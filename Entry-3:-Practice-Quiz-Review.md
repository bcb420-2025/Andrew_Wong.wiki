Goal: Answer all the questions in the practice quiz.

Estimated time: 1 hour
Actual time: 1 hour

### Question 2
**Prompt:** Write an R expression that returns all gene names from `myIDs` for which both UniProt ID and RefSeq ID are available.

```r
myIDs$name[!is.na(myIDs$uID) & !is.na(myIDs$refID)]
```

---

### Question 3
**Prompt:** Write an R expression that adds a column of expression changes as fold changes (i.e., log-ratio) values to the `myIDs` data frame.

```r
myIDs$logFC <- log2(myIDs$stim / myIDs$ctrl)
```

---

### Question 4
**Prompt:** Write an R expression that returns all gene names from `myIDs` that begin with a number.

```r
myIDs$name[grepl("^[0-9]", myIDs$name)]
```

---

### Question 5
**Prompt:** Write an R expression that returns all gene names which have expression greater than 20 in at least one condition.

```r
myIDs$name[myIDs$ctrl > 20 | myIDs$stim > 20]
```

---

### Question 6
**Prompt:** You type `install.packages("stringr")` into the RStudio console, since you want to use the `str_pad()` function. But when you then type `str_pad("DIVMTQSPSS", 15)`, you get the error: `Error in str_pad("DIVMTQSPSS", 15): could not find function "str_pad"`. What happened, how do you fix this?

**Answer:** The package was not loaded into RStudio. Before running `str_pad("DIVMTQSPSS", 15)`, you must run:

```r
library("stringr")
```

---

### Question 7
**Prompt:** Given:

```r
seq <- "mssyfvnsfcgrypngpdyqlhnygdhssvseqfrdsasmhsgrygygyngmdlsvgrsg"
```
What is one way this string representation of a sequence can be split into a vector of single characters?

```r
unlist(strsplit(seq, split = ""))
```

or:

```r
strsplit(seq, "")[[1]]
```

---

### Question 8
**Prompt:** Write a command to return all names of proteins shorter than 2,000 residues.

```r
tf$name[tf$seqLen < 2000]
```

---

### Question 9
**Prompt:** Write a command to return the number of proteins longer than "Hoxa5".

```r
length(tf$name[tf$seqLen > tf$seqLen[tf$name == "Hoxa5"]])
```

---

### Question 10
**Prompt:** Write a command that retrieves all distinct species in `tf`.

```r
unique(tf$species)
```

---

### Question 11
**Prompt:** Given:

```r
x <- 6:1
```
For each of the below, check whether the R commands give the result `3.5`:

- `mean(x)`
- `mean(x[])`
- `mean(x[c(-1,-6)])`
- `mean(x[c(2, 2, 5, 5)])`
- `sum(x) / length(x)`
- `mean(x[1:6])`
- `mean(6:1)`
- `mean(x[c(TRUE, FALSE, FALSE, FALSE, FALSE, TRUE)])`
- `mean(x[x==3]) + 1/2`
- `mean(x[x>2]) - 1`

**Answer:** All of these commands return `3.5`.

---

### Question 12
**Prompt:** What does this piece of code set `mySeq` to?

```r
mySeq <- "ABC_12"
mySeq <- gsub("[^a-zA-Z]", "", mySeq)
```

**Answer:** `"ABC"` (all non-alphabetic characters are removed).

---

### Question 14
**Prompt:** Given:

```r
x <- matrix(c(0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89), byrow = FALSE, ncol = 3, nrow = 4)
```
What is the output of `x[, 2]`?

**Answer:**

```r
[1]  3  5  8 13
```

---

### Question 15
**Prompt:** What is the output of `x[ncol(x), nrow(x)]`?

**Answer:**

```r
Error in x[ncol(x), nrow(x)] : subscript out of bounds
```

---

### Question 16
**Prompt:** What is the output of `x[1, 2]`?

**Answer:**

```r
3
```

---

### Question 17
**Prompt:** What is the output of `x[as.integer(TRUE), TRUE]`?

**Answer:**

```r
[1]  0  3 21
```

---

### Question 18
**Prompt:** What is the output of `x[nrow(x), ncol(x)]`?

**Answer:**

```r
89
```

---

### Question 19
**Prompt:** By excluding the parameter `byrow`, would the answers to the previous questions be different? If yes, how? If not, why? How is it better to write the function, with or without the `byrow` parameter, and why?

**Answer:** The answers would not change, because the default parameter is `byrow = FALSE`. However, specifying `byrow` is better practice for clarity and to avoid unintentional changes in the matrix's structure.

---

### Question 20
**Prompt:** Name the different types of identifiers that can be associated with a protein.

**Answer:**
- UniProt
- NCBI RefSeq (protein-specific IDs like `NP_...`)
- Ensembl Protein IDs (e.g., `ENSP...`)

*Note: HGNC and Hugo Gene ID are gene identifiers, not protein identifiers.*

---

### Question 21
**Prompt:** Why does `strsplit()` need `unlist()`? Couldn’t it just return a vector?

**Answer:**
`strsplit()` returns a **list** because it is designed to handle multiple strings at once, where each string is split into its own vector. To flatten the list into a single vector (for a single input string), `unlist()` is necessary. For example:

```r
unlist(strsplit(mySeq, ""))

