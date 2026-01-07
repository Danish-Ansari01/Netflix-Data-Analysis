# 🎬 Netflix Data Analysis using Python

## 📌 Project Overview

This project focuses on performing **end-to-end exploratory data analysis (EDA)** on a Netflix movies dataset using **Python**. The goal is to clean, preprocess, analyze, and visualize the data to extract meaningful business insights related to movie popularity, genres, voting patterns, and release trends.

The project demonstrates real-world data handling skills, feature engineering, and data storytelling using visualizations.

---

## 📂 Dataset Details

- **Source**: Netflix movie dataset
- **Records**: 9,827 rows
- **Columns**: 9
- **Data Type**: Structured CSV data

### Key Columns:

- `Title`
- `Release_Date`
- `Popularity`
- `Vote_Count`
- `Vote_Average`
- `Genre`

---

## 🧹 Data Cleaning & Preprocessing

The following preprocessing steps were performed:

- Converted `Release_Date` into year format
- Removed non-essential columns (`Overview`, `Poster_URL`, `Original_Language`)
- Checked and handled duplicates
- Ensured correct data types for numerical and categorical columns
- Split multi-genre values and normalized them using `explode()`

---

## 🧠 Feature Engineering

- Created custom **popularity categories** from `Vote_Average`:

  - Not_popular
  - Below_avg
  - Average
  - Popular

- Converted `Genre` into categorical data
- Optimized dataframe for analysis and visualization

---

## 📊 Exploratory Data Analysis (EDA)

Key business questions answered:

- What is the most frequent genre on Netflix?
- Which movie has the highest popularity?
- Which movie has the lowest popularity?
- How are movies distributed across popularity categories?
- Which year recorded the highest number of movie releases?

---

## 📈 Data Visualization

Visualizations were created using **Matplotlib** and **Seaborn**, including:

- Genre-wise movie distribution (bar plot)
- Vote average category distribution
- Release year distribution (histogram)

All plots are clean, sorted, and insight-driven.

---

## 🔍 Key Insights

- **Drama** is the most dominant genre on Netflix
- **2020** had the highest number of movie releases
- _Spider-Man: No Way Home_ is the most popular movie in the dataset
- Clear trends exist between genres, popularity, and audience voting behavior

---

## 🛠️ Tools & Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📁 Project Structure

```
Netflix-Data-Analysis/
│
├── Netflix_Analysis.ipynb
├── netflix_movies.csv
├── README.md
```

---

## 🚀 How to Run the Project

1. Clone the repository

```bash
git clone https://github.com/your-username/Netflix-Data-Analysis.git
```

2. Install required libraries

```bash
pip install pandas numpy matplotlib seaborn
```

3. Open the Jupyter Notebook

```bash
jupyter notebook Netflix_Analysis.ipynb
```

---

## 📌 Future Improvements

- Add interactive dashboards (Power BI / Tableau)
- Include TV shows analysis
- Apply sentiment analysis on movie descriptions
- Build recommendation logic

---

## 👤 Author

**Danish Ansari**
Aspiring Data Analyst | Python | Data Visualization | EDA

📫 Connect with me on LinkedIn and feel free to explore, fork, or contribute to this project.

---

⭐ If you like this project, don’t forget to give it a star!
