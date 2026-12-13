# BUG-04: Preview does not warn about files that will be skipped

**Severity:** Low | **Status:** Open | **Environment:** Linux, Python 3

## Steps to reproduce
Run from the repo root in bash:
```bash
mkdir -p p/txt && echo 1 > p/a.txt && echo 2 > p/txt/a.txt
python app/organize_files.py p
```

## Expected
Preview marks `a.txt` as a name clash.

## Actual
```
a.txt -> txt/
Preview only. Add --apply to move.
```

## Impact
The preview does not match what --apply will do.

## Suggested fix
Run the same clash check in preview mode.
