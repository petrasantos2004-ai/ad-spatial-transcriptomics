# Spatial transcriptomics of the prefrontal cortex in Alzheimer's disease

Stereo-seq measures gene expression while keeping track of where in the tissue each measurement came from, so the cortical layers stay visible in the data. This project builds a StereoPy workflow for human prefrontal cortex sections and asks whether it recovers the laminar structure and the differences between normal aging and Alzheimer's disease.

Course project for BIMI 7500 (Genomic Sequencing and Omics Data Analysis) at Tulane University, 2026.

## Data

Public Stereo-seq data from Gong et al., *Stereo-seq of the prefrontal cortex in aging and Alzheimer's disease*, Nature Communications 2025, under GEO accession [GSE269906](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE269906). The expression files are large and are not included here.

The notebook in this repository runs on section B01809A3 (normal aging), at bin size 50.

## Workflow

Quality control, filtering, normalization, highly variable genes, PCA, a spatial neighbor graph, Leiden clustering, UMAP, and marker genes for each cluster.

Starting from 123,842 bins and 42,301 genes, filtering on at least 200 genes per bin and under 15% mitochondrial reads leaves 117,418 bins and 36,759 genes. Leiden clustering gives nine clusters.

![Spatial clusters](figures/spatial_clusters.png)

## What came out

The clusters separate cleanly in space and line up with broad tissue compartments rather than with cortical layers:

| Cluster | Provisional label | Among its top markers |
|---|---|---|
| 1, 9 | Oligodendrocyte / white matter | CRYAB, CLDN11, MBP-related |
| 2 | Vascular / endothelial | CLDN5, ENG |
| 3, 4 | Neuron-enriched | KCNIP4, SLC1A2, CSMD1 |
| 5 | Perivascular / immune | |
| 6 | Vascular smooth muscle | |
| 7 | Astrocyte-rich | AQP4 |
| 8 | Glial / mixed | |

**The layer markers did not separate.** Of the six markers the original paper uses for layers (AQP4, HPCAL1, PVALB, PCP4, KRT17, MBP), only AQP4 reaches the top 50 of any cluster, and all six are present in the data. At bin 50 each bin mixes several cells, and clustering on expression alone groups cells by type rather than by layer, so recovering layers would need the spatially constrained clustering the paper used. The labels in the table are provisional and read off marker genes by hand.

Only one section was analysed, so the comparison across disease stages that the project was designed around is still open.

## Layout

| Folder | Contents |
|---|---|
| `notebooks/` | The StereoPy workflow for section B01809A3 |
| `figures/` | Quality control plots, UMAP and spatial clusters |
| `results/` | Provisional cluster annotations |
| `report/` | The methodology report, covering the full three-section design |

## Running it

```bash
pip install -r requirements.txt
```

StereoPy wants its own environment and Python 3.8. Download the `.gef` files from GEO into a `data/` folder, then run the notebook. PCA and clustering took about 15 minutes per section on a laptop.

## Authors

Shuang Li, Petra Dos Santos and Jada Brumfield, Tulane University School of Medicine.
