# Groundwater Hydrochemistry — Self-Organizing Map (SOM) Analysis

This project applies a **Self-Organizing Map (SOM)**, an unsupervised neural network technique, to explore patterns and groupings in groundwater quality data collected from 30 sampling points (K1–K30). The SOM reduces 13 hydrochemical variables into a 2D map, making it possible to visualize how samples relate to one another and which chemical parameters drive those relationships.

## Project Overview

Groundwater chemistry datasets often contain many correlated variables (major ions, trace metals, nutrients), making it difficult to identify patterns using traditional statistics alone. A SOM addresses this by training a grid of neurons to represent the structure of the data, then allowing each sample to "map" onto the neuron most similar to it.

This analysis produces:

- **Component planes** — one hexagonal map per chemical parameter, showing where in the SOM grid that parameter is most/least intense. Comparing planes side-by-side reveals which variables co-vary.
- **U-Matrix** — a map of distances between neighbouring neurons, used to identify natural cluster boundaries.
- **Sample hit map** — shows exactly which neuron each sample (K1–K30) was assigned to, revealing groups of chemically similar samples.
- **Cluster map** — applies K-means clustering to the trained SOM neurons to partition the map into a small number of hydrochemical groups (facies).

## Data

`PRINCESOM.xlsx` contains 30 groundwater samples with the following parameters:

| Category | Parameters |
|---|---|
| Major cations | Ca, Mg, Na, K |
| Major anions | Cl, HCO₃, SO₄, NO₃ |
| Trace metals | Zn, Mn, Fe, Pb, Cr |

All concentrations are in mg/L.

## Methodology

1. **Preprocessing** — Data is standardized (zero mean, unit variance) using `StandardScaler` so that all variables contribute equally regardless of their original concentration ranges.
2. **SOM training** — A 5×4 hexagonal-topology SOM is trained using the [MiniSom](https://github.com/JustGlowing/minisom) library with a Gaussian neighbourhood function.
3. **Visualization** — Component planes, U-matrix, and hit maps are rendered as hexagonal grids using `matplotlib`.
4. **Clustering** — K-means is applied to the trained neuron weight vectors to group the SOM grid into hydrochemical clusters, which are then mapped back to the original samples.

## Repository Contents

```
.
├── PRINCESOM.xlsx              # Raw groundwater chemistry data (30 samples × 13 variables)
├── SOM_analysis_notebook.ipynb # Jupyter notebook — full analysis pipeline
├── requirements.txt            # Python dependencies
├── outputs/
│   ├── SOM_component_planes.png
│   ├── SOM_umatrix_hitmap.png
│   └── SOM_cluster_map.png
└── README.md
```

## How to Run

1. Clone this repository:
   ```bash
https://github.com/Prince-Nyame/PROJECT.git
   cd groundwater-som-analysis
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Open the notebook:
   ```bash
   jupyter notebook SOM_analysis_notebook.ipynb
   ```

4. Run all cells in order (**Kernel → Restart & Run All**). All settings (grid size, colormap, number of clusters) can be adjusted in **Cell 2**.

## Key Results

- The SOM achieved a quantization error of **~1.15**, indicating a good fit to the standardized data.
- Sample **K4** consistently mapped to its own isolated neuron, reflecting an exceptionally high mineralization signature (elevated Ca, Mg, Na, Cl).
- A cluster of samples (**K9, K17, K24, K30**) shared a single neuron, suggesting these sites have very similar, relatively dilute hydrochemical profiles.
- Three K-means clusters were identified across the SOM grid, broadly separating samples into low-, moderate-, and high-mineralization groups.

## Tools & Libraries

- Python 3
- [MiniSom](https://github.com/JustGlowing/minisom) — SOM implementation
- pandas, numpy — data handling
- scikit-learn — standardization and K-means clustering
- matplotlib — visualization

## Author

Prince

## License
