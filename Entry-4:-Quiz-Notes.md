Goal: Record my notes for the R Basics Quiz

## R Data Frame to SQL Tasks
| **Task**                   | **R Code**                                   | **SQL Equivalent**                           |
|----------------------------|-----------------------------------------------|-----------------------------------------------|
| Fetch a single column      | `myIDs$ctrl`                                 | `SELECT ctrl FROM myIDs;`                     |
| Filter rows                | `myIDs[myIDs$ctrl > 20, ]`                   | `SELECT * FROM myIDs WHERE ctrl > 20;`        |
| Fetch multiple columns     | `myIDs[c("ctrl", "stim")]`                   | `SELECT ctrl, stim FROM myIDs;`               |
| Filter rows + columns      | `myIDs[myIDs$ctrl > 20, c("ctrl", "stim")]`  | `SELECT ctrl, stim FROM myIDs WHERE ctrl > 20;` |
 

## Logical Operators
| Operator | Behavior | Example | Result |
|----------|----------|---------|--------|
| `&&`  | Evaluates **only the first element** of each vector and returns a single logical value. | `c(1, 0, 1) && c(0, 1, 1)` | `FALSE` (since `1 && 0` is `FALSE`) |
| `||`  | Evaluates **only the first element** of each vector and returns a single logical value. | `c(0, 1, 1) || c(0, 0, 1)` | `FALSE` (since `0 || 0` is `FALSE`) |
| `&`   | Performs **element-wise logical AND**, returning a vector of logical values. | `c(1, 0, 1) & c(0, 1, 1)` | `FALSE  FALSE  TRUE` |
| `|`   | Performs **element-wise logical OR**, returning a vector of logical values. | `c(0, 1, 0) | c(1, 0, 1)` | `TRUE  TRUE  TRUE` |

## Working with Data Frames in R

Data frames are for storing tabular data. Below is an overview of how they are created and manipulated.

### Creating a Data Frame

Data frames can be created using `data.frame()`:

```r
myIDs <- data.frame(
  uID   = c("P38903","P31383","P47177", NA, "Q07747","Q08641","P47129","P52910","P00330","P81450"),
  name  = c("2A5D", "2AAA", "2NDP", "3HA0", "AAD4", "AB140", "ACF4", "ACS2", "ADH1", "ATP18"),
  refID = c("NP_014657","NP_009386","NP_012683.1","NP_012559","NP_010038","XP_014882","NP_012616","NP_013254",NA,NA),
  ctrl  = c(19.489,7.776,9.221,21.686,9.585,18.151,3.251,12.786,28.885,11.026),
  stim  = c(6.841,2.164,61.569,27.792,96.769,0.001,18.772,2069.059,1989.718,168.802),
  stringsAsFactors = FALSE
)

<h3>Common Data Frame Operations</h3>
Operation | Code Example | Description
-- | -- | --
View structure | str(myIDs) | Displays structure and data types of a data frame.
View summary statistics | summary(myIDs) | Summarizes numerical and categorical variables.
Select a column | myIDs$ctrl | Extracts the ctrl column.
Select a row | myIDs[1, ] | Extracts the first row.
Select multiple columns | myIDs[, c("name", "stim")] | Selects specific columns.
Filter rows based on a condition | subset(myIDs, stim > 1000) | Filters rows where stim > 1000.
Add a new column | myIDs$ratio <- myIDs$stim / myIDs$ctrl | Creates a new column ratio.
Sort by a column | myIDs[order(myIDs$stim, decreasing = TRUE), ] | Sorts by stim in descending order.
Remove rows with NA values | na.omit(myIDs) | Removes rows with missing values.
Bind new rows | rbind(myIDs, new_row) | Adds a new row to the data frame.
Bind new columns | cbind(myIDs, new_col) | Adds a new column to the data frame.


