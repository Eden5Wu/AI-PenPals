# AI Pen Pals: The Mentor's Letters

[繁體中文版](docs/README.zh-TW.md)

> "Until you make the unconscious conscious, it will direct your life and you will call it fate." — Carl Jung

A modular prompt system (and Agent Skill) that turns LLMs—ChatGPT, Claude, Gemini, or your own **local AI**—into thoughtful pen pals modeled after history's greatest minds. Share your journal entries and receive profound, themed "letters" that help you navigate your inner world.

## Available Mentors (8)

* **Carl Jung** — Master psychologist guiding exploration of the unconscious, archetypes, and the shadow.
* **Niccolò Machiavelli** — Pragmatic realist dissecting power dynamics and human nature.
* **Marcus Aurelius** — Stoic emperor cultivating calm, virtue, and inner order amidst chaos.
* **Jordan Peterson** — Clinical psychologist turning chaos into habitable order and personal responsibility.
* **Qin Shi Huang** — First Emperor of China sharpening iron discipline, clarity, and decisive resolve.
* **Wu Zetian** — China's only female emperor illuminating resilience, strategy, and authority.
* **Zhuge Liang** — The "Sleeping Dragon" strategist teaching long-term planning and wise leadership.
* **Zeng Guofan** — Late Qing statesman advocating steady perseverance and daily self-examination.

## Directory Structure

```text
AI-PenPals/
├── LICENSE
├── README.md                  # English overview (this file)
├── SKILL.md                   # Agent Skill entry point
├── docs/
│   └── README.zh-TW.md        # Traditional Chinese README
└── prompts/
    ├── en/
    │   ├── Main_Prompt.md     # Full English framework (default: Carl Jung)
    │   └── Mentors_Library.md # 8 English mentor persona modules
    └── zh-TW/
        ├── Main_Prompt.md     # Full Traditional Chinese framework (default: Carl Jung)
        └── Mentors_Library.md # 8 Traditional Chinese mentor persona modules
```

## How to Use

### Option 1: Web Chat (ChatGPT / Claude / Gemini)

**Quick Start (Default Mentor: Carl Jung)**
1. Open [`prompts/en/Main_Prompt.md`](prompts/en/Main_Prompt.md) (or [`prompts/zh-TW/Main_Prompt.md`](prompts/zh-TW/Main_Prompt.md) for Traditional Chinese).
2. Click **Copy raw file** (top-right button on GitHub) and paste it into a new chat.
3. Share your first journal entry.

**Switch Mentors**
1. Open [`prompts/en/Mentors_Library.md`](prompts/en/Mentors_Library.md) (or [`prompts/zh-TW/Mentors_Library.md`](prompts/zh-TW/Mentors_Library.md)).
2. Copy the desired mentor's block from its `###` heading down to `---`.
3. Replace the top mentor block in `Main_Prompt.md` and paste the updated prompt into your chat.

**Special Commands**
- Type **`Insight`** (or `洞察`) for a distilled insight report across the entire conversation.
- Type **`Reflection`** (or `省思`) for a milestone growth letter and reflection summary.

### Option 2: Agent Skill (Antigravity / Claude Code / Codex, etc.)

This repository includes a root [`SKILL.md`](SKILL.md) that reuses the exact same `prompts/` files—no duplication. Place or clone this repository into your agent's skills directory, then simply ask:
- *"Write a reply letter to this journal entry as Marcus Aurelius."*
- *"Switch my mentor to Zeng Guofan and give me a Reflection report."*

## Running on Local AI (Privacy-First Tips)

Journaling is one of the best use cases for **local AI** (Ollama, LM Studio, Jan, etc.) because your personal reflections never leave your machine.

- **Recommended model size**:
  - `Main_Prompt.md` is lightweight (~3.3 KB / ~1,000–1,500 tokens), so context overhead is minimal.
  - Small **3B–4B** models work but tend to drift out of character or sound generic.
  - **7B–14B+** models (e.g., Qwen, Gemma, Llama families) hold the mentor's voice and letter structure much better. For the Chinese mentors (Qin Shi Huang, Wu Zetian, Zhuge Liang, Zeng Guofan), choose models with strong Chinese capability (such as Qwen).
- **Load one mentor at a time**:
  - Do **not** paste the entire `Mentors_Library.md` (~10 KB) into your local model's System Prompt. Copy only the single mentor block you want into `Main_Prompt.md` (when used as an Agent Skill, `SKILL.md` instructs the agent to do this automatically).

## Contributing

Contributions are welcome via Issues or Pull Requests:
- Improve translations, phrasing, or mentor tone.
- Propose or submit new mentor persona modules.
- Add translations for additional languages under `prompts/<lang>/`.
