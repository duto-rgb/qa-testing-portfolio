# Exploratory test charters

| # | Explore | With | To discover | Findings |
|---|---|---|---|---|
| 1 | CSV cleaning | Malformed and unusual input | Silent data problems | BUG-02, BUG-05, uneven rows pass through unflagged |
| 2 | File safety | Reused paths and name clashes | Ways to lose or strand files | BUG-01, BUG-03, BUG-04 |
| 3 | Error handling | Missing files and non-UTF-8 text | Whether errors help the user | BUG-06 |
