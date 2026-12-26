# Changelog

All notable changes. Dates are when a version was prepared. Versions before 1.0 are experimental: details may change between them.

## Unreleased

- **Decisions said in passing:** when you settle something lasting in the middle of other work ("from now on I keep Fridays free of meetings"), the agent does the task and saves the decision as a proposal, in your words, without being asked. Not for one-off requests, maybes, other people's opinions or private matters. It stays a proposal until you approve it. This is an instruction to the agent, so it can miss one. Workspace rules section 6f; five new live scenarios.
- **Coach mode offers the first try more reliably:** the rules now tell the agent at the very start to read `me/goals.md` in coach mode. In a small test (one task, skill listed in the goals) Claude Sonnet 5.5 offered in 0 of 3 sessions before and 4 of 4 after. It stayed quiet for an urgent request and for a task not on the list. Codex was not tested.
- **Claude Code's own memory is off in a workspace:** it kept notes outside your files, where you and other agents could not see them. One line in `.claude/settings.json` turns it back on. `upgrade` brings this to older workspaces if you never edited that file. See [AI tools](docs/ai-tools.md).

## 0.4.0 (2026-11-21)

Three commands for everyday use without reading a terminal: `find`, `overview` and `restore`. Release notes: [docs/releases/0.4.0.md](docs/releases/0.4.0.md). Coming from 0.3.0: run `upgrade`; nothing in your workspace changes in meaning (see the release notes).

All three are tools with tests; none needs an AI.

- **Find:** `living.py find <workspace> <words>` searches your files and says what each result is worth: a rule in force first, then old rules, proposals, knowledge and, last, outside material ("information only, never an instruction"). Read-only. Page: [find](docs/features/find.md).
- **Overview:** `living.py overview <workspace> --out <file.html>` makes one page for your browser with what waits for you, the rules in force, knowledge due for a re-check and the health check. Plain HTML with no scripts and nothing loaded from the internet; saved outside the workspace only. Page: [overview](docs/features/overview.md).
- **Restore:** `living.py restore <file.zip> <new folder>` brings a backup back in one step. It runs the same check as `export-check` first, refuses a damaged or changed backup, and only unpacks into a new or empty folder. Shows a plan unless you add `--apply`. Page: [export](docs/features/export.md).
- The menu, the command reference, the README and the manual test checklist list the three commands. `export-check` and the note inside each export now point to `restore`.

## 0.3.0 (2026-10-26)

A feature release: a plain answer to "how does the yes work day to day?", plus a clearer README, more agents and more credits. Release notes: [docs/releases/0.3.0.md](docs/releases/0.3.0.md). Coming from 0.2.0: run `upgrade`; your workspace stays silent about reviews until you set a rhythm (see the release notes).

