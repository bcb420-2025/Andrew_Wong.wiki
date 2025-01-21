Goal: Record my notes for the R Basics Quiz

## Misc Notes

R Data Frame to SQL Tasks
| **Task**                   | **R Code**                                   | **SQL Equivalent**                           |
|----------------------------|-----------------------------------------------|-----------------------------------------------|
| Fetch a single column      | `myIDs$ctrl`                                 | `SELECT ctrl FROM myIDs;`                     |
| Filter rows                | `myIDs[myIDs$ctrl > 20, ]`                   | `SELECT * FROM myIDs WHERE ctrl > 20;`        |
| Fetch multiple columns     | `myIDs[c("ctrl", "stim")]`                   | `SELECT ctrl, stim FROM myIDs;`               |
| Filter rows + columns      | `myIDs[myIDs$ctrl > 20, c("ctrl", "stim")]`  | `SELECT ctrl, stim FROM myIDs WHERE ctrl > 20;` |
 

Logical Operators
| Operator | Behavior | Example | Result |
|----------|----------|---------|--------|
| `&&`  | Evaluates **only the first element** of each vector and returns a single logical value. | `c(1, 0, 1) && c(0, 1, 1)` | `FALSE` (since `1 && 0` is `FALSE`) |
| `||`  | Evaluates **only the first element** of each vector and returns a single logical value. | `c(0, 1, 1) || c(0, 0, 1)` | `FALSE` (since `0 || 0` is `FALSE`) |
| `&`   | Performs **element-wise logical AND**, returning a vector of logical values. | `c(1, 0, 1) & c(0, 1, 1)` | `FALSE  FALSE  TRUE` |
| `|`   | Performs **element-wise logical OR**, returning a vector of logical values. | `c(0, 1, 0) | c(1, 0, 1)` | `TRUE  TRUE  TRUE` |


