# ⚽ Hypothesis Testing with Men's and Women's Soccer Matches

![A soccer pitch for an international match.](soccer-pitch.jpg)

Do women’s international soccer matches have more goals than men’s?  
In this project, I applied **hypothesis testing** to FIFA World Cup results since 2002 to determine if the mean number of goals differs between men’s and women’s tournaments.

---

## 📌 Guiding Question  
- Are more goals scored in women’s international soccer matches than in men’s?  

### Hypotheses
- **Null hypothesis ($H_0$):** The mean number of goals scored in women’s matches = men’s.  
- **Alternative hypothesis ($H_A$):** The mean number of goals scored in women’s matches > men’s.  
- **Significance Level:** 10%  

---

## 📂 The Data

Two CSV files containing international soccer match results:  

- **`women_results.csv`** → all official women’s matches.  
- **`men_results.csv`** → all official men’s matches.  

Each dataset includes:  
- `date` → match date  
- `tournament` → competition name  
- `home_score`, `away_score` → goals scored by each team  

---

## 🛠️ Project Steps

### 1. Exploratory Data Analysis (EDA)  
- Loaded `women_results.csv` and `men_results.csv`.  
- Inspected columns, data types, and distributions of match scores.  

### 2. Filtering the Data  
- Restricted matches to **official FIFA World Cup tournaments**.  
- Considered only matches after **2002-01-01**.  

### 3. Choosing the Correct Test  
- Checked for normality and independence of samples.  
- Selected an **independent samples t-test** (or non-parametric test if assumptions failed).  

### 4. Performing the Hypothesis Test  
- Conducted statistical testing using **SciPy / Pingouin**.  
- Extracted p-value and stored results in a dictionary:  

### 5. Interpreting the Results 
- Compared p-value against the 0.10 significance level. 
- Extracted p-value and stored results in a dictionary:

---

## ✅ Key Deliverables  
- Filtered and prepared FIFA match datasets.
- Applied EDA and preprocessing to ensure correct input for testing.
- Performed hypothesis testing to evaluate scoring differences.
- Reported p-value and statistical decision in dictionary format.
- Provided clear conclusion at a 10% significance threshold.

---

## 🧰 Skills Used  
- Python (`pandas`, `scipy`, `seaborn`)  
- Hypothesis testing & p-value interpretation  
- Exploratory Data Analysis (EDA)  
- Statistical inference & decision-making  
- Data filtering & preprocessing  
