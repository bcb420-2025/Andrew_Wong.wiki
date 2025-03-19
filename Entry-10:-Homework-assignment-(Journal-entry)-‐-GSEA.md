**Objective**  
Completing Assignment GSEA Assignment.

**Estimated Duration**  
- 1 hours

**Actual Duration**  
- **Work Time**: 1.5 hours 

## Procedure

1. I ran this to download the dataset. I could not find the 2025 version so I used the 2024 version from January 01. 
- [Human_GO_AllPathways_no_GO_iea_January_01_2024_symbol.gmt](https://download.baderlab.org/EM_Genesets/January_01_2024/Human/symbol/Human_GO_AllPathways_no_GO_iea_January_01_2024_symbol.gmt)     2024-01-01 17:43   19M

```{python}
andrewwong@Andrews-MacBook-Pro-54 Personal % curl -O https://download.baderlab.org/EM_Genesets/January_01_2024/Human/symbol/Human_GO_AllPathways_with_GO_iea_January_01_2024_symbol.gmt

  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 21.8M  100 21.8M    0     0  11.4M      0  0:00:01  0:00:01 --:--:-- 11.4M
```

2. Read the ranked file
<img width="574" alt="image" src="https://github.com/user-attachments/assets/5334b3a9-ece0-4172-9442-c6623ecfdfda" />

3. Prepared ranked list for gprofiler.

4.
<img width="638" alt="image" src="https://github.com/user-attachments/assets/11590911-6655-4c88-96af-3ff7dd71bfa1" />


5. Found top genes for each query. 
top_mesenchymal
<img width="890" alt="image" src="https://github.com/user-attachments/assets/83a70165-3fe1-451d-b4e0-c02eb1d187d9" />


top_immuno
<img width="871" alt="image" src="https://github.com/user-attachments/assets/668fd42e-4b4b-4cd1-91e2-77121322dd3d" />



