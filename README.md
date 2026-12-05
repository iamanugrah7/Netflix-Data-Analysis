# 🎬 Netflix Data Analysis and Visualization

## 📌 Project Overview

This project focuses on analyzing Netflix movies and TV shows using Python and Microsoft Power BI. The main objective is to explore the Netflix dataset, perform data cleaning, conduct Exploratory Data Analysis (EDA), identify meaningful patterns, and develop an interactive dashboard to visualize key insights.

## 🎯 Project Objectives

- Analyze the distribution of Movies and TV Shows on Netflix.
- Identify the top 10 countries contributing Netflix content.
- Explore the most popular content genres by title count.
- Analyze Netflix titles based on their release years.
- Understand Netflix content addition trends over time.
- Build an interactive dashboard using Power BI.
- Extract meaningful insights from the dataset.

## 🛠️ Technologies and Tools Used

| Technology | Purpose |
|---|---|
| Python | Data analysis and processing |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Development environment |
| Microsoft Power BI | Interactive dashboard creation |

## 📂 Project Workflow

### 1. Data Collection
- Collected the Netflix dataset from Kaggle.
- Loaded the dataset into a Jupyter Notebook using Pandas.

### 2. Data Loading and Inspection
- Examined the first few rows of the dataset.
- Checked the dataset's shape, columns, and data types.
- Identified missing values and duplicate records.

### 3. Data Cleaning and Preprocessing
- Replaced placeholder values such as "Not Given" with missing values.
- Checked and handled duplicate records.
- Cleaned text fields.
- Converted date columns into appropriate date formats.
- Extracted duration values and units.
- Created an additional column for the year content was added.

### 4. Exploratory Data Analysis (EDA)
- Analyzed Movies and TV Shows distribution.
- Examined content by country.
- Explored genre distribution.
- Analyzed release-year trends.
- Investigated content addition trends over time.

### 5. Data Visualization
Used Matplotlib and Seaborn to create visualizations and understand patterns in the dataset.

### 6. Power BI Dashboard
Developed an interactive dashboard containing:
- Total Netflix Titles
- Total Movies
- Total TV Shows
- Movies vs TV Shows Distribution
- Netflix Titles by Release Year
- Netflix Content Added by Year
- Top 10 Countries by Netflix Content
- Top 10 Netflix Genres
- Interactive slicers for Content Type, Country, and Year Range

## 📊 Key Performance Indicators (KPIs)

| Metric | Result |
|---|---:|
| Total Netflix Titles | 8,790 |
| Total Movies | 6,126 |
| Total TV Shows | 2,664 |
| Movies Percentage | 69.69% |
| TV Shows Percentage | 30.31% |

## 🔍 Key Insights

### 1. Movies vs TV Shows Distribution
- Movies account for approximately 69.69% of the total Netflix titles.
- TV Shows account for approximately 30.31%.
- Movies represent the larger share of the Netflix catalog.

### 2. Netflix Titles by Release Year
- The dataset contains titles released across several decades.
- A significant concentration of titles belongs to more recent release years.
- The number of titles increases considerably during the 2010s.

### 3. Top 10 Countries by Netflix Content
The leading countries displayed in the dashboard include:
1. United States
2. India
3. United Kingdom
4. Pakistan
5. Canada
6. Japan
7. South Korea
8. France
9. Spain

**Insight:** The United States contributes the highest number of titles, followed by India and the United Kingdom.

### 4. Top 10 Netflix Genres
The leading genres displayed in the dashboard include:
1. International Movies
2. Dramas
3. Comedies
4. International TV Shows
5. Documentaries
6. Action & Adventure
7. TV Dramas
8. Independent Movies
9. Children & Family Movies
10. Romantic Movies

**Insight:** International Movies, Dramas, and Comedies are among the most represented categories in the Netflix dataset.

### 5. Netflix Content Added by Year
- Content additions increased significantly from 2016 onward.
- The highest number of additions appears around 2019.
- Content additions remained relatively high during 2020 and 2021.

**Insight:** Netflix experienced considerable catalog growth during the late 2010s.

## 📈 Dashboard Features

The Power BI dashboard provides:
- Interactive KPI cards.
- Donut chart for Movies vs TV Shows.
- Bar charts for countries and genres.
- Release-year analysis.
- Content addition trends.
- Content Type slicer.
- Country slicer.
- Year Range slicer.
- Dark-themed dashboard design.

## 📝 Conclusion

The Netflix Data Analysis project demonstrates how data analytics and visualization can transform raw data into meaningful insights.

The analysis reveals that Movies make up approximately 69.69% of the total titles, while TV Shows account for 30.31%. The United States is the leading country by content count, followed by India and the United Kingdom.

The genre analysis highlights International Movies, Dramas, and Comedies as the most represented categories. The release-year analysis shows a significant concentration of relatively recent titles, while the content addition analysis indicates substantial catalog growth between 2016 and 2021.

Python libraries such as Pandas, NumPy, Matplotlib, and Seaborn were used for data cleaning, preprocessing, exploratory analysis, and visualization. Microsoft Power BI was used to create an interactive dashboard with KPI cards, charts, and slicers.

Overall, this project helped develop practical skills in data cleaning, exploratory data analysis, data visualization, and business intelligence using Python and Power BI.

## 📁 Project Structure

```text
Netflix-Data-Analysis/
│
├── Dataset/
│   ├── netflix1.csv
│   └── netflix_cleaned.csv
│
├── Notebooks/
│   └── netflixdataset.ipynb
│
├── Dashboard/
│   ├── Netflix_Content_Analysis_Dashboard.pbix
│   └── Netflix_Content_Analysis_Dashboard.pdf
│
├── README.md
│
└── Visualizations/
```

## 👨‍💻 Skills Demonstrated

- Data Cleaning
- Data Preprocessing
- Exploratory Data Analysis (EDA)
- Data Manipulation
- Data Visualization
- Dashboard Development
- Business Intelligence
- Data Storytelling

**Project:** Netflix Data Analysis and Visualization  
**Tools:** Python | Pandas | NumPy | Matplotlib | Seaborn | Power BI
