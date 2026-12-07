# genski

**General skills for AI agents.**

genski is a collection of independent skills for AI agents such as Claude Code, Codex, Gemini CLI, Cursor, GitHub Copilot, and chat apps like Claude.ai. Most of the skills teach agents how experienced software engineers think, decide, and work; others cover adjacent crafts such as writing.

The name is short for *general skills*.

**genski itself is not a skill.** It is a repository of skills. Each top-level folder is one complete, self-contained skill that you can install, update, or remove on its own, without touching any other skill in the repo. Install the one skill you need, a handful, or all of them.

---

## The skills

| Skill | What it covers | Often used with |
| --- | --- | --- |
| [`software-design`](software-design/) | Managing complexity, module boundaries, layering, coupling, domain modelling, avoiding over-engineering | |
| [`code-quality`](code-quality/) | Naming, functions, comments, code smells, safe refactoring | `software-design`, `error-handling` |
| [`error-handling`](error-handling/) | Failing fast, error types, propagation, user-facing messages, cleanup | `testing`, `backend-reliability`, `backend-data` |
| [`testing`](testing/) | Test levels, testing behaviour, test doubles, flaky tests, TDD | |
| [`security`](security/) | Untrusted input, injection, auth, secrets, crypto, dependencies | |
| [`code-review`](code-review/) | Reviewing changes and responding to review feedback | `code-quality`, `security`, `software-design`, `testing` |
| [`decisions`](decisions/) | Weighing trade-offs, escalating decisions, writing ADRs | |
| [`backend-api-design`](backend-api-design/) | HTTP APIs, status codes, errors, pagination, idempotency, versioning | `security`, `error-handling`, `testing`, `decisions` |
| [`backend-data`](backend-data/) | Data modelling, queries, indexes, transactions, migrations, caching | `software-design`, `security` |
| [`backend-reliability`](backend-reliability/) | Timeouts, retries, circuit breakers, overload, health checks, shutdown | `error-handling`, `backend-data` |
| [`backend-observability`](backend-observability/) | Structured logging, metrics, tracing, alerting, dashboards | `error-handling`, `security` |
| [`frontend-components`](frontend-components/) | Component design, state, data fetching, effects, rendering performance | `security`, `testing` |
| [`frontend-accessibility`](frontend-accessibility/) | WCAG 2.2 AA: semantics, keyboard, focus, ARIA, forms, contrast | |
| [`writing-craft`](writing-craft/) | Writing, rewriting, and critiquing prose of any kind | |
| [`search-optimization`](search-optimization/) | SEO, AEO, and GEO: citable content, schema, crawlability, off-site authority, AI visibility tracking | `frontend-accessibility`, `writing-craft`, `decisions` |

"Often used with" lists the other skills a skill mentions by name (for example, "apply the `security` skill"). These are suggestions, not dependencies: every skill works on its own. If a mentioned skill isn't installed, the agent simply carries on without it.

---

## Installation

Every skill installs the same way. In the instructions below, replace `<skill>` with the folder name of the skill you want, for example `testing` or `writing-craft`.

A skill is installed when its folder (containing `SKILL.md` at the top level) sits in the place your agent looks for skills:

```
<your agent's skills folder>/
└── testing/
    ├── SKILL.md
    └── references/
```

Pick the section that matches how you use AI: a **coding agent** (a command-line or editor tool that reads files from disk) or a **browser or desktop chat app** (where you upload skills).

### Coding agents (Claude Code, Codex, Gemini CLI, Cursor, Copilot, and others)

#### Where skills go

Agents look in two kinds of place:

- **Global (user) skills**: available in every project on your machine.
- **Project skills**: committed inside one repository, so everyone who works on it gets the same skills.

