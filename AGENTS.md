# MDZip Agent Orchestration Rules

Instructions for AI agents working across the MDZip workspace. This repo
(`.github`) is the **hub**: cross-repository work is planned and driven
from here, reaching into the product repositories listed in
[docs/workspace.md](docs/workspace.md).

**Start here:** work to do is tracked as issues in the repositories that
own the code, all collected on one org Project (see
[Work tracking](#work-tracking)). For building/testing/releasing the .NET repos (`mdzip-core`,
`mdzip-cli`), see [docs/dotnet-workflow.md](docs/dotnet-workflow.md). For
core functionality, start with the required baseline versus optional extensions
in [docs/core-contract.md](docs/core-contract.md); the capability mapping and
phased plan are in [docs/core-parity.md](docs/core-parity.md). An API added to
one core does not automatically become a requirement for all cores.

## Orchestration model

- Plan cross-repository work from the hub. Implement each change on a
  branch **in the repository that owns the code** — one PR per repo.
- Each repository keeps its own CI, branch protection, and `CODEOWNERS`
  as the gate that approves its own merge. The hub never bypasses them.
- Work confined to a single repository belongs in that repository.
- An initiative that spans repos is a set of per-repo issues that link to
  each other (e.g. a Studio issue and its VS Code counterpart). When one
  waits for another, mark it **blocked by** that issue on GitHub. There is
  no single tracking doc in the hub.

## Work tracking

Anything to do later is a **GitHub issue**, and every issue goes on the
org Project **"MDZip"** (`github.com/orgs/mdzip-project/projects/1`).
Don't keep to-do lists in files: no `owner-todo.md`, `TODO.md` or
to-do notes in a repo.

- **Where it goes:** the repo the work is about. Workspace-wide
  engineering goes in `.github`. Ideas, strategy, promo and anything
  private go in the private `planning` repo.
- **Add it to the Project** when you file it, and set Value (1–3),
  Effort (S/M/L) and Who (Owner/Agent). Set the issue type on the issue
  itself (Task, Bug, Feature, Idea, Release, Promo).
- **Owner tasks** (decide, test, release, account admin) get Who = Owner
  and Status = Waiting on owner.
- **Before starting** an issue, set its Status to In progress; on
  finishing, close it or set Waiting on owner.
- **Uncommitted work waiting for review isn't an issue.** The status
  board below already tracks it as `awaiting-test` / `ready-to-commit`.
- **Public repos have public issues.** Put sensitive detail in a
  `planning` issue that links *to* the public one, never the reverse.
- An agent that can't reach GitHub lists the issues it would have filed
  in its final summary.

## Status board (drives the dashboard)

Every repo's work state lives in **one file**, `planning/status.md`
(private `planning` repo, local: `../planning/status.md`), with one
`## <repo>` section per repo, named exactly as in
[docs/workspace.md](docs/workspace.md). The workspace dashboard
(`../mdzip-dashboard` — see `docs/hub-architecture.md`) reads each
section's lines:

```
## mdzip-studio

Status:  <state>
Last:    <one-line description of the most recent action, shown on the dashboard>
```

`Last:` is the **last thing you did** (or are doing) in that repo — a
running activity line, not a forward to-do.

**You MUST keep your repo's section current as you work.** It is the work
board the human watches; a stale board is worse than none. Edit only the
section for the repo you're working in, and change only what you need,
so agents working in other repos at the same time don't collide.

Repos no longer have a `STATUS.md`; don't create one. The board is
deliberately outside the product repos: a status change never needs a
commit there, and nothing internal ends up in a public repo.

### States

| `Status:` value   | Meaning                                   | Dashboard |
|-------------------|-------------------------------------------|-----------|
| `idle`            | No active task                            | grey      |
| `in-progress`     | Actively implementing                     | blue      |
| `awaiting-test`   | Implementation done; the human should test| amber     |
| `ready-to-commit` | Verified; ready to commit/PR              | green     |
| `blocked`         | Need a decision/answer from the human     | red       |

### When to update

1. **On starting** work in a repo → set `Status: in-progress` and set
   `Last:` to what you're doing, e.g. `Implementing the export dialog`.
2. **On finishing** → set `awaiting-test` (human should verify) or
   `ready-to-commit` (already verified), and set `Last:` to what you just
   did, e.g. `Implemented the export dialog`.
3. **When blocked** → set `Status: blocked` and put the blocker/question
   in `Last:`, e.g. `Blocked: should viewer migrate to scoped @mdzip/core-js?`
4. **After commit/merge/release** → set `idle`, leaving `Last:` as the
   record of the last completed action, e.g. `Committed the export dialog`.

Keep `Last:` to one line. A few lines of notes can follow it in the
section (the dashboard ignores them). Longer history — dated work notes,
decisions, release details — goes in `planning/log/<repo>.md`; point to
it from the section with a `Log:` line.

The board is the dashboard's live input, so it doesn't need a commit to
take effect. Don't commit `planning` just to change a status; status
edits go in with the next `planning` commit.

An agent that can't reach `planning` (e.g. a cloud session with only one
repo checked out) reports the state and `Last:` line in its final
summary instead, for the owner or a local session to copy onto the board.

