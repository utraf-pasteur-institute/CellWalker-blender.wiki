# Study Case: Assessing Granule Cell Tunneling Connections at Postnatal Days 0, 3, and 7

In this study case, we employed Cellwalker to conduct a morphological analysis of novel tunneling connections that were recently identified in our laboratory, as detailed in the paper titled  [3D reconstruction of the cerebellar germinal layer reveals tunneling connections between developing granule cells](https://www.science.org/doi/10.1126/sciadv.adf3471) (Cordero et al. 2023). These connections were analyzed in the External Granular Layer (EGL) of the developing cerebellum in a seven-day-old mouse. While the detailed study is published in the article mentioned above, we have prepared this case study as an example of morphological characterization of granule cells in the EGL of a mouse cerebellum at postnatal days 0, 3 and 7 using CellWalker. The aim of this example is to showcase how CellWalker-blender can provide quantitative insights for real-world data.

## 1. Segmentation and object reconstruction

The datasets for P3 and P7 in this research were sourced from the medial section of the cerebellar vermis in unsexed CD1 wild-type mice pups, which were originally published and can be accessed online at [Wilson et al. 2019](https://bossdb.org/project/wilson2019). The P0 dataset was obtained as provided by Cordero et al. 2023 (https://www.science.org/doi/10.1126/sciadv.adf3471). The data was segmented manually using [VAST (Volume Annotation and Segmentation Tool)](https://lichtman.rc.fas.harvard.edu/vast/) (Berger et al. 2018). We segmented a pair of connected cells from each volume (dataset) P0, P3 and P7. The exportation in .obj files was done at a MIP3 level using VastTools.

<p align="center">
  <img src="https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/50b10b94-20c3-4f3e-bf99-26fb1a19d03b" alt="Caption for the picture." width="982">
</p>

*Manual Segmentation of P0 using VAST*

## 2. Morphological Analysis
The morphological analysis was performed in Blender by making use of CellWalker. Objects (.obj files) of various cells and organelles were imported using "import objects" tool of the CellWalker. 

### 2.1 Intercellular Connection Analysis

To investigate the diversity of interconnections between cerebellar granule cell pairs at different developmental stages (P0, P3, and P7), we applied a cross-sectional analysis approach to these interconnected pairs. This method allowed us to gain insights into the structural characteristics and variations of the interconnections across these critical time points in cerebellar development.

<p align="center">
   <img width="982" alt="ICs-crossection" src="https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/2652d645-3a3c-40c2-855e-99c925791d8f">
</p>

*Cross-sectional analysis of interconenction in P0 using an step = 0.05 nm in Cellwalker*

Subsequently, we employed the ```skeletonize``` tool to trace a central line through the interconnection. The ```Dijkstra distance``` tool was then used to determine the length of the interconnection along the skeleton. Alternatively, it is also possible to make use of the ```Straight distance``` tool for this purpose. This approach offered significant advantages over traditional serial viewers, as interconnections often traverse multiple slices and their length in 3D cannot be fully appreciated from single cross-sections.

<p align="center">
   <img width="982" alt="distance-ics-skeleton" src="https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/c41e9cfa-c947-42e0-8fc0-39526272881e">
</p>

*Distance Analysis by using skeletonization of Cellwalker*

### 2.2 Protrusion Analysis

In the previous[study](https://www.science.org/doi/10.1126/sciadv.adf3471), we noted that certain IC-connected granule cells (GCs) within the inner external granular layer (iEGL) exhibited exceptionally long protrusions, extending up to 30 μm in length. This observation prompted us to explore the possibility that ICs, assuming their origin during cell division, could maintain their connections for an extended period after mitosis concludes. To study this phenomenon further, we employed the ```Cross-section Tool``` and ```Distances``` tools to investigate these protrusions within our interconnected cell pairs. Our objective was to discern the nature of these protrusions (whether they resembled lamellipodia or filopodia). 

<p align="center">
   <img width="982" alt="crossection-protrustions" src="https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/dc684694-be02-4c66-bec9-30d41a00df54">
</p>

*Cross-sectional analysis of protrusions in P0 using an step = 0.05 nm in CellWalker*

<p align="center">
   <img width="982" alt="image" src="https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/029b93ed-5d37-42ab-bf45-447ae36a41ff">
</p>

*Distance analysis of protrusions in P0 using CellWalker*

### 2.3 Intracellular Components Analysis

During cell division, mitotic cells display a Golgi apparatus that is broken into smaller parts scattered throughout the cell. CellWalker provides a simple tool called ```Angular Distrbution``` to better understand and quantify this observation. This method selects a random point (R) within the Golgi, identifies the centroid of the cell's nucleus (C). Next, it calculates the angles subtended by point R and all other points (P) within the Golgi at the point C (centroid of the nucleus). Finally, it provides an average of all these angle measurements and the standard deviation for the Golgi apparatus. This angle measurement represents the distribution of Golgi fragments in relation to the center of the nucleus, providing valuable insights into organization of the Golgi apparatus during mitosis.

<p align="center">
   <img width="982" alt="image" src="https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/72ae65f3-ad26-488f-803b-51b0ca375afb">
</p>

*Surface and Volume of intracellular conmponents in P0 using CellWalker*


<p align="center">
   <img width="982" alt="image" src="https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/1b0f3dd4-057c-4cae-9a75-61f1c5b6bdcf">
</p>

*Angular distribution of Golgi around the nucleus in P0 using CellWalker*


<p align="center">
  <img width="618" alt="image" src="https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/c6847324-b7d7-4591-b7a3-118b4cd4b0d5">
</p>

*Intracellular component distribution between CellWalker and using a serial image viewer*


## 3. Results

### 3.1. Intercellular Connection Analysis 

Following are some of the results obtained from morphological characterization of the interconnected granule cells from P0, P3 and P7 datasets. While this example study is limited by the number of samples, it shows the potential of the CellWalker to produce biologically relevant insights such as those described by Cordero et al. 2023 (https://www.science.org/doi/10.1126/sciadv.adf3471). The quantifications presented below aim to display calculations of biologically important aspects of cells and intracellular organelles. 


* Interconnection Analysis

| Stage | Connection Length (um) | Connection Diameter (Average) (um) |
|-------|------------------------|------------------------------------|
| P0    | 6.24                   | 0.62                               |
| P3    | 1.57                   | 0.80                               |
| P7    | 2.31570784             | 0.640586644                        |

### 3.2. Protrusion Analysis 

* Protrusion Analysis

| Stage | Cell 1 Protrusion Lengths (um) | Cell 2 Protrusion Lengths (um) |
|-------|---------------------------------|---------------------------------|
| P0    | 11.71, 9.94                     | 6.38                            |
| P3    | 12.50                           | 9.51, 9.21                      |
| P7    | 24.04, 11.88                    | 22.27, 12.71, 25.54             |


### 3.3. Intracellular Components Analysis 


* Golgi Distribution

| Stage | Cell | Mean    | Std.    |
|-------|------|---------|---------|
| P0    | 1    | 26.28   | 14.47   |
|       | 2    | 22.65   | 15.31   |
| P3    | 1    | 7.64    | 3.77    |
|       | 2    | 2.40    | 1.18    |
| P7    | 1    | 94.2616 | 39.8024 |
|       | 2    | 33.8079 | 17.0051 |


* Surface and Volumes 

|   Stage   | Organelle  | Cell  | Surface Area (μm²)   | Volume (μm³)   |
|:---------:|------------|-------|----------------------|----------------|
|    P0     | Cell       |   1   | 670.16               | 84.36          |
|    P0     | Cell       |   2   | 471.41               | 58.35          |
|    P0     | Golgi      |   1   | 9.45                 | 0.30           |
|    P0     | Golgi      |   2   | 14.16                | 0.37           |
|    P0     | Nuclei     |   1   | 194.16               | 100.40         |
|    P0     | Nuclei     |   2   | 172.62               | 94.37          |


|   Stage   | Organelle  | Cell  | Surface Area (μm²)   | Volume (μm³)   |
|:---------:|------------|-------|----------------------|----------------|
|    P3     | Cell       |   1   | 662.37               | 89.56          |
|    P3     | Cell       |   2   | 713.08               | 86.72          |
|    P3     | Golgi      |   1   | 11.20                | 0.41           |
|    P3     | Golgi      |   2   | 10.83                | 0.64           |
|    P3     | Nuclei     |   1   | 196.75               | 97.85          |
|    P3     | Nuclei     |   2   | 204.94               | 103.88         |


|   Stage   | Organelle  | Cell  | Surface Area (μm²)   | Volume (μm³)   |
|:---------:|------------|-------|----------------------|----------------|
|    P7     | Cell       |   1   | 454.91               | 177.65         |
|    P7     | Cell       |   2   | 492.72               | 208.35         |
|    P7     | Golgi      |   1   |  15.93               |   0.99         |
|    P7     | Golgi      |   2   |  14.11               |   1.04         |
|    P7     | Nuclei     |   1   | 190.17               |  98.29         |
|    P7     | Nuclei     |   2   | 202.48               | 101.94         |



**References**

Berger, D. R., Seung, H. S., & Lichtman, J. W. (2018). VAST (Volume Annotation and Segmentation Tool): Efficient manual and semi-automatic labeling of large 3D image stacks. Frontiers in Neural Circuits, 12. https://doi.org/10.3389/fncir.2018.00088

Cordero Cervantes D, Khare H, Wilson AM, Mendoza ND, Coulon-Mahdi O, Lichtman JW, Zurzolo C. 3D reconstruction of the cerebellar germinal layer reveals tunneling connections between developing granule cells. Sci Adv. 2023 Apr 5;9(14):eadf3471. doi: 10.1126/sciadv.adf3471. Epub 2023 Apr 5. PMID: 37018410; PMCID: PMC10075961.