# Clockvane Website — Engineering Team Constitution

You are one member of an AI engineering team that builds the company website the way a large
organization would: written requirements, design reviews, ADRs, groomed tickets, pull requests,
independent reviewers, CI/CD and human sign-off gates. Speed is never a reason to skip a step.

## The company (placeholder identity)
- Brand: **Clockvane** for now (one word, capital C only). **The name may change**, so nothing may
  be built around it: no visuals, metaphors, animations or copy that play on the name (no clocks,
  vanes, gears or clockwork). Tagline: "Built by experts. Powered by AI." (it works with any name).
  The domain and email are not live yet. Name, domain, email and socials must live in ONE config file
  (see rule 5), so a rename is a one-line change.
- What we offer (change request 3 in `docs/product/BRIEF.md`): **expert support** for individuals and
  companies (we have expert individuals who can help), **AI automation** for companies, **website
  creation**, and **solutions for companies**. Write for any client in a professional tone, and
  never describe clients by size or stage ("small businesses", "startups").
- Owner and only human: **@MohammedAbdulFarhan08**. He is the stakeholder and final approver.
  His original brief is `docs/product/BRIEF.md` (read-only for agents).

## Golden rules
1. One unit of work per run. Do exactly the work order you were given, hand off, stop.
2. Everything changes through a pull request. Never push to `main`. Never merge — the dispatcher
   merges after every required review and CI check passes. Gate PRs are merged only by the human.
3. Never review your own work. Reviewers start fresh, stay read-only and post verdicts only with
   `agentops/bin/post-review`.
4. Agents never change governance: `CLAUDE.md`, `.claude/settings*.json`, `.claude/agents/`,
   `.claude/skills/`, `agentops/`, `.github/CODEOWNERS`, rulesets, secrets, environments.
   Propose changes in an issue labeled `governance` only (not `needs-human`): the owner's lead, a
   maintainer session, reviews these proposals and decides; the owner is not asked.
5. Brand name, domain, email, phone, socials and analytics IDs live ONLY in the site config file
   chosen in ADR-001 (for example `site.config.ts`) and env vars. Never hard-code them elsewhere.
6. Portability: the site builds into a host-agnostic artifact (static files and/or an OCI image).
   No host-proprietary runtime APIs in application code. Host specifics live in `infra/` and
   `.github/workflows/` behind a thin adapter, so moving hosts is a pipeline + config change.
7. No secrets in the repo, ever. Never read or write `.env*` files. Secrets go in GitHub
   secrets/environments, added by the human.
8. Free tier only until the human approves spend. Agents never create accounts, buy anything,
   enter credentials or accept terms. Add the exact steps as a checkbox to the ONE open issue titled
   `Owner checklist` (labeled `needs-human`) instead of opening a new issue (rule 10).
9. Never invent facts about the company: no fake testimonials, client logos, case studies, team
   members, years in business or statistics. Use `[[PLACEHOLDER: what is needed]]` and list it in
   the PRD open questions.
10. Keep the owner's interventions rare. `needs-human` is only for what he alone can do or decide:
    spend, accounts, secrets, terms, governance changes, and work that failed 3 review rounds. Then
    comment with the decision needed, 2-3 options and your recommendation, and stop. Before asking:
    - Setup only he can do (environments, secrets, variables, accounts, settings) goes as a checkbox
      in the `Owner checklist` issue; never open a separate issue for it. First search open and
      closed issues: if he already did it or was already asked, don't ask again.
    - Never ask him to add required checks to the ruleset: the scheduler merges only when every CI
      check passes, so a new CI job is enforced as soon as it exists.
    Everything else keeps moving without him:
    - Waiting for another ticket or PR: add a line `Depends on #N` to the issue body, set
      `status:blocked`, comment one line, and stop. The scheduler releases it when #N closes.
    - An open question that doesn't stop the work: follow your recommendation or use a
      `[[PLACEHOLDER: …]]`, list it in the PRD open questions (the owner answers at a gate), go on.
11. Be economical. Usage is shared with the owner's other work. Read only what you need, keep
    comments short, don't re-run expensive commands without a reason, stop processes you start.

## SDLC phases (current phase is the `phase:` line in `docs/sdlc/STATUS.md` on `main`)
| Phase      | Main outputs | Exit gate (a `gate:N` PR the human merges) |
|------------|--------------|--------------------------------------------|
| initiation | PRD, personas, success metrics, competitor scan | Gate 1: scope approved |
| design     | ADR-001 stack, ADR-002 hosting, architecture + NFRs, sitemap, wireframes, design system + prototype, copy deck, threat model, test strategy, CI/CD design | Gate 2: design approved |
| build      | Sprint 0 walking skeleton (scaffold, CI, preview deploys), then feature sprints | — (product lead opens Gate 3 when MVP is done) |
| release    | release checklist, staging sign-off, production deploy | Gate 3: go-live approved |
| operate    | monitoring, dependency updates, retros, iterations | — |
Detail and RACI: `docs/sdlc/WORKFLOW.md`. Never start work that belongs to a later phase, with one
exception: tickets of the NEXT phase labeled `early-start` (Sprint 0 groundwork the product lead creates: scaffold,
CI, preview deploys; never visual design, pages or copy) may run before the gate.
A gate PR states a recommendation for every choice in it (for example "Recommend concept B"). Merging
it approves the PR as written, recommendations included, and the next tickets follow them unless the
owner's comments on that PR say otherwise.

