# 💰 GDP per Capita Project

### 📝 Project Summary
This project explores global GDP per capita data using Python. The analysis focuses on handling missing values, detecting outliers and visualising economic patterns across regions. The aim of this project was to perform exploratory data analysis (EDA), clean and standardise inconsistent data, handle missing values using statistical methods, detect and remove outliers and visualise distributions, correlations and regional comparisons.

### 🎯 Key Skills Demonstrated:
`exploratory data analysis` &nbsp; `data cleaning` &nbsp; `handling missing values` &nbsp; `outlier detection` &nbsp; `statistical analysis` &nbsp; `data visualisation` &nbsp; `pandas` &nbsp; `numpy` &nbsp; `matplotlib` &nbsp; `seaborn` &nbsp; `python`

### 🧰 Tools & Libraries
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Platform:** Jupyter Notebook, Google Colab

---
### 🗂️ Database Overview
Source: [GDP (in USD) per Capita Income by Country (Kaggle)](https://www.kaggle.com/datasets/rajkumarpandey02/gdp-in-usd-per-capita-income-by-country)
Data includes GDP per capita estimates for countries and territories from International Monetary Fund (IMF), World Bank and United Nations (UN), along with UN region and the year the estimate was made.

### ⚙️ Python Operations Demonstrated:  
A selection of the operations used during the project.

| Operation                           | Purpose                                                           |
|-------------------------------------|-------------------------------------------------------------------|
| `read_csv()`                        | Load data from CSV files into a DataFrame                         |
| `head()`/`tail()`                   | View the first or last rows of the DataFrame (default = 5 results)|
| `info()`/`describe()`               | Insect column types and summary statistics                        |
| `dropna()`                          | Remove missing values                                             |
| `fillna()`                          | Replace missing values with a specified value                     |
| `groupby()`                         | Group data by one or more columns for aggregation                 | 
| `agg()`/`mean()`/`sum()`            | Perform aggregate calculations                                    |
| `sort_values()`                     | Sort DataFrame by one or more columns                             |
| `merge()`/`join()`                  | Combine two dataframes by one or more columns                     |
| `plot()`/`hist()`/`boxplot()`       | Create visualisations for data exploration                        |
| `nlargest()`/`nsmallest()`          | Identify top or bottom n rows of DataFrame based on a column value |

---
### 🐍 Python EDA Process
This section outlines how I explored and analysed the global GDP per capita dataset using Python, including the approach taken and key operations applied.

#### 🧭 Approach
- Inspected dataset structure and column types to understand available economic indicators and regional classifications.
- Identified and corrected invalid or missing values (e.g. zero values used to represent missing estimates).
- Used summary statistics and visualisations to explore distributions, regional patterns and outliers.
- Compared GDP per capita estimates across sources (IMF, World Bank, UN) to assess consistency and correlation.

#### ⚙️ Operations in Practice
This is a selection of operations used in the project.
- `read_csv`: loading GDP data into a dataframe.
- `info` `describe`: inspecting data types, ranges and summary statistics.
- `replace` `isna` `fillna`: identifying and handling missing or invalid values.
- `groupby` & aggregates: comparing GDP per capita across regions.
- `sort_values`: ranking countries by GDP per capita.
- `corr`: assessing relationships between IMF, World Bank and UN estimates.
- `hist` `boxplot` `scatter`: visualising distributions, correlations and outliers.
- `nlargest` `nsmallest`: identify top and bottom 5 countries by GDP estimate.

#### 📝 EDA Snippets
**1. UN Regions by Median IMF Estimate**
```python
df.groupby("UN_Region")["IMF_Estimate"].median().sort_values()  
```
<img width="325" height="286" alt="image" src="https://github.com/user-attachments/assets/d3dce2af-783d-413e-b864-de07b2356e3b" />
<br> <br>

**2. Top 5 Countries/Territories by IMF Estimate**
```python
df.nlargest(5,"WorldBank_Estimate")
```
<img width="944" height="201" alt="image" src="https://github.com/user-attachments/assets/3d0d9b55-09c3-4080-9ff3-0385907be4f2" />
<br> <br>

**3. Average of World Bank and UN Estimates**
```python
df['avg_worldbank_un'] = df[['WorldBank_Estimate', 'UN_Estimate']].mean(axis=1)
```
<img width="1075" height="217" alt="image" src="https://github.com/user-attachments/assets/47c40226-6308-453f-b437-eab74bac1ad7" />
<br> <br>

**4. Count of Missing Values Across Columns**
```python
df.isnull().sum()
```
<img width="209" height="324" alt="image" src="https://github.com/user-attachments/assets/f20b0a13-c46e-4b96-9860-034a66071c31" />
<br> <br>

**5. Replace Missing Values with Average of World Bank and UN Estimates**
```python
df["IMF_Estimate"] = df["IMF_Estimate"].fillna(df['avg_worldbank_un'])
```
<img width="1047" height="190" alt="image" src="https://github.com/user-attachments/assets/662fb769-f6e9-4279-adf6-e18b0b4f06c7" />
<br> <br>

**6. Removing Outliers**

**a) Boxplot for UN Estimate**
```python
sns.boxplot(x=df["UN_Estimate"])
plt.show()
```
<img width="519" height="430" alt="image" src="https://github.com/user-attachments/assets/0a93bf50-2c57-4313-a4c8-1241bc7d8e5c" />
<br> <br>

