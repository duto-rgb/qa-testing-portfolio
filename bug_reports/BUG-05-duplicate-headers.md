# BUG-05: Headers can become duplicates after tidying

**Severity:** Low | **Status:** Open | **Environment:** Linux, Python 3

## Steps to reproduce
Run from the repo root in bash:
```bash
printf 'Name,name \nA,B\n' > d.csv
python app/clean_csv.py d.csv out.csv
cat out.csv
```

## Expected
Unique headers, or a warning.

## Actual
```
Rows in: 1, rows out: 1
name,name
A,B
```

## Impact
Tools that read columns by name may silently lose one.

## Suggested fix
Add suffixes such as `name_2`.
