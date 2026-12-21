---
layout: default
title: WISDM Walkthrough
permalink: /walkthrough
---

# **WISDM** Walkthrough

### Here, we provide a walkthrough of **WISDM**, an open-source package for developing and applying species distribution models (SDMs) and visualizing their outputs, starting from a new empty library.

**WISDM** is a base package for SyncroSim, yet familiarity with SyncroSim is not required to get started with **WISDM**. Throughout the walkthrough, terminology associated with SyncroSim is italicized, and whenever possible, links are provided to the SyncroSim online documentation. For more on SyncroSim, please refer to the SyncroSim [Overview](https://docs.syncrosim.com/getting_started/overview.html){:target="_blank"} and [Quickstart tutorial](https://docs.syncrosim.com/getting_started/quickstart.html){:target="_blank"}.

<br>

## **WISDM** - main steps

This walkthrough is a detailed guide for working with **WISDM**. The general steps include:

1. <a href="#step1">Installing **WISDM**</a>
2. <a href="#step2">Creating a new, empty **WISDM** library</a>
3. <a href="#step3">Editing and viewing model inputs</a> 
4. <a href="#step4">Running models</a>
5. <a href="#step5">Viewing model outputs and results</a>

<br>

<p id="step1"> <h2>Step 1: Installing <b>WISDM</b></h2> </p>

Running **WISDM** requires that the SyncroSim software be installed on your computer. Download the latest version of SyncroSim <a href="https://syncrosim.com/download/" target="_blank">here</a> and follow the installation prompts.

**WISDM** is a [package](https://docs.syncrosim.com/how_to_guides/package_overview.html){:target="_blank"} within the SyncroSim simulation modeling framework. To install the **WISDM** *package*, open SyncroSim Studio and select **File** > **Local Packages** > **Install from Server**, then select the **WISDM** package and click OK.

A dialog box will open with three options: Install packages and Miniforge (recommended), Install packages and Miniconda, or Install packages only. If you do not have **Miniforge** or **Miniconda** installed on your computer, select one of the first two options and click **Continue**. Once Miniforge or Miniconda is done installing, a dialog box will open asking if you would like to create or update a conda environment. Click **Yes**. Note that the process of installing Miniforge/Miniconda and the **WISDM** conda environment can take several minutes. If you choose not to install the conda environment, you will need to manually install all required package dependencies. [Conda Quickstart: Using SyncroSim with Conda](https://docs.syncrosim.com/getting_started/quickstart_conda.html){:target="_blank"} provides additional information on installing packages using Conda.

> **Miniforge** and **Miniconda** are installers for conda, package environment managers that install any required packages and their dependencies. By default, **WISDM** runs conda to install, create, save, and load the required environment for running **WISDM**. The **WISDM** environment includes <a href="https://www.r-project.org/" target="_blank">**R**</a> and <a href="https://www.python.org/" target="_blank">**Python**</a> software and associated packages.

<br>

<p id="step2"> <h2>Step 2: Creating a new, empty <b>WISDM</b> Library</h2> </p>

Having installed the **WISDM** package, you are now ready to create your SyncroSim library. A library is a file (with extension *.ssim*) that contains all your model inputs and outputs. Note that the format of each library is specific to the package for which it was initially created. You can opt to create an empty library or use a template library. In this walkthrough, we will create a new library. To create a new, empty library, click **File > New > Empty Library...** Type in a name for the new empty library (or accept the default) and save it to your preferred folder (or accept the default).

<img align="middle" style="padding: 3px" width="499" src="assets/images/template.png">

<br>

<p id="step3"> <h2>Step 3: Editing and viewing model inputs</h2> </p>

The contents of your newly created library are now displayed in the *Explorer* pane on the top left. The library stores information on three levels: 1.) the *library*, 2.) the *project*, and 3.) the *scenario(s)*. To open the properties window for any level, double click on the level name or right-click on it and select **Open**. In the properties window, you can change the name of any level under the **General > Summary** node.

