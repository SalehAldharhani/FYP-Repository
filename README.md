# ZRA1: Illicit Bitcoin Transaction Detection

Final year project, BSc (Hons) Computer Science for Cyber Security, University of Bradford.
Student: Saleh Aldharhani. Supervisor: Dr Ahmad Zareie.

This repository holds the Google Colab notebooks for the mid-term report. They explore the Elliptic Bitcoin dataset, describe the structure of its transaction graph, and run a simple threshold prototype that shows why a naive rule is not enough to detect illicit transactions.

## Notebooks

| Notebook | What it does | Report |
|---|---|---|
| `notebooks/01_EDA.ipynb` | Loads the data, class balance overall and per time step, feature statistics, graph overview | Section 3.2, Figure 3.2 (cell 7) |
| `notebooks/02_Graph_Statistics.ipynb` | Degree, k-core, radius and diameter, closeness and betweenness with igraph | Section 3.2, Figures 3.3 to 3.8 |
| `notebooks/03_Threshold_Baseline.ipynb` | Tests 3,135 single-feature threshold rules (165 features x 19 percentiles) on the 46,564 labelled transactions | Sections 4.3 and 5.1, Table 5.1, Figure 4.2 |

## How to run

1. Open a notebook in Google Colab (File > Open notebook > GitHub, or upload the file).
2. Run the cells in order. Each notebook downloads the dataset from Kaggle with `kagglehub`, so a Kaggle login may be needed the first time.
3. Figures are saved as PNG files in the Colab file panel. All figures use the same colours as the report: illicit green, licit orange, unknown purple.

Figure 3.1 in the report (the graph of time step 1) was drawn in Gephi, not in these notebooks.

## Data

The Elliptic Data Set (Weber et al., 2019) is available on Kaggle: https://www.kaggle.com/datasets/ellipticco/elliptic-data-set.
It is not included in this repository, in line with its licence.

- 203,769 transactions, 234,355 directed edges, 166 features, 49 time steps
- 4,545 illicit, 42,019 licit, 157,205 unknown
- Features file has no header: column 0 = transaction ID, column 1 = time step, columns 2 to 166 = features. Class "1" = illicit, "2" = licit.

## Main result so far

The best threshold rule (feature column 6, threshold -0.0637) reaches an illicit F1 of 0.572 (precision 0.511, recall 0.649). Its accuracy of 0.905 is barely above the 0.902 obtained by calling every transaction licit, which shows why accuracy is misleading on this problem.

## Reference

Weber, M., Domeniconi, G., Chen, J., Weidele, D.K.I., Bellei, C., Robinson, T. and Leiserson, C.E. (2019) 'Anti-money laundering in Bitcoin: experimenting with graph convolutional networks for financial forensics', KDD '19 Workshop on Anomaly Detection in Finance. https://arxiv.org/abs/1908.02591
