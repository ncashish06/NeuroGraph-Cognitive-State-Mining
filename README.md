# 🧠 NeuroGraph-Cognitive-State-Mining

> **Modeling the human brain as a graph to uncover structural patterns underlying cognitive and creative function.**

NeuroGraph represents 70 anatomical brain regions as graph nodes and functional fiber connectivity as weighted edges. The project tackles the classic **"Small N, High P" problem** — drawing statistically meaningful insights from only 114 subjects — by comparing two distinct feature extraction strategies across three binary classification tasks, all evaluated under strict **Leave-One-Out Cross-Validation (LOO-CV)**.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Prediction Tasks](#-prediction-tasks)
- [Feature Strategies](#-feature-strategies)
- [Methodology](#-methodology)
- [Technical Stack](#-technical-stack)
- [Repository Structure](#-repository-structure)
- [Getting Started](#-getting-started)
- [Data Format](#-data-format)

---

## 🔍 Project Overview

Each subject's brain is loaded as a sparse weighted adjacency matrix (the `fibergraph` key from `.mat` files), normalized by its maximum edge weight to scale all values to `[0, 1]`. These normalized matrices are then processed through two parallel pipelines:

1. **Topological Feature Engineering** — compact 7-feature graph-metric vectors
2. **Raw Edge Weights** — full flattened 4,900-dimensional adjacency vectors (70 × 70)

Both feature sets are merged with subject metadata (age, IQ, personality scores) from `metainfo.xls` and evaluated with three classifiers under LOO-CV.

---

## 🎯 Prediction Tasks

All three tasks are formulated as **binary classification** problems:

| Task | Source Column | Binarization | Labels |
|------|--------------|--------------|--------|
| **Gender** | `Sex` | Direct (already binary) | Male / Female |
| **Math Capability** | `FSIQ` | Above / Below median FSIQ | High-FSIQ / Low-FSIQ |
| **Creativity** | `CAQ` | Above / Below median CAQ | High-CAQ / Low-CAQ |

> **FSIQ** = Full Scale IQ (Wechsler); **CAQ** = Creative Achievement Questionnaire

---

## 🧬 Feature Strategies

### Strategy 1 — Topological Graph Features (17-dim vector)

Graph-theoretic metrics extracted per subject from their normalized connectivity graph, combined with metadata columns:

| Feature | Description |
|---------|-------------|
| `avg_clustering` | Average clustering coefficient across all nodes |
| `density` | Ratio of actual to possible edges |
| `efficiency` | Global efficiency (inverse average shortest path) |
| `assortativity` | Degree assortativity coefficient |
| `transitivity` | Network-level clustering |
| `avg_betweenness_centrality` | Mean betweenness centrality (weighted) |
| `avg_closeness_centrality` | Mean closeness centrality (weighted) |
| `CCI`, `Age`, `Subject_type`, `FSIQ`, `CAQ` | Subject metadata |
| `Neuroticm`, `Extraversion`, `Openness`, `Agreeableness`, `Conscientiousness` | Big Five personality traits |

### Strategy 2 — Raw Edge Weights (4,900-dim vector)

The full normalized 70×70 adjacency matrix is flattened into a 4,900-dimensional feature vector per subject, capturing every pairwise fiber connection directly.

---

## 🧪 Methodology

### 1. Preprocessing

- Load `.mat` files; extract `fibergraph` sparse matrix
- Normalize edge weights: divide by the matrix maximum
- Convert to dense array; build `networkx` graph
- Merge topological features with `metainfo.xls` on `subject_id` (URSI)
- Drop rows with missing `CCI` or `CAQ` values

### 2. Average Brain Networks & Difference Graphs

For each classification group (e.g., High-FSIQ vs Low-FSIQ), an **average connectivity matrix** is computed by taking the element-wise mean of all subjects' adjacency matrices in that group. These are visualized as heatmaps. **Degree centrality** is then computed on the average graph to identify the top hub brain regions per group.

### 3. Classifiers

Three models are evaluated on both feature strategies for all three tasks:

| Model | Key Configuration |
|-------|------------------|
| **Logistic Regression** | `solver='liblinear'`, L2 regularization, `random_state=42` |
| **SVM** | Linear kernel, `probability=True`, `random_state=42` |
| **Random Forest** | `n_estimators=100`, `random_state=42` |

All models use `StandardScaler` for feature normalization, fit on the training split of each LOO fold.

### 4. Evaluation — Leave-One-Out Cross-Validation (LOO-CV)

Given the small cohort (*N* ≈ 114), LOO-CV is used to maximize training data per fold. Metrics reported per task:

- Average Accuracy, Precision, Recall, F1-score (across all folds)
- Overall **ROC AUC** (computed from aggregated out-of-fold probability predictions)

---

## 🛠 Technical Stack

| Component | Technology |
|-----------|------------|
| **Environment** | Google Colab / Jupyter Notebooks |
| **Language** | Python 3 |
| **Graph Construction** | NetworkX |
| **Data I/O** | SciPy (`loadmat`), Pandas (`read_excel`) |
| **Machine Learning** | Scikit-learn (LogisticRegression, SVC, RandomForestClassifier) |
| **Visualization** | Matplotlib, Seaborn (heatmaps of average connectivity matrices) |
| **Data Format** | `.mat` files (MATLAB sparse matrices) + `.xls` metadata |

**Install dependencies:**
```bash
pip install bctpy nilearn networkx scikit-learn matplotlib seaborn scipy pandas openpyxl
```

---

## 📁 Repository Structure

```
NeuroGraph-Cognitive-State-Mining/
├── brain_network_analysis.ipynb   # Main Colab notebook (preprocessing, modeling, visualization)
├── data/
│   ├── metainfo.xls               # Subject metadata (URSI, Sex, Age, FSIQ, CAQ, Big Five, etc.)
│   └── smallgraphs/               # Per-subject .mat files containing 'fibergraph' sparse matrices
├── visualization/                 # Brain connectivity heatmaps
├── LICENSE
└── README.md
```

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/ncashish06/NeuroGraph-Cognitive-State-Mining.git
   ```

2. **Mount Google Drive** (if using Colab) and place the project folder at:
   ```
   /content/drive/MyDrive/Colab Notebooks/SML-Spring26-Project/
   ```
   Ensure `data/smallgraphs/` contains the `.mat` files and `data/metainfo.xls` is present.

3. **Open the notebook:**
   ```
   brain_network_analysis.ipynb
   ```

4. **Run all cells in order.** The notebook is self-contained and handles mounting, loading, feature extraction, modeling, and visualization sequentially.

---

## 📊 Data Format

### Subject Graphs (`data/smallgraphs/*.mat`)

Each `.mat` file contains a sparse matrix under the key `fibergraph` with shape `(70, 70)`, representing fiber tract counts between 70 anatomical brain regions. Files are named with the subject's URSI ID as a prefix (e.g., `M87100217_*.mat`).

### Subject Metadata (`data/metainfo.xls`)

| Column | Description |
|--------|-------------|
| `URSI` | Subject ID (renamed to `subject_id` for merging) |
| `Sex` | Binary gender label |
| `Age` | Subject age |
| `FSIQ` | Full Scale IQ score |
| `CAQ` | Creative Achievement Questionnaire score |
| `CCI` | Cognitive Composite Index |
| `Subject_type` | Subject group label |
| `Neuroticm` … `Conscientiousness` | Big Five personality trait scores |

---

## 📄 License

This project is for academic and research purposes. See [LICENSE](LICENSE) for details.
