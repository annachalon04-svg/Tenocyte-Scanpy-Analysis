# How closely do tendon cells made from stem cells resemble primary human tenocytes?

A single-cell RNA sequencing analysis in Python with [Scanpy](https://scanpy.readthedocs.io).

**[Open the notebook](Tenocyte_project_notebook.ipynb)**: all the results are saved in it, so nothing needs to be run.

## The question

Tenocytes, the cells of tendons, are hard to grow in the lab. Nakajima et al. (2021) made tenocyte-like cells from human induced pluripotent stem cells (iPSCs), as a possible treatment for tendon injuries. This project reanalyses their public data to test:

- how closely the cells resemble primary human tenocytes at each stage of differentiation;
- whether some cells become a different cell type.

## Main results

1. **The cells switch on key tendon genes.** Stem cell genes fade early, and *SCX* is found in 84% to 97% of the cells at the final stages (syndetome).
2. **They do not closely match the primary tenocytes.** The syndetome stages score 0.52 to 0.55 (Spearman correlation across 2,000 genes). For comparison, the undifferentiated stem cells already score 0.45, and the reference compared with itself scores 0.95. The final stages are therefore only slightly closer to the reference than the starting cells are. Most syndetome cells also express cartilage genes.
3. **Some cells leave the tendon path.** 39% of the somite cells and 63% of the sclerotome cells look like nerve-type cells. These cells also stay separate when the data are clustered again with a different method, scVI (agreement between the two sets of clusters: 0.95, where 1 means identical).

![UMAP of all the cells, coloured by stage and by cluster](umap.png)

*Map of the 11,766 cells kept, coloured by stage (top) and by cluster (bottom).*

![Expression of stem cell genes and tendon genes at each stage](key_genes.png)

*Mean expression of stem cell genes (left) and tendon genes (right) at each stage.*

## The analysis

| Step | What is done | Method |
|:---|:---|:---|
| 1. Load the data | Nine samples: eight stages and a reference | Scanpy |
| 2. Cell calling | Separate cells from empty droplets | EmptyDrops (R) |
| 3. Quality control | Remove damaged cells, pieces of cells and doublets | Scanpy, Scrublet |
| 4. Combine and normalise | Make the cells comparable | Scanpy |
| 5. Clustering | Group similar cells | PCA, Leiden, UMAP |
| 6. Identify the cell types | Name each group from its genes | Wilcoxon test, GeneCards, known markers |
| 7. Follow key genes | Compare the stages | Average expression and share of cells |
| 8. Compare with primary tenocytes | Score each stage against the reference | Spearman correlation |
| 9. Check the clusters | See whether a second method finds the same groups | scVI, adjusted Rand index |

## Limitations

- There is only one sample per stage.
- The primary tenocytes were grown in the lab, and only 268 passed quality control.
- Some cut-offs and the names of the clusters are my own judgement.
- scVI uses the same cells and genes as the first clustering, so it checks the method and not the biology. In two other training runs, the agreement was 0.84 and 0.92, and some neighbouring clusters partly merged.
- Similar gene expression would not prove that the cells work like tenocytes.

## Run it yourself

1. Open the notebook in [Google Colab](https://colab.research.google.com) (*File > Open notebook > GitHub*).
2. Choose a GPU under *Runtime > Change runtime type*. This makes step 9 much faster.
3. Choose *Runtime > Run all*.

The data are downloaded from GEO ([GSE156753](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE156753)). They are not stored in this repository.

## Use of AI tools

ChatGPT helped with early planning and code. Claude helped to review the method, restructure the notebook, write its code, interpret the results, find sources and draft parts of the text. It also carried out the two other scVI training runs mentioned in the limitations.

## Data and main references

- Nakajima, T. et al. (2021). Grafting of iPS cell-derived tenocytes promotes motor function recovery after Achilles tendon rupture. *Nature Communications*, 12, 5012. [doi.org/10.1038/s41467-021-25328-6](https://doi.org/10.1038/s41467-021-25328-6)
- Wolf, F. A., Angerer, P. and Theis, F. J. (2018). SCANPY: large-scale single-cell gene expression data analysis. *Genome Biology*, 19, 15. [doi.org/10.1186/s13059-017-1382-0](https://doi.org/10.1186/s13059-017-1382-0)
- Lun, A. T. L. et al. (2019). EmptyDrops: distinguishing cells from empty droplets in droplet-based single-cell RNA sequencing data. *Genome Biology*, 20, 63. [doi.org/10.1186/s13059-019-1662-y](https://doi.org/10.1186/s13059-019-1662-y)
- Lopez, R. et al. (2018). Deep generative modeling for single-cell transcriptomics. *Nature Methods*, 15, 1053-1058. [doi.org/10.1038/s41592-018-0229-2](https://doi.org/10.1038/s41592-018-0229-2)

The full list of references is at the end of the notebook.

**Anna Chalon**, 2026
