# CI/CD Pipeline with GitHub Actions

## What is this project?
A Python calculator app with an automated CI pipeline using GitHub Actions.
Every time code is pushed to main, tests run automatically.

## How it works
1. Developer pushes code to GitHub
2. GitHub Actions triggers automatically
3. Spins up Ubuntu runner
4. Installs Python and pytest
5. Runs all tests
6. Pass = green tick, Fail = red cross

## Tech Stack
- Python 3.12
- pytest for testing
- GitHub Actions for CI pipeline

## Project Structure
- `app.py` - Calculator functions (add, subtract)
- `test_app.py` - Automated tests
- `.github/workflows/ci.yml` - CI pipeline definition

## How to run locally
```bash
pip install pytest
pytest test_app.py -v
```

## CI Pipeline result
Every push triggers automatic testing — no manual work needed.
