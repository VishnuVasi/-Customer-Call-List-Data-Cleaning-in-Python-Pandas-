# 🧹 Customer Call List — Data Cleaning in Python (Pandas)

A real-world data cleaning project using Python and Pandas, transforming a messy customer dataset into a clean, call-centre-ready contact list. Every step is documented with the reasoning behind each decision.

---

## 📌 Project Overview

**Business Problem:** A call centre needs a clean, reliable customer contact list — free of duplicates, inconsistent formatting, missing phone numbers, and opted-out customers.

**Input:** Raw Excel file with 21 rows of messy customer data (`Customer Call List.xlsx`)  
**Output:** Clean, filtered dataset exported as both `.xlsx` and `.csv`, ready for call centre operations

---

## 📓 Notebook Preview

> View the full notebook: [`data_cleaning_customer_call_list.ipynb`](data_cleaning_customer_call_list.ipynb)

---

## 🔧 Cleaning Steps — What Was Done & Why

### 1. Remove Duplicates
```python
df = df.drop_duplicates()
```
Customer 1020 (Anakin Skywalker) appeared twice with identical data. Dropped to avoid calling the same person twice.

---

### 2. Drop Irrelevant Column
```python
df = df.drop(columns='Not_Useful_Column')
```
The `Not_Useful_Column` contained boolean flags with no business relevance to the call centre use case. Removed to reduce noise.

---

### 3. Clean the Last Name Column
```python
df["Last_Name"] = df["Last_Name"].str.lstrip("...")
df["Last_Name"] = df["Last_Name"].str.lstrip("/")
df["Last_Name"] = df["Last_Name"].str.rstrip("_")
```
Raw data had garbage characters attached to last names:
- `...Potter` → `Potter`
- `/White` → `White`
- `Flenderson_` → `Flenderson`

Used targeted `lstrip` and `rstrip` to surgically remove only the offending characters without affecting the name itself.

---

### 4. Standardise Phone Numbers
```python
df["Phone_Number"] = df["Phone_Number"].str.replace('-', '')
df["Phone_Number"] = df["Phone_Number"].str.replace('|', '')
df["Phone_Number"] = df["Phone_Number"].str.replace('nan', '')
df["Phone_Number"] = df["Phone_Number"].str.replace('/', '')
```
Phone numbers came in four different formats: `123-545-5421`, `876|678|3469`, `123/643/9775`, and raw integers. Stripped all separators to get a uniform numeric string.

Then converted to string type and re-inserted formatting using a lambda:
```python
df["Phone_Number"] = df["Phone_Number"].apply(lambda x: str(x))
df["Phone_Number"] = df["Phone_Number"].apply(lambda x: x[0:3] + '' + x[3:6] + '' + x[6:10])
```

---

### 5. Split Address into Structured Columns
```python
df["Address"].str.split(',', expand=True)
```
The `Address` column contained combined street, state, and zip code in a single string. Split on comma to extract `street_Address`, `state`, and `zip-code` as separate columns — making the data joinable and filterable by geography.

---

### 6. Standardise Yes/No Values
```python
df["Paying Customer"] = df["Paying Customer"].str.replace('Yes', 'Y')
df["Paying Customer"] = df["Paying Customer"].str.replace('No', 'N')
df["Do_Not_Contact"] = df["Do_Not_Contact"].str.replace('Yes', 'Y')
df["Do_Not_Contact"] = df["Do_Not_Contact"].str.replace('No', 'N')
```
Both columns had mixed representations: `Yes`, `No`, `Y`, `N` — making filtering unreliable. Normalised everything to single-character flags for consistency.

---

### 7. Replace N/A Strings and Null Values
```python
df = df.replace('N/a', '')
df = df.fillna('')
```
Two separate issues handled: string `'N/a'` values (e.g. Creed Braton's entire record) and actual `NaN` nulls. Both replaced with empty strings for a clean, uniform dataset.

---

### 8. Apply Business Rules — Filter the Dataset
```python
# Remove customers who opted out
for x in df.index:
    if df.loc[x, "Do_Not_Contact"] == 'Y':
        df.drop(x, inplace=True)

# Remove customers with no phone number
for x in df.index:
    if df.loc[x, "Phone_Number"] == '':
        df.drop(x, inplace=True)
```
**Business logic:** The call centre only wants contactable customers with valid phone numbers. Dropped 5 rows — 4 who opted out (Do_Not_Contact = Y) and 1 with no phone number on record.

---

### 9. Reset Index
```python
df.reset_index(drop=True)
```
After row deletions, index had gaps (0, 2, 4, 7...). Reset to a clean sequential index.

---

### 10. Export Clean Data
```python
df.to_excel('Customer_Call_List.xlsx', index=False)
df.to_csv('Customer_Call_List.csv', index=False)
```
Exported in both formats — Excel for the business team, CSV for downstream pipeline use.

---

## 📊 Before vs After

| Metric | Raw Data | Clean Data |
|---|---|---|
| Total Rows | 21 | 15 |
| Duplicate Rows | 1 | 0 |
| Columns | 8 | 10 |
| Phone Format | 4 different formats | Uniform |
| Yes/No Values | Mixed (Yes/No/Y/N) | Uniform (Y/N) |
| Address Structure | Single combined string | 3 separate columns |
| Opted-out customers | Present | Removed |
| Missing phone numbers | Present | Removed |

---

## 🛠️ Tools & Libraries

- **Python 3.11**
- **Pandas** — data manipulation, filtering, string operations
- **Jupyter Notebook** — step-by-step documented workflow
- **openpyxl** — Excel read/write

---

## 📂 Repository Structure

```
python-data-cleaning/
│
├── data_cleaning_customer_call_list.ipynb   ← Main notebook
├── Customer Call List.xlsx                  ← Raw input data
├── Customer_Call_List.xlsx                  ← Cleaned output
├── Customer_Call_List.csv                   ← Cleaned output (CSV)
└── README.md
```

---

## 💡 Key Takeaways

- Real-world data is never clean — this dataset had **7 distinct data quality issues** in just 21 rows
- String cleaning requires precision: `lstrip("...")` only strips the leading dots, not all dots — important distinction
- Business rules matter as much as technical cleaning: knowing *why* a row should be dropped is as important as knowing *how*
- Exporting in multiple formats makes the output usable by both technical and non-technical consumers
