---
title: "A local LLM inside a Qt app: building Brain Q&A"
date: 2026-12-02 12:00:00 +0100
categories: [AI, Qt]
tags: [llm, ollama, llama, qt6, qml, cpp, local-ai]
mermaid: true
render_with_liquid: false
---

Every app with a help screen has the same problem. You write answers to the questions you expect, and the user asks something else. And it's not only help screens. It's every app that has something to explain to its user.

Someone wants one short sentence. Someone else wants the long version with examples. Static text can't do any of that. It says the same thing to everyone, once.

A large language model (LLM) can. It can take your content and answer questions you never wrote down, in the style the user asks for, and keep talking when they want more. The app stops being a page the user reads and becomes something they can talk to.

I'm not an AI or LLM expert. I'm a developer who is curious about the new tools and wants to see what they can really do, beyond the demos. So I built something small with one.

Here I'll show you how I put a small local LLM inside a Qt app: how the app talks to the model, how the right context gets to it, what the numbers look like on a laptop, and what went wrong.

## What I wanted to build

A very small proof of concept: a Qt Quick app with C++ logic that asks a local model questions and shows the answer as it is written.

The app is called **Brain Q&A**. You pick a part of the brain from a list and ask a question about it. The model answers using a short Markdown file about that part. You can ask follow-up questions, and "New chat" starts again.

<video controls autoplay loop muted playsinline width="100%" style="max-width:720px">
  <source src="/assets/images/brain-qa/brain-qa.mp4" type="video/mp4">
</video>

The brain is just the topic. The same idea works for a user manual, device docs, or a product's help pages.

## Why local

- **Privacy:** the questions and the data never leave the computer.
- **Offline:** once the model is downloaded, no network is needed.
- **No API costs:** no account, no key, no bill per question.

For the embedded and desktop world I work in, those three matter a lot.

## Architecture

There are four pieces:

- **QML UI** (`qml/Main.qml`): the part list, the question field and the conversation.
- **`OllamaClient`** (`src/OllamaClient.cpp`): a C++ class exposed to QML. It reads the files, builds the request, sends it and parses the reply.
- **Ollama:** a local server that runs the model. It listens on `http://localhost:11434` and has a simple HTTP API.
- **`ai-data/`:** the knowledge base. One Markdown file per brain part, plus a `context/` folder with the rules for the assistant.

```mermaid
flowchart LR
    UI["QML UI<br/>Main.qml"] -- "ask(part, question)" --> C["OllamaClient<br/>C++"]
    D[("ai-data/")] -- "rules + one part file" --> C
    C -- "POST /api/chat" --> O["Ollama<br/>llama3.2:1b"]
    O -- "streamed chunks" --> C
    C -- "transcript property" --> UI
```