First, you need to add the **WISDM** package to your *library*. Open the *library* properties window, and select **General > Packages**. At the bottom, click the **Add...** button, check the box next to **wisdm**, and click **OK**. Under the **System > Tools** node, verify that both R and Python executables are mapped to your *library* by selecting **R** and **Python**. If an installation is not found, click **Browse...**, and select the applicable *.exe* file. If you do not know the path to the executable, open the Command Prompt and run `dir C:\python.exe /s /b` or `C:/R.exe /s /b`, as applicable. Lastly, under **Options > General**, and check/turn on **Use conda**. For large datasets, also check **Exclude input external files from results scenarios**.

> Remember to save your project frequently while making edits.

Most model inputs in SyncroSim are organized into *scenarios*, where each *scenario* consists of a suite of properties, one for each of the model’s required inputs. The default *scenario* name is **_[1] New Scenario_**. Open the *scenario* properties window to view or edit the details under the **General > Summary** node.

<br>

### Pipeline

In the *scenario* properties window, under the **General** tab, is the the model **Pipeline**. This allows you to select which stages of the model to include in the model run and their run order. A full run of **WISDM** consists of 7 to 10 stages: (1) Create multiprocessing tiles (optional); (2) Prepare spatial data; (3) Prepare site data; (4) Generate background sites (optional); (5) Prepare training and testing data; (6) Variable reduction; (7) Hyperparameter tuning, (8) Fit statistical model(s); (9) Apply the model(s); (10) Ensemble the models (optional). This walkthrough runs through all 10 stages. The following list represents all possible *Pipeline* elements.

* Stage 1: Prepare Multiprocessing (optional)
* Stage 2: Spatial Data Preparation
* Stage 3: Site Data Preparation
* Stage 4: Background Data Generation (optional)
* Stage 5: Prepare Training/Testing data
* Stage 6: Variable Reduction
* Stage 7: Hyperparameter Tuning
* Stage 8: Boosted Regression Tree
* Stage 8: Generalized Additive Model
* Stage 8: Generalized Linear Model
* Stage 8: Generalized Linear Model - LASSO
* Stage 8: Maxent
* Stage 8: Random Forest
* Stage 9: Apply Model
* Stage 10: Ensemble Model (optional)

Note that all stages in this *pipeline* are dependent on the results of the previous stage. You cannot run a stage without having first run the previous required stages (optional stages can be skipped). However, you can choose to fit your data to any number of the statistical models available for Stage 8 (i.e., GLM, Random Forest, or Maxent). Although you can add all necessary stages to the *pipeline* in one *scenario*, separating stages into separate *scenarios* prevents you needing to re-run all previously executed stages in the *pipeline* should the *scenario* fail. This walkthrough separates many of the stages into separate *scenarios*. To learn more about running all *pipeline* stages in one *scenario*, see the [Getting Started with WISDM](){:target="_blank"} tutorial.

To create a new scenario, in the menu bar, select **Scenario** > **New...**. For this walkthrough, the **Prepare Test/Training Data** and **Variable Reduction** stages are in one *scenario*, and all model stages are in one *scenario*.

<img align="middle" style="padding: 3px" width="470" src="assets/images/pipeline-models.png">

<br>

### Spatial multiprocessing inputs

Under the **WISDM > Data Preparation** node, you'll find the **Template Raster** datasheet. Here, you'll provide the system path to a *Raster file* with the desired extent, resolution, and coordinate reference system (CRS) for the analysis and outputs. This **Template Raster** is required for multiple stages in the *pipeline*, including the optional Prepare Multiprocessing stage. 

If you are choosing to run with Spatial Multiprocessing, you can also specify the *Number of multiprocessing tiles* that you would like to use. If you don't specify a value, the package will select an appropriate value for you. 

<img align="middle" style="padding: 3px" width="579" src="assets/images/template-raster.png">

Note that Stage 1 (Prepare Multiprocessing) only needs to be added to the pipeline and run if spatial multiprocessing is required (i.e., for large landscapes and/or high resolution data). In this walkthrough, we will use spatial multiprocessing. After providing the template raster system path, run the *scenario* by selecting it in the *Explorer* and either clicking the green arrow in the ribbon or right-clicking on the scenario and selecting **Run**. A Run Monitor tab will open when the *scenario* starts running.

Once the *scenario* is done running, you should see a green checkmark next to the *scenario* in the *Explorer*. To view the results, expand the *scenario* and the Results folder, and open the file. Under the **WISDM > Data Preparation > Spatial Data > Template Raster** datasheet, you will see the number of multiprocessing tiles, and under **System > Spatial Multiprocessing** datasheet, you will see the tiling raster that was created. This tiling raster is used to clip other spatial layers into smaller rectangular blocks, effectively creating more manageable processing sizes.

