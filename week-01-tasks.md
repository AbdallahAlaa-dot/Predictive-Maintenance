# Week 1 Tasks: Phase 1 (Data Understanding & EDA, Part 1)

**Project:** Predictive Maintenance & Failure Early-Warning System
**Dataset:** AI4I 2020 Predictive Maintenance (UCI), synthetic
**Time budget:** 10 to 15 hours

> Rule: do not move to Week 2 until every deliverable below is done and the defense questions are answered.

---

## Goals of the Week

- Set up a clean, reproducible project foundation.
- Load the raw data and verify its basic properties yourself (never assume).
- Understand the target variable and spot early signs of leakage.

---

## Task 1: Project Setup (about 1.5 h)

- [ ] Create the GitHub repository `Predictive-Maintenance`
- [ ] Clone it locally and create the folder structure:
  ```
  Predictive-Maintenance/
  ├── data/raw/
  ├── data/processed/
  ├── notebooks/
  ├── src/{data,features,models,evaluation,api}/
  ├── reports/
  ├── tests/
  ├── configs/
  ├── models/
  ├── app/
  ├── requirements.txt
  └── README.md
  ```
- [ ] Create a virtual environment (`venv` or `conda`)
- [ ] Install: `pandas numpy matplotlib seaborn scikit-learn jupyter`
- [ ] Freeze versions into `requirements.txt`
- [ ] Add a `.gitignore` (venv, `.ipynb_checkpoints`, `__pycache__`)
- [ ] First commit: "Initial project structure"

**Deliverable:** repo on GitHub with the structure above.

---

## Task 2: Obtain the Dataset (about 1 h)

- [ ] Download AI4I 2020 from the UCI repository
- [ ] Save it in `data/raw/` and **never modify it**
- [ ] Record the source URL, download date, and license in `data/raw/README.md`
- [ ] Read the official dataset description and note what each column means

**Deliverable:** raw CSV in `data/raw/` plus a short data source note.

---

## Task 3: Load and Inspect (about 3 h)

Create `notebooks/01_data_inspection.ipynb` and answer each item **with output from your own run**:

- [ ] Shape (rows, columns)
- [ ] Column names and a one-line meaning for each
- [ ] Data types (`df.info()`), and whether any type looks wrong
- [ ] Missing values per column
- [ ] Duplicate rows, and duplicate `Product ID` / `UDI` values
- [ ] Statistical summary (`describe()`) for numeric columns
- [ ] Unique values and counts for categorical columns (e.g. `Type`)
- [ ] Any physically implausible values (negative, zero, extreme)

**Deliverable:** notebook that runs top to bottom without errors.

---

## Task 4: Understand the Target (about 2.5 h)

- [ ] Identify the target column (`Machine failure`)
- [ ] Count and percentage of each class
- [ ] Plot the class distribution
- [ ] Calculate the imbalance ratio
- [ ] Write 3 sentences: why is Accuracy a misleading metric here?
- [ ] List all other columns that look like they describe the failure itself (candidates for leakage)
- [ ] Check how the failure columns relate to the target (e.g. crosstab) and **write down what you find**

**Deliverable:** a "Target Analysis" section in the notebook with your written conclusions.

---

## Task 5: First Data Quality Notes (about 1.5 h)

- [ ] Classify each column: identifier / numeric feature / categorical feature / target / possible leakage
- [ ] Write the list of columns you plan to **exclude** from features, with a reason for each
- [ ] Write down open questions for Week 2

**Deliverable:** `reports/week-01-notes.md` with the column classification table and open questions.

---

## Task 6: Documentation and Commit (about 1 h)

- [ ] Start the README with: project title, goal, dataset, and a **Limitations** section (synthetic data, rows are independent snapshots, not a time series)
- [ ] Commit notebook, notes, and README
- [ ] Push to GitHub

---

## Final Deliverables Checklist

- [ ] GitHub repo with the full folder structure
- [ ] Raw data untouched in `data/raw/` with source note
- [ ] `01_data_inspection.ipynb` runs cleanly
- [ ] Target distribution and imbalance documented
- [ ] Leakage candidates identified with evidence
- [ ] `reports/week-01-notes.md`
- [ ] README with a Limitations section

---

## Defense Questions (answer in writing before Week 2)

1. Why must `data/raw/` stay unchanged, and where do cleaned files go?
2. If 97% of rows are "No Failure", what accuracy does a model that always predicts 0 get? Why is that useless?
3. What is target leakage? Which columns in this dataset are suspects, and what is your evidence?
4. Why is `UDI` / `Product ID` not a useful feature?
5. Each row is an independent snapshot. What does this mean for calling the system "early-warning"?
6. What are two things this synthetic dataset can never tell you about real factory data?

---

## Self-Review Before Submitting

- Every number in my notes came from my own output, not from memory or a blog post.
- I separated **verified results**, **assumptions**, and **recommendations**.
- No data was changed or dropped yet. Cleaning decisions start in Phase 2.

---

## What to Send Me for Review

1. Output of shape, `info()`, missing values, and duplicates.
2. Target class counts and your imbalance ratio.
3. Your leakage candidates and the evidence for them.
4. Your answers to the defense questions.
