# Chicago Vehicle Crash Analytics & Prevention Insights
Database Systems & Data Prep 

## 📄 Project Overview
This project analyzes vehicle crash data from the City of Chicago (2017–Present) to identify high-risk patterns, demographics, and environmental factors contributing to accidents. Additionally, the project benchmarks different database technologies (SQL vs. NoSQL) to recommend the best architecture for managing city-scale crash data.

## 🔍 Key Insights
- **The "Unable to Determine" Gap:** A significant portion of "unknown" crash causes correlates with hit-and-run incidents involving vulnerable road users (pedestrians/cyclists).
- **Weather Impact:** Foggy conditions were identified as the most frequent adverse weather event leading to crashes, surpassing rain or snow in specific clusters.
- **Demographics:** Younger drivers show higher crash volumes due to higher *exposure* (time on road), not because they make different types of errors compared to older drivers.
- **Database Benchmarking:**
    - **Neo4j** outperformed MongoDB in complex, relationship-heavy queries (e.g., finding crash hotspots related to specific street intersections).
    - **PostgreSQL** is recommended for scenarios requiring strict relational integrity.

## 📂 Repository Structure
- **`notebooks/`**:
    - `Chicago_car_project.ipynb`: Data cleaning, merging (Crashes, People, Vehicles), and feature engineering.
    - `EDA.ipynb`: Initial exploratory data analysis of crash trends.
    - `neo4j_vs_mongodb.ipynb`: Performance benchmarking of database technologies.
    - `unable_to_determine.ipynb`, `age.ipynb`, `Chicago_weather.ipynb`: Deep dives into specific risk factors.
- **`reports/`**: Full project report (PDF) and presentation slides.

## 🛠️ Tech Stack
- **Languages:** Python (Pandas, NumPy, Matplotlib, Seaborn)
- **Databases Evaluated:** PostgreSQL, MongoDB, Neo4j
- **Data Source:** Chicago Data Portal (Crashes, People, Vehicles datasets)
