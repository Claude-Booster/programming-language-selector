# Language Decision Record

Keep the record under 15 lines:

```text
Language Decision Record
- Task: <one line>
- Decision: <language> <version if determinable> (confidence: high|medium|low)
- Decided by: fast-path | hard-constraint | repo-evidence | scoring | user-choice
- Evidence: <2–4 bullets: manifests, file counts, platform, standards>
- Rejected: <language> — <one-line reason> (maximum 3)
- Assumptions: <only for medium or low confidence>
- Follow-ons: test framework, package manager, linter implied by the choice
```

Scored example:

```text
Language Decision Record
- Task: folder watcher that uploads invoice files
- Decision: Python 3.12 (confidence: high)
- Decided by: repo-evidence, scoring
- Evidence: manifest targets 3.12; 214 Python files; CI uses Python setup
- Rejected: Go — introduces a second toolchain
- Rejected: C# — no .NET tooling present
- Follow-ons: pytest, ruff, existing package manifest
```

Hard-constraint example:

```text
Language Decision Record
- Task: credit-limit validation in nightly order batch
- Decision: RPGLE free-format with embedded SQL (confidence: high)
- Decided by: hard-constraint
- Evidence: IBM i SQLRPGLE and CL source
- Rejected: Python — would require PASE and a new deployment path
- Follow-ons: existing batch compiler and test library
```

Tie-break example:

```text
Language Decision Record
- Task: add a local utility
- Decision: Go (confidence: medium)
- Decided by: scoring
- Evidence: both candidates score below 15 points apart
- Rejected: Rust — same fit, but the repo already uses Go
- Assumptions: team can maintain one Go toolchain
- Follow-ons: gofmt, go test, existing CI
```
