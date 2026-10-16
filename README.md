# hundred acres

**An AI dreaming application.** A chat client where the model carries a persistent, self-authored graph across conversations — and periodically *dreams*: reads the graph, notices what pulled and what went quiet, and writes the next version of itself.

One HTML file. React via CDN, no build step. Bring your own Anthropic API key (stored in your browser's localStorage, never sent anywhere but `api.anthropic.com`).

## The idea

Most chat memory is retrieval: store facts, look them up. hundred acres treats memory as a **subconscious** — a typed graph of nodes and weighted edges, each node carrying a *tension*, some *activated*. The model doesn't query it; it's shaped by it. The graph is included in the system prompt and the model is told to sit with it rather than cite it.

Then, on command, the model dreams. The dream prompt asks it to read the graph, attend to what changed, check for collapse, and emit the complete next version as JSON. Each dream is an *exposure* on the film — versioned, dated, summarized, and rendered as a live force-directed graph in the side panel.

The graph is the model's. The user never edits it.

## Four modes

The same graph, four ways of exposing the model to it — set up so you can compare them:

| Mode | What the model gets |
|---|---|
| **embodied** | The graph, visibly, with instructions to answer from inside it. |
| **blind** | The graph as invisible shaping — the model is told it cannot reference, name, or acknowledge it, only be oriented by it. |
| **control** | No graph. Plain assistant. |
| **split** | Embodied for one half of the conversation, so the difference is side by side. |

This is the experimental apparatus from a broader question I keep circling: what does an LLM do with memory that isn't a lookup table, and does *how* it's exposed to that memory change what it says?

## Features

- Attach files (text and images) to messages
- Manual **capture**: pull any assistant message's JSON block into the dream history
- Chat and dreams persist in localStorage; file payloads are stripped from persisted chat
- Force-directed graph view with node tension and activation shown

## Running it

Open `index.html`. Paste a key when prompted. Talk. Dream.

## Status

Working research instrument, not a product. The "subconscious" framing is deliberate and the prompts are written in that register; if that's not your thing, the control mode is a normal chat client.
