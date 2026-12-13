# QA Testing Portfolio

![10 test cases](https://img.shields.io/badge/10_test_cases-1f6feb) ![6 bugs logged](https://img.shields.io/badge/6_bugs_logged-d73a49) ![1 fixed and retested](https://img.shields.io/badge/1_fixed_and_retested-2ea44f)

Exploratory testing of two small Python tools, with every bug written up so it can be reproduced. This is a demo project; the version under test is in `app/`.

## First test run
```mermaid
pie showData
    title 10 test cases
    "Passed" : 4
    "Failed" : 6
```

## Start here
[**BUG-01: the CSV cleaner could overwrite your original file**](bug_reports/BUG-01-same-path-overwrite.md). It shows the whole loop: reproduce, report, fix, retest.

## All bugs
| ID | Title | Severity | Status |
|---|---|---|---|
| [BUG-01](bug_reports/BUG-01-same-path-overwrite.md) | Same input and output path overwrites the original CSV | High | ✅ Fixed |
| [BUG-02](bug_reports/BUG-02-blank-first-line.md) | Blank first line is treated as the header | Medium | Open |
| [BUG-03](bug_reports/BUG-03-file-named-like-folder.md) | A file named like a target folder blocks sorting | Medium | Open |
| [BUG-04](bug_reports/BUG-04-preview-hides-clashes.md) | Preview does not warn about files that will be skipped | Low | Open |
| [BUG-05](bug_reports/BUG-05-duplicate-headers.md) | Headers can become duplicates after tidying | Low | Open |
| [BUG-06](bug_reports/BUG-06-raw-traceback.md) | Missing file or wrong encoding shows a raw traceback | Low | Open |

## How the testing was planned
- [Test charters](TEST_CHARTERS.md): what was explored and why
- [Test cases](TEST_CASES.md): expected behaviour and results
