# 🤖 AI Impact on the Future Job Market in 2030

## 📌 Project Overview

Artificial Intelligence (AI) is rapidly transforming industries and reshaping the global workforce. This project conducts an Exploratory Data Analysis (EDA) on a dataset that examines the impact of AI on the future job market by 2030.

The primary objective is to identify trends, automation risks, workforce readiness, and emerging opportunities created by AI adoption across industries and countries.

---

## 🎯 Objectives

- Analyze the impact of AI across different industries.
- Identify occupations with high automation risk.
- Explore the relationship between education and AI readiness.
- Study the influence of work experience on future employability.
- Visualize patterns and trends through data analysis.
- Generate actionable insights for future workforce planning.

---

## 📊 Dataset Description

| Feature | Description |
|----------|-------------|
| Employee ID | Unique identifier for employees |
| Job Title | Current occupation |
| Industry | Industry sector |
| Country | Employee location |
| Education Level | Academic qualification |
| Years of Experience | Professional experience |
| AI Adoption Level | Degree of AI integration |
| Automation Risk | Probability of job automation |
| Future Demand Score | Predicted future demand for the role |

---

## 🛠️ Technologies Used

### Programming Language
- Python 3

### Libraries
- NumPy
- Pandas
- Matplotlib
- Seaborn

### Development Environment
- Jupyter Notebook
- Kaggle Notebook
- VS Code

---

## 📂 Project Structure

```text
AI-Impact-on-Jobs-2030/
│
├── data/
│   └── ai_impact_2030.csv
│
├── notebooks/
│   └── AI_Impact_EDA.ipynb
│
├── images/
│   ├── industry_analysis.png
│   ├── automation_risk.png
│   ├── education_analysis.png
│   └── correlation_heatmap.png
│
├── requirements.txt
│
└── README.md
```

---

## 🔍 Exploratory Data Analysis (EDA)

### 1. Import Libraries

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```

### 2. Load Dataset

```python
df = pd.read_csv("ai_impact_2030.csv")
```

### 3. Dataset Overview

```python
df.head()
df.info()
df.describe()
```

### 4. Missing Values Analysis

```python
df.isnull().sum()
```

### 5. Duplicate Records Check

```python
df.duplicated().sum()
```

### 6. Data Visualization

#### Distribution Plot

```python
sns.histplot(df['Years_of_Experience'])
plt.show()
```

#### Industry Analysis

```python
sns.countplot(data=df, x='Industry')
plt.xticks(rotation=45)
plt.show()
```

#### Correlation Heatmap

```python
sns.heatmap(df.corr(numeric_only=True), annot=True)
plt.show()
```

---

## 📈 Key Analysis Performed

### Industry Analysis

- AI adoption by industry.
- Industry-wise automation risk assessment.
- Future job demand comparison.

### Education Analysis

- Education level distribution.
- AI readiness based on qualification.
- Impact of education on employability.

### Experience Analysis

- Experience versus automation risk.
- Experience versus future demand score.

### Country-wise Analysis

- Regional AI adoption trends.
- Country-wise workforce transformation.

---

## 📊 Visualizations Included

- Histograms
- Bar Charts
- Pie Charts
- Count Plots
- Box Plots
- Heatmaps
- Correlation Matrices

---

## 🚀 Installation

### Clone Repository

```bash
```

### Navigate to Project Directory

```bash
cd AI-Impact-on-Jobs-2030
```

### Install Required Libraries

```bash
pip install -r requirements.txt
```

---

## ▶️ Usage

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
AI_Impact_EDA.ipynb
```

Run all cells sequentially.

---

## 📋 Requirements

Create a `requirements.txt` file:

```text
numpy
pandas
matplotlib
seaborn
jupyter
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## 📌 Key Findings

- AI adoption is expected to increase significantly by 2030.
- Routine and repetitive jobs face higher automation risks.
- Technology-oriented careers are likely to experience strong demand.
- Higher education levels generally correlate with better AI adaptability.
- New opportunities will emerge in:
  - Artificial Intelligence
  - Machine Learning
  - Data Science
  - Cybersecurity
  - Human-AI Collaboration

---

## 🔮 Future Enhancements

- Machine Learning prediction models.
- Interactive Streamlit dashboard.
- Power BI reporting dashboard.
- AI job market forecasting.
- Real-time workforce analytics.

---

## 👨‍💻 Author

**Rashmirekha Mahalik**

Aspiring Data Scientist | Python Developer | AI Enthusiast

---

## 📜 License

This project is intended for educational and research purposes.

You are free to use, modify, and distribute this project with proper attribution.

---

## 🙏 Acknowledgements

- Kaggle
- Python Community
- Pandas Documentation
- Matplotlib Documentation
- Seaborn Documentation

---

## ⭐ Support

If you found this project useful, please give it a ⭐ on GitHub.

Thank you for visiting this project!
