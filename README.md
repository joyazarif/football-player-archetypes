# Discovering Football Player Archetypes Using Unsupervised Machine Learning

A university machine-learning project that applies **K-Means clustering** to football player attributes to explore interpretable player profiles.

> **Project context:** Hochschule Mainz · Machine Learning · Winter Semester 2026/2027

## Research question

Can unsupervised machine learning identify different football player profiles based on physical, technical, attacking and defensive attributes?

## Project overview

The project uses numerical player attributes to cluster outfield football players without using their playing position as a clustering input. Position and other player metadata are used only after clustering to help interpret the resulting groups.

The final analysis focuses on **15,738 outfield players** and **28 numerical attributes**.


Dataset and Data Source

This project uses the EA SPORTS FC 25 Database, Ratings and Stats dataset, downloaded from Kaggle.

* Dataset name: EA SPORTS FC 25 Database, Ratings and Stats
* Author: nyagami
* Platform: Kaggle
* Source: https://www.kaggle.com/datasets/nyagami/ea-sports-fc-25-database-ratings-and-stats

The dataset contains football player information and attributes, including physical, technical, attacking and defensive statistics.

The data was used for exploratory data analysis, data cleaning, feature selection, preprocessing and unsupervised machine learning using K-Means clustering.

The original dataset is not included in this repository. Users must download it separately from the original Kaggle source to reproduce the analysis.

Please refer to the original Kaggle dataset page for licensing and usage conditions.

### Identified profiles

The K-Means solution with three clusters was interpreted as:

1. **Defensive and physically strong players** — relatively strong physical and defensive attributes.
2. **Technical and well-rounded players** — comparatively strong stamina, passing, dribbling and ball-control attributes.
3. **Fast and attack-oriented players** — comparatively high acceleration and sprint speed, with stronger attacking than defensive attributes.

These are statistical profiles inferred from the selected attributes, not definitive tactical positions.

## Methodology

1. Exploratory data analysis
2. Data cleaning
3. Selection of 28 numerical attributes
4. Feature standardization with `StandardScaler`
5. Initial K-Means experiment including all players
6. Second experiment excluding goalkeepers
7. Comparison of cluster counts using the Elbow method and Silhouette Score
8. Evaluation using Silhouette Score, Davies-Bouldin Index and Calinski-Harabasz Index
9. Interpretation using cluster averages, position distributions and representative players

## Important experiment and adjustment

The first experiment included goalkeepers and outfield players. The resulting clusters primarily separated goalkeepers from outfield players rather than revealing the intended outfield-player profiles.

The analysis was therefore repeated on outfield players only. Goalkeepers were excluded using the `Position` field. Position was not used as a clustering feature; it was used only for filtering and later interpretation.

## Final model results

For the selected three-cluster model (`K = 3`), the recorded evaluation metrics were:

| Metric | Result | General interpretation |
|---|---:|---|
| Silhouette Score | 0.2111 | Indicates substantial overlap between clusters |
| Davies-Bouldin Index | 1.5458 | Used comparatively; lower is generally better |
| Calinski-Harabasz Index | 4967.57 | Used comparatively; higher is generally better |

The Silhouette Score was higher for `K = 2` (0.2271) than for `K = 3` (0.2111). The three-cluster solution was retained because it provided more differentiated and interpretable player profiles. The clusters overlap and should not be treated as sharply separated categories.

### Cluster distribution

| Cluster | Interpreted profile | Players | Share |
|---|---|---:|---:|
| 0 | Defensive and physically strong | 4,959 | 31.51% |
| 1 | Technical and well-rounded | 5,862 | 37.25% |
| 2 | Fast and attack-oriented | 4,917 | 31.24% |
| **Total** | | **15,738** | **100%** |

## Repository structure

```text
football-player-archetypes/
├── data/
│   └── README.md
├── notebooks/
│   └── Fussballspieler_ML_Alle_Phase.ipynb
├── outputs/
│   └── (generated CSV files and figures)
├── poster/
│   └── Fussballspieler_Profile_Poster_A1.pdf
├── .gitignore
├── requirements.txt
└── README.md
```

## How to run the notebook

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd football-player-archetypes
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
```

On Windows:

```bash
.venv\Scripts\activate
```

On macOS/Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Add the dataset

Place the original file at:

```text
data/all_players.csv
```

The dataset is not included in this repository by default. Check its licence and redistribution terms before uploading it. See `data/README.md` and replace the source placeholder with the verified dataset citation.

### 5. Run the notebook

Open Jupyter:

```bash
jupyter lab
```

Then open:

```text
notebooks/Fussballspieler_ML_Alle_Phase.ipynb
```

Run the notebook from top to bottom. It creates an `outputs/` directory and writes processed data, cluster assignments, evaluation tables and visualizations there.

## Limitations

- The final Silhouette Score (0.2111) indicates that the clusters overlap considerably.
- K-Means represents clusters by centroids and may not capture every structure in football player data.
- Results depend on feature selection, scaling and the chosen number of clusters.
- The profiles are statistical groupings, not validated tactical roles or player-quality rankings.
- The dataset represents player attributes at a particular point in time.


## Author

**Name:** Mohammad Zarif Joya
**Institution:** Hochschule Mainz  
**Course:** Machine Learning  

