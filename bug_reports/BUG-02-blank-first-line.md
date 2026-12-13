# BUG-02: Blank first line is treated as the header

**Severity:** Medium | **Status:** Open | **Environment:** Linux, Python 3

## Steps to reproduce
Run from the repo root in bash:
```bash
printf '\nName,City\nA,B\n' > b.csv
python app/clean_csv.py b.csv out.csv
cat out.csv
```

## Expected
Blank lines skipped, header becomes `name,city`.

## Actual
```
Rows in: 2, rows out: 2

Name,City
A,B
```

## Impact
Headers are not tidied and the row count is wrong.

## Suggested fix
Drop empty rows before picking the header.
