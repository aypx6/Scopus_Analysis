# Scopus Research Problem Discovery & Analysis

Automated topic clustering and literature landscape exploration for Scopus bibliographic datasets, paired with an interactive Power BI dashboard (`Dashboard.pbix`).

## Repository Contents

- `Generalized_Research_Problem_Discovery.ipynb` — End-to-end NLP & clustering notebook (text cleaning, TF-IDF, Truncated SVD, K-Means evaluation, keyword/theme extraction, trend charts, and exports).
- `Dashboard.pbix` — Power BI dashboard (`Overview` and `Research Landscape` report pages).
- `your_research_dataset.csv` — Input Scopus bibliographic dataset.
- `requirements.txt` — Python dependencies required to run the notebook.
- `output/` — Summary tables (`cluster_summary.*`, `cluster_count_evaluation.*`) and generated charts under `output/visualizations/`.

> **Note:** Large generated tabular exports (`output/cleaned_data.*` and `output/clustered_articles.*`) are excluded via `.gitignore` to keep the repository lightweight. Running the notebook regenerates `output/clustered_articles.csv` and `output/clustered_articles.xlsx` locally.

## Setup & Usage

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Open `Generalized_Research_Problem_Discovery.ipynb` and adjust the configuration block near the top if needed:
   - `INPUT_FILE`: Path to your `.csv`, `.xlsx`, or `.xls` bibliographic export (defaults to `"your_research_dataset.csv"`).
   - `SELECTED_COLUMNS`: List of text columns to cluster on (defaults to `["Title", "Abstract", "Author Keywords", "Index Keywords"]`, or `None` to use auto-suggested columns).
   - `CLUSTER_MODE`: `"AUTO"` (selects `k` by highest silhouette score) or `"MANUAL"` (uses `MANUAL_N_CLUSTERS`).
   - `INTERACTIVE`: Keep `False` for top-to-bottom unattended runs, or set `True` to be prompted interactively.
3. Run the notebook from top to bottom.

## Notebook Workflow

1. Load CSV/XLSX/XLS dataset and inspect columns.
2. Select and validate research-text columns.
3. Deduplicate records and preprocess text.
4. Build TF-IDF features and apply Truncated SVD.
5. Evaluate candidate cluster counts (`k`) using Silhouette Score and Davies-Bouldin Index.
6. Run K-Means clustering, extract representative keywords/names, and identify representative papers.
7. Export cluster summaries, evaluation metrics, clustered dataset, and visualizations.

## Visualizations

| Cluster Map | Research Trends Over Time |
| --- | --- |
| ![2D Cluster Map](output/visualizations/04_2d_cluster_map.png) | ![Research Trends Over Time](output/visualizations/05_research_trends_over_time.png) |
