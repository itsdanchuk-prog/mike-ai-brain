# Mike — an AI partner that remembers you

Chat AIs are generic, and they forget. Every new chat starts from zero.

Mike is different: **his brain is this folder.** Who you are, how you like to work, what you've decided, what he's learned — all of it lives in plain text files on your computer. You can read them, edit them, and take them with you to a better model when one comes out. The memory was never inside the AI.

## What you need

- **[Claude Code](https://claude.com/claude-code)** — the AI that reads and writes the folder. It needs a Claude subscription or an Anthropic API account.
- **[Obsidian](https://obsidian.md)** — free. Optional, but it's the nicest way to see and edit Mike's brain.

## Setup

1. **Download this folder.** Click the green **Code** button above → **Download ZIP**, and unzip it wherever you like.
2. **Install Obsidian**, open it, choose **Open folder as vault**, and pick the `mike` folder.
3. **Install Claude Code** by following the [official guide](https://claude.com/claude-code).
4. **Open a terminal inside the `mike` folder** and run:
   ```
   claude
   ```
5. **Say hi.** Mike will see it's his first day and interview you — a few questions, one at a time. Then he saves what he learned, and he'll know it in every session after that.

## What's inside

```
mike/
├── CLAUDE.md          ← the first thing Claude Code reads: "go to START HERE"
├── START HERE.md      ← what Mike loads every session, and the first-day interview
├── INDEX.md           ← the map: which file to open for which need
├── DECISIONS.md       ← every decision you make, with the reason
├── 00 Core/
│   ├── user.md        ← who you are — filled in on day one
│   ├── mike.md        ← who Mike is and how he works
│   └── memory.md      ← how he saves things, and where
├── 01 Specialists/    ← Mike's team — one file per kind of work
├── 02 Projects/       ← one folder per piece of work
└── 03 Knowledge/      ← books, courses and videos he's learned from
```

## How it grows

- **Teach him:** give him a video transcript or notes and say *"learn this."* It goes into `03 Knowledge/`.
- **Hire a specialist:** say *"create a specialist for marketing."* It becomes a file in `01 Specialists/` that uses that knowledge.
- **Correct him:** when he gets something wrong, tell him how it should be done. He updates the file, so the fix sticks.

Everything is plain text. If you don't like how Mike behaves, open `00 Core/mike.md` and change it.