Now that that the tiling raster has been created, you can add it to the **Prepare Multiprocessing** stage/scenario that requires the template raster. Simply select the results file and click and drag it on to the next stage/scenario. This creates a Dependencies folder for that scenario, and inside that folder you will see the file you added. For subsequent stages/scenarios, only the results from the previous stage/scenario need to be added. For example, **Site Data Preparation** requires the template raster and covariate data. Adding the results from **Spatial Data Preparation** provides both the template raster and covariate data; there is no need to add the results from **Prepare Multiprocessing**.

<br>

### Spatial data inputs

Next, add your covariates. Open the *project* properties window (default name is **_Definitions_**), and click the **WISDM** tab. Here, you must list the names of all covariates you want to consider for model development. Right-click on the upper-left corner of the **Covariates** table to view the options. It is recommended to enable **Is Categorical** and **Description**, which can be done by clicking on each. You can edit the covariates table in the application, or you can edit it in Excel. To edit the table in Excel, right-click on the upper-left corner of the table and select **Export All**. Save the file, and SyncroSim will automatically open it for you to edit. After editing and saving the file, import the definitions by right-clicking on the upper-left corner of the table and select **Import**. Select the Excel file and click **Open**. You can also create your own *.csv* or *.json* files with the covariates to import.

<img align="middle" style="padding: 3px" width="657" src="assets/images/covariates.png">

Return to the *scenario* properties for **Spatial Data Preparation**, and under the **WISDM > Data Preparation > Spatial Data** node, you'll find a datasheet called **Covariate Data**. Here, you will identify system paths to the raster files (e.g., GEOTiffs) for each covariate listed in the aforementioned **Covariates** datasheet. The extent of each raster must be greater than or equal to the template raster extent. As with the **Covariates** table, you can right-click in the upper-left corner of the table to create an Excel spreadsheet to edit the **Covariate Data** and import. Additionally, you have the option to specify the Resample Method and Aggregation Method, which can be enabled by right-clicking in the upper-left corner of the table and clicking each method to enable it. By default, **WISDM** using bilinear resampling.

<img align="middle" style="padding: 3px" width="582" src="assets/images/covariate-data.png">

Below the **Covariate Data** datasheet, you will see a **Restriction Raster** datasheet. This is an optional input, where you can specify a file path to a raster that will be used to multiply the probability raster during the apply model stage. The **Restriction Raster** is often binary, with the value of 0 indicating areas where occurrence probability will be reduced to zero. In addition to providing a file, you can provide a brief description of the **Restriction Raster** used. Run the **Spatial Data Preparation** scenario (can take hours) and add the results to the next scenario.

Open the **Site Data Preparation** properties window. The **WISDM > Data Preparation > Spatial Data > Template Raster** and **Covariate Data** datasheets should be populated. Under **Data Preparation**, select the **Field Data > Field Data** node to view the datasheet. Here, you will identify site locations by their X and Y coordinates and include response values for the target species. Response values can be provided as presence-only (1), presence/absence (1 or 0), or counts (integers >= 0). To upload your data, right-click in the upper-left corner of the table and select **Import**. By default, **WISDM** assumes that the field data coordinates are provided in the template raster's reference system. If the coordinates are provided in an alternate coordinate reference system, the corresponding authority code should be entered under the **Field Data > Field Data Options** datasheet. 

<img align="middle" style="padding: 3px" width="498" src="assets/images/field-data-options.png">

The *Aggregate or weight data* input gives you the option to handle redundancy and avoid pseudo-replication by either aggregating field data locations so only one field data observation is represented per pixel or proportionately down-weighting pixels with multiple points. If the input is left blank, all field data points will be retained without aggregation or weighting. Run the **Site Data Preparation** scenario and add the results to the next scenario.

Open the **Background Data Generation** scenario's properties window, and the **Background Data Options** datasheet will be visible under the **WISDM > Data Preparation > Field Data** node. Here, you can identify preferences for background site or pseudo-absence generation, such as whether background sites should be generated, the number of sites that should be generated, the method used for generation, KDE (kernel density estimation) background surface method, and the isopleth threshold used for binary mask creation.  

