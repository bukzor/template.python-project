---
managed-by: Skill(llm-subtask)
status: open
cost-benefit-sweh:
  timebox:
    "@value": 4
    rationale:
      the scripts and workflow already exist and are tested downstream; the cost
      is triage plus the parameterization (project name, lib-vs-app) and
      deciding the dedupe direction in Part 2
    confidence: tentative
  benefit-2w:
    "@value": 1
    rationale:
      pays out only at the next lib scaffold, but Part 1 closes a standing gap —
      policy this repo already declares `must` has no implementation anywhere
    confidence: tentative
---

# Port the release pipeline from `basedpyright-as-pyright`

**Priority:** Medium **Complexity:** Medium (Part 1 mechanical; Part 2 is a
judgement call) **Context:** `basedpyright-as-pyright` built a complete PyPI
release pipeline on 2026-09-10 (its ADR 0002). Doing so produced the first
concrete _implementation_ of several policies this template already declares,
and, separately, a local restatement of policy that already lived here.

This is a sibling of
`2026-06-27-000-harvest-template-improvements-from-basedpyright-as-pyright.md`,
which triages the scaffold diff. This file covers the release/CD work
specifically, which is large enough to drown that task's checklist.

## Part 1 — Policy this template mandates but never implemented

The highest-value items. `technical-policy.kb/` names these mechanisms
normatively; `lib/ci/` here contains only `copier` and `acceptance-test`, so
nothing enforces them.

- [ ] **`require-no-platform-leak`** — `platform-isolated-in-providers.md` says
      a leak "fails the build (a `require-no-platform-leak` check)". That check
      exists downstream and nowhere here. Port the script _and_ the pre-commit
      hook entry that runs it. _Upstream-generic._
- [ ] **`providers/github/get-context`** — the normalized SHA/ref/default-branch
      reader; the only file permitted to touch `$GITHUB_*`. Directly realizes
      `entry-point-agnostic-core.md`'s "context discovery" concern.
      _Upstream-generic._
- [ ] **The `lib/git/` guards** — `require-reachable-from` (with its exit-2
      "unaskable" case for shallow clones and bad revisions),
      `require-clean-tree`, `require-tag-absent`. First real instances of the
      `require-` contract in `get-require-ensure-verbs.md`. _Upstream-generic._
- [ ] **`lib/changelog/get-version`** and **`lib/ci/get-requested-version`** —
      first real `get-` instances, including the mandated failure mode: a `get-`
      that cannot answer errors rather than printing `""`
      (`wrong-is-loud-or-impossible.md`). _Upstream-generic._
- [ ] **`lib/ci/require-releasable`** — the composed gate. _Parameterizable_ at
      most; the composition is generic.
- [ ] **`tests/release_gates_test.py`** — 13 tests against throwaway repos.
      Travels with the scripts; it is what makes them portable rather than
      hoped-for. _Upstream-generic._

Note the gap this leaves open even after porting: `ensure-published` and
`reconcile`, which `build-once-immutable-release.md` names, were **not** built
downstream either. Publishing stays a `pypa/gh-action-pypi-publish` step (a
deliberate punt — re-implementing OIDC by hand would trade an audited path for a
hand-rolled one), and no reconciliation audit exists in either repo.

## Part 2 — Duplicated policy, direction undecided

`basedpyright-as-pyright/docs/dev/principles.kb/` restates this repo's
`technical-policy.kb/` almost one-to-one, written without noticing the upstream
originals:

| downstream `principles.kb/`       | upstream `technical-policy.kb/`  |
| --------------------------------- | -------------------------------- |
| `verb-taxonomy` (conventions.kb)  | `get-require-ensure-verbs`       |
| `thin-entry-thick-core`           | `entry-point-agnostic-core`      |
| `quarantine-the-platform-surface` | `platform-isolated-in-providers` |
| `build-once-promote-unchanged`    | `build-once-immutable-release`   |
| `fail-closed-never-quietly-wrong` | `wrong-is-loud-or-impossible`    |
| `obvious-failure-punting`         | `punt-with-a-tripwire`           |
| `name-by-what-it-represents`      | (inside `platform-isolated-...`) |
| `self-guarding-effects`           | (inside `wrong-is-loud-...`)     |
| `commit-point-and-reconciliation` | (inside `build-once-...`)        |

- [ ] **Decide the direction.** Downstream should cite rather than restate, but
      a _generated_ repo cannot link into the template at runtime — so the
      shared home may need to be `~/.claude/design-rules.kb/` rather than either
      repo. Until decided, the two will drift.
- [ ] **Note the frontmatter asymmetry**: upstream policies carry `force:` and
      `why:` under a schema; the downstream restatements carry none.

## Part 3 — Genuinely new policy, candidates for `technical-policy.kb/`

No upstream counterpart. Each would need a `force:` and a `why:`.

- [ ] **The version is authored in exactly one place** — and the corollary: let
      the human state it, then _check_ it. A restatement the system verifies is
      a gate, not a second source.
- [ ] **The request asserts, the truth decides, disagreement refuses** —
      `git push --force-with-lease` semantics for releases. The ref name
      `triggers/release/vX.Y.Z` states an expectation; `CHANGELOG.md` decides;
      the pipeline refuses on mismatch. This is the session's core idea.
