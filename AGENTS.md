# AGENTS.md — CasaPlazAI

Guidance for humans and agents working in this repo.

## Project shape

Vite + vanilla TypeScript, no frontend framework. One entry:
`index.html` mounts the workspace (`src/app/main.ts`) with three views
over one editor store — Plan (2D canvas engine), 3D and Walk (three.js).
`viewer.html` is only a redirect stub: `/viewer[?q][#plan=…]` goes to
`/?q&view=3d#plan=…`. The 2D and 3D engines exchange plan state
exclusively through the frozen `FloorplanData` schema living in
`src/shared/schema/` (contract docs: `docs/schema.md`).

Layers (issue #178): `src/ui/` is the framework-free component kit and
design tokens (imports nothing from editor, viewer or app; showcase at
`/dev/kit.html` under `npm run dev`, not built); `src/app/` is the shell
(AppState, command registry, keyboard dispatcher, panels, dialogs);
`src/editor/` holds the store and the canvas engine behind the
`EditorEngine` interface (`src/editor/engine.ts`); `src/viewer/` holds
the 3D engine, which reports UI through `ViewerUiSink`. Every control,
shortcut, tooltip and the README shortcut table read from
`src/app/commands.ts`.

## Useful commands

```bash
npm install           # bootstrap (clean clones: node_modules absent)
npm run dev           # vite dev server (workspace at /, kit showcase at /dev/kit.html)
npm run build         # production build to dist/
npm run preview       # serve dist/ (used by e2e)
npm run lint          # eslint (flat config)
npm run typecheck     # tsc --noEmit
npm run test          # vitest run (unit + stub tests)
npm run e2e           # playwright (chromium; serves dist/ via preview — build first)
npm run verify:fast   # lint + typecheck + test
npm run verify        # lint + typecheck + test + e2e  <- the gate
```

Clean-clone gate: `npm install && npm run build && npm run verify` must
exit 0. e2e serves the existing `dist/` and does not build it: run
`npm run build` before `npm run e2e` or `npm run verify`, or every spec
times out waiting for the workspace. e2e helpers for the workspace
(open, follow the /viewer redirect, aim through `__editorCam`, switch
views) live in `e2e/fixtures/workspace.ts`.
Playwright browsers: `npx playwright install chromium` (once per machine).

Parallel worktrees: e2e ports are assigned per worktree via `E2E_PORT`
(main=4199, wt-editor=4201, wt-viewer=4202, wt-fixes=4203), so sessions
running `npm run e2e` side by side never collide. Create each plan worktree from next and run
`npm install` in it. Keep the port assignments above.

## Repo conventions

- Schema is the sole editor/viewer interchange contract; evolve it only
  via `src/shared/schema/migrate.ts` (see `docs/schema.md`).
- Import schema symbols only through the barrel
  `src/shared/schema/index.ts`.
- Demo fixture `demo/demo-apartment.json` must keep validating; it is
  covered by `tests/unit/fixtures.spec.ts`.
- Keep the milestone PR in draft until the tester passes it and the reviewer approves.

Claude Code and Codex use the local flow below by default. Keep the project
rules, safety gates and checks above. Use the legacy issue workflow only
when Thomas explicitly requests it. Keep GitHub settings and CI unchanged.

## Local flow

- Flow: local
- Integration branch: next

Read the milestone and trial notes before proposing work. Brainstorm with
Thomas and agree where the idea belongs. Keep each plan to 1 to 3 human
hours. Split larger work before starting. Use Superpowers brainstorming
and writing-plans. Cut the plan branch from next before committing the
design in docs/superpowers/specs/. Record the starting SHA as `Review base:`
in the plan under docs/superpowers/plans/. On project-sized designs, one
fresh builder check lists open questions. Ask Thomas to approve the design,
then write and commit the plan and ask him to approve the plan before building.

For an obvious low-risk change that fits in one message, show the exact edit
and wait for approval. Make it on its own branch from next, verify, commit,
push the branch and report. Skip the formal design, plan and review. Use a
normal plan for uncertain changes or ones affecting safety or data.

Execute normal plans with superpowers:executing-plans, Native, never
subagent-driven-development. Thomas tries the build and decides whether to keep it.

- Models: the session's model is the higher tier. Dispatch the builder check and the reviewer on it. Dispatch the developer one tier lower (Fable to Opus, Opus to Sonnet). Never dispatch anything on a model above the session's.
- Effort: medium for the session and every sub-agent.
- Developer, reviewer and builder check are general-purpose sub-agents. Never use the agent types named developer or reviewer: they belong to the old flow.
- The developer sub-agent executes the whole plan with superpowers:executing-plans. One developer run per plan, never one per task. More than one developer only for "Parallel groups" that Thomas confirmed in the plan: at most three, disjoint files, one worktree each, merged by the reviewer.
- The developer stops after the last task's ledger line and reports. It does not run the final review, the fix pass, the ledger cleanup or superpowers:finishing-a-development-branch.
- The reviewer may edit. It fixes findings that pass the gate below itself, each with a failing-then-passing test, commits them, and runs the check suite once at the end. It does not refactor, rename, or restyle.
- Wrong direction: if the build does not do what "Done means" asks, or a fix would mean rewriting a task, the reviewer fixes nothing, reports, and stops. Thomas decides.
- The reviewer's report lists every fix with its test, and everything it left alone.
- The final review covers Review base..HEAD only.
- Push the plan branch to origin after each completed task. It is not a shared branch.
- At finish: keep the plan branch and push it. No PR. Do not show the finish menu.
- Before deleting the ledger: append "## Outcome" to the plan file (rulings, deferred minors, not verified) and commit it.
- Never push or merge to main or to the integration branch. Thomas merges kept plans into the integration branch. main changes only by the milestone PR.
- The milestone PR is merged with a merge commit, never squash or rebase.
- Read GitHub issues only when Thomas requests inbox triage. Preview, hold uncertain items, and get approval for exact backlog lines before saving. After integration into remote next, preview eligible numbers and confirm before closing that exact list on a separate request.
- Notes from trying the build live in docs/feedback.md; read it before proposing work.
- docs/milestone.md names the current milestone, its "Done means", and its plans. Read it before proposing work; say whether a new idea belongs to it, to docs/later.md, or to the next milestone.

Scope rules:

- Every design states "Done means" (a short checklist) and "Not now" (what is left out on purpose).
- Build to "Done means" and stop. Do not improve beyond it.
- Anything noticed on the way that "Done means" does not need goes to docs/later.md as one line and is not worked on in this plan.
- Tests: write the tests "Done means" needs. No tests for cases outside it.
- Docs: write the docs "Done means" needs. Do not correct or extend other docs in this plan; note them in docs/later.md.
- Review Focus in a plan: at most two lines, only for crashes or lost data.
- In the final review, only findings that break "Done means", crash, or lose data enter the fix pass. Everything else goes to docs/later.md. Do not re-grade other findings upward.
- A ruling may narrow the work or keep it the same size. A ruling that would widen it is a stop: report and ask.
- If the same check fails after two fix attempts, stop and report instead of digging.

Use `plan/<slug>` branches. Commit the design, plan, implementation and
outcome on the plan branch. Run the project's applicable checks. Write
failing tests first for changes to logic. Keep the task ledger local.
If feedback notes do not exist yet, start them with the first trial.