Still under the **WISDM > Data Preparation**, you'll find the **Validation Options** datasheet. Here, you'll indicate if data should be split into training and testing datasets and the proportion of data that should be used for training. If left blank all data is used for training and no data is reserved for testing. In this datasheet, you can also indicate if cross validation (CV) should be used, the number of CV folds the data should be split into (the default is 10), and if the data in the folds should be stratified by the response (i.e., relatively equal representation of the response variables in each fold). If *Use cross validation for model selection* is left blank, cross validation will not run. If running **Background Data generation** and **Prepare Test/Training Data** stages in separate *scenarios*, like in this walkthrough, **Validation Options** can be specified in either *scenario*.

Run the **Background Data Generation** scenario and add the results to the next scenario. If you did not specify **Validation Options** in the **Background Data Generation** scenario and wish to do so, you will need to specify the options before running the **Prepare Test/Training Data** stage, which is the case for this walkthrough. In the **Prepare T/T Data & Variable Reduction** scenario properties window, under **WISDM > Field Data**, the **Validation Options** datasheet is grayed out because the data were inherited from the **Background Data Generation** scenario. To edit the datasheet, uncheck the option at the bottom to inherit the values.

Run the **Prepare T/T Data & Variable Reduction** scenario.

<img align="middle" style="padding: 3px" width="496" src="assets/images/validation-options.png">

<br>

### Statistical models

Under the **WISDM > Models** node, you'll find the **Generalized Linear Model**, **Random Forest**, and **Model Outputs** datasheets. Depending on which statistical models you included in your pipeline, you can access the corresponding model configuration datasheet here and customize your desired statistical analysis. If fields are left blank, default values will be used. 

<img align="middle" style="padding: 3px" width="410" src="assets/images/GLM.png">

<br> 

### Output options

In the **WISDM > Output Options** datasheet, you can choose which output maps to generate. Five output options are available for selection: (1) Probability Map, (2) Binary Map, (3) Residuals Map, (4) Multivariate Environmental Similarity Surface (MESS) Map, and (5) Most Dissimilar Variable (MoD) Map. Choosing at least one option is required to produce output maps. If this datasheet is left blank, the probability map will be generated by default and all other maps will not be generated. 

<img align="middle" style="padding: 3px" width="659" src="assets/images/output-options.png">

<br>

<p id="step4"> <h2>Step 4: Running models</h2> </p>

Right-click on the **_Brewer's Sparrow Scenario_** and select **Run** from the context menu. If prompted to save your library, click **Yes**. 

During the model run, the **Covariate Correlation Viewer** window will open in your default browser, showing correlations between *Covariates*. Here, you can manually remove covariates from consideration based on user interpretation (e.g., if the correlation values are deemed unacceptable). To remove a *Covariate*, uncheck the box next to the variable name in the *Covariates to include* list. A default threshold correlation absolute value of 0.7 (highest of Spearman, Pearson, Kendall) is used to color code the correlation values. This value, and the number of plots shown, can be changed. To view  changes, simply select the *Update* button. Once you are satisfied with your list of covariates, select the *Save & Close* button. The window will close and the analysis will continue in Syncrosim.

<img align="middle" style="padding: 3px" width="869" src="assets/images/correlation-viewer.png">

The example model run should complete within a couple of minutes. If the run is successful, you will see a Status of **Done** in the **Run Monitor** window. If the run fails, you can click on the **Run Log** link to see a report of any problems that occurred.

<img align="middle" style="padding: 3px" width="700" src="assets/images/run-monitor.png">

<br>

<p id="step5"> <h2>Step 5: Viewing model outputs and results</h2> </p>

Once the run is complete, you can view the details of the *Results Scenario*:

* Select **_Brewer's Sparrow Results Scenario_** from the *Results* folder nested under the **_Brewer's Sparrow Scenario_** in the **Library Explorer**.

<img align="middle" style="padding: 3px" width="292" src="assets/images/result-scenario.png">

* Right-click and choose **Open** from the context menu to view the details of the results scenario.

<img align="middle" style="padding: 3px" width="631" src="assets/images/result-scenario-properties.png">

