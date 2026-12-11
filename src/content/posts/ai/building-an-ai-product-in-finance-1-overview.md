---
title: "Building an AI Product in Finance, Part 1: Overview"
description: "A map of an AI assistant at a consumer brokerage, and why chat can feel live even after you leave the screen."
pubDate: 2026-09-19
categories:
  - AI
toc: true
cover:
  src: /images/2026-09-19-ai-product-in-finance-1-overview/cover.jpg
  alt: "Cartoon portal title card for the series Building an AI Product in Finance, Part 1: Overview"
---

In early 2025, my team was asked to build an AI product at a consumer brokerage. The job was easy to say: answer with that customer's context, then take the action inside the app when they ask.

I built most of the system. One post cannot cover it, so this is a series.

This post is the map, then the one design that made chat feel live on a phone: stream while you are looking, catch up when you come back.

---

Story — early 2025
------------------

I wanted the chat to feel live. Paragraphs arrive as they are ready. The user should not wait on a spinner and then get a wall of text.

Phones do not stay on the screen. People switch apps. The OS kills the connection. The answer is still being written.

> A live stream is a radio station. If you leave, you miss it.
>
> A saved turn is a recording. You can come back and pick up where you stopped.

The first version only streamed. It felt great until someone left.

Then I tried only asking "anything new?" Resume was easy. The chat felt dead.

So I use both. While you are on the screen, paragraphs stream in. When that stretch is done — or you leave — the phone checks in for anything that arrived later. The model does not run again.

I send whole paragraphs, not a drip of half-sentences. Legal wanted that.

---

The Infrastructure
------------------

![Map of the assistant. The live path is the phone, a front door, a queue, and a worker.](/images/2026-09-19-ai-product-in-finance-1-overview/fig-01.png "focus:stream-queue")

This is the map. The bright path is the live one. The rest of the boxes get their own posts.

The phone talks to a front door. The door does not think. It takes the question, gives the phone a handle, and puts the work on a queue. A worker picks it up, writes the conversation, and talks to the model.

If you leave and come back, you bring the same handle. The worker already has the recording.

Under that there is a second path for us: a daily check of the cases I keep in the repo, and jobs that fill the knowledge store. Not this post.

The point of the map: the phone never talks to the agent directly. That split is what makes streaming and leaving the same design.

The next picture is how the service is cut.

![Three layers: the door, the service, and a separate runner that talks to the model.](/images/2026-09-19-ai-product-in-finance-1-overview/fig-02.png)

HTTP, the turn, and the model have different owners. I can stop a turn without tearing down the website. I can test the agent without calling a model.

On a quiet day the first paragraph shows up in about **two seconds**. The user is already reading. The rest of the turn is still running.

Two ideas, and that is the architecture:

- Different owners for the door, the turn, and the model.
- Say what to measure. Do not sprinkle timers through the agent.

---

Hybrid Streaming
----------------

The recording is a numbered list: this paragraph, that tool, the final answer. Come back means "give me everything after number n." The model still ran once.

While you are there, the live stream writes those events as they happen, then closes on purpose. After that, the phone checks in for leftovers — a late tool, a follow-up, a cancel.

Cancel is another line on the same list. The worker sees it and stops.

![Stop flows down through chat, the stream, and the model client, then unblocks.](/images/2026-09-19-ai-product-in-finance-1-overview/fig-04.png)

If you never come back, the worker still finishes, or it hits a deadline. The next time the conversation opens, the missed pieces are already there.

---

Next
----

The map has other boxes. They belong in later posts.

Next is [Part 2](/blog/posts/building-an-ai-product-in-finance-2-agent-loop/) — the agent loop, the prompt, and how I pack context. After that, the daily check that tells me if the harness is healthy. Then the eval sandbox, with fake cases and no personal data.
