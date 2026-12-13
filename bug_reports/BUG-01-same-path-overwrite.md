# BUG-01: Same input and output path overwrites the original CSV

**Severity:** High | **Status:** Fixed | **Environment:** Linux, Python 3

## Steps to reproduce
Run from the repo root in bash:
```bash
printf 'a\n1\n1\n' > s.csv
python app/clean_csv.py s.csv s.csv
cat s.csv
```

## Expected
A warning or refusal, so the original is kept.

## Actual
```
Rows in: 2, rows out: 1
a
1
```

## Impact
The original data is replaced with no backup.

## Suggested fix
Refuse when input and output resolve to the same file.

## Fix and verification
**Fix:** [commit 3d24ee3](https://github.com/duto-rgb/python-workflow-automation/commit/3d24ee3cd365b786d1f59c5c7f031afc810a3600) in python-workflow-automation refuses to run when input and output are the same file, and adds a regression test.

**Verified:**
- The new test failed before the fix and passed after it (5 of 5 tests pass, locally and in GitHub Actions).
- Rerunning the steps above against the fixed script leaves `s.csv` unchanged:
```
clean_csv.py: error: output must be a different file from input
```

`app/` here keeps the original version under test, so the steps above still reproduce the bug.
