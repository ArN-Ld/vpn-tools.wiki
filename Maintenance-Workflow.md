# Maintenance Workflow

## Standard Flow

1. Sync repository and create a focused branch.
2. Implement changes with docs updates.
3. Run validation checks.
4. Merge only after checks pass.

## Validation Commands

```bash
python -m py_compile src/vpn_tools/*.py src/vpn_tools/ui/*.py mullvad_speed_test.py mullvad_coordinates.py
pytest -q
```

## Upstream Review

A fork-safe quarterly upstream review is documented in:

- `docs/MAINTENANCE.md`
- `scripts/upstream_review.sh`

Run:

```bash
bash scripts/upstream_review.sh upstream main
```

## Dependency Updates

Dependabot is configured for:
- Python dependencies
- GitHub Actions dependencies
