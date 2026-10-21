# genski

**General skills for AI coding agents.**

genski is a library of engineering knowledge written for AI coding agents. It teaches agents such as Claude Code, Codex, and Gemini CLI how experienced software engineers think, decide, and work, so that every piece of code an agent writes follows the same high standards, in any language, framework, or project.

The name is short for *general skills*.

---

## What genski is

Every experienced engineer carries a set of habits built over years: how to divide a system into parts, when to add an abstraction and when to hold back, how to handle failure, how to write a test that stays useful, how to keep an application secure. These habits are what separate code that keeps working and stays easy to change from code that slowly becomes painful to touch.

genski writes those habits down in a form agents can read and follow.

It draws on the principles that the most respected engineers and organisations in the industry agree on, including the work of John Ousterhout, Robert C. Martin, Martin Fowler, Kent Beck, Eric Evans, Michael Nygard, Edsger Dijkstra, and David Parnas, along with established standards such as the OWASP Top 10 and the Twelve-Factor App. genski turns these ideas into concrete rules, checklists, and examples an agent can apply to the task in front of it.

Each piece of knowledge in genski is a **skill**: a folder containing a `SKILL.md` file with focused instructions on one area of engineering, such as software design, testing, or security. Together, the skills form a complete guide to building quality software.

---

## What genski does

### It gives agents engineering judgement

On their own, AI agents write code that works but often lacks the judgement of an experienced engineer. They tend to add layers and abstractions nobody needs, place logic in the wrong part of a system, skip error handling, or write tests tied so closely to the implementation that they break with every change.

genski supplies that judgement. Before an agent writes code, the relevant skills guide it through the same questions a senior engineer would ask:

- Which part of the system owns this feature and its data?
- Which layer does each piece of this code belong in?
- Is this new abstraction justified by a real need today?
- What happens if this operation fails halfway, or runs twice?
- How will someone test this, change it, or debug it in six months?

### It keeps quality consistent

Every agent using genski follows the same rules. Code written by Claude Code on one day and by Codex the next follows the same design principles, the same testing approach, and the same security practices. The same holds across team members: everyone's agents share one standard.

### It works across languages and frameworks

genski describes principles, not tools. Its rules hold whether a project is written in TypeScript, Python, Go, or Java, and whether it is a web API, a frontend application, or a command-line tool. One library serves every project.

### It adapts to each project

Each project describes its own stack, structure, and conventions in an `AGENTS.md` file at its root. genski's skills direct the agent to read that file first, then apply genski's principles through the project's own tools and patterns.

For example, genski teaches that a request handler should only read the request, call one piece of business logic, and return a response. A project's `AGENTS.md` then tells the agent where its handlers live and what they're called. The agent combines the two: the principle from genski, the specifics from the project.

Projects can also set their own conventions in `AGENTS.md`, and the agent follows the project's choice wherever the two differ. genski provides strong defaults; each project has the final say.

### It loads only what each task needs

genski is designed so agents can carry a lot of knowledge without being overwhelmed by it. It works in three stages:

1. **Discovery.** When an agent starts, it reads only the short name and description of each skill.
2. **Activation.** When a task matches a skill's description, the agent reads that skill's full `SKILL.md`, which holds the essential rules and checklist.
3. **Depth on demand.** Each `SKILL.md` points to more detailed reference files and says when to open them. The agent reads those only when the task calls for that depth.

A task to rename a variable loads almost nothing. A task to design a new feature loads the design, testing, and security guidance it needs. Either way, the agent's attention stays on the work.

---

## Installation

Each top-level folder in this repo (`software-design/`, `testing/`, `security/`, and so on) is one skill. Installing genski means putting those folders where your coding agent looks for skills. Agents look in two kinds of place:

- **Global (user) skills**: available in every project on your machine.
- **Project skills**: committed inside one repository, so everyone who works on it gets the same skills.

### Option 1: one command, any agent

