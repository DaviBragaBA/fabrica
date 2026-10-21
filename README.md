# Fábrica

A portable harness for AI coding agents: ten skills and two agents that bring the same method and the same safety brakes to any repo, installed once with `npx skills add . -g`.

```mermaid
flowchart LR
    A([Idea]) --> B["grilling<br/>interview until<br/>assumptions die"]
    B -->|survives| C["spec-driven<br/>(pensador)<br/>spec with a<br/>done-criterion"]
    C --> D["implementador<br/>+ anti-slop<br/>minimal diff, tests"]
    D -->|reversible| H([Done])
    D -->|irreversible| E["approval-gate<br/>dry-run, then<br/>yes or no"]
    E -->|yes| F([Apply and log])
    E -->|no| G([Stop])
```

`pensador` and `implementador` are the two Cursor agents (planner and implementer); the other names are skills.

[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
![Skills](https://img.shields.io/github/directory-file-count/DaviBragaBA/fabrica/skills?type=dir&label=skills)
![Format: SKILL.md](https://img.shields.io/badge/format-SKILL.md-083fa1?logo=markdown&logoColor=white)
![Install: npx skills add](https://img.shields.io/badge/install-npx%20skills%20add-CB3837?logo=npm&logoColor=white)

## What it is

Fábrica (Portuguese for "factory") is a pack of skills for AI coding agents such as Cursor and Claude Code. A skill is a short Markdown file that the agent opens by itself when your prompt matches its trigger, so every session follows the same method: grill the idea, write a spec, build with a minimal diff, and stop at a human gate before anything irreversible. You install it once per user, and it applies in any repo, including a fresh clone or an empty folder.

## Highlights

- **One loop from idea to shipped change.** Ten skills cover it: `grilling`, `spec-driven`, `anti-slop` and `approval-gate` for the loop itself, plus `ai-architecture`, `k8s-ops`, `prompt-contract`, `context-budget`, `finetune-gate` and `autonomous-agent` for AI-specific decisions.
- **Human approval before anything irreversible.** `approval-gate` requires a dry-run and an explicit yes or no before apply, deploy, delete, payment or e-mail. Without a yes, nothing is written.
- **A fine-tune gate that defaults to "no".** `finetune-gate` asks four questions (narrow task, a failed prompt and RAG eval, a clean dataset, a cost case) and puts dataset and eval before any training.
- **Spec before code.** `spec-driven` requires `specs/NNN-slug.md` with a contract and an observable done-criterion. The `pensador` agent plans and never implements, and `implementador` stops when there is no spec.
- **An engineering checklist for agents.** `autonomous-agent` reviews an agent as software: harness versus permission, ReAct versus Plan-and-Execute versus Reflection chosen by eval, one store, memory, eval and an autonomy matrix, backed by six reference files.
- **Portable by design.** One `npx` command installs it at user level, the skills contain no machine-specific paths, and an optional `drop-in/` folder carries the same routing into a single repo.

## How it works

Each skill is a folder with a `SKILL.md`: YAML frontmatter (`name`, `description`) followed by a short body. The `description` is the trigger. The agent keeps it in view and opens the body only when your prompt matches. Bodies are short on purpose so they get followed, and longer material sits in files the skill links to (`autonomous-agent/references/`, `k8s-ops/reference.md`).

The `skills` CLI copies the folders to the user level once (`-g`), so the skills are available in every session, whatever folder is open. The optional `drop-in/` folder carries the same routing into one repository as an `AGENTS.md` plus two Cursor agents.

### Skills

| Skill | Triggers on | What the agent does |
|---|---|---|
| `grilling` | A plan, decision or idea ("should we...", "does this make sense?") | Interviews in numbered rounds, each question with a recommended answer. Does not implement while a question is open. For software and AI it adds two branches: AI or plain rule? Fine-tune or RAG and prompt? |
| `anti-slop` | Prose, UI copy, READMEs, generated code | Cuts chatbot-style prose, generic UI, comments that repeat the code, and agents with no stop condition or eval |
| `spec-driven` | "Implement X", a feature, an API, a change that spans several files | Requires `specs/NNN-slug.md` with a contract and an observable done-criterion before any code |
| `ai-architecture` | RAG, LLM, gateway, "mete IA" (add AI) | Fills a canvas: job, AI or rule, knowledge, runtime, control plane (gateway, orchestrator, approval gate, audit log), failure |
| `approval-gate` | apply, deploy, delete, pay, send e-mail | Dry-run, then "yes or no". Without a yes, it writes nothing to the world |
| `k8s-ops` | Kubernetes, pods, GitOps, self-healing | Works from desired state: generate YAML, audit it, apply behind the gate, fix the manifest instead of "rebooting harder" |
| `prompt-contract` | System prompts, JSON or TOON output | Treats a prompt as a contract: input, output schema, refusal shape, temperature |
| `context-budget` | Long threads, token cost | Pays for context only where it changes the next action. A spec wins over digging through the chat |
| `finetune-gate` | fine-tune, LoRA, "vamos treinar" (let's train) | Four questions. One "no" means no training. Dataset and eval come first |
| `autonomous-agent` | Reviewing an agent: ReAct, LangGraph, "isto está sólido?" (is this solid?) | Engineering checklist for an existing agent. It does not generate agent definition files; that belongs to a separate generator outside this repo |

### Agents

Defined in `drop-in/.cursor/agents/`.

| Agent | Role |
|---|---|
| `pensador` ("thinker") | Plans impact, writes the spec, lists the files to touch. Does not implement |
| `implementador` ("implementer") | Executes the spec with a minimal diff and tests. With no spec, it stops and asks for the `pensador` |

### Example: the fine-tune gate

`finetune-gate` treats "let's train a model" as a no until proven otherwise. All four questions must lean yes:

1. Is the task narrow and repeated (same schema, thousands of similar items)?
2. Did prompt plus RAG already fail on a real eval set?
3. Is there a clean dataset (JSONL, deduplicated, no secrets or PII)?
4. Does it cost less over the next year than calling a bigger model?

If any answer is no, the skill offers the cheaper loop: a better `prompt-contract`, retrieval, or a classifier that is not an LLM. Training is the last step, after dataset hygiene, a tiny eval and a model card.

### Boundaries

- It does not train models. `finetune-gate` is a traffic light, and in most cases the answer is not to fine-tune.
- It does not stand up a cluster. `k8s-ops` teaches the agent to talk about and audit YAML; installing Minikube is a separate step, only if you ask.
- It does not replace your code. The path is spec, then implementation, and the `pensador` does not write the feature.
- It is not the course folder. Course lab code stays in its own repository; this one only carries the method.

### Language

Skill bodies are written in English. Trigger phrases mix English and Portuguese ("faz sentido", "mete IA", "vamos treinar"), and the drop-in `AGENTS.md` and the two Cursor agents are written in Portuguese.

## Tech stack

- **Skills:** Markdown with YAML frontmatter, one `SKILL.md` per skill (the format the `skills` CLI installs), plus reference files loaded on demand.
- **Agents:** Cursor agent definitions (`.cursor/agents/*.md`) and an `AGENTS.md` for standing, repo-level instructions.
- **Installer:** the open-source [`skills`](https://github.com/vercel-labs/skills) CLI (MIT), run through `npx`. It needs Node.js.
- **No application code and no runtime dependencies.** `package.json` holds metadata only and is marked `"private": true`.

## Run locally

Install once per machine (needs Node.js for `npx`):

```sh
git clone https://github.com/DaviBragaBA/fabrica.git
cd fabrica
npx -y skills add . --list   # optional: preview the skills without installing
npx -y skills add . -g -y    # install for your user
```

`-g` installs at user level, so any session on this login sees the skills. `-y` skips the confirmation prompts. With `skills` 1.7, the skills land in `~/.agents/skills/` (read by Cursor, OpenCode, Amp and other agents) and are linked into `~/.claude/skills/` for Claude Code.

Update after a `git pull` with the same command:

```sh
git pull
npx -y skills add . -g -y
```

### Drop-in (optional)

To put the routing `AGENTS.md` and the two agents inside another repo, copy them from the root of this repo. Replace `../your-clone` with the path of the target repo.

```sh
cp drop-in/AGENTS.md ../your-clone/
cp -r drop-in/.cursor ../your-clone/
```

PowerShell:

```powershell
Copy-Item -Force .\drop-in\AGENTS.md ..\your-clone\
Copy-Item -Recurse -Force .\drop-in\.cursor ..\your-clone\
```

### Use it

Nothing to invoke. Describe the work in any session and the agent opens the skill whose trigger matches (see the table above).

## Project structure

```
fabrica/
├── skills/                    # npx skills add . -g installs these
│   ├── grilling/              # SKILL.md
│   ├── spec-driven/
│   ├── ai-architecture/
│   ├── approval-gate/
│   ├── finetune-gate/
│   ├── k8s-ops/               # SKILL.md + reference.md
│   ├── autonomous-agent/      # SKILL.md + references/ (6 files)
│   └── ...                    # anti-slop, prompt-contract, context-budget
├── drop-in/                   # optional: copy into another repo
│   ├── AGENTS.md
│   └── .cursor/agents/        # pensador.md, implementador.md
├── CONTRIBUTING.md            # how to contribute + mandatory security rules
├── AGENTS.md                  # pointer for AI coding agents working on this repo
├── SECURITY.md                # how to report a vulnerability
├── LICENSE                    # MIT
└── package.json               # metadata only
```

## Where the patterns come from

The patterns were extracted from the UNIPDS postgraduate course in applied AI engineering. The course lab code stays in the [course repository](https://github.com/unipds-engenharia-de-ia-aplicada/engenharia-de-software-com-ia-aplicada); this repo only carries the method.

| Pattern in the course | Skill here |
|---|---|
| Discipline 4: autonomous agents (OpsPilot case) | `autonomous-agent` |
| Spec plus Copilot with guardrails | `spec-driven`, `pensador` |
| Agent-versus-rule canvas, gateway, approval gate | `ai-architecture`, `approval-gate` |
| Kubernetes generation, audit and self-healing | `k8s-ops` |
| JSON prompts, TOON | `prompt-contract` |
| Is fine-tuning worth it? (Amplitude) | `finetune-gate` |

## Author

**Davi Braga**, Business Analyst at Nubank · Software engineer in applied AI

- Portfolio: [davi-braga-portfolio.vercel.app](https://davi-braga-portfolio.vercel.app)
- GitHub: [DaviBragaBA](https://github.com/DaviBragaBA)

## License

[MIT](LICENSE)