- [ ] **Only the pipeline writes the record** — `build-once-immutable-release`
      already forbids hand-publishing, but says nothing about who writes the
      _tag_. Downstream enforces it with a `v*` tag ruleset plus a deploy-key
      release identity.
- [ ] **Release only what the default branch has seen** — reachability as a
      release precondition, since only there has CI run.
- [ ] **Mechanism/policy split in `lib/`** — `lib/<subject>/` (raw, reusable) vs
      `lib/ci/` (guarded, composed).

## Part 4 — Scaffold gaps (concrete files)

- [ ] **`CHANGELOG.md`** — not scaffolded at all. Seed it with the "topmost
      heading is the version" preamble and an `## Unreleased` section.
      _Upstream-generic_ once Part 3's version policy is adopted.
- [ ] **`py.typed`** — not scaffolded, and its absence silently shipped
      `basedpyright-as-pyright` 0.1.0 as untyped to every downstream type
      checker. _Parameterizable_ (libraries only), and folds into the
      `project_type: app | lib` question
      (`2026-06-24-000-copier-projecttype-app--lib-question.md`).
- [ ] **hatch-vcs versioning** — version from the git tag, no number in
      `pyproject.toml`. _Parameterizable_ (lib only).
- [ ] **`release-pypi.yml`** — _Parameterizable._ One registry per workflow file
      keeps each trusted-publisher grant narrow (`least-privilege-grants.md`:
      the workflow file is the RBAC unit). Depends on the "no CI is scaffolded"
      item in the harvest task — the template's own workflows live outside
      `copier-template/`, so generated repos get none.

## Part 5 — Caveats to ship _with_ the pipeline

Discovered by running it; each is cheap to document and expensive to rediscover.

- [ ] `skip-existing: true` makes the TestPyPI rehearsal **vacuous** for a
      version already staged there — it uploads nothing and passes, so the
      "promote a checked artifact" guarantee quietly lapses. Bump the version or
      delete the staged files before a real release.
- [ ] The tag job can fail **after** a successful upload, leaving a published
      version with no tag. Make it last and independently re-runnable
      (`gh run rerun --job`) so recovery never re-publishes.
- [ ] `Integration` bypass on a ruleset is **organization-only**. On a
      user-owned repo, `GITHUB_TOKEN` cannot bypass a tag ruleset at all (HTTP
      422); the identity must be a `DeployKey` actor.
- [ ] `fetch-depth: 0` is required — hatch-vcs reads tag history, and
      reachability is unanswerable in a truncated history.
- [ ] A `concurrency:` group keyed on the ref; two runs for one version would
      both build and then collide at the registry, after the irreversible half
      had begun for one of them.

## Part 6 — Hygiene noticed in passing

- [ ] **21 `llm-triggers-lint` errors in this repo — two unrelated
      populations.** Do not sweep them as one batch.

      **Six** are `CLAUDE.md` carriers declaring a skill: `Skill(llm-subtask)`
      (`.claude/ideas.kb/`, `.claude/todo.kb/`), `Skill(llm-kb)` (root),
      `Skill(llm-discourse-graph)` (`discourse.kb/`), and `Skill(llm-design-kb)`
      (`docs/dev/design/`, `docs/dev/technical-policy.kb/`). Decide each:
      **delete** where the skill's own `description:` already names that
      occasion — the declaration is a second copy of a trigger that already
      routes — and **migrate** to `triggers:` with a stated juncture only where
      the condition is genuinely repo-specific. Migrating first produces a
      well-formed duplicate, which lints clean and is still wrong.

      **Fifteen** are false positives, and no edit here can fix them: the
      `discourse.kb/` claims and questions whose `depends: [claims.kb/….md]` is
      an epistemic-graph edge, declared by `llm-discourse-graph`'s schemas —
      which this repo `$ref`s — and documented in its `SKILL.md`.
      `llm-triggers-lint` claims that field name unconditionally
      (`DIRECTIVE_FIELDS = ('requires', 'depends', 'triggers')`) and consults no
      schema, so it reads valid graph data as retired trigger fields.
      "Migrating" them would corrupt the graph.

      Both halves are tracked upstream at bukzor-agent-skills scope:
      `.claude/todo.kb/2026-09-10-000-stop-mandating-per-repo-skill-redeclaration.md`.
      Unrelated to the release work; run
      `~/.claude/skills/llm-triggers/bin/llm-triggers-lint .` to see them.

- [ ] **`copier-template/CLAUDE.md.jinja` ships no frontmatter** — so no
      `triggers:` and no `git-caution:`. Generated repos get a `CLAUDE.md` that
      routes no skill. (The downstream `requires: Skill(llm-kb)` was hand-added,
      not inherited — fixed there on 2026-09-10.)

## Success Criteria

- [ ] Part 1 lands: every mechanism `technical-policy.kb/` names either exists
      under `lib/`, or is an explicit punt with a tripwire.
- [ ] Part 2 is decided and recorded, so the two kbs stop drifting.
- [ ] A freshly scaffolded lib can reach PyPI without hand-writing a workflow.
- [ ] `copier update` round-trips into `basedpyright-as-pyright` cleanly.

## Notes

Full rationale, alternatives, and the rejected designs (tag-triggered releases,
a versionless trigger, conventional-commit version derivation, `release/v*` as
the request namespace) are in
`basedpyright-as-pyright/docs/adr/0002-release-requested-by-branch-recorded-by-tag.md`.
Don't re-litigate those here; port the outcome.
