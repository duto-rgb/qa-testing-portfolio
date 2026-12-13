# BUG-03: A file named like a target folder blocks sorting

**Severity:** Medium | **Status:** Open | **Environment:** Linux, Python 3

## Steps to reproduce
Run from the repo root in bash:
```bash
mkdir c && touch c/txt c/a.txt
python app/organize_files.py c --apply
```

## Expected
Both files sorted.

## Actual
```
a.txt -> txt/
txt -> no_extension/
SKIP (name clash): a.txt
Moved 1 file(s).
```

## Impact
`a.txt` is left behind until the tool is run a second time.

## Suggested fix
Move extensionless files first.
