# malaria_visualization

**Distribution and Trends of Anopheline Vectors in Africa (1898–2016)**

A data science project analyzing over a century of mosquito surveillance records across sub-Saharan Africa. Using the Africa Vectors Database, the project combines exploratory visualization, geospatial mapping, and machine learning to support malaria vector control decisions.

---

## Project Goals

1. Understand the distribution of *Anopheles* mosquito species across Africa
2. Reveal temporal sampling trends from 1898 to 2016
3. Visualize geospatial spread of key malaria vectors
4. Predict mosquito presence using Random Forest classification
5. Identify high-impact areas for WHO intervention fund allocation

---

## Contents

| File | Description |
|------|-------------|
| `242220011_Oche_Ike_Mosquito_Visualization_Project.ipynb` | Main analysis notebook |
| `Africa_Vectors_database_1898-2016.csv` | Primary dataset (13,464 records, 41 columns) |
| `Africa Vectors database_1898-2016_key.pdf` | Column value labels / data dictionary |
| `242220011 Malaria Mosquito Database (1898–2016).pdf` | Project report |
| `readme.txt` | Original dataset documentation |

---

## Analysis Sections

### 1. Data Exploration
- Column types, missing value analysis, and descriptive statistics

### 2. Species Distribution
- Horizontal bar chart of the most recorded *Anopheles* species
- *An. gambiae complex* identified as the most prevalent

### 3. Temporal Trends (1898–2016)
- Line plot of sampling frequency per year
- Notable spike in records during the 2000s

### 4. Geospatial Mapping
- Interactive Folium map with clustered markers at sampling locations
- Labeled by vector name and country

### 5. ML Example 1 — Species Presence Prediction
- Random Forest classifier to predict *An. gambiae ss* presence
- Feature correlation heatmap, ROC curve, confusion matrix, and feature importance

### 6. ML Example 2 — WHO Intervention Priority Mapping
- Random Forest model predicting high-risk zones for malaria control
- Intervention priority heatmap (Folium)
- Country-level priority ranking and resource allocation recommendations

---

## Key Findings

- **An. gambiae** is the most frequently sampled and predicted species — a primary malaria vector
- Sampling peaked in the **2000s**, reflecting increased global research investment
- Geographic concentration in **West and Central Africa**, with data gaps in some regions
- **Longitude and Latitude** are the top predictive features; year of study is also significant
- **Guinea-Bissau** and **Equatorial Guinea** rank among the highest WHO intervention priorities per model output

---

## Setup

```bash
pip install pandas numpy matplotlib seaborn folium scikit-learn
```

Open the notebook:

```bash
jupyter notebook 242220011_Oche_Ike_Mosquito_Visualization_Project.ipynb
```

---

## Dataset Citation

Snow, Robert W. (2017). *A geo-coded inventory of anophelines in the Afrotropical Region south of the Sahara: 1898–2016*. Kenya Medical Research Institute – Wellcome Trust Collaborative Programme, Nairobi, Kenya.

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).  
Contact: rsnow@kemri-wellcome.org

---

## Course

CPE 812 – Advanced Machine Learning  
Student ID: 242220011 | Oche Ike