The open-source [`skills`](https://github.com/vercel-labs/skills) CLI knows where each agent keeps its skills. It asks which agents you use and installs genski for them:

```bash
npx skills add Allan-njoroge/genski
```

You need [Node.js](https://nodejs.org) for this. If you'd rather not use it, follow Option 2.

### Option 2: clone and copy

**1. Clone the repo** somewhere permanent, for example your home folder:

```bash
git clone https://github.com/Allan-njoroge/genski.git ~/genski
```

**2. Find your agent's skills folder** in the table below.

| Agent | Global skills folder | Project skills folder |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| OpenAI Codex | `~/.agents/skills/` | `.agents/skills/` |
| Gemini CLI | `~/.gemini/skills/` | `.gemini/skills/` or `.agents/skills/` |
| Google Antigravity | `~/.gemini/config/skills/` (older versions: `~/.gemini/antigravity/skills/`) | `.agents/skills/` |
| Cursor | `~/.cursor/skills/` | `.cursor/skills/` |
| GitHub Copilot | `~/.copilot/skills/` | `.github/skills/` |
| Any other agent that supports [Agent Skills](https://agentskills.io) | see its docs | see its docs |

`~` means your home folder: `/Users/<you>` on macOS, `/home/<you>` on Linux, `C:\Users\<you>` on Windows. Many agents now also read `.agents/skills/`, which makes it a good shared choice when a team uses more than one agent.

**3. Copy the skills into that folder.** Set `TARGET` to the folder from the table, then run the commands for your system. They copy every folder that contains a `SKILL.md`.

macOS / Linux / Git Bash:

```bash
TARGET=~/.claude/skills        # change to your agent's folder
mkdir -p "$TARGET"
for d in ~/genski/*/; do
  [ -f "$d/SKILL.md" ] && cp -r "$d" "$TARGET/"
done
```

Windows (PowerShell):

```powershell
$Target = "$HOME\.claude\skills"   # change to your agent's folder
New-Item -ItemType Directory -Force $Target | Out-Null
Get-ChildItem "$HOME\genski" -Directory |
  Where-Object { Test-Path (Join-Path $_.FullName "SKILL.md") } |
  ForEach-Object { Copy-Item $_.FullName $Target -Recurse -Force }
```

For a **project install**, run the same commands from your project's root with a relative target such as `.claude/skills` or `.agents/skills`, then commit the folder so your teammates get the skills too.

**4. Restart your agent** (or start a new session) so it discovers the new skills. Most agents can list what they loaded, for example `/skills` in Claude Code and Gemini CLI. Then try a task such as *"add an endpoint to create orders"* and the agent should pick up `backend-api-design`, `software-design`, and the other relevant skills on its own.

### Staying up to date

To update a copied install, pull the latest version and copy again:

```bash
cd ~/genski && git pull
```

Or, on macOS and Linux, link the skills instead of copying them, so a `git pull` updates every agent at once:

```bash
for d in ~/genski/*/; do
  [ -f "$d/SKILL.md" ] && ln -sfn "${d%/}" "$TARGET/$(basename "$d")"
done
```

### Agents without skills support

If your agent doesn't support Agent Skills yet, you can still use genski as plain instructions. Copy the skill folders into your project (for example into `docs/genski/`) and add a line like this to the project's `AGENTS.md`, or whichever instructions file your agent reads (`CLAUDE.md`, `GEMINI.md`, `.cursorrules`, `.github/copilot-instructions.md`):

```markdown
Before writing code, read the relevant skill in `docs/genski/` (each folder has a SKILL.md
with a description of when to use it) and follow its rules.
```

---

## How a skill is structured

```
software-design/
├── SKILL.md              # essential rules, checklist, and examples
└── references/           # in-depth material, opened when a task needs it
    ├── complexity.md
    ├── boundaries.md
    └── domain-modelling.md
```

Every `SKILL.md` follows the same pattern:

- **A description** that tells the agent what the skill covers and when to use it.
- **A pre-work checklist** the agent runs through before writing code.
- **Concrete rules** written as specific instructions, so they can be applied directly.
- **Examples** showing good and poor approaches side by side.
- **Common mistakes** that agents and people tend to make in this area.
- **Pointers to references** for deeper material, with guidance on when each is needed.

Skills are written in the open [Agent Skills](https://agentskills.io) format, which is supported by Claude Code, Codex, Gemini CLI, Cursor, GitHub Copilot, and many other agents. One library serves every agent on the team.

---

## The foundations

genski's principles come from these works, among others. Each skill credits its sources so readers can go deeper.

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