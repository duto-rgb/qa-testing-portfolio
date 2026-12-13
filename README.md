# QA Testing Portfolio

Demo exploratory testing of two small Python command-line tools (copied into `app/`).

**Result:** 10 test cases, 4 passed, 6 failed, 6 bugs logged. BUG-01 has since been fixed and retested.

- [Test charters](TEST_CHARTERS.md)
- [Test cases](TEST_CASES.md)

## Bugs
| ID | Title | Severity |
|---|---|---|
| [BUG-01](bug_reports/BUG-01-same-path-overwrite.md) | Same input and output path overwrites the original CSV | High |
| [BUG-02](bug_reports/BUG-02-blank-first-line.md) | Blank first line is treated as the header | Medium |
| [BUG-03](bug_reports/BUG-03-file-named-like-folder.md) | A file named like a target folder blocks sorting | Medium |
| [BUG-04](bug_reports/BUG-04-preview-hides-clashes.md) | Preview does not warn about files that will be skipped | Low |
| [BUG-05](bug_reports/BUG-05-duplicate-headers.md) | Headers can become duplicates after tidying | Low |
| [BUG-06](bug_reports/BUG-06-raw-traceback.md) | Missing file or wrong encoding shows a raw traceback | Low |

## Skills shown
Exploratory testing, test case design, bug reporting, severity assessment.
