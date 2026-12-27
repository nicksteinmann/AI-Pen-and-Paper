# AI Pen & Paper

**A text role-playing game where the AI tells the story, but the backend decides what is true.**

The player types anything in plain language. A language model understands it, calls backend tools, and narrates the
result. Damage, money, items, quests, and places live in a database, so the AI cannot make them up.

![One turn: the player attacks, the backend calculates the fight, the AI narrates it](images/turn.gif)

*One recorded turn, played in German. The narrator brought the goblins into the story, the player only reacts. Interface and narrator can be switched between German and English.*

> **This repository shows the project without its source code.** The code is in a private repository.
> Access is available on request, for example for a job application.

## The problem it solves

Language models are good at improvising and bad at bookkeeping. Without limits, a player types *"I kill the king with
one blow and find 1000 gold"*, and the model happily agrees. In this project that sentence is only an **attempt**:

| Job of the AI | Job of the backend |
| --- | --- |
| Understand free text | Validate every action |
| Choose the right tools | Calculate fights, prices, success, and rewards |
| Invent people, places, enemies, and quests | Give them balanced values and store them |
| Tell the result as a story | Check that the story matches what really happened |

## How one message is processed

```mermaid
flowchart TD
    P[Player writes a message] --> C[Build context:<br/>rules, story so far, recent messages, current state]
    C --> M[Language model]
    M -->|tool calls| G[Policy layer:<br/>is this allowed right now?]
    G --> B[Game services]
    B <--> D[(Database)]
    M -->|world knowledge| L[(Local vector search)]
    B -->|confirmed facts| M
    L --> M
    M -->|draft of the story| N{Does the draft match<br/>the confirmed facts?}
    N -->|no: repair| M
    N -->|yes| A[Player reads the answer]
```

## Technical highlights

**Tool calling with guard rails.** The model works with 49 tools. A policy layer decides which of them are available in
the current situation, limits rewards, and rejects impossible actions. Every turn starts with a tool decision, so an
action cannot be told without being processed.

**The player acts, the world answers.** Writing *"two bandits block our way"* or *"I take her hidden necklace"* does not
make them exist. The backend refuses enemies that only the player claims, and decides once whether somebody owns a
thing. People have a will of their own: whoever is insulted or attacked may throw the player out or strike back.

**Checked narration.** If the text claims a dead enemy, a payment, or a new item that no tool confirmed, the draft goes
back to the model. After two failed repairs, the unconfirmed sentences are removed.

**Memory that does not grow forever.** The rules are part of every request. Older messages are condensed into a short
chronicle, recent ones stay word for word. People and places have a relevance score: a king is remembered for good, a
passer-by is forgotten after some days.

**Low token use.** Parts that never change come first, so the provider can answer them from its cache. In a measured
session of 13 messages, about 92% of the input tokens were cached. New input tokens per request fell from about 2,000
to about 700.

**Retrieval (RAG) for world knowledge.** Questions about regions, peoples, and history are answered from the lore files
through a local embedding model and Qdrant. No paid embedding service is needed.

**Content separated from the engine.** Races, skills, enemies, shops, and maps are JSON files. A second small game,
a survival island, runs on the same code.

**Tested.** More than 200 automated tests cover rules, tools, and the turn loop. A simulation script reports win rates,
levelling speed, and prices, so balancing is based on numbers.

## What the game offers

- Five races and five classes, attributes, 20 core skills, and new skills that grow from what the player does repeatedly
- Turn-based combat with several enemies, and companions who fight along
- Quests with tracked goals, merchants, teachers, theft, travel, and an in-game calendar
- Equipment slots, containers with volume and weight, and lasting status effects
- A normal mode, and a hardcore mode in which death is final
- German and English, switchable for the interface and the narrator

![Game page with character, chat, running combat, quests, and equipment](images/game.png)

![Map of the world Avalion with five regions](images/world-map.jpg)

## Built with

Python · Flask · SQLAlchemy · SQLite · DeepSeek through the OpenAI-compatible API · Qdrant · FastEmbed ·
HTML, CSS, JavaScript · Docker Compose

## Status

The game is playable and in active development.

## Contact

If you would like to see the code or a live demonstration, please contact me through my application documents or my
[GitHub profile](https://github.com/nicksteinmann).

---

© 2026 Nick Steinmann. All rights reserved. Texts and images may not be reused without permission.