This opens the *Results Scenario Properties* window. The format of the *Results Scenario Properties* is similar to the *Scenario Properties* but contains read-only datasheets with updated information produced during the model run.

You can look through the results scenario to see the updated or newly populated datasheets. You should find that the **Field Data**, **Covariate Data**, **GLM**, and **Random Forest** datasheets have updated entries. Note that the model configuration options for **Random Forest** were left empty in the *Parent Scenario*. In this case, **WISDM** uses default settings during model fitting and reports the selections in the results scenario.

<img align="middle" style="padding: 3px" width="442" src="assets/images/random-forest-output.png">

<br>

### Data preparation outputs

The **Field Data** datasheet has also been updated to only include training data and background (pseudo-absence) sites inside the extent of the *template raster*. In the **Options** datasheet, if weight was selected, the *Weights* column will also be populated. If aggregate was selected, records with -9999 may occur in the *Response* column, this indicates redundancy, and these records will be removed from model fitting. The *Use In Model Evaluation* and *Model Selection Split* columns will also be populated based on selections defined in the **Validation Options** datasheet. The *Use in Model Evaluation* column indicates which sites were used for model training and testing. A **Yes** in this column means that the site was reserved for model evaluation (i.e., testing) and was not used during model fitting (i.e., training). The *Model Selection Split* column indicates how the training data has been spilt for cross validation. This column is only populated if *Use cross validation for model selection* was chosen under **Validation Options**, and will display the cross-validation fold assigned to each site. 

<img align="middle" style="padding: 3px" width="713" src="assets/images/field-data-output.png">

<br>

Back in the **Covariate Data** datasheet, you'll find that all your input rasters have been replaced by clipped, reprojected, and resampled rasters that match the properties of your **Template Raster** (extent, CRS, spatial resolution). The *Resample Method* and *Aggregation Method* columns have been populated with default values to indicate which approach was used to prepare the data.

<img align="middle" style="padding: 3px" width="716" src="assets/images/covariate-data-output.png">

<br>

In the results scenario you should also find that the **Spatial Multiprocessing** datasheet under the **Data Preparation** tab has been populated, along with the **Site Data** and **Retained Covariate List** datasheets under the **Variable Reduction** tab. 

Since we opted for multiprocessing, we can see that a tiling raster has been created and added to the **Spatial Multiprocessing** datasheet. This tiling raster is used to clip other spatial layers into smaller rectangular blocks, effectively creating more manageable processing sizes. 

**Site Data** is an output of the *Site Data Preparation* stage of the *Pipeline* and provides site specific values for each covariate. The **Retained Covariate List** is an output of the *Variable Reduction* stage of the *Pipeline* and lists the candidate variables that were considered during model fitting.

<br>

### Model outputs

To view spatial outputs, move to the results panel at the bottom left of the *Explorer* window. Under the **Maps** tab, double-click on **Map Outputs** to visualize the map.

<img align="middle" style="padding: 3px" width="292" src="assets/images/library-explorer-maps.png">

The first two maps are *Probability* maps showing model-predicted habitat suitability values in geographic space. Values in the legend on the left-hand side of the screen represent probabilities as percentages. The two maps represent outputs using *GLM* and *Random Forest* statistical analyses. One map will be visible for each modeling approach.

<img align="middle" style="padding: 3px" width="939" src="assets/images/map-outputs.png">

Under the **Images** tab, you will also find the **Images Outputs** tab. Outputs include *Response Curves*, *Standard Residuals*, *Residuals Smooth*, *Calibration*, *ROC/AUC*, *AUCPR*, *Confusion Matrix*, and *Variable Importance*. These outputs provide information on model performance and offer quick comparison of different statistical models.

<img align="middle" style="padding: 3px" width="939" src="assets/images/library-explorer-images-plots.png">

<img align="middle" style="padding: 3px" width="939" src="assets/images/library-explorer-images-plots.png">

<br>

## Export data

To export a map or model output created by the **WISDM** package, add the results scenario with the desired outputs to the results, then open the **Export** tab at the bottom of the screen. All available files for export will be listed. To export, simply double-click on the desired output and choose the directory in which to save the file in the pop-up window. Note that if multiple results scenarios are included in the active results scenarios, files for each of the selected scenarios will be exported. 

<img align="middle" style="padding: 3px" width="293" src="assets/images/export.png">

