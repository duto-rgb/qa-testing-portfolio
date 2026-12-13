# Test cases

TC-01 to TC-04 match the automated tests in the python-workflow-automation project. The rest were run by hand.

| ID | Scenario | Expected | Result |
|---|---|---|---|
| TC-01 | Trim spaces and drop duplicate rows | Clean output | Pass |
| TC-02 | Empty input | Empty result | Pass |
| TC-03 | Run organiser without --apply | Nothing moves | Pass |
| TC-04 | Destination file already exists | Not overwritten | Pass |
| TC-05 | Same input and output path | Original kept | Fail (BUG-01), passed retest after fix |
| TC-06 | Blank first line | Header detected | Fail (BUG-02) |
| TC-07 | File named `txt` beside `a.txt` | Both sorted | Fail (BUG-03) |
| TC-08 | Preview with a name clash | Clash shown | Fail (BUG-04) |
| TC-09 | Headers differ only by case or space | Unique headers | Fail (BUG-05) |
| TC-10 | Missing input file | Readable error | Fail (BUG-06) |
