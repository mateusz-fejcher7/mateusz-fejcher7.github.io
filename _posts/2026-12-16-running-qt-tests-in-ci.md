---
title: "Running Qt tests in CI: a red test blocks the merge"
date: 2026-12-16 12:00:00 +0100
categories: [CI/CD, Qt]
tags: [ci, github-actions, qt6, qttest, qtquicktest, ctest, cmake]
mermaid: true
render_with_liquid: false
---

CI is green, so you merge. Then the todo list starts saving titles with spaces around them, because the change broke `add()`. The code compiled, and that's all CI checked.

Tests are one of the most important parts of a project. I believe they are the most important. When a change breaks some logic or a feature, the tests tell you right away. You catch the problem early, and you don't have to spend your time or your focus hunting for it.

Tests also let you trust a code change. That matters even more now, when AI can write hundreds of lines of code in a minute. You can still try the app and its features by hand. But reading all the generated code and testing every feature of the whole app takes a lot of time.

In the [previous post](https://mateusz-fejcher7.github.io/posts/docker-in-ci-your-own-qt-build-image/) CI got its own Qt 6.12 image, and every push ended with a green build. But a green build only tells you the code compiles. Wire the Delete button to nothing, and CI is still green.

In this post CI starts running real tests: a smoke test that starts the app, Qt Test for the C++ model, and Qt Quick Test for the QML. The results show up in the PR, and at the end a PR with a red test can't be merged.

## Three kinds of tests, one runner

The demo app is the same small todo list you already know: a C++ model (`TodoModel`) and two QML files (`Main.qml`, `TodoDelegate.qml`). It gets three kinds of tests:

- **Smoke test:** does the app start at all?
- **Qt Test:** does the C++ logic in `TodoModel` work?
- **Qt Quick Test:** do the QML components react to clicks the right way?

All three are registered in **CTest**, the test runner that comes with CMake. CI doesn't need to know about any of them. It calls one command, `ctest`, and CTest runs everything.

```mermaid
flowchart LR
    A[ctest] --> B[smoke<br/>does the app start?]
    A --> C[tst_todomodel<br/>Qt Test, C++]
    A --> D[tst_qml<br/>Qt Quick Test, QML]
    C --> E[JUnit XML]
    D --> E
    E --> F[Test report in the PR]
```

The two Qt test programs also save their results as **JUnit XML**, a common file format for test results that GitHub tools can read. That's how the results end up in the PR as a table. The details come later, in the CI part.

`Qt6::Test` and `Qt6::QuickTest` are already in the image from post 2. They come with the Qt packages we installed there. **The Dockerfile doesn't change**, so CI doesn't build a new image either.

## First, make the code testable

Until now `TodoModel` and the QML files were compiled into the app itself. A test program can't link an executable, so there was nothing for a test to use.

The fix is small: the QML module moved into a static library, `todoapp_qml`. The app and the tests both link it, and the app itself is now only `main.cpp`. At the end of the top-level `CMakeLists.txt`, `enable_testing()` and `add_subdirectory(tests)` switch the tests on.

The full file is in the repository: [CMakeLists.txt](https://github.com/mateusz-fejcher7/qt-cicd-demo/blob/03-qt-tests-in-ci/CMakeLists.txt).

## Smoke test: does it start?

The cheapest test there is: start the app headless, wait 8 seconds, and check it's still running.

```cmake
# Start the app headless for 8 s.
# Exit 124 = timeout killed it = still running = pass.
# Exit 255 = QML failed to load (exit(-1) in main.cpp) = fail.
add_test(NAME smoke
    COMMAND sh -c "timeout 8 \"$0\"; test $? -eq 124" $<TARGET_FILE:todoapp>
)
```

- **`timeout 8`** kills the app after 8 seconds and returns exit code 124. For an app that would run forever, 124 means success.
- **If QML fails to load**, `main.cpp` calls `exit(-1)`, the app quits right away with 255, and the test fails.
- **`$<TARGET_FILE:todoapp>`** is the full path to the built app. It's passed to `sh` as `$0`.

The app needs no screen, because the test sets `QT_QPA_PLATFORM=offscreen`.

Why bother with such a simple test? Because QML errors are often found only at runtime. I added `import NoSuchModule` to `Main.qml` to try it. The build was green, and the smoke test failed in 0.05 s with `module "NoSuchModule" is not installed`. A missing module means `Main.qml` can't load at all, so the app exits right away. The smoke test doesn't catch everything, though. With a smaller error, like a typo in a binding, Qt only prints a warning and the app keeps running. That's what the other tests are for.

## Qt Test for the model

`TodoModel` has three things worth testing: `add()` trims the title and rejects empty ones, `remove()` and `toggle()` ignore rows that don't exist, and `toggle()` tells the view that something changed.

A Qt Test is a class with private slots, and every slot is one test function. `QCOMPARE` checks two values, and when they differ it prints both and stops the test. `QTEST_MAIN` at the end of the file writes `main()` for you.

The nicest part is the **data-driven test** for `add()`. Instead of five test functions for five inputs, there's one test plus a table. The `add_data()` function fills the table, and Qt Test runs `add()` once for every row:

```cpp
QTest::newRow("plain")           << "milk"     << true  << "milk";
QTest::newRow("spaces around")   << "  milk  " << true  << "milk";
QTest::newRow("tab and newline") << "\tmilk\n" << true  << "milk";
QTest::newRow("empty")           << ""         << false << "";
QTest::newRow("only spaces")     << "   "      << false << "";
```

The columns are: input, should `add()` accept it, what should be stored. The row names show up in the output and in the report, so a failure tells you exactly which input broke.

`toggle()` is checked with **`QSignalSpy`**. A view only redraws a row when the model emits `dataChanged`. If `toggle()` forgets the signal, the data is right, but the checkbox on screen never updates. The spy records every emission, so the test can count them.

The full file is in the repository: [tests/tst_todomodel.cpp](https://github.com/mateusz-fejcher7/qt-cicd-demo/blob/03-qt-tests-in-ci/tests/tst_todomodel.cpp).

In `tests/CMakeLists.txt` the test is a normal executable that links `todoapp_qml` (the model is plain C++, no QML engine needed), registered with `add_test`:

```cmake
add_test(NAME tst_todomodel
    COMMAND tst_todomodel -o ${JUNIT_DIR}/tst_todomodel.xml,junitxml -o -,txt
)
```

The two `-o` options are for the CI report, I'll come back to them.

## Qt Quick Test for the QML

Qt Quick Test runs tests written in QML. That's handy for QML components, because the test talks to them the same way the app does.

The C++ side is one line, `QUICK_TEST_MAIN(todoapp)`. It creates a QML engine, finds every `tst_*.qml` file in a folder and runs it. Two things in CMake make it work:

- **The test links `todoapp_qmlplugin`**, the QML plugin that `qt_add_qml_module` creates next to the library. So `import TodoApp` in a test just works, with no import path to set.
- **`QUICK_TEST_SOURCE_DIR`** points at `tests/qml/`. The `.qml` test files are read from there at runtime.

`TodoDelegate` is one row of the list: a checkbox, a label and a Delete button. The tests click the checkbox and the button and check that `toggled` and `removed` are emitted, and that a done item is struck out. To find the controls from a test, each one got an `objectName`. That's the only change to the app's QML.

One test, to show the idea:

```qml
function test_deleteEmitsRemoved() {
    const delegate = createDelegate(false)
    spy.target = delegate
    spy.signalName = "removed"
    spy.clear()

    mouseClick(findChild(delegate, "deleteButton"))
    compare(spy.count, 1)
}
```

`mouseClick` simulates a mouse click, and `SignalSpy` is the QML twin of `QSignalSpy`. The `TestCase` has `when: windowShown`, so no test starts before the window is on screen. Clicks sent earlier go nowhere.

One trap I hit: my first clicks did nothing. `TestCase` is an invisible item, and items created inside it get no mouse events. So the delegate is created in a visible root `Item` instead.

The second file, `tst_todomodel.qml`, calls `add("  milk  ")` from QML and checks it stores `"milk"`. So the model is tested from QML too, not only from C++.

The full files are in the repository: [tests/qml/](https://github.com/mateusz-fejcher7/qt-cicd-demo/tree/03-qt-tests-in-ci/tests/qml).

## Run it locally first

Same commands as in [post 2](https://mateusz-fejcher7.github.io/posts/docker-in-ci-your-own-qt-build-image/#try-it-on-your-machine-first), plus `ctest`:

```sh
docker run --rm --platform linux/amd64 -v "$PWD":/src \
  ghcr.io/mateusz-fejcher7/qt-cicd-demo/qt-ci:fe1306eacdd6 sh -c "
  cmake -S . -B /tmp/build -G Ninja -DCMAKE_BUILD_TYPE=Release &&
  cmake --build /tmp/build &&
  ctest --test-dir /tmp/build --output-on-failure"
```

This uses the image CI built on GHCR, so you don't even have to build it yourself. The result:

```
1/3 Test #1: smoke ............................   Passed    8.04 sec
2/3 Test #2: tst_todomodel ....................   Passed    0.09 sec
3/3 Test #3: tst_qml ..........................   Passed    0.41 sec

100% tests passed, 0 tests failed out of 3
```

The smoke test takes 8 seconds by design. The real tests take half a second together.

It works outside Docker too. The tests set `QT_QPA_PLATFORM=offscreen`, so they run without a window popping up.

## Tests in CI

### Results the PR can read

`ctest` prints text. To show the results in the PR, the report action needs the JUnit XML files.

Qt Test can write JUnit itself. That's what the two `-o` options in `add_test` do:

```
-o build/junit/tst_todomodel.xml,junitxml   ->  JUnit file for the report
-o -,txt                                    ->  normal text output to the console
```

Without the second `-o`, the console output would be empty, and the log in CI would be too. The `junit` folder is created at configure time:

```cmake
set(JUNIT_DIR ${CMAKE_BINARY_DIR}/junit)
file(MAKE_DIRECTORY ${JUNIT_DIR})
```

CTest can write JUnit too, but it only knows about whole programs, so you'd get three rows: smoke, tst_todomodel, tst_qml. Qt Test's own JUnit has one row per test function, and the report names exactly which function failed.

The smoke test is a shell command, not a Qt Test, so it has no JUnit file and no row in the report. If it fails, the Test step goes red and the log shows why.

### A new job: `test`

The workflow now has three jobs:

```
push / PR
   |
job "image":  make sure the image exists        (same as post 2)
   |
job "build":  configure + build  ->  upload the build folder
   |
job "test":   download the build folder  ->  ctest (smoke, C++, QML)  ->  test report
```

Why a separate job? So the color tells you what broke. **A red `build` is a compile error. A red `test` is a failing test.** And when the build fails, `test` doesn't start at all.

`build` gets two new steps at the end:

```yaml
      # tar keeps the execute bit, an artifact alone would lose it
      - name: Pack the build folder
        run: tar -cf build.tar build

      - name: Upload the build folder
        uses: actions/upload-artifact@v7
        with:
          name: build
          path: build.tar
          retention-days: 1
```

- **An artifact** is a file a job uploads to GitHub, so a later job (or a person) can download it. Jobs run on separate machines, so this is how they share files.
- **`tar` first**, because artifacts don't keep file permissions. Without it, the test programs lose their execute bit and can't start.
- **`retention-days: 1`**: the build folder is only needed for this run. No point keeping it for the default 90 days.

Then the new job, piece by piece.

#### 1. Wait for `build`, use the same image

```yaml
  test:
    needs: [image, build]
    runs-on: ubuntu-24.04
    permissions:
      contents: read
      packages: read
      checks: write
    container:
      image: ${{ needs.image.outputs.ref }}
      credentials:
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
```

- **`needs: [image, build]`**: `test` starts only after `build` is green. It also lists `image`, because a job can only read the outputs of jobs it lists directly, and it needs the image tag.
- **Same container as `build`.** The tests run on exactly the binaries that were built, in the same environment. Build once, test that build.
- **`checks: write`**: the test report creates its own check in the PR. That's the only extra permission, and only this job gets it. `build` stays read-only.

#### 2. Get the code and the build

```yaml
      - name: Check out the code
        uses: actions/checkout@v5

      - name: Download the build folder
        uses: actions/download-artifact@v8
        with:
          name: build

      - name: Unpack the build folder
        run: tar -xf build.tar
```

Why check out the code again? Qt Quick Test reads the `.qml` test files at runtime, from `QUICK_TEST_SOURCE_DIR`.

The order matters. Checkout cleans the folder first, so it would delete an unpacked build. Checkout first, then unpack.

#### 3. Run the tests

```yaml
      - name: Test
        run: ctest --test-dir build --output-on-failure
```

The same command as locally. `--output-on-failure` prints the full output of a failing test. Without it you only see "Failed".

#### 4. The report, even when tests fail

```yaml
      - name: Test report
        if: ${{ !cancelled() }}
        uses: mikepenz/action-junit-report@v6
        with:
          check_name: Test report
          report_paths: build/junit/*.xml
```

The action reads the JUnit files and turns them into a table in the run summary and a check in the PR.

The `if:` line is the one that's easy to forget. By default a step only runs if every step before it passed. So when a test fails, the Test step goes red and the report is skipped. You'd get a report every time it's all green, and never when you need it.

`!cancelled()` says "run this even after a failure". It's like `always()`, with one difference: it doesn't run when someone cancels the workflow. GitHub's docs recommend it over `always()`.

The full file is in the repository: [.github/workflows/ci.yml](https://github.com/mateusz-fejcher7/qt-cicd-demo/blob/03-qt-tests-in-ci/.github/workflows/ci.yml).

### A green run

![Green run with the test summary](/assets/images/ci-cd/tests-green-run.png)

Three jobs in a row, all green, and a **test summary: 18 ran, 18 passed**. "Test report" is listed as its own check under the jobs.

The whole run took 1m 53s. In post 2 it was 47 s to 1 min. The `test` job alone took 49 s, and 8 of those are the smoke test.

Why 18 when there are 8 test functions? Qt Test adds `initTestCase` and `cleanupTestCase` to every test class, and they get rows too. 10 rows come from `tst_todomodel` (5 of them are the rows of the `add` table) and 8 from `tst_qml` (two QML test cases).

The **build** artifact at the bottom is the build folder, 485 KB. The tar file is 3.1 MB, upload-artifact zips it.

## Make it fail on purpose

A test you've never seen fail is a test you can't trust. So I broke `add()`:

```cpp
bool TodoModel::add(const QString &title)
{
    const QString trimmed = title;   // was: title.trimmed()
    ...
```

Pushed to the PR, and:

![Red run, test summary and annotations](/assets/images/ci-cd/tests-red-run.png)

- **`image` and `build` are green, `test` is red.** You know right away it's not a compile error.
- **The summary: 18 ran, 14 passed, 4 failed.**
- **The annotations name the failing tests**: three rows of `TestTodoModel::add` (`spaces around`, `tab and newline`, `only spaces`) and `TodoModelFromQml::test_addTrims` from QML. One small bug, caught from C++ and from QML.

The annotations point at `TestTodoModel#L1`, not at the real line. Qt Test's JUnit has no field for file and line. The real location is in the log of the Test step:

![Test step log with Actual and Expected](/assets/images/ci-cd/tests-red-log.png)

```
FAIL!  : TestTodoModel::add(spaces around) Compared values are not the same
   Actual   (titleAt(model, 0)): "  milk  "
   Expected (stored)           : "milk"
   Loc: [/__w/qt-cicd-demo/qt-cicd-demo/tests/tst_todomodel.cpp(47)]
```

Actual vs expected, file and line. The `only spaces` row fails a bit earlier, on line 44: `add("   ")` should return `false`, and now it returns `true`, because three spaces aren't empty until you trim them.

## Block the merge

A red check is only a hint. Nothing stops you from clicking **Merge** anyway. To make it a rule, add a **ruleset** on `main`:

1. Repository **Settings -> Rules -> Rulesets -> New branch ruleset**.
2. Target: the default branch (`main`), enforcement **Active**.
3. Turn on **Require status checks to pass** and add two checks: `build` and `test`.

Rulesets are free on public repositories. Back on the PR with the broken `add()`:

![Merge blocked by the required checks](/assets/images/ci-cd/merge-blocked.png)

**Required checks failing**, and the **Squash and merge** button is greyed out. "1 required failing, 1 failing": `test` is required, Test report isn't.

After undoing the break, everything is green again and the button is back:

![Ready to merge after the fix](/assets/images/ci-cd/merge-ready.png)

One side effect: the ruleset also blocks direct pushes to `main`. From now on every change goes through a PR, which is the point. Pushing tags still works.

## What this setup doesn't do

These tests check **pieces** of the app: the C++ model, one QML component at a time. They don't start the whole app and click through it like a user would: type a todo, press Add, tick it, delete it. For example, if `Main.qml` stopped calling `remove()` when you click Delete, these tests would still pass. Testing the whole app gets its own post.

## Recap

At the start, a green check only told you that the code compiles. Now it tells you more:

- **The app starts.** The smoke test checks it.
- **The C++ logic works.** Qt Test checks it.
- **The QML behavior is checked.** Qt Quick Test clicks the controls and checks the result.

All of it runs on every PR, and a PR with a red test can't be merged. When I broke `add()` on purpose, CI caught it in under two minutes and named the exact tests that failed.

That's the trust I wrote about at the beginning. It doesn't matter if you or an AI wrote the change. You still need to review the code, but you don't have to check these pieces by hand after every change. The tests do it for you, and you keep your time and focus for other things.

The code for this post is in the [qt-cicd-demo](https://github.com/mateusz-fejcher7/qt-cicd-demo) repository, at the tag `03-qt-tests-in-ci`.