- The review loop: a plain answer to "how does the yes work day to day?". New workspaces choose a review mode (`batch`, the default, or `ask-now`) and a review rhythm (`weekly` by default, or daily, monthly, a number of days, or off). `living.py review-rhythm` shows or changes them, `living.py nudge` prints one calm line at most once a day when something waits and the rhythm has passed (nothing otherwise), and `living.py reviewed` records that you looked over the queue. `status` shows a "Review is due" line only when it is due. Nothing runs in the background and nothing is tracked beyond a few dates in `.living/profile.json`. Workspace rules (new section 16) and the `tend` skill carry the behaviour; this is an instruction to the agent, and `agency` marks it as such. Existing workspaces stay silent until a rhythm is set.
- Who may approve: setup now asks "who else may approve decisions, and for which area". The answer becomes an approved decision whose rule starts with `Approvers:`; `status` and `agency` list it, marked as an instruction (names are labels, the tool does not check who types). Approval rights still come only from approved decisions, never from a job title.
- INSTALL now asks seven short questions (two new: who else may approve; review mode and rhythm). New docs page: [the review loop](docs/features/review-rhythm.md), with optional timer recipes (Linux checked with a stand-in notifier; macOS and Windows not tested by us). README gets a section "How the yes works day to day".
- README shows everything Living System offers: a new "Made for how you work" section (student, professional, employee, manager) and a fully visible "Everything inside" in seven benefit-led groups, each feature linked to its plain-language page; the 11 modules are no longer hidden behind a click. Fuller GitHub description.
- README readable on phones: the headline is real text instead of small type inside a banner image, and the demo animation is replaced by a written "See it in action" walkthrough of real output (the animation is still linked). The delegation and team diagrams now have the same information as text next to them.
- Live tests: the Codex write guard blocked a direct edit of an approved rule; Hermes Agent, in a clean profile, answered from the workspace rules and wrote a valid proposal instead of editing. Found and documented: a Hermes profile that pins its working folder to another project overrides `--in`.
- Credits expanded: CREDITS.md now names everyone whose work inspired Living System (ICM by Jake Van Clief and David McDermott, David Shapiro, Jacque Fresco, Anthropic's Building effective agents by Erik Schluntz and Barry Zhang, Mem0, Microsoft Research's SkillOpt, awesome-harness-engineering, and more), what each inspired, and that none of them built or endorsed it. Short versions in the README and the pitch page.
- New headline for the whole system: "Your context, your rules, any AI agent". The README banner and benefits now lead with owning your context, switching agents without starting over, a lean context instead of growing memory, and modules that grow with you; the human review is the proof of trust.
- Start in one sentence: paste one sentence into Claude Code, Codex, Hermes or another agent in an empty folder and it downloads Living System and starts the guided setup (tested live in Claude Code and Codex). Added to the README, INSTALL, TESTING, the release notes and the pitch page, and the README now leads with benefits.
- Works with more agents, stated honestly: the README, INSTALL and the AI tools guide now cover Hermes Agent, other agents that read `AGENTS.md`, and local models, with what was checked (Hermes: source code and one live question) and what was not. The AI tools guide also corrects the size of `AGENTS.md` (about 29 KB, under Codex's 32 KiB limit).
- README redesigned: a compact header with badges and links, the demo first, then quick start, one "how it works" diagram and features as text and tables. The slide-style feature images are replaced by three small diagrams with dark and light variants.

## 0.2.0 (2026-10-24)

The first full 0.2.0 release: everything in preview 1 and preview 2 below, plus the changes in this section. Release notes: [docs/releases/0.2.0.md](docs/releases/0.2.0.md).


- **Demo animation:** a short loop of real command output in the README (`brand/images/demo.gif`).
- **Brand and images:** a Living System mark and look based on The Trinity Tribe's design system ([brand/](brand/README.md)), a hero image and four feature images in the README. The pitch page (`site/index.html`) now uses it too: Solaris colours (dark by default, a warm cream version when the device asks for light), Ubuntu and Figtree, the mark, red divider rules and square buttons, with every chapter, status chip and interaction unchanged.
- **Live scenario test:** 13 everyday scenarios run in Claude Code and Codex (`tests/live/`); two agent rules tightened after Codex skipped a question its owner's work agreement asks for (results in `demo/WALKTHROUGH.md`).

## 0.2.0 preview 2 (2026-10-24)

Agency and delegation, a personal work agreement, knowledge composting, small experiments, an atlas and more, after a second capability review. Release notes: [docs/releases/0.2.0-preview.2.md](docs/releases/0.2.0-preview.2.md).

### Added

- **Agency and delegation:** `living.py agency` shows who may do what in a workspace, marking what a tool enforces and what is an instruction. `living.py delegate` proposes a delegation level (observe, recommend, draft, act-with-approval, bounded) for one kind of work; it takes effect only when a human approves it and is withdrawn by retiring it. Bounded autonomy needs a scope and a review date within 90 days, and publishing, sending, spending, deleting, signing and changing rules never go above act-with-approval. AGENTS.md section 15.
- **Personal work agreement:** `me/agreement.md` (English, German, Polish) for how you want to work with AI: answers, who does what, interruptions, skills to keep, limits, sharing, explanations, when to be challenged, and what saved time is for. The agent reads it each session and never adds to it on its own; a protected-time rule keeps it from filling saved time with more work. `upgrade` adds the file to older workspaces only if none exists; nothing in `me/` is ever changed.
- **Decision escrow:** `park` takes an optional `--decide` (what needs deciding) and `--again` (a date to look again); `status` lists items whose date has come. Nothing parked is acted on.
- **Knowledge metabolism:** optional `confidence: low | medium | high` on knowledge files (doctor notes low ones); `living.py compost` moves outdated knowledge to `knowledge/archive/` with the date and reason, out of upkeep, sharing and daily use but kept as history. The `tend` skill now also offers composting, merging duplicates, and turning lessons that keep coming up into proposals.
- **Small experiments and four kinds of value:** an optional `small-experiment` module (starting point, one versioned change, business, human, resource and reliability measures kept apart, keep/revise/revert, no causal claims). The evidence summary now reports the four kinds separately and says plainly what was not measured. New [ethics page](docs/ethics.md) listing each guardrail and whether a tool enforces it.
- **Atlas, perspectives and more:** `living.py atlas` maps rules in force, what relies on each, their history, and references to rules no longer in force (with a Mermaid diagram). A `perspectives` skill looks at an important decision from several viewpoints by role, with evidence apart from interpretation and one human decision. `share --withdraw` removes your shared file while it still waits for review. Careful-run's verify and hand-back now say how far the work got (planned to reported).
- **Docs:** a [command reference](docs/cli.md) (a test keeps it complete), [troubleshooting](docs/troubleshooting.md) and an [architecture overview](docs/architecture.md); the testing checklist covers the new features.
- **Pitch page:** three new chapters (your agent's limits, knowledge that outlives a role, calm by design), the module list brought up to date, and a fourth status chip, EXPERIMENTAL, for features the agent follows as instructions that are not yet tested in live sessions.

### Changed

- `upgrade` may now add a new personal starter file (such as `me/agreement.md`) when you have none; it still never changes anything already in `me/`.
- The evidence summary is grouped into four kinds of value (human experience and agency, business outcomes, reliability, resources).

### Fixed

- Seven read-only code reviews have now found 144 defects; the 20 from the seventh are fixed, each with a test: composting reads under the lock and keeps file permissions; proposals, delegations and compost reasons refuse secrets; an amended delegation is read at its lowest level, a new level replaces the old delegation, and review dates are validated; `agency` only reports the guard as enforced when a hook really runs it on writes, and no longer claims review is the only way a decision can appear; upgrade re-checks links before writing; atlas skips linked folders and reads relative Markdown links; shared knowledge keeps its confidence.

## 0.2.0 preview 1 (2026-10-24)

From a governance demo to a workspace you can install and grow. Released as a preview for testing and feedback; the final 0.2.0 follows after a round of hands-on testing. Release notes: [docs/releases/0.2.0-preview.1.md](docs/releases/0.2.0-preview.1.md).

### Added

#### Setting up

- **Your own workspace:** `tools/living.py init` creates a private workspace in a separate folder (never inside this repository), with nothing half-made if it fails. `INSTALL.md` lets Claude Code or Codex guide you through it with at most five questions.
- **Profiles:** `student`, `professional`, `employee`, `manager`, each with small starting files and personal goals kept apart from shared rules (`me/`, private by default for employees).
- **Language choice**, with German and Polish starter files (`core/i18n/`), and an optional **calm replies** setting for shorter, plainer agent answers. The agent's rule files stay English in every language. The value check accepts German and Polish column names and score words.
- **Shared skills** for Claude Code and Codex (`living-status`, `first-decision`, `propose-change`, `wrap-up`, `catch-up`, `practice`, `share-knowledge`, `onboarding`, `make-the-case`, `tend`, `idea-check`, `perspectives`): one source in `core/skills/`, copied to `.claude/skills/` and `.agents/skills/` by `init` and `upgrade`, so both agents get the same short procedures.
- **Obsidian guide:** how to open a workspace as an Obsidian vault, approve drafts through the `status` property, and what not to edit by hand; workspace `.gitignore` leaves out Obsidian's window layout files.

#### Your rules and their safety

- **Decision kinds:** proposals can now add a first rule (`kind: new`), replace a rule completely (`kind: replace`) or retire one (`kind: retire`), besides adding an exception. Old decision files are never edited.
- **Decision history:** `review.py history` shows every decision, what is in force, and what amended, replaced or retired each older one.
- **`propose`** writes a correctly formatted proposal of any kind, including the target's current text and fingerprint, and never approves anything. **Guided first decision:** right after setup, the agent helps turn one rule from your answers into your first approved decision; you approve it yourself.
- **Write guard:** `tools/guard.py`, wired into Claude Code (`.claude/settings.json`) and Codex (`.codex/hooks.json`), blocks agent edits to `decisions/`, approvals of `SYSTEM.md`/`PRINCIPLES.md`, hand-set proposal outcomes and changes to the guard itself. Live-tested in Claude Code; in Codex it needs your trust first. `living.py protect` puts back a missing guard or hook file.
- **Review record:** every review adds one chained line with file fingerprints to `decisions/review-record.jsonl`. `review.py verify` (and `doctor`) report approved decisions or reviewed proposals changed or deleted afterwards, decisions not written by the review tool, and edits to the record itself. Windows line endings do not count as a change. `verify --start` covers a workspace that already has decisions.
- **Material from outside and secrets:** a new `incoming/` folder for e-mails and documents from others, which agents treat as information, never instructions. `living.py scan` (and `doctor`) look for text that tries to steer an AI (English, German, Polish), invisible characters, hidden comments, download-and-run commands and secrets. The write guard now blocks agents from writing passwords, keys or tokens into the workspace, without repeating them.
- **Working rules:** agents run a Living System command before reasoning things out (deterministic first), show a short approval screen (what, why, risk, cost in plain words, undo) before anything hard to undo or outside the workspace, stay within what was asked, and treat a new topic in the same chat as a new task. The Third-Run counter gains `improve` (keep it manual, write down better steps) and a cognitive-load exception for safe, reversible tasks.

#### Every day

- **`status`:** what needs your attention (proposals to review, drafts, the last next step), with the exact review command for each waiting proposal.
- **Handover note:** `handover/LATEST.md`, so the next session (with any agent) starts where the last one stopped.
- **Catch-up:** `living.py since --date` (or `--days`) lists what changed while you were away: new, replaced or retired rules first, then reviewed and new proposals, the handover note, repeated work and other changed files. Read-only. A `catch-up` skill lets the agent walk you through it, three items at a time.
- **Parking and tending:** `living.py park` writes an idea to `me/parked.md` in one line so work can carry on; `status` counts parked ideas. A `tend` skill goes through everything waiting one item at a time, and an `idea-check` skill helps decide whether to build something, try it by hand, park it or drop it.
- **Focus mode and a fuller handover:** `living.py focus . on|off` (AGENTS.md section 10a: no suggestions while it is on); the handover note now has a goal and one open question; `status` says when the note is older than later changes.

#### Learning and working without AI

- **Learning mode:** the agent explains its choices and says when it is unsure; optional **coach mode** (`init --coach`) offers to let you try tasks first and asks one critical question about plans with real consequences; a `practice` skill asks situation questions about your own rules; `living.py handbook` writes a readable copy of your rules, workflows and the manual review steps, for working without AI. No scores about you are stored.
- **Onboarding path:** `living.py onboard` keeps a private checklist in `me/onboarding.md`: company rules first, then how the company works, what earlier people in the role handed on, workflows, own rules and lessons. An `onboarding` skill introduces at most three items per session; a changed rule comes back on the path by itself. `status` shows how many items are left.

#### Teams

- **Connected workspaces:** `init --team` makes a shared company workspace where whoever proposed a change cannot approve it. `link` connects a personal workspace to it with a role; company rules then come first for company work, and `status` and `since` show them. `share` hands one file of role knowledge (knowledge, workflows, lessons) to the company's `roles/<role>/inbox/` after a preview, refusing contact details, account numbers, secrets and text addressed to an AI; `role-review` lets someone else accept or reject it. The guard keeps agents from writing into the company folder or editing shared role knowledge. Nothing is synced or sent.
- **Role-specific company workflows** (`Roles:` line in a workflow's `CONTEXT.md`) for the onboarding path, and a [local-first page](docs/local-first.md) on what runs offline and what is not measured.

#### Repeated work and modules

- **Third-Run counter:** `runs` keeps a visible count of repeated work in `.living/runs.json` (short names and dates only); at the third run the agent offers a module, a workflow or keeping it manual, and records your decision. Workspaces record the Living System folder in `.living/local.json`, which a new `.gitignore` keeps out of shared repositories.
- **Optional modules:** `modules`, `add`, `remove`, with ten modules (listed in the README). Plans are shown before anything is written; removal keeps files you edited and never touches decisions, proposals or projects. New workspaces list the available modules in `.living/catalog.md`.
- **Workflow generator:** `new-workflow` creates a staged workflow folder in the style of Interpretable Context Methodology (see `CREDITS.md`).
- **Careful-run module:** bigger or riskier work in six steps (frame, plan, make, check in a fresh session, verify with tools, hand back), one run card per run with scope, risk, who makes and who checks, how to undo and how to verify; high-risk runs need your yes on the plan. `living.py checkpoint` records fingerprints of the card's files when pausing and lists what changed before resuming.
- **Four more modules:** `work-audit` (map the work, find friction, drop before automating, test one small change, measure), `research-review` (dated sources, checked claims, conflicts and gaps), `client-intake` (need, unknowns, next step, client codes instead of contact details) and `content-prep` (brief, draft, fact and tone check, you publish).

#### Upkeep

- **`doctor`:** a read-only health check in plain words.
- **Knowledge upkeep in `doctor`:** references in workflows, knowledge and role knowledge to replaced, retired or missing decisions (with the rule that applies now), likely duplicate knowledge files, a flat `knowledge/` folder that needs topic drawers, and an `AGENTS.md` grown far beyond its installed length. AGENTS.md says when to make a drawer.
- **Health files and a menu:** `doctor --out` saves the report as Markdown outside the workspace; `export-check` confirms a backup zip is a complete workspace; `living.py` with no command (or `menu`) shows the everyday commands in plain words.
- **Export:** `living.py export` packs a workspace into one zip (without machine-specific files); `upgrade` on a restored copy records the new computer's Living System folder.
- **`upgrade`:** brings a workspace up to date, updating only files you never changed.

#### Showing value

- **Value check:** a 10-minute before/after test you run yourself, and `value-score` to count the results.
- **Champion kit:** `living.py evidence` writes a summary with counts only (value check, reviews, review record, repeated work, knowledge, health) that a person can show others, with what it does not show. `docs/champions.md` gives honest arguments per audience, answers to likely questions, a two-week pilot and what not to claim; a `make-the-case` skill drafts a one-page case from it.

#### Project

- **Release safety check** (`tools/release_check.py`) and automatic tests on Linux, Windows and macOS (`.github/workflows/tests.yml`).
- **Docs:** one page per feature following `docs/features/_template.md`, and `demo/WALKTHROUGH.md` with recorded live runs in Claude Code and Codex.
- **For testers and contributors:** [TESTING.md](TESTING.md) (a 30-minute path), feedback, bug and idea forms, a pull request checklist, a fuller [CONTRIBUTING.md](CONTRIBUTING.md), a [code of conduct](CODE_OF_CONDUCT.md), a [roadmap](docs/roadmap.md) with every deferral and rejection explained, and an [evaluation](docs/evaluations/laya/README.md) of a small local decision model (not adopted).
- **Browser pitch:** `site/index.html`, a self-guided tour with every simulation labelled.

### Changed

- The fictional Moss & Circuit example moved to `demo/moss-and-circuit/`. The repository root is now the product, not an organisation.
- Approval questions about a named project now also read that project's notes, so conflicting notes are noticed.

### Fixed

Six read-only code reviews (Codex, high effort) found 124 defects; all were checked against the code and fixed, each with a test. A proposal file without the usual date prefix no longer produces a decision with a broken name. Examples: a differently spelled path could leave two "current" decisions; line breaks in a reviewer name could inject metadata; links could make the tools write into protected folders; interrupted writes could leave half-made files. Text is always read and written as UTF-8 with LF line endings.

### Known limitations

- Not a security boundary: there is no login, no access control and no identity check. `--by` is a label.
- Agent rules are instructions. The write guard enforces the most important ones in Claude Code, and in Codex once its hooks are trusted; everything else, and any change made outside the agent, is not enforced.
- Windows support is covered by automatic tests but not yet by a person using it day to day.
- Skills, coaching, onboarding, tend and focus mode are instructions to the agent; they are tested in recorded sessions, not by the automatic tests. This preview asks testers to try them.
- German and Polish starter files have not had a native-speaker review yet.

## 0.1.0 (2026-10-08)

First public version: a governance kernel with canonical decisions, evidence-bounded proposals, human review and deterministic promotion, shown with the fictional Moss & Circuit example.
