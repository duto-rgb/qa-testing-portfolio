# BUG-06: Missing file or wrong encoding shows a raw traceback

**Severity:** Low | **Status:** Open | **Environment:** Linux, Python 3

## Steps to reproduce
Run from the repo root in bash:
```bash
python app/clean_csv.py nope.csv out.csv
printf 'name\nJos\xe9\n' > l.csv
python app/clean_csv.py l.csv out.csv
```

## Expected
A short, readable error message.

## Actual
```
FileNotFoundError: [Errno 2] No such file or directory: 'nope.csv'
UnicodeDecodeError: 'utf-8' codec can't decode byte 0xe9 in position 8: invalid continuation byte
```

## Impact
Non-technical users can't tell what to fix. (Last line of each traceback shown.)

## Suggested fix
Catch both errors and print guidance.
