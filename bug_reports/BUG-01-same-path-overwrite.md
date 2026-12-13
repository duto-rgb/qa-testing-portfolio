# BUG-01: Same input and output path overwrites the original CSV

**Severity:** High | **Status:** Open | **Environment:** Linux, Python 3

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