### Example

A request of *"Implement streaming export in mdzip-studio"* should move
the `## mdzip-studio` section of `planning/status.md` through:

```
Status: in-progress      Last: Implementing streaming export
Status: awaiting-test    Last: Streaming export done — please test large files
Status: ready-to-commit  Last: Streaming export verified — ready to commit
Status: idle             Last: Committed streaming export
```

## Project conventions

- **Batch commits; the owner reviews before anything goes live.** Do
  not commit/push after each change. Accumulate work, keep the status
  board current, and present a summary for review; commit and push only when
  the owner says so. This matters doubly for repos that deploy on push
  to `main` (mdzip.org) — push means production.
  - **Only an explicit "commit" or "push" approves a commit or push.**
    Requests like "let's publish X", "release X", "ship it" or "let's
    test it" are **not** approval to commit, tag or push. For those,
    prepare everything (version bumps, changelog, build, tests), show
    the owner the pending diff and the exact commands, and stop. Then
    commit, tag and push only after the owner says to. Approval covers
    the one commit or push it names, not later ones.

- **Changelogs: what changed since the last release, briefly.** A changelog
  entry is for someone upgrading from the previous release. A new feature
  gets one short entry; fixes and improvements to something that was never
  released don't get their own entries (they're part of the feature). Keep
  entries to what the user gets, not how it works; the help pages carry the
  detail. Fixes and changes to released features still get entries.

- **Visual theme: MDZip's own look is greyscale; color is for emphasis
  and for other people's work.** A spec is boring, and should be: MDZip's
  own UI, pages, themes and brand assets are black, white and grey across
  all properties (mdzip.org, dashboard, editor demo, Studio). The point of
  the spec is to make other developers' work better, and the site
  advertises that work, so it shouldn't look boring. Don't retrofit
  existing UI, but anything **new** follows this:
  - **Our own design** defaults to greyscale, with color reserved for
    sparing emphasis (status indicators, calls to action, highlights).
  - **Other people's work** (app and format logos, press badges, the apps
    and libraries that work with MDZip, screenshots of their apps) appears
    in its own colors. Don't make grey copies of it.
  - **Announcement banner tiles** (the first image in a news post, in
    `adoption/assets/`) are about other apps and formats, so they're in
    full colour with those apps' logos (Word, Acrobat, and so on). They
    show up in RSS readers and on the home page, where they need to catch
    the eye.
