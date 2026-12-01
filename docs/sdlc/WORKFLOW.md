# SDLC workflow

How this team builds and runs the company website. Agents follow this; the owner approves gates.

## Team (RACI: R = does it, A = accountable, C = consulted/reviews, I = informed)

Eight roles since agentops v9.20 (agent-kit 1.0.0): the product owner and engineering manager became
the **product lead**, SDE3 and SDE2 the **engineer**, the UX designer joined the **principal design
engineer**, and the DevOps lead and engineer became **devops**. The content writer is optional.

| Area | Product lead | Tech lead | Design eng. | Engineer | QA | DevOps | Security | Code rev. | Owner (human) |
|------|--------------|-----------|-------------|----------|----|--------|----------|-----------|---------------|
| PRD, scope, metrics | R/A | C | C | | | | | | approves (Gate 1) |
| Backlog, tickets, gates, retros | R/A | C | C | | | C | | | I |
| Stack, architecture, NFRs | C | R/A | C | C | C | C | C | | approves (Gate 2) |
| Design direction, design system, wireframes | C | C | R/A | C | | | | | approves (Gate 2) |
| Copy deck, SEO copy (content writer when used) | C/A | | R | | | | | | approves (Gate 2) |
| Hosting, CI/CD, release process | I | C | | | C | R/A | C | | approves (Gate 2) |
| Threat model, headers, privacy | I | C | | | | C | R/A | | approves (Gate 2) |
| Test strategy and the checks CI runs | I | C | | C | R/A | C | | | I |
| Feature code | C | C (`arch-impact`) | C (`ui-review`) | R/A | | | C (sensitive code) | C | I |
| Pipelines, IaC, Dependabot | | C | | | | R/A | C (sensitive code) | C (deps) | adds secrets |
| Release to production | C | C | | | C | R/A | C (audit) | | approves (Gate 3 + deploy) |

## Phases

### 1. Initiation — "what and why"
- **Entry:** `docs/product/BRIEF.md` exists.
- **Tickets (product lead creates and does):** competitor scan, PRD, personas + success metrics.
- **Outputs:** `docs/product/PRD.md`, `personas.md`, `success-metrics.md`, `competitor-scan.md`.
- **Exit — Gate 1:** the product lead opens a `gate:1` PR that sets `phase: design` in `STATUS.md` and lists the
  open questions. The owner reads the PRD, answers questions in the PR, and merges it.

### 2. Design — "how, on paper"
- **Tickets:** ADR-001 stack + architecture + NFRs + standards (tech lead); sitemap + user flows,
  wireframes, design direction from two light mockups, design tokens + components (design engineer);
  voice & tone + copy deck per page + microcopy (content); ADR-002 hosting + CI/CD design +
  release process (devops); threat model + headers + privacy (security); test strategy (QA).
- **Order:** sitemap → (copy deck ∥ wireframes) → visual direction → tokens/components →
  prototype. ADR-001 and ADR-002 in parallel with design; threat model after ADR-002.
- **Exit — Gate 2:** `gate:2` PR sets `phase: build`. The owner opens the prototype, reads the two
  ADRs and the copy, and merges to approve (or comments to request changes).

### 3. Build — sprints
- **Sprint 0 (walking skeleton):** scaffold + tooling (engineer) → CI on PRs (devops) → preview
  deploys + staging from `main` (DevOps) → tokens, base layout, header/footer, site config with
  placeholders (engineer) → e2e/a11y/Lighthouse harness, run by CI on every PR (QA).
- **Feature sprints:** one ticket per page or feature, priority from the PRD; QA tickets alongside.
- **Every PR:** CI green → one or two reviewers routed by `agentops/review-matrix.json` → all verdicts approve
  on the same commit → dispatcher sets `agent-review/summary` and squash-merges.
- **Exit:** the product lead opens `gate:3` (release candidate) when the MVP pages in the PRD are merged and
  staging passes the release checklist.

### 4. Release — go-live
- Devops fills `docs/templates/RELEASE-CHECKLIST.md` into `docs/releases/vX.Y.Z.md`; QA runs the
  release test pass and security the pre-release audit; devops and QA review it (`gate:3` reviewers).
- The owner merges the `gate:3` PR, then approves the production deployment in GitHub
  (Actions → the waiting run → Review deployments). Nothing reaches production without both.

### 5. Operate
- Dependency update PRs (Dependabot/Renovate) go through the same review flow.
- The product lead creates retro tickets after a gate and every ~10 merged PRs.
- Improvements come back as tickets; marketing agents join later (separate team, same rules).

## Pull request lifecycle (what the dispatcher does, deterministically, no AI cost)
```
PR opened ─► CI running? wait ─► CI failed? ─► author: ACTION=fix
                │
                ▼
      next missing reviewer (order: code → security → design → devops → tech lead → product lead)
                │
       ┌────────┴─────────┐
   approve             changes ─► author: ACTION=fix ─► (new commit ⇒ only reviewers whose files changed)
       │                           after 3 rounds ⇒ needs-human
       ▼
 all approve on same commit ─► set agent-review/summary=success
       │
   gate:N PR? ─► label needs-human, owner merges     otherwise ─► squash-merge, delete branch
```

## Escalation
`needs-human` on any issue or PR stops agents touching it. The owner answers in a comment and
removes the label. Things that always need the owner: accounts, secrets, money, domain/email,
legal text, real company facts, gate approvals, production deploys, governance changes.

## Environments
| Env | Source | Deploys | Approval |
|-----|--------|---------|----------|
| preview | each PR | automatic (if the host supports it) | none |
| staging | `main` | automatic on merge | none |
| production | version tag `vX.Y.Z` | GitHub `production` environment | owner, every time |
