Goal: Record my notes for the R Basics Quiz

## Misc Notes
R Data Frame to SQL Tasks
| **Task**                   | **R Code**                                   | **SQL Equivalent**                           |
|----------------------------|-----------------------------------------------|-----------------------------------------------|
| Fetch a single column      | `myIDs$ctrl`                                 | `SELECT ctrl FROM myIDs;`                     |
| Filter rows                | `myIDs[myIDs$ctrl > 20, ]`                   | `SELECT * FROM myIDs WHERE ctrl > 20;`        |
| Fetch multiple columns     | `myIDs[c("ctrl", "stim")]`                   | `SELECT ctrl, stim FROM myIDs;`               |
| Filter rows + columns      | `myIDs[myIDs$ctrl > 20, c("ctrl", "stim")]`  | `SELECT ctrl, stim FROM myIDs WHERE ctrl > 20;` |
 