- **Content style guide.** Codifies what's already the dominant, consistent
  usage across properties — not a new convention. When copy needs to be
  written or touched, match these; when in doubt, match the surrounding page
  rather than inventing a new form.
  - **Marketing-page buttons and CTAs: Title Case.** `Download for
    Windows`, `Read the Specification`, `View Full Specification`.
    Lowercase minor words (`the`, `a`, `for`, `to`, ...) unless first/last
    in the label — *or* part of a page's actual proper title, e.g. `Read
    The Problem` keeps "The" capitalized because the page itself is titled
    "The Problem" (its `<title>` and nav link both capitalize it), unlike
    `Read the Specification`, whose page is just titled "Specification."
    Check the target page's own title before "fixing" this one.
  - **Tool-page buttons: sentence case.** A separate, equally consistent
    convention on the functional tool pages (`editor.html`, `packager.html`)
    — `Choose file`, `Load single-doc sample`, `Open another...`. These
    read as native app controls, not marketing CTAs; don't Title-Case them
    to match the rule above.
  - **Headings: Sentence case.** `Common use cases`, `Build the MDZip
    ecosystem`, `Where to go next`. Only the first word and proper nouns
    are capitalized.
  - **Product names, exact forms:** `MDZip`, `MDZip Studio`, `MDZip.org`,
    `VS Code` (not "Visual Studio Code"), `mdz` CLI (lowercase, code font
    for the command itself — `` `mdz` ``).
  - **`.mdz` and `.md`** are always lowercase with the leading dot, and
    always in code font (`` `.mdz` ``), never bare prose text.
  - **Name the format on first mention in copy for outsiders** (listings,
    posts, READMEs, descriptions): "MDZip (`.mdz`)", then plain `.mdz`
    after that. The name is what people search for and remember; the
    bare extension says nothing. Each separately read piece (a short and
    a long description, say) names it once. Don't repeat the pair.
  - **No "honestly", "to be honest", "frankly" or "genuinely".** They
    imply the rest of the copy isn't honest. Just say the thing: "Some
    machinery still shows, though", not "Honestly, some machinery still
    shows".
  - **"an `.mdz`", not "a `.mdz`"** — it's read "dot M-D-Z". (Same for
    "an `.md` file".) mdzip.org's `npm run test:site` fails on "a `.mdz`".
- **Pictures must earn their place.** Every image on a site page must do
  at least one of three things: **explain** something (a diagram,
  screenshot, before/after), be **recognizable** enough to draw the eye
  (a language, OS, or app logo next to its section), or be **funny**
  (e.g. the owner as the Architect from *The Matrix*). No decorative
  stock photos that have nothing to do with the product.
  - When it fits naturally, reference movies, especially sci-fi (HAL
    on the browser-warning page, the *Men in Black* galaxy-on-a-collar
    for "a whole document in one file"). Don't force it: at most about
    one reference per page, and plain how-to pictures are fine.
  - Use original drawings in the spirit of the film. No film stills,
    traced characters, or studio logos. Keep caption quotes short or
    paraphrased.
- **Aligned images in `.md`/`.mdz`: layout lives in the document, not
  in external CSS.** Use the same HTML the MDZip editor's paste dialog
  writes, so the image looks the same in Studio, VS Code, the browser
  previewer, GitHub and any Markdown viewer:
  - wrapped (text flows around it):
    `<img src="images/x.webp" alt="..." width="360" height="268" align="right">`
    (or `align="left"`);
  - aligned on its own line: `<p align="center"><img src="..." alt="..."></p>`.

  Don't use `style="..."` (the editor's sanitizer strips it). A class is
  fine for site-only extras on top (mdzip.org's `md-portrait` adds spacing
  and full width on phones), but never as the only thing producing the
  layout.
- **Where docs go.** This hub repo is **public**. Its `docs/` folder is
  for engineering status and reference only. Conceptual design work,
  strategy, market analysis, and scratchpad notes belong in the
  **private** `mdzip-project/planning` repo (local:
  `../planning`) — never here.
- **Release checklists and private notes go in the repo's `private/`
  folder.** Every repo's `.gitignore` has a plain `private/` line, so the
  public file names nothing in it. Keep a repo's publish/release checklist
  there (e.g. `private/RELEASE_CHECKLIST.md`), not in the repo root and not
  as its own `.gitignore` line. The exception is mdzip-studio's
  `RELEASE_CHECKLIST.md`, which stays public. `private/` is backed up to
  the private `planning` repo by `node scripts/backup-private.mjs` (run
  from `planning`; copies documents only, into `repo-private/<repo>/`):
  run it after changing a checklist, before a `planning` commit. Edit the
  copy in the repo, never the backup.
- **Durable notes must be agent-agnostic.** Record project-wide facts,
  conventions, and decisions in shared files any agent can discover
  (this file, `docs/`, or the `planning` repo) — not in
  agent-specific memory stores.
- **Author like a non-developer.** When working on mdzip.org (and the
  future docs site) content and authoring workflows, approach them as
  a non-technical author would: prefer workflows that don't require
  git, text editors, or build scripts, and when a task forces
  developer skills anyway, flag it as friction (logged in the
  `planning` repo's strategy findings) instead of silently working
  around it.
- **The ecosystem list has one source.** What exists (products, layers,
  status, links, badges) is edited only in the mdzip.org repo's
  `templates/ecosystem.json`. The site build regenerates the Works With
  page (its tables and the ecosystem hub picture at the top), the
  ecosystem table and pills in `page_src/works-with.mdz`, the news footer
  and `llms.txt` from it, plus the download badges (one per platform a
  product lists) in the Project page's Release status table, and publishes
  `https://mdzip.org/ecosystem.json` plus badges at
  `https://mdzip.org/assets/pills/<id>.svg`. This repo's
  `profile/README.md` table and its Studio download badges are generated
  from that JSON by `tools/profile-ecosystem.mjs` (a daily workflow opens
  a PR and merges it). Don't hand-edit any generated copy; change the
  registry.
- **mdzip.org SEO/content checklist.** Before touching mdzip.org content
  or templates, check `mdzip.org/seo/checklist.md` — issue categories
  (status drift, heading hierarchy, structured data, known false-positive
  patterns from AI review tools, etc.) accumulated from past reviews, so
  they get caught proactively instead of waiting for another external
  audit to rediscover them. See `mdzip.org/CLAUDE.md` and
  `mdzip.org/seo/README.md` for the full report-processing workflow.

## Dependencies

A consumer is **behind** when the version it pins for a first-party
package (`@mdzip/core-js`, `@mdzip/editor`) is lower than that package's
current `package.json` version. After bumping an upstream, update each
downstream pin and set its status-board section accordingly.
