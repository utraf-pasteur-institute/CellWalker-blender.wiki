# Study Case: Assessing Granule Cell Tunneling Connections at Postnatal Days 0, 3, and 7

In this study case, we employed Cellwalker to conduct a morphological analysis of a novel tunneling connection that was recently identified in our laboratory, as detailed in the paper titled  ["3D reconstruction of the cerebellar germinal layer reveals tunneling connections between developing granule cells"](https://www.science.org/doi/10.1126/sciadv.adf3471). These connections were analyzed in the External Granular Layer (EGL) of the developing cerebellum in a seven-day-old mouse. In order to enhance our understanding of these connections during crucial stages of cerebellar development, here we provided additional insights into these connections at earlier developmental stages, specifically at postnatal days 0 and 3.

## 1. Segmentation and object reconstruction

The datasets for P3 and P7 in this research were sourced from the medial section of the cerebellar vermis in unsexed CD1 wild-type mice pups, which were originally published and can be accessed online at [Wilson et al. 2019](https://bossdb.org/project/wilson2019). Posteriorly, the data was segmented manually using [VAST (Volume Annotation and Segmentation Tool)](https://lichtman.rc.fas.harvard.edu/vast/) (Berger et al. 2018). We segmented a pair of connected cells for each volume P0, P3 and P7. The exportation in .obj files was done at a MIP3 level using  VastTools.

<p align="center">
  <img src="https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/50b10b94-20c3-4f3e-bf99-26fb1a19d03b" alt="Caption for the picture." width="982">
</p>

*Manual Segmentation of P0 using VAST*

## 2. Morphological Analysis
The morphological analysis was performed in Blender by making use of Cellwalker, objects were imported using "import objects" Cellwalker's subtool. 

### 2.1 Intercellular Connection Analysis

To investigate the diversity of interconnections among cerebellar granule cell pairs at different developmental stages (P0, P3, and P7), we applied a cross-sectional analysis approach to these interconnected pairs. This method allowed us to gain insights into the structural characteristics and variations of the interconnections across these critical time points in cerebellar development.

<p align="center">
   <img width="982" alt="ICs-crossection" src="https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/2652d645-3a3c-40c2-855e-99c925791d8f">
</p>

*Cross-sectional analysis of interconenction in P0 using an step = 0.05 nm in Cellwalker*

Subsequently, we employed the ```skeletonize``` tool to trace a central line through the interconnection's centerpoints. This generated an output that could be effectively utilized with the ```Dijkstra distance``` tool to determine the length of the interconnection. Alternatively, users could make use of the ```Straight distance``` tool for this purpose. This approach offered significant advantages over traditional serial viewers, as interconnections often traverse multiple slices and cannot be fully appreciated from a single cross-section.

<p align="center">
   <img width="982" alt="distance-ics-skeleton" src="https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/c41e9cfa-c947-42e0-8fc0-39526272881e">
</p>

*Distance Analysis by using skeletonization of Cellwalker*

### 2.2 Protrusion Analysis

In the previous[study](https://www.science.org/doi/10.1126/sciadv.adf3471), we noted that certain IC-connected granule cells (GCs) within the inner external granular layer (iEGL) exhibited exceptionally long protrusions, extending up to 30 μm in length. This observation prompted us to explore the possibility that ICs, assuming their origin during cell division, could maintain their connections for an extended period after mitosis concludes. To stydy this phenomenon further, we employed the ```Cross-section Tool``` and ```Distances``` tools to scrutinize these protrusions within our interconnected cell pairs. Our objective was to discern the nature of these protrusions (whether they resembled lamellipodia or filopodia) and estimate the time required for their growth and development. 

<p align="center">
   <img width="982" alt="crossection-protrustions" src="https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/dc684694-be02-4c66-bec9-30d41a00df54">
</p>

*Cross-sectional analysis of protrusions in P0 using an step = 0.05 nm in Cellwalker*

<p align="center">
   <img width="982" alt="image" src="https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/029b93ed-5d37-42ab-bf45-447ae36a41ff">
</p>

*Distance analysis of protrusions in P0 using Cellwalker*

### 2.3 Intracellular Components Analysis

In addition, the paper highlights that during cell division, mitotic cells display a Golgi apparatus that is broken into smaller parts scattered throughout the cell. To better understand and quantify this observation, we implemented a straightforward method. This method selects a random point within the Golgi, identifies the centrosome of the cell's nucleus, and then calculates the angle between these two points and all other points within the Golgi. This angle measurement helps us assess the distribution of Golgi fragments in relation to the nucleus, providing valuable insights into cellular organization during mitosis. For this step we make use of ```Angular Distrbution```

<p align="center">
   <img width="982" alt="image" src="https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/72ae65f3-ad26-488f-803b-51b0ca375afb">
</p>

*Surface and Volume of intracellular conmponents in P0 using Cellwalker*


<p align="center">
   <img width="982" alt="image" src="https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/1b0f3dd4-057c-4cae-9a75-61f1c5b6bdcf">
</p>

*Angular distribution of Golgi around the nucleus in P0 using Cellwalker*


<p align="center">
  <img width="618" alt="image" src="https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/c6847324-b7d7-4591-b7a3-118b4cd4b0d5">
</p>

*Intracellular component distribution between Cellwalker and using a serial image viewer*


## 3. Results

### 3.1. Incertonection Analysis 

The previous study found that interconnection lengths in mitotic cells ranged from 1.3 to 2.25 μm, whereas in migrating cells, they were slightly longer, falling between 1.85 and 2.6 μm, suggesting that ICs can extend over greater distances in migrating cells compared to mitotic ones. Additionally, the diameter of connections in mitotic cells was larger, measuring between 0.85 and 1.082 μm, while in migrating cells, it was slightly smaller, ranging from 0.604 to 0.789 μm. 


| Measurement                       | P0     | P3     | P7     |
|-----------------------------------|--------|--------|--------|
| Connection Length                 | 6.24 μm| 1.58 μm| 2.32 μm|
| Connection Diameter (Average)     | 0.62 μm| 0.80 μm| 0.64 μm|



P0: 
Object name	Surface area	Volume
Segment__0001_Cell2	471.4051618	58.34924964
Segment__0002_Nuclei_2	172.6175185	94.36790273
Segment__0006_Nuclei_1	194.1598799	100.3960812
Segment__0008_Golgi_2	14.15677955	0.365048327
Segment__0009_Golgi_1	9.450310286	0.295531511
Segment__0004_Cell1.002	670.1624914	84.36082585


Connection length: 6.24 um
Connection diameter (average of major axis value along cross-sections) 0.62 um

Cell1

Golgi distribution
Mean 26.28 
Std 14.47

Protrusion lengths
Calculated using the example provided on the github

Lamellipodia: 11.71 um
Filopodia: 9.94 um

Cell 2


Protrusion lengths
Calculated using the example provided on the github
Lamellipodia: 6.38 um
Filopodia: No present

Golgi distribution
Mean 22.65
Std 15.31

P3: 
Connection length: 1.58
Connection diameter (average of major axis value along cross-sections) 0.80

Object name	Surface area	Volume
Segment__0001_Cell1_	662.3689436	89.55619348
Segment__0002_Cell1_.Nuclei_1	196.7472317	97.85052382
Segment__0003_Cell1_.Cell_2	713.0844669	86.71656801
Segment__0004_Cell1_.Cell_2.Nuclei_2	204.9371815	103.8817557
Segment__0005_Cell1_.TNT	6.273187868	0.477652521
Segment__0006_Cell1_.Golgi_C1	11.20271208	0.408482947
Segment__0007_Cell1_.Centrosome_C1	0.479960734	0.013731866
Segment__0008_Cell1_.Cell_2.Centrosome_C1	0.52751811	0.018275829
Segment__0009_Cell1_.Cell_2.Golgi_C1	10.82719436	0.638022042


Cell1

Golgi distribution
Mean 7.64
Std 3.77

Protrusion lengths
Calculated using the example provided on the github
12.50 um

Cell 2

Protrusion lengths
9.51 um 
9.21 um

Calculated using the example provided on the github

Golgi distribution
Mean 2.40
Std 1.18


P7:
Connection length: 2.32 um
Connection diameter (average of major axis value along cross-sections) 0.64 um

Cell1

Golgi distribution
Mean 94.2616
Std 39.8024

Protrusion lengths
Calculated using the example provided on the github
24.0401553
11.8789614

Cell 2

Protrusion lengths
Calculated using the example provided on the github
22.2742206
12.7061445
25.5463627

Golgi distribution
Mean 33.8079
Std 17.0051




|   Stage   | Organelle  | Cell  | Surface Area (μm²) | Volume (μm³)  |
|:---------:|------------|-------|----------------------|----------------|
|    P0     | Cell       |   1   | 670.16               | 84.36          |
|    P0     | Cell       |   2   | 471.41               | 58.35          |
|    P0     | Golgi      |   1   | 9.45                 | 0.30           |
|    P0     | Golgi      |   2   | 14.16                | 0.37           |
|    P0     | Nuclei     |   1   | 194.16               | 100.40         |
|    P0     | Nuclei     |   2   | 172.62               | 94.37          |


|   Stage   | Organelle  | Cell  | Surface Area (μm²) | Volume (μm³)  |
|:---------:|------------|-------|----------------------|----------------|
|    P3     | Cell       |   1   | 662.37               | 89.56          |
|    P3     | Cell       |   2   | 713.08               | 86.72          |
|    P3     | Golgi      |   1   | 11.20                | 0.41           |
|    P3     | Golgi      |   2   | 10.83                | 0.64           |
|    P3     | Nuclei     |   1   | 196.75               | 97.85          |
|    P3     | Nuclei     |   2   | 204.94               | 103.88         |



**References**

Berger, D. R., Seung, H. S., & Lichtman, J. W. (2018). VAST (Volume Annotation and Segmentation Tool): Efficient manual and semi-automatic labeling of large 3D image stacks. Frontiers in Neural Circuits, 12. https://doi.org/10.3389/fncir.2018.00088
