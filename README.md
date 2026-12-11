# Remote Sensing Project
![Project Banner](./Assets/Edited_Renders/data_visualization.jpg)
## About the Project 
This project uses Sentinel-2 L2A composite bands, OpenTopography digital elevation models (DEMs), and Dynamic World V1 land cover labels. The goal was to understand August NDVI changes between 2024, 2025, and 2026 using change statistics and machine learning clustering. The initial area of interest (AOI) lies in the Vancouver area, and its bounds include the UBC campus and neighbour Bowen Island. All data preprocessing and statistical analyses were executed in Python and documented within reproducible Jupyter Notebooks. The datasets come from Google Earth Engine and OpenTopography (see [Citations](#data-citations)). I visualized datasets in Blender 3D to explore science communication, marketing, and technological art.

## Environment Setup and Dependencies:
### Corbel Spatial Geospatial Wheels Index
The wheels index was used as a supplement for missing dependencies after installing GDAL and osgeo libraries with pip. See the linked source.   
**GitHub**: [Corbel Spatial Wheels](https://github.com/corbel-spatial/geospatial-wheels-index)

### Google Earth Engine
Harmonized Sentinel-2 L2A products were queried from Google Earth Engine (GEE) for efficient data cleaning, pixel masking, and data export. This simplified batch processing for composites and avoided the extra cleaning Copernicus Browser data requires (e.g. bottom-of-atmosphere (BOA) reflectance and offsets). I masked the data with scene classification layers (SCL) before export, then saved the composites as GeoTIFFs in Google Drive. I also used GEE to practice writing queries and authenticating for batch processing, instead of working with large Copernicus Browser downloads. See [`earth_engine_data.ipynb`](earth_engine_data.ipynb.ipynb) for Sentinel-2 L2A and Dynamic World V1 queries.

### Python Libraries 
- **Geospatial & Remote Sensing**: affine, rasterio, GDAL (via osgeo), pyproj, shapely, affine, earthengine-api (ee)
- **Data Analysis & Machine Learning**: numpy, pandas, scipy, scikit-learn 
- **Visualization**: matplotlib, seaborn
- **API & Notebook Utilities**: requests, ipython, itertools

## Data Workflow
### Python Data Preparation and Cleaning
GeoTIFFs in [`Datasets`](Datasets) were read using rasterio to retrieve band data and metadata (i.e. NoData values, bounds, resolution, and coordinate reference systems (CRS)). I converted NoData values to NaN, used the 10 m Sentinel-2 L2A grid as the reference grid for reprojection, and cropped the data to match the DEM AOI. I calculated slope from the DEM with GDAL. I automated the Sentinel loading to handle multiple rasters, using dictionaries to store metadata and band-level data, and plotted each dataset with matplotlib as a validation check. See [`data_cleaning.ipynb`](data_cleaning.ipynb) section **Data Cleaning** for full workflow. 

### K-means and Statistical Analysis
Preliminary statistics were computed for NDVI, elevation, and slope under a shared validity pixel mask, using NumPy and SciPy to examine distributions, anomalies, and Pearson correlations between datasets. I then compared the August NDVI composites from 2024 to 2026 under a separate shared validity mask. I quantified change by counting the pixels whose NDVI change exceeded set thresholds, shown in NDVI difference plots, and tabulated the results in pandas DataFrames for quick reference. See [`data_cleaning.ipynb`](data_cleaning.ipynb) section **Temporal NDVI Change Statistics**.

The unsupervised K-means clustering algorithm was implemented in two ways. First, I clustered NDVI alone for each composite year to visualize how the clusters change between 2024-2026. Second, I ran K-means on a combined feature set of NDVI, elevation, and slope to see how terrain relates to NDVI patterns. See [`data_cleaning.ipynb`](data_cleaning.ipynb) sections **K-Means Clustering and Correlation** and **K-Means NDVI Clustering** for more details.

###  RandomForest using Dynamic World V1 Labels 
Alongside the unsupervised NDVI analysis, I trained a scikit-learn RandomForestClassifier on August 2026 Dynamic World (DW) V1 labels. The goal was to compare the K-Means NDVI clusters with DW's land-cover classes and to practice supervised learning. Because Dynamic World labels are model-generated rather than hand-labelled, this approach relies on weak supervision and introduces some circularity.

The training features include 2026 Sentinel-2 L2A bands (B2, B3, B4, B8), NDVI, elevation, and slope. DW V1 contains nine standard classes (Water, Trees, Grass, Flooded Vegetation, Shrub and Scrub, Built, Bare, and Snow and Ice). I excluded Water, Flooded Vegetation, and Snow and Ice. These were filtered out to isolate summer months, track vegetation changes, and remove low-count pixels. 

The model was trained on a 200,000-pixel subset and evaluated with a spatial block split (250 x 250 pixel blocks). Light tuning of max_features, min_samples_leaf, and n_estimators found default settings performed best. Additionally, I compared a random 70:30 pixel split with the spatial block split, and trained on subsets of different sizes (10,000 to 200,000 pixels), to see how train versus test accuracy, false alarms, misses and per-class F1 changed, and to check for overfitting. I examined the misclassified pixels, mapping where the forest and DW disagreed and comparing feature profiles across classes, to see which classes were confused with which and what terrain those pixels share.

I then applied the trained model to the 2024–2026 composites to predict land-cover labels and assess annual variation. They were compared with the K-Means clusters. See sections **RandomForest Classification against Dynamic World V1** and **RandomForest Prediction Class Predictions for 2024-2026** in [`data_cleaning.ipynb`](data_cleaning.ipynb) for the full analysis.

### Analysis Results
After data cleaning and masking, I computed initial statistics for NDVI, elevation, and slope, including summary statistics (mean, std, median), NDVI difference statistics, and Pearson correlations between NDVI, elevation, and slope. See section **Data Analysis\Temporal NDVI Change Statistics** in [`data_cleaning.ipynb`](data_cleaning.ipynb) for full analysis. Below is a summary of key statistics and a plot of the rasters used.<br>

- Mean NDVI by year: [0.73, 0.77, 0.72].<br>
- Mean elevation of 556.10 m and mean slope of 20.67°.<br> 
- NDVI difference plots at a 0.2 threshold: [0.04, -0.05, -0.01]. The threshold is set as a baseline for visualization; a finer threshold was set at 0.05 for analysis.<br>
- Share of valid pixels with NDVI change beyond ±0.05 (up / down): 2024→2025: 29.5% / 2.1%; 2025→2026: 1.9% / 54.3%; 2024→2026: 8.1% / 15.2%.<br>
- Pearson correlation between NDVI years is strongly linear: [0.9777, 0.973, 0.966].<br>
- Also computed: Pearson correlation between NDVI, elevation, and slope, not shown here.<br>

![Cropped ROI dataset features](./Assets/cropped_ROI_dataset_features.png)<br>

The K-Means cluster can be found under sections **Data Analysis\K-Means Clustering and Correlation\K-Means Clustering Correlation** and **Data Analysis\K-Means Clustering and Correlation\K-Means NDVI Clustering**. See key statistics below, including a visual of the NDVI cluster centres by year.

- NDVI cluster centres (k = 4), low to high: 0.160, 0.473, 0.748, 0.855.<br>
- Also computed: cluster centres per year from NDVI, elevation, and slope, to compare terrain with NDVI clusters.<br>
- Also computed: crosstabs of the NDVI clusters against 2026 DW V1 classes for each year. Tables are in the notebook, not shown here.<br>

![NDVI K-means clusters](./Assets/NDVI_kmeans_clusters.png)<br>

Lastly, the RandomForest analysis is found under sections **Data Analysis\RandomForest Classification against Dynamic World V1** and **Data Analysis\RandomForest Prediction Class Predictions for 2024-2026**. Key statistics and label predictions for yearly NDVI are shown below.

- Trained on a 200,000-pixel subset and evaluated on a spatial block split: train accuracy (0.946), test accuracy (0.936).<br>
- F1 scores: Trees (0.966), Built (0.907), Shrub and Scrub (0.506), Grass (0.403), and Bare (0.388).<br>
- Small classes score low on precision, where a subset of the Trees class is mislabelled as Grass, Shrub and Scrub, or Bare.<br>
- Scores measure agreement with DW V1 labels derived from Sentinel-2 output, not ground truth. This results in overfitting, with some leakage.<br>
- Tuning n_estimators, max_features, and min_samples_leaf found no gain over near-default settings.<br>

![Random forest predictions](./Assets/RandomForest_predictions.png)<br>

## OTHER (WIP)
- Fix asset, remove Bowen and Northern Vancouver

## Data Exports for QGIS and Blender Visualizations 
I exported datasets as GeoTIFF and CSV files for further analysis and visualization. See [`blender_and_band_exports.ipynb`](./blender_and_band_exports.ipynb). Note that [`Data Export/blender_inputs.npz`](./Data%20Export/blender_inputs.npz) and [`Data Export/export_inputs.npz`](./Data%20Export/export_inputs.npz) were created to store and load data from [`data_cleaning.ipynb`](data_cleaning.ipynb), which is a separate notebook to keep data cleaning and exports separate. As a check, I loaded GeoTIFFs into QGIS to validate UTM bounds, pixel values, resolution, and correct band order. The GeoTIFF is stored under [`Data Export/export_bands.tif`](./Data%20Export/export_bands.tif).

I exported position, elevation, slope, and DW labels from Python to CSV as separate columns for Blender. I plotted the data as a point cloud to mimic the look of LiDAR, a visual preference. These renders are stylized for science communication and marketing, unlike the analysis plots. In Blender, I used geometry nodes to load the points, with a point cloud setup, Attribute Statistic nodes, and colour ramps. In the Separate Geometry node, the selection compares each point's index from the CSV with a frame-driven value, so the points appear as the timeline plays. The image below (i.e., [`Assets/Edited Renders/geometry_nodes.png`](./Assets/Edited%20Renders/geometry_nodes.png)) shows the workflow for the DEM, using viridis as the cmap, and *z_elev_bld* and the elevation value. The full workflow is stored under [`Assets/GIS_geometry_nodes_workflow_3_set.blend`](./Assets/GIS_geometry_nodes_workflow_3_set.blend).<br>

![Elevation Render](./Assets/geometry_nodes.png)<br>

Additional visualizations created are stored under [`Assets/Edited Renders/`](./Assets/Edited%20Renders/), with curated images shown below. Please note the NDVI and slope plots have been exaggerated for visual effect in orthographic views (slope: [0°, 73°], NDVI: [-1, 1], elevation: [0 m, 1503 m]). The exported data has a shared validity mask between all NDVI dates and the DEM, accounting for visual gaps, as imputation methods were not used (yet).<br>  

![Elevation Render](./Assets/Edited_Renders/3_raster_set_orthographic_2.jpg)<br>
![Elevation Render](./Assets/Edited_Renders/4_raster_set_birds_eye_view.jpg)<br>

## Future Work
Additional exploratory work investigated LiDAR and Landsat in the ROI; these are not included in the main analysis. Future expansions may include the following:
- Using LiDAR point cloud data to visualize finer-resolution details and expand on the existing Blender visualization. Alternatively, .LAZ point clouds will be visualized using Potree or Innerscene tools for validation checks.<br>
- A comprehensive temporal analysis using openEO or similar time-series libraries will be used to expand the current temporal analysis.<br>
- Understanding imputation and interpolation methods for NoData, bad pixels, shadows, or varying illumination angles.<br>
- Understand the correlation between temporal NDVI, Landsat temperature fluctuations, and fill sinks.<br>
- Further exposure to batch processing and conversion of Jupyter notebooks to .py for workflow optimization (i.e., [`earth_engine_data.ipynb`](./earth_engine_data.ipynb) and [`blender_and_band_exports.ipynb`](./blender_and_band_exports.ipynb)).<br>
- Extend labelled data visualizations and animations with key statistics for terrain AOI.<br>
- Explore alternative ML methods (HDBSCAN, GMM, XGBoost, CNNs).<br>
- Additional RandomForestClassifier adjustments: neighbourhood features, block split over every fold, alternative labels such as ESA WorldCover, and more timestamps for phenological change.<br>

## Data Citations
### Earth Engine Datasets
#### Dynamic World V1 Dataset
**Dataset**: [Dynamic World V1](https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_DYNAMICWORLD_V1#description)<br>
**Dataset Name**: dynamic_world_20260807_T10UDV.tif<br>
**Dataset Citation**: Brown, C.F., Brumby, S.P., Guzder-Williams, B. et al. Dynamic World, Near real-time global 10 m land use land cover mapping. Sci Data 9, 251 (2022). doi:10.1038/s41597-022-01307-4<br>
**Use License**: This dataset is licensed under CC-BY 4.0 and requires the following attribution: "This dataset is produced for the Dynamic World Project by Google in partnership with National Geographic Society and the World Resources Institute."
Contains modified Copernicus Sentinel data [2015-present].

#### Harmonized Sentinel-2 L2A MSI Dataset
**Dataset**: [Harmonized Sentinel-2 L2A MSI](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_SR_HARMONIZED#terms-of-use)<br>
**Dataset Name**: Multiple images from Harmonized Sentinel-2 MSI: MultiSpectral Instrument, Level-2A (SR), see EE filters in [`earth_engine_data.ipynb`](earth_engine_data.ipynb.ipynb).<br> 
**Dataset Citation**: European Union/ESA/Copernicus<br> 
**Use License**: Terms and Conditions of the Copernicus Sentinel Data

### OpenTopography Dataset
**Dataset**: [OpenTopography](https://portal.opentopography.org/result?id=rt1789275687841)<br>
**Dataset Name**: CA_MRDEM<br>
**Dataset Citation**: Natural Resources Canada (2025).  Medium Resolution Digital Elevation Model of Canada.  Distributed by OpenTopography. https://doi.org/10.5069/G9N8780J. Accessed 2026-09-13<br> 
**Use License**: Open Government Licence - Canada<br>