| Agent | Global skills folder | Project skills folder |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| OpenAI Codex | `~/.agents/skills/` | `.agents/skills/` |
| Gemini CLI | `~/.gemini/skills/` | `.gemini/skills/` or `.agents/skills/` |
| Google Antigravity | `~/.gemini/config/skills/` (older versions: `~/.gemini/antigravity/skills/`) | `.agents/skills/` |
| Cursor | `~/.cursor/skills/` | `.cursor/skills/` |
| GitHub Copilot | `~/.copilot/skills/` | `.github/skills/` |
| Any other agent that supports [Agent Skills](https://agentskills.io) | see its docs | see its docs |

`~` means your home folder: `/Users/<you>` on macOS, `/home/<you>` on Linux, `C:\Users\<you>` on Windows. Many agents also read `.agents/skills/`, which makes it a good shared choice when a team uses more than one agent.

#### Option 1: the `skills` CLI (needs [Node.js](https://nodejs.org))

The open-source [`skills`](https://github.com/vercel-labs/skills) CLI knows where each agent keeps its skills and asks which agents to install for.

```bash
# See which skills this repo contains
npx skills add Allan-njoroge/genski --list

# Install one skill
npx skills add Allan-njoroge/genski --skill <skill>

# Install several: repeat --skill
npx skills add Allan-njoroge/genski --skill testing --skill security

# Install everything
npx skills add Allan-njoroge/genski
```

#### Option 2: copy the folder yourself (no Node.js needed)

**1. Get the repo.** Clone it somewhere permanent, for example your home folder:

```bash
git clone https://github.com/Allan-njoroge/genski.git ~/genski
```

No git? Download the ZIP from the green **Code** button on GitHub and unzip it to `~/genski`.

**2. Copy the skill's folder** into your agent's skills folder from the table above.

macOS / Linux / Git Bash:

```bash
SKILL=testing                  # the skill you want
TARGET=~/.claude/skills        # your agent's skills folder
mkdir -p "$TARGET"
cp -r ~/genski/"$SKILL" "$TARGET/"
```

Windows (PowerShell):

```powershell
$Skill  = "testing"                    # the skill you want
$Target = "$HOME\.claude\skills"       # your agent's skills folder
New-Item -ItemType Directory -Force $Target | Out-Null
Copy-Item "$HOME\genski\$Skill" $Target -Recurse -Force
```

To install several skills, repeat the copy for each one. To install all of them, copy every folder that contains a `SKILL.md`:

```bash
for d in ~/genski/*/; do [ -f "$d/SKILL.md" ] && cp -r "$d" "$TARGET/"; done
```

```powershell
Get-ChildItem "$HOME\genski" -Directory |
  Where-Object { Test-Path (Join-Path $_.FullName "SKILL.md") } |
  ForEach-Object { Copy-Item $_.FullName $Target -Recurse -Force }
```

For a **project install**, run the same commands from your project's root with a relative target such as `.claude/skills` or `.agents/skills`, then commit the folder so your teammates get the skill too.

**3. Restart your agent** (or start a new session) so it discovers the skill. Most agents can list what they loaded, for example `/skills` in Claude Code and Gemini CLI.

#### Agents without skills support

If your agent doesn't support Agent Skills yet, you can still use a skill as plain instructions. Copy the skill's folder into your project (for example into `docs/skills/<skill>/`) and add a line like this to the project's `AGENTS.md`, or whichever instructions file your agent reads (`CLAUDE.md`, `GEMINI.md`, `.cursorrules`, `.github/copilot-instructions.md`):

```markdown
Before writing code, read the relevant skill in `docs/skills/` (each folder has a SKILL.md
with a description of when to use it) and follow its rules.
```

### Browser and desktop chat apps (Claude.ai, Claude Desktop, and others)

Chat apps that support skills take a skill as an uploaded ZIP file.

**1. Make a ZIP of the skill's folder.** The ZIP must contain the folder itself, with `SKILL.md` directly inside it (`testing.zip` → `testing/SKILL.md`), not loose files.

- **From a clone**, run one of:

  ```bash
  cd ~/genski && zip -r testing.zip testing
  ```

  ```powershell
  # Windows 10+ built-in tar. Avoid Compress-Archive on Windows PowerShell 5.1:
  # it writes backslashes into ZIP paths, which uploads can reject.
  cd "$HOME\genski"; tar -a -c -f testing.zip testing
  ```

- **Without a clone**: download the repo ZIP from the green **Code** button on GitHub, unzip it, then right-click the skill's folder and choose *Compress* (macOS) or *Send to → Compressed (zipped) folder* (Windows).

**2. Upload it.** In Claude.ai or Claude Desktop, open **Settings → Capabilities → Skills** (code execution must be turned on), choose **Upload skill**, and select the ZIP. Other chat apps that support Agent Skills have a similar upload option; check their help pages. Menu names change over time, so look for *Skills* in the settings if yours differ.

**3. Start a new chat** and the skill is used whenever a request matches its description.

Repeat for each skill you want. Uploading one skill never changes the others.

**No skills support in your chat app?** Open the skill's `SKILL.md`, and paste it into a project's custom instructions or at the start of a chat. The core rules are all in `SKILL.md`; attach files from `references/` too if you want the extra depth.

---

## Updating and removing a skill

Skills are versioned and updated independently. Updating one never changes another.

**Update one skill:**

- **`skills` CLI:** run the same `npx skills add Allan-njoroge/genski --skill <skill>` command again.
- **Copied folder:** pull the latest version, delete the old copy of that one skill, and copy it again. Deleting first makes sure files removed upstream don't linger.

  ```bash
  cd ~/genski && git pull
  rm -rf "$TARGET/$SKILL" && cp -r ~/genski/"$SKILL" "$TARGET/"
  ```

  ```powershell
  git -C "$HOME\genski" pull
  Remove-Item "$Target\$Skill" -Recurse -Force; Copy-Item "$HOME\genski\$Skill" $Target -Recurse
  ```

- **Linked folder (macOS / Linux):** instead of copying, you can link a skill so every `git pull` updates it automatically. Link only the skills you want:

  ```bash
  ln -sfn ~/genski/"$SKILL" "$TARGET/$SKILL"
  ```

- **Chat apps:** delete the old skill in the app's Skills settings, then upload a fresh ZIP.

**Remove one skill:** delete its folder from your agent's skills folder (or delete it in the chat app's settings). Nothing else is affected.

To see what changed in a skill, check its `CHANGELOG.md` if it has one, or its history on GitHub: `git log -- <skill>/`.

---

## How a skill is structured

Every skill is a folder that holds everything it needs:

```
software-design/
├── SKILL.md              # essential rules, checklist, and examples (required)
└── references/           # in-depth material, opened when a task needs it
    ├── complexity.md
    ├── boundaries.md
    └── domain-modelling.md
```

Some skills also carry maintainer files (`README.md`, `CHANGELOG.md`, `sources/`, and so on) inside their own folder. Agents ignore these; they are there for whoever maintains that skill.

Every `SKILL.md` follows the same pattern:

- **A description** that tells the agent what the skill covers and when to use it.
- **A pre-work checklist** the agent runs through before starting.
- **Concrete rules** written as specific instructions, so they can be applied directly.
- **Examples** showing good and poor approaches side by side.
- **Common mistakes** that agents and people tend to make in this area.
- **Pointers to references** for deeper material, with guidance on when each is needed.

Skills are written in the open [Agent Skills](https://agentskills.io) format, which is supported by Claude Code, Codex, Gemini CLI, Cursor, GitHub Copilot, Claude.ai, and many other tools.

### How skills load

Agents can carry many skills without being overwhelmed by them. Skills load in three stages:

1. **Discovery.** When an agent starts, it reads only the short name and description of each installed skill.
2. **Activation.** When a task matches a skill's description, the agent reads that skill's full `SKILL.md`.
3. **Depth on demand.** Each `SKILL.md` points to more detailed reference files and says when to open them. The agent reads those only when the task calls for that depth.

---

## What the engineering skills do

### They give agents engineering judgement

On their own, AI agents write code that works but often lacks the judgement of an experienced engineer. They tend to add layers and abstractions nobody needs, place logic in the wrong part of a system, skip error handling, or write tests tied so closely to the implementation that they break with every change.

The engineering skills supply that judgement. Before an agent writes code, they guide it through the same questions a senior engineer would ask:

- Which part of the system owns this feature and its data?
- Which layer does each piece of this code belong in?
- Is this new abstraction justified by a real need today?
- What happens if this operation fails halfway, or runs twice?
- How will someone test this, change it, or debug it in six months?

### They keep quality consistent

Every agent using the same skills follows the same rules. Code written by Claude Code on one day and by Codex the next follows the same design principles, the same testing approach, and the same security practices. The same holds across team members: everyone's agents share one standard.

### They work across languages and frameworks

The skills describe principles, not tools. Their rules hold whether a project is written in TypeScript, Python, Go, or Java, and whether it is a web API, a frontend application, or a command-line tool.

### They adapt to each project

Each project describes its own stack, structure, and conventions in an `AGENTS.md` file at its root. The engineering skills direct the agent to read that file first, then apply their principles through the project's own tools and patterns.

For example, the skills teach that a request handler should only read the request, call one piece of business logic, and return a response. A project's `AGENTS.md` then tells the agent where its handlers live and what they're called. The agent combines the two: the principle from the skill, the specifics from the project. Where the two differ, the project has the final say.

---

## Maintaining this repo

These rules keep every skill independently installable and updatable:

- **One folder, one skill.** A skill's folder name matches the `name` in its `SKILL.md` frontmatter. Everything the skill needs lives inside its folder.
- **No shared files.** A skill never links to or loads files outside its own folder. If two skills need the same material, each keeps its own copy.
- **Refer to other skills by name only.** Write "apply the `security` skill", never a path like `../security/SKILL.md`, and never assume the other skill is installed.
- **Change one skill per commit.** Scope commit messages to the skill, for example `feat(testing): add guidance on snapshot tests`, so each skill's history is easy to follow with `git log -- <skill>/`.
- **Record notable changes inside the skill.** If a skill keeps a changelog, it lives in that skill's own `CHANGELOG.md`.
- **Adding a skill:** create a new top-level folder with a `SKILL.md`, then add a row to [the skills table](#the-skills).

---

## The foundations

The engineering skills draw on these works, among others. Each skill credits its sources so readers can go deeper.

- *A Philosophy of Software Design*, John Ousterhout
- *Clean Architecture* and *Clean Code*, Robert C. Martin
- *Refactoring*, Martin Fowler
- *Test-Driven Development: By Example*, Kent Beck
- *The Pragmatic Programmer*, Andrew Hunt and David Thomas
- *Domain-Driven Design*, Eric Evans
- *Release It!*, Michael Nygard
- *Building Evolutionary Architectures*, Neal Ford, Rebecca Parsons, and Patrick Kua
- [The Twelve-Factor App](https://12factor.net)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