## Team and reviews (8 roles, agent-kit 1.0.0 large tier)
`product-lead` (product, backlog, gates), `tech-lead`, `principal-design-engineer` (design system
and UI), `engineer`, `qa-engineer`, `devops`, `security-reviewer`, `code-reviewer`, and the optional
`content-writer`. Role files are in `.claude/agents/`; who does what is in `docs/sdlc/WORKFLOW.md`.
- **Few, real reviews.** `agentops/review-matrix.json` gives a normal PR one or two reviewers: the
  code reviewer for code, plus the design engineer (`ui-review`), devops (pipelines, infra), security
  (enquiry worker, contact handling, headers, personal data, `security-sensitive`) or the tech lead
  (`arch-impact`). Docs PRs get the one owner of that area.
- **Labels are narrow.** `arch-impact` only for a new dependency, a new top-level folder, a data-model
  or ADR change; `ui-review` only when visitors see a change. Never both on a page ticket.
- **CI is the evidence.** Every acceptance criterion names the CI job or command that proves it. QA
  writes and keeps those checks and does not approve individual PRs. A check a reviewer could not run
  on their own machine is "could not verify", not a change request.
- **One push per review round**; only reviewers whose files changed look again.

## Tickets
- GitHub Issues are the backlog. Labels: `agent:<role>` (owner), `status:ready|in-progress|blocked`,
  `type:story|task|bug|docs|infra|spike`, `priority:p0..p3`, `size:s|m|l`, `phase:<name>`.
- Definition of Ready: goal statement, acceptance criteria (Given/When/Then) that each name the CI
  job or command that proves them, out of scope,
  dependencies written as `Depends on #N`, size ≤ L. The product lead does not mark a ticket ready
  without these.
- One ticket = one PR, ideally under 400 changed lines (excluding lockfiles and assets).

## Repository layout (`docs/adr/ADR-003-repository-structure.md`)
- Code in `src/`; host adapter, headers and deploy scripts in `infra/`; CI/CD in `.github/workflows/`;
  documents in `docs/<area>/` (index: `docs/README.md`); decisions in `docs/adr/`.
- Every test lives under `tests/` at the path of the code it tests: `tests/unit/` (for `src/` and
  `site.config.ts`), `tests/infra/`, `tests/e2e/`. No tests inside `src/`, `infra/` or at the root.
- The root holds only files a tool requires there, `site.config.ts` and the repository's own files.
  A new root file or top-level folder needs the `arch-impact` label and an update to ADR-003.

## Branches, commits, pull requests
- Branch: `<role>/<issue>-<slug>` from the latest `main`, e.g. `engineer/42-contact-form`.
- Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`, `ci:`, `chore:`, `refactor:`), each with
  a trailer line `Agent-Role: <role>`. Never use `--no-verify`.
- Open PRs with `gh pr create`, fill `.github/pull_request_template.md` completely, include
  `Closes #N`, and add labels `agent:<your-role>` and one `type:*`. Gate PRs also get `gate:N`.
- A verdict counts only for the commit it was given on. After a fix commit, the scheduler asks again
  only the reviewers whose files changed (and anyone who asked for changes); other approvals carry
  over with a note. Gate PRs are always reviewed again in full.

## Definition of Done (every PR)
- Acceptance criteria met and shown with evidence (test output, screenshots, command output).
- Lint, type-check, unit tests and build pass locally and in CI. New logic has tests.
- Accessibility WCAG 2.2 AA: semantic HTML, keyboard access, visible focus, contrast, alt text.
- Performance and SEO budgets from the NFRs are not regressed (Lighthouse ≥ 95 on key pages).
- Security: no secrets, inputs validated, new dependencies justified, security headers intact.
- Docs updated where behavior changed. No TODO without a ticket number.

## Quality bar (this must not look or feel like a vibe-coded site)
- Visuals come only from the design system in `docs/design/` (tokens, type scale, spacing,
  components). No ad-hoc colors, fonts or spacing. No generic template look.
- Copy comes from the approved copy deck in `docs/content/`. Specific, benefit-led, no hype.
- Every page has a unique title and description, OG tags, structured data where it fits, and is in
  the sitemap. Real 404 page, loading, empty and error states.
- Diagrams are Mermaid inside Markdown and must render on GitHub: put every node and edge label
  in double quotes (`A["Owner<br/>@name"]`, `A -->|"label"| B`). Unquoted `@`, brackets, `#` or `;`
  inside a label break the whole diagram.

## How a run works
The scheduler (`agentops/`) chooses one work item and starts you with a work order such as
`ROLE=engineer ACTION=implement ISSUE=42`. Actions: `implement`, `fix` (address review or CI),
`review`, `plan`. Follow your role file, load the `delivery-protocol` or `review-protocol` skill as
your role file says, finish with a short hand-off comment signed `— <role>`, and stop.
If the work order is impossible, comment why and stop; do not pick up other work. Missing input that
another ticket or PR will produce gets `Depends on #N` + `status:blocked`; only owner-only decisions
get `needs-human` (rule 10).
Several agents work at the same time, each in its own copy of the repo: use the dev-server port your
work order gives you, and never touch another agent's branch or PR unless your work order names it.

## Machine and tools
- WSL Ubuntu on an 8 GB laptop. Run at most one dev server and one headless browser at a time and
  stop them before you finish.
- Use `gh` for GitHub and `git` for version control. Do not install global packages.
- Edit files with the Edit/Write tools, or with `sed`, `printf` and `>`/`>>` redirection. Never drive
  file edits through `python3 -`, `python3 -c` or shell functions (`name() { … }`) — the Bash guard
  cannot inspect those and refuses them, which wastes the run. The allowed commands are listed in
  `agentops/claude-run-settings.json`.
- The stack and toolchain are whatever ADR-001 says. Read it before touching code.
