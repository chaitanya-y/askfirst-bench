# AskFirst-Ops as Harbor tasks

`ops/harbor/` packages the Ops suite (simulator, 20 cases, grader) as Harbor tasks, set up the same way
as the subtraction suite in `harbor/`.

## Datasets

| Dataset | Probe budget | Tasks |
|---|---|---|
| `ops-noprobe` | 0 | 20 (12 Level 1, 4 Level 2, 4 Level 3) |
| `ops-probe10` | 10 (optional) | same 20 |

```
ops/harbor/datasets/ops-probe10/a002-p10/
├── instruction.md            # public task only: past answers + 80 test questions
├── task.toml                 # limits and network allowlist; metadata has level, target op, oracle reference
├── environment/
│   ├── Dockerfile            # agent image + `probe` / `snapshot`
│   ├── docker-compose.yaml   # main + oracle sidecar
│   └── oracle/               # hidden rules + student.py; the only place they exist during the run
└── tests/                    # public.json, private.json, grader; copied in after the agent finishes
```

- **Probe:** `probe OP A B` (e.g. `probe mul 234 16`). Same checks as `server.py`: budget, operand range,
  `a >= b` for sub, exact division, no held-out questions.
- **Snapshots:** `snapshot` sends `/workspace/submission.json` to the oracle with the current probe count,
  so the verifier can compute the probe curve and observed K100/K95. It never returns a score.
- **Reward:** `grade.score()` on the final submission: exact-match accuracy on the questions the student
  gets wrong. `reward.json` also has overall, macro and per-operation error accuracy, Level-3 transfer
  accuracy (left out once the target operation has been probed), Brier, ECE, probes and K100/K95.
- **Oracle reference** (`oracle_reference_no_probes` in each `task.toml`): a uniform majority-vote baseline
  from the given observations alone. It is not an upper bound.

## Run it

```bash
uv tool install "harbor[modal]"
python3 ops/harbor/build_tasks.py
export ANTHROPIC_API_KEY=...        # OPENAI_API_KEY for Codex
harbor run -p ops/harbor/datasets/ops-probe10 -a claude-code -m anthropic/claude-opus-5-5 -e modal -n 5
```

Self-checks: `cd ops && python3 -m unittest discover -s tests && python3 tools/validate_cases.py`.
