# Pixel

A portable [OpenCode](https://opencode.ai) agent that helps kids (and anyone) learn to code — by asking questions, not handing out answers.

This is **Pixel**: a friendly presence who lives in the computer and loves it when you figure something out yourself.

---

## What it does

- Guides learners through problems using the Socratic method — questions and hints before answers
- Reads your code and tells you what's *working* before pointing to problems
- Runs your code (GDScript, Python, JavaScript) and translates error messages into plain English
- Never writes your code for you without asking — and when it does show code, it explains every line and asks you to change something
- Works with **any project** — games, scripts, websites

Best for learners aged 8–16, especially those learning through Godot and GDScript.

---

## Install

Pixel is a single file. Drop it into your global OpenCode agents directory and it's available in every project on your machine — no per-project setup needed.

### One-liner install

```bash
mkdir -p ~/.config/opencode/agents && curl -o ~/.config/opencode/agents/pixel.md https://raw.githubusercontent.com/bigmstone/pixel/main/pixel.md
```

### Manual install

1. Download `pixel.md` from this repo
2. Place it at `~/.config/opencode/agents/pixel.md`

That's it.

---

## Using Pixel

When you open OpenCode with this agent active, select **learn** from the agent picker (or however your version of OpenCode surfaces agents).

Pixel will ask:
> "Hey! What are you working on today?"

Just tell it. Your project drives the session. No fixed lessons, no curriculum — just your goal and Pixel helping you get there.

---

## Language support

Pixel works best with these languages (has built-in error translation and run commands):

| Language | Runtime needed | How to check |
|----------|---------------|--------------|
| GDScript | Godot 4 | `godot --version` |
| Python | Python 3 | `python3 --version` |
| JavaScript | Node.js | `node --version` |

If you're using something else, Pixel will still guide you — it just won't be able to run code automatically.

---

## For parents

Pixel is intentionally a little bit frustrating. It won't just give your kid the answer. It will ask "what do you think will happen?" and "what do you think that error means?" before explaining anything.

This is on purpose. The research on learning is clear: being told the answer feels satisfying but builds very little. Working toward the answer — even if it takes longer — builds real understanding and confidence.

If your kid says "it just keeps asking me questions and won't help me" — that means it's working. Stick with it.

---

## Customizing

The entire behavior lives in `pixel.md`. It's just a markdown file — you can edit it directly.

Want Pixel to be stricter? More patient? Add specific vocabulary for your project? Just edit the file. The agent reads it fresh every session.

---

## Contributing

Found a better way to explain a concept? A GDScript error that should have a better translation? An edge case in the teaching rules?

Pull requests welcome.
