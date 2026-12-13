---
managed-by: Skill(llm-subtask)
cost-benefit-sweh:
  timebox:
    "@value": 2
    rationale: "mostly aggregator; todo.kb children carry their own ratings"
    confidence: confident
  benefit-2w:
    "@value": 1
    rationale:
      "unblocks first CI signal for freshly-scaffolded projects; the other
      harvested fixes (unsatisfiable pytest-pyright pin, license mismatch,
      hardcoded pyupgrade target, stale pre-commit-hooks rev, missing PyPI
      metadata) already landed"
    confidence: confident
---

- [x] Add a `ci.yml` workflow (`.github/` is entirely absent today) -- landed
      2026-12-13 with basedpyright `all` and direnv-loaded CI
- [ ] `copier update` this repo's root from its own template, replacing the
      2026-12-13 hand-port of the basedpyright/direnv change. The root has
      drifted besides: `pre-commit-hooks` v4.4.0 vs the template's v6.0.0, and
      its `.envrc` lacks `node_modules/.bin`.
- [ ] Roll basedpyright `all` + direnv CI out to the template's consumers
      (`basedpyright-as-pyright`, `bukzor.color`, `prototype.hearts-2025`,
      `pyright-select`, `typed-json`) by `copier update`. `bukzor-tools` is done
      by hand, and is the reference for fixing what `all` flags.
- [ ] `.github/workflows/test-template.yml` fails on a missing
      `input-for-test.yml`. Delete the workflow? `lib/ci/acceptance-test` covers
      generation and every hook; only `lib/ci/copier --help` is unique to it.
      Proposed 2026-12-13, not ruled.
- [ ] `copier-template/main.py` is not `.jinja`, so a generated project prints a
      literal `Hello from {{project_name}}!`.
- [ ] [todo.kb/2026-06-24-000-copier-projecttype-app--lib-question.md](todo.kb/2026-06-24-000-copier-projecttype-app--lib-question.md)
      — add `project_type: app | lib` copier question (library compatibility)
- [ ] [todo.kb/2026-06-27-000-harvest-template-improvements-from-basedpyright-as-pyright.md](todo.kb/2026-06-27-000-harvest-template-improvements-from-basedpyright-as-pyright.md)
      — triage `basedpyright-as-pyright` scaffold→final diff into template
      improvements
- [ ] [todo.kb/2026-06-28-000-adopt-buck2-as-the-polyglot-spine-rename--pythonnode-proof.md](todo.kb/2026-06-28-000-adopt-buck2-as-the-polyglot-spine-rename--pythonnode-proof.md)
      — rename + Python+Node buck proof + cell-alias spike + third-party derisk

## Later

We haven't (yet) decided where to place these in the task queue. Please read and
consider slotting them.

- (none)
