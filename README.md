# AtliQ Hotels Data Analysis
 
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
 
An exploratory data analysis of more than 134,000 hotel bookings from 25 AtliQ properties across four Indian cities, covering May to July 2022.
 
---
 
## Objective
 
To identify which cities, room types and booking platforms perform best, and to analyse how occupancy and revenue vary over time.
 
## Methodology
 
| Phase | Description |
|-------|-------------|
| **1. Data Exploration** | Loaded six CSV files and reviewed their structure, unique values and summary statistics. |
| **2. Data Cleaning** | Removed records with invalid guest counts and revenue outliers (above mean + 3 standard deviations). |
| **3. Data Transformation** | Calculated occupancy percentage and merged fact tables with dimension tables. |
| **4. Insights Generation** | Answered business questions using `groupby`, `merge` and `concat`. |
 
## Key Findings
 
- **Weekend occupancy** (72%) is significantly higher than **weekday occupancy** (51%).
- **Delhi** records the highest average occupancy (61.5%) and customer rating (3.78).
- **Mumbai** generates the highest realized revenue (668.6M).
- **Bangalore** has the lowest occupancy and customer ratings.
- The most frequently used booking channel is **"others"**, followed by **makeyourtrip**.
 
## Project Structure
 
```
Hotels_Analysis_Project/
├── datasets/                  # Source data (bookings, hotels, rooms, dates, August data)
├── Hotels_analysis/
│   └── hotels_analysis.ipynb  # Analysis notebook
└── README.md
```
 
## Getting Started
 
```bash
git clone https://github.com/syedhasmi/Hotels_Analysis_Project.git
cd Hotels_Analysis_Project
pip install pandas matplotlib jupyter
jupyter notebook Hotels_analysis/hotels_analysis.ipynb
```
 
## Future Work
 
- Standardise date formats before merging tables to prevent data loss.
- Complete the remaining exercises in the notebook.
- Develop an interactive dashboard using Power BI or Streamlit.
 
---
 
**Dataset:** Codebasics
**Author:** Hasmi Najimali Saiyad · [GitHub](https://github.com/syedhasmi)
 
