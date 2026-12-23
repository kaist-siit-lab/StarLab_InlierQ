# Contributing

## Setup

```bash
bash Detector2D/setup.sh
conda activate inlierq
bash scripts/build_native.sh
```

## Pull requests

- Branch from `main` and open the pull request against `main`.
- Keep one change per pull request.

## Lint and tests

```bash
ruff check .
python -m unittest discover -s tests
```