**b) Calculate Interquartile Range (IQR), Upper Boundary and Lower Boundary**
```python
lower_q = df["UN_Estimate"].quantile(0.25)
higher_q = df["UN_Estimate"].quantile(0.75)
iqr = higher_q - lower_q
```
```python
upper_boundary = higher_q + 1.5 * iqr
lower_boundary = lower_q - 1.5 * iqr
```

**c) Create a DataFrame without the Outliers**  
*To exclude values below the lower boundary and values above the upper boundary*
```python
df_filtered = df[(df["UN_Estimate"] < upper_boundary) & (df["UN_Estimate"] > lower_boundary)]
```

---
### 📊 Key Visualisations

**1. Histograms for IMF, UN and World Bank GDP Estimates**
```python
df[["IMF_Estimate", "UN_Estimate", "WorldBank_Estimate"]].hist(bins=3, figsize=(12,9))
plt.show()
```
<img width="754" height="581" alt="image" src="https://github.com/user-attachments/assets/af00165e-e269-4282-af36-79809542982e" />

**2. Correlation Heatmap of IMF, UN and World Bank Estimates**
```python
corr = df[["IMF_Estimate", "UN_Estimate", "WorldBank_Estimate"]].corr()
plt.figure(figsize=(9,6))
sns.heatmap(corr, annot=True)
plt.show()
```
<img width="720" height="507" alt="image" src="https://github.com/user-attachments/assets/bdf6a2e9-73c7-49df-8b63-f5e8b9750df2" />

**3. Bar Chart of World Bank GDP Estimate by UN region**
```python
fig = plt.figure(figsize = (8,5))
ax = sns.barplot(x = "UN_Region",  y = "IMF_Estimate",
                 data = df, errorbar = None)
ax.bar_label(ax.containers[0])
ax.set_title("Regions by IMF Estimate")
plt.show()
```
<img width="731" height="466" alt="image" src="https://github.com/user-attachments/assets/58c12a95-2fed-45bc-afa6-edd2f96a4ddc" />

**4. Scatter Plot of UN GDP Estimate by UN region**
```python
df.plot(x='UN_Region', y='UN_Estimate', kind='scatter',
        figsize=(10,6),
        title="Scatter Plot")
plt.show()
```
<img width="751" height="457" alt="image" src="https://github.com/user-attachments/assets/03ccf412-f800-4def-abb8-fa33753bd8b0" />

---
### 🧠 Insights
- GDP per capita is skewed, with a small number of high-income countries influencing global averages.
- Strong correlations exist between IMF, World Bank and UN estimates, indicating broad agreement across sources
- Significant regional disparities persist, particularly between high-income regions and developing regions.

---
### 🪞 Reflections
- This project strengthened my ability to perform exploratory data analysis using pandas and NumPy.
- Handling real-world economic data required careful treatment of missing and invalid values.
- Aggregate statistics can be misleading in the presence of extreme outliers, reinforcing the importance of visual analysis.
- GDP per capita alone is an incomplete measure of living standards without supporting socioeconomic indicators.

---
### 📂 Files in this Repo
- [`GDP_per_Capita_Project.ipynb`](GDP_per_Capita_Project.ipynb)
