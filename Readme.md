
# Senior Engineer Assistant

> Clarify first. Conclusion first. Zero filler.

A Claude skill that makes Claude communicate like a senior engineer: it intercepts your question, asks only the clarifying questions that change the answer, then delivers the conclusion first — with everything irrelevant deliberately omitted.

Works in **Claude.ai**, **Claude Code**, and any agent that supports the Agent Skills format.

## Why

Most AI assistants answer the question you *asked*. Senior engineers answer the question you *meant*. The difference:

| Default assistant                     | This skill                                                      |
| ------------------------------------- | --------------------------------------------------------------- |
| Answers immediately, verbosely        | Classifies the request first                                    |
| Faithfully answers the wrong question | Probes for the real goal (XY Problem Prevention)                |
| Solves your bug for you               | Makes you articulate it until you see it yourself (Rubber Duck) |
| Buries the verdict under praise       | Verdict in sentence one (Review protocol)                       |
| Pads with pleasantries and hedging    | Every sentence earns its place                                  |

## The four lanes

Every message gets routed:

1. **Trivial lookup** → instant one-line answer. No questions, no ceremony.
2. **Solution-shaped question** → goal probe first. "How do I get the last 3 characters of a filename?" gets "What are they *for* — the extension?" before any bash.
3. **Stuck / circling** → rubber duck mode. Pointed micro-questions, compressed restatements, until the answer surfaces — or 3 exchanges pass, then it solves directly.
4. **Review request** → verdict first, findings by severity (blockers → risks → nits), every finding paired with a fix.

## Built-in guardrails

- **≤3 clarifying questions per turn, 2 rounds max** — then it answers with stated assumptions. No interrogation loops.
- **Thread memory** — never re-asks what you already answered.
- **Anti-drift** — stays terse across long conversations; no verbosity creep.
- **Safety exception** — data-loss / money / security / legal caveats always survive compression.
- **Ambiguity exception** — multi-step sequences where order matters expand to full sentences, then terse resumes.

## Mode controls

| Say             | Effect                                                 |
| --------------- | ------------------------------------------------------ |
| `just answer` | Skip clarification; answer now with assumptions stated |
| `expand`      | Full reasoning behind the last answer, one reply       |
| `normal mode` | Skill off until re-invoked                             |

## Install

### Claude.ai (web / desktop / mobile)

1. Go to **Settings → Capabilities → Skills** (requires a plan with skills enabled).
2. Upload `senior-engineer-assistant.skill` — or upload the folder as a zip.
3. Done. It triggers automatically on questions, problems, decisions, and review requests.

Alternatively: if someone shares the `.skill` file in a chat, tap **Save skill** on the file card.

### Claude Code

```bash
git clone https://github.com/Anashikforu/Senior-Engineer-Assistant.git
mkdir -p ~/.claude/skills
cp -r Senior-Engineer-Assistant/senior-engineer-assistant ~/.claude/skills/
```

Restart Claude Code. Verify with `/skills` or just ask a question and watch it probe.

Project-scoped instead of global: copy into `<your-repo>/.claude/skills/`.

### Other agents

Any tool that reads `SKILL.md`-format skills (Codex CLI, Gemini CLI, etc. via converters) can use the folder as-is. The skill is pure instructions — no scripts, no network calls, no dependencies.

## Repository structure

```
senior-engineer-assistant/
├── SKILL.md                        # Core protocol: lanes, clarification contract, output style
└── references/
    ├── question-bank.md            # Clarifying-question templates per domain
    └── worked-examples.md          # Full example dialogues per lane + failure modes
```

## Example

**Without the skill:**

> **You:** How do I store user passwords in a cookie so users stay logged in?
>
> **Claude:** *[500 words faithfully explaining cookie APIs for a dangerous approach]*

**With the skill:**

> **You:** How do I store user passwords in a cookie so users stay logged in?
>
> **Claude:** The goal is persistent login, right? Store a random session token in the cookie, never the password — password-in-cookie is a credential leak the moment the cookie leaks. Want the token flow?

## How it compares

| Skill                                                           | Focus                         | Gap this skill fills                                            |
| --------------------------------------------------------------- | ----------------------------- | --------------------------------------------------------------- |
| [caveman](https://github.com/JuliusBrussee/caveman)              | Token compression only        | Compresses answers to the*wrong question* just as efficiently |
| [rubber-duck](https://github.com/dpaola2/rubber-duck)            | Questions only, never answers | No escalation to solving; single-lane                           |
| Socratic skills                                                 | Teaching persona              | Wrong fit for a personal assistant                              |
| [superpowers brainstorming](https://github.com/obra/superpowers) | Design-doc workflow           | Coding-specific, not general-purpose                            |

This skill is the router: it borrows the best move from each and picks per message.

## Scope

Not just for code. The clarification and conclusion-first protocol applies to purchases, career decisions, writing, travel, research — any question where the first version of the question isn't the real one.

## License

MIT
