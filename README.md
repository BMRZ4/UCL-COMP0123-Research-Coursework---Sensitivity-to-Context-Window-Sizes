# How Does Context Window Size Affect Word Co-occurrence Networks?

COMP0123 — Complex Networks and Online Social Networks (2026/27), University College London

## Research question

Is the construction of word co-occurrence networks sensitive to the size of the context window, in terms of network properties and linguistic community structure?

This project investigates how changing the context window radius alters the structure of networks constructed from written English. It compares six networks built from the same corpus and vocabulary, then uses randomised controls and robustness checks to distinguish changes associated with window size from those associated with increasing connectivity.

## Data and network construction

The analysis uses the Brown Corpus through [NLTK](https://www.nltk.org/), selecting four genres: news, academic writing (`learned`), fiction and government. After preprocessing, the corpus contains 183 documents, 19,255 sentences and 347,161 cleaned word tokens.

- Nodes: the 2,000 most frequent eligible words, excluding English stopwords in the primary analysis.
- Edges: undirected, unweighted links between distinct vocabulary words occurring within a given positional distance in the same sentence at least twice.
- Context window radii: 1, 2, 3, 5, 10 and 20.
- Primary co-occurrence threshold: 2. A threshold of 1 and stopword inclusion are examined as supplementary robustness checks.

The notebook downloads the required Brown Corpus, stopword list and universal POS tagset automatically when they are not already available. The repository includes the derived network data, rather than requiring a separate copy of the raw corpus.

## Methods

The analysis covers network connectivity, degree distributions, clustering, shortest paths, degree assortativity, Fast Modularity community detection, Pair-Jaccard partition similarity and linguistic validation using genre and part-of-speech (POS) labels. Representative words are ranked by degree within their respective communities.

Density-matched networks, Erdős–Rényi random networks, degree-preserving rewiring and shuffled-text networks are used as controls. Additional checks examine input-order stability, five stratified 80% document subsamples, stopword inclusion and the co-occurrence threshold.

## Repository structure

```text
.
├── Notebook_BMRZ4.ipynb           # Complete analysis with saved outputs
├── README.md
├── requirements.txt               # Analysis dependencies
└── results/                       # Export from the completed run
    ├── configuration.json         # Experimental settings and package versions
    ├── data/                      # Vocabulary, labels, metrics, partitions and replicates
    ├── graphs/                    # Node lists and network edge lists
    ├── figures/                   # Six main figures and one supplementary figure
    └── tables/                    # Eight exported result and appendix tables
```

Selected files in `results/`:

- [Node list](results/graphs/nodes.csv) and [primary network edge lists](results/graphs/).
- [Vocabulary and linguistic labels](results/data/03_vocabulary.csv).
- [Community memberships](results/data/07_community_memberships.csv) (community identifiers in the exported CSV are zero-based; presented community numbers start at 1).
- [Random network replicate results](results/data/12_random_network_replicates.csv).
- [Final sensitivity decisions](results/tables/Table_06_sensitivity_decisions.csv).
- [Experimental configuration](results/configuration.json).

## How to reproduce the analysis

The completed run used Python 3.13.18. The recorded direct package versions are listed in `requirements.txt` and `results/configuration.json`. IPython is required for notebook output display; its exact version was not recorded.

### Google Colab

1. Download `Notebook_BMRZ4.ipynb` and `requirements.txt` from the repository.
2. Open the notebook in Google Colab and upload `requirements.txt` to the Colab session using the Files panel.
3. If necessary, install the recorded dependencies in a separate code cell:

   ```python
   %pip install -r /content/requirements.txt
   ```

   Restart the runtime if prompted.
4. Run all notebook cells in order, from the setup through the results export.

### Local Jupyter environment

With Python and a Jupyter-compatible environment available, download or clone the repository, open a terminal in its root directory, and install the dependencies:

```bash
python -m pip install -r requirements.txt
```

Open `Notebook_BMRZ4.ipynb` in JupyterLab, Jupyter Notebook or VS Code and execute the cells sequentially. Internet access is required for the initial NLTK data download if the resources are not already installed.

### Reproducibility settings and outputs

The full analysis uses seed 42, 20 random replicates per model and window radius (240 ER and degree-preserving simulations in total), five shuffled corpora, five stratified document subsamples, up to 500 sampled shortest-path sources and five successful swaps per edge for each degree-preserving network. The run may take substantial time.

Each new execution creates a timestamped folder under `COMP0123_results/` containing the configuration, data, graph files, figures and tables, and produces a ZIP archive. The `results/` directory in this repository contains the completed submission run. Exported CSVs retain numerical precision; displayed tables use rounded values.

## Main findings

| Dimension | Sensitivity established? |
| --- | --- |
| Network topology | Yes |
| Community structure | Not established |
| Linguistic relevance | Not established |

The primary networks become more connected as the context window widens. Clustering meets the adopted practical sensitivity criteria, whereas the evidence for community structure and linguistic relevance does not meet all required criteria. These conclusions are specific to the corpus, network construction and descriptive evaluation rules used in this project.

## Data source

Brown Corpus, accessed through the Natural Language Toolkit (NLTK). The dataset is downloaded by the notebook, and its original terms apply. This repository is provided for coursework assessment and reproducibility.