[Ollama](https://ollama.com) does the heavy lifting. You install it, run `ollama pull llama3.2:1b`, and the model is ready to answer HTTP requests. The Qt side only needs `QNetworkAccessManager` and `QJsonDocument`. No AI library, no Python.

## How the context gets to the model

A language model remembers nothing between requests. Every request has to carry the rules, the facts and the conversation so far.

The whole `ai-data/` folder is about 125 KB, roughly 30,000 tokens. My model's context window is 8,192 tokens, so it doesn't fit. And a small 1B model does better with a short, focused prompt anyway: less noise, better chance of answering from the right facts.

So each question sends only what it needs:

| Message | Content | Size |
|---|---|---|
| system | `context/01-assistant-rules.md` + the selected part file | ~1,400 to 1,700 tokens |
| user / assistant | the last 6 questions and answers about this part | grows with the chat |
| user | the new question | a few tokens |

The rules say how to behave: answer from the data, don't invent facts, 2 to 6 sentences, no lists, stay on topic. The part file has the facts. The user already picked the part in the list, so the app knows which file to load. No search, no vector database.

The history makes follow-ups like "tell me more about the second point" work. Over three questions the prompt grew from 1,362 to 2,286 tokens, so 6 exchanges still fit. A new part or "New chat" clears it.

The other `context/` files are never sent. They're notes for me and for the next steps.

## The code

Everything that talks to the model lives in one C++ class, `OllamaClient`. It's registered with `QML_ELEMENT`, so QML creates it like any other type.

```cpp
class OllamaClient : public QObject
{
    Q_OBJECT
    QML_ELEMENT
    Q_PROPERTY(QVariantList parts READ parts CONSTANT FINAL)
    Q_PROPERTY(QString transcript READ transcript NOTIFY transcriptChanged FINAL)
    Q_PROPERTY(bool busy READ busy NOTIFY busyChanged FINAL)
    Q_PROPERTY(QString error READ error NOTIFY errorChanged FINAL)

public:
    Q_INVOKABLE void ask(const QString &partId, const QString &question);
    Q_INVOKABLE void cancel();
    Q_INVOKABLE void clearChat();
};
```

QML calls three methods and reads four properties. It knows nothing about HTTP, JSON or Ollama. Here is what happens to one question.

**On start**, the object lists every `ai-data/*.md` file and fills `parts`. The `ComboBox` uses it as its model, so adding a new brain part means adding one Markdown file.

**`ask()`** reads the rules file and the selected part file, glues them into the system message, adds the history and the new question, and posts this to `http://localhost:11434/api/chat`:

```json
{
  "model": "llama3.2:1b",
  "stream": true,
  "options": { "temperature": 0.3, "num_ctx": 8192 },
  "messages": [
    { "role": "system",    "content": "<rules> ### PART DATA <part file>" },
    { "role": "user",      "content": "What does it do?" },
    { "role": "assistant", "content": "<earlier answer>" },
    { "role": "user",      "content": "Tell me more about the second point." }
  ]
}
```

`stream: true` makes Ollama send the answer as it's written, so the first words show up after about a second. A temperature of 0.3 keeps the answers close to the facts instead of creative. `num_ctx` is the context window. On the Qt side it's a plain `QNetworkAccessManager::post()`, with a 120-second timeout because the first request may have to load the model.

**The reply** comes back as NDJSON, one small JSON object per line, each with a few characters of the answer. The catch is that `readyRead` doesn't care about lines: one signal can bring half a line, or three and a half. So the bytes go into a buffer, and only complete lines are parsed. Each piece is appended to the answer, and `transcriptChanged` is emitted.

**In QML** the conversation is a single binding:

```qml
text: client.transcript
```

Every chunk updates the binding, and the text grows on screen. No timers, no manual refresh. `busy` turns the Ask button into Stop (which calls `cancel()`) and locks the part list, and `error` shows up in a red label, for example when Ollama isn't running.

**When the answer is complete**, the question and answer go into the history, the oldest exchange is dropped past 6, and `busy` goes back to false. `clearChat()` is what "New chat" and a new part selection call.

## The numbers

Measured on my own laptop:

- **Hardware:** MacBook Air, Apple M4, 16 GB RAM
- **Ollama:** 0.40.15
- **Model:** `llama3.2:1b`, 1.2 billion parameters, Q8_0 quantization, 1.3 GB download

| | Value |
|---|---|
| Memory while loaded | 1.7 GB at `num_ctx` 8192 (1.5 GB at 4096) |
| Runs on | 100% GPU |
| Cold start, first word | ~3.0 s (~1.6 s of that is loading the model) |
| Warm, first word | ~0.9 s |
| Reading the prompt | ~1,600 to 1,800 tokens/s |
| Writing the answer | ~65 to 70 tokens/s |
| Typical answer | 350 to 640 tokens, 6 to 10 s in total |

A few things I noticed:

- **The speed stays flat as the chat grows.** With the history, the prompt went from 1,362 to 2,286 tokens, and generation stayed at 66 to 69 tokens/s.
- **A bigger context window costs memory.** Going from 4,096 to 8,192 tokens added about 200 MB.
- **Ollama caches the prompt.** When I asked the same part a second question, the first word came after 0.03 s. The system message was the same as before, so Ollama didn't have to read it again.

For a 1.3 GB model on a fanless laptop, that is fast enough to feel like a conversation.

## What went wrong

The answers' content looked broadly correct. Following the rules was a different story:

- **It ignores the length rule.** I asked for 2 to 6 sentences and got 350 to 640 tokens.
- **It ignores "no lists, no headings"** in 4 of 5 answers. The UI shows plain text, so the user sees raw `**asterisks**`. You can spot them in the video.
- **It refuses off-topic questions with the wrong phrase.** "What is the capital of France?" got "I do not have that information in my data" instead of "I can only help with the brain".

I left the length rule in on purpose. A 1B model follows some instructions and forgets others once the answer gets going.

## What I'd do next

- **Render the markdown instead of fighting it.** `TextEdit` can show Markdown with `textFormat: TextEdit.MarkdownText`. If the model insists on `**bold**`, the UI might as well show it bold.
- **Load related parts.** A question about the hippocampus often touches the amygdala. The part index in `context/` could tell the app which neighbour files to add, as long as they fit in the window.
- **A more structured prompt.** The prompt template in `context/` is a first idea for that. I want to see if short, clearly labelled sections work better than one long list of rules.
- **Cap the length in code.** Ollama has a `num_predict` option that stops the answer after a set number of tokens. It cuts the answer mid-sentence, so it's a safety net, not a fix.
- **Try a bigger model.** The model name can be changed with the `BRAIN_AI_MODEL` environment variable, so trying a 3B model is one line. It will be slower and use more memory, and I want to see if it follows the rules better.

## Recap

- A local model is easy to reach from Qt. Ollama gives you an HTTP API, and `QNetworkAccessManager` plus `QJsonDocument` are all you need.
- **The context is the real work.** The model knows only what you send, so send little and send the right thing: the rules, one part file, and a short history.
- **Streaming makes it feel fast.** The first word after under a second matters more than the 6 to 10 seconds for the whole answer.
- **A 1B model gets the facts mostly right and the rules mostly wrong.** Plan for that in the UI.
- On a MacBook Air with an M4, it uses 1.7 GB of memory and writes about 65 to 70 tokens per second.

For me the most interesting part is the use case: the user asks the questions I didn't predict, in the style they want, and keeps asking. Even with a small model on a laptop, that already works.

The code for this post is in the [brain-qa](https://github.com/mateusz-fejcher7/brain-qa) repository.
