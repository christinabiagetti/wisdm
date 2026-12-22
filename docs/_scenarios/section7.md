---
layout: default
section: 7
title: Output Options
permalink: reference/output-options
---

<!--- Sidebar Navigation Menu --->
<div class="sidenav">
    <li>Library</li>
    {% for section in site.library %}
        {% if section.section != page.section %}
            <a href="{{site.baseurl}}{{ section.url }}"> &emsp;{{ section.title }} </a>
        {% else %}
            <a class="selected" href="{{site.baseurl}}{{ section.url }}"> &emsp;{{ section.title }} </a>
        {% endif %}
    {% endfor %}
    <li>Project</li>
    {% for section in site.project %}
        {% if section.section != page.section %}
            <a href="{{site.baseurl}}{{ section.url }}"> &emsp;{{ section.title }} </a>
        {% else %}
            <a class="selected" href="{{site.baseurl}}{{ section.url }}"> &emsp;{{ section.title }} </a>
        {% endif %}
    {% endfor %}
    <li>Scenario</li>
    {% for section in site.scenarios %}
        {% if section.section != page.section %}
            <a class="indent1" href="{{site.baseurl}}{{ section.url }}"> &emsp;{{ section.title }} </a>
        {% else %}
            <a class="selected" href="{{site.baseurl}}{{ section.url }}"> &emsp;{{ section.title }} </a>
        {% endif %}
    {% endfor %}
</div>

# **Output Options**

The **Output Options** node is a *Scenario Datasheet*.

In the SyncroSim UI, the **Output Options** node can be accessed by double clicking on a **WISDM** *Scenario* or right-clicking on a **WISDM** *Scenario* and selecting **Open** from the context menu. Then select the **WISDM** tab.

For more information about viewing outputs, see the [SyncroSim documentation](https://docs.syncrosim.com/how_to_guides/results_overview.html). Information about specific **Map Outputs**, **Model Outputs** and **Ensemble Outputs** can also be found below.

<br>

## **Output Options**

The **Output Options** datasheet contains information about the spatial outputs of the *Scenario*. The spatial outputs can be found in the **Maps** tab in the lower left panel when the *Scenario's* results have been added and can be exported from the **Export** tab. The outputs may include:
* Probability Map
* Binary Map
* Residuals Map
* MESS Map
* MoD Map

### **Make probability map**
Determines whether to create a probability map for the *Scenario*. The probability map is the main output of the fitted model and shows probability values based on input **Field Data** and **Covariate Data**. These probability values represent the percent likelihood of occurrence in different areas of the **Template Raster** and generally range from values of 0 - 100%. 

<div class=indentation> 
    <i>Default:</i> Yes.
</div>

### **Make binary map**
Determines whether to create a binary map, which is generated from the probability map using thresholds calculated from the model.

<div class=indentation> 
    <i>Default:</i> No.
</div>

### **Binary threshold optimization method**
Indicates which method do use for setting the threshold value when generating the binary map. Options include:
* <u>Max kappa</u>: 
    * The threshold at which kappa is highest.

* <u>Max sensitivity and specificity</u>: 
    * The threshold at which the sum of the sensitivity (true positive rate) and specificity (true negative rate) is highest.

* <u>No omission</u>: 
    * The highest threshold at which there is no omission.

* <u>Prevalence</u>: 
    * The threshold at which modeled prevalence is closest to observed prevalence.

* <u>Sensitivity equals specificity</u>: 
    * The threshold at which there is equal sensitivity and specificity.

### **Make residuals map**
Determines whether to create a model deviance residuals map for the *Scenario*. The residuals map is a similar output to the **Residuals Smooth Plot** in the **Model Outputs** datafeed, but is mapped to the extent of the **Template Raster** rather than on an x/y plot of coordinates. This map shows the spatial relationship between the model deviance residuals. A spatial pattern in the model deviance residuals could indicate an issue with the model fit, and can be identified through spatial clusters of high or low residuals.

<div class=indentation> 
    <i>Default:</i> No.
</div>

### **Make multivariate environmental similarity surface (MESS) map**
Determines whether to create a MESS map for the *Scenario*. The MESS map represents values as positive, negative, or zero. This map shows how well locations on the **Template Raster** fit into the range of covariate data to which the training data were fit. Positive areas on this map represent areas where the covariate ranges are more similar to those to which the training data of the model were fit. Negative areas on this map represent areas where the covariate ranges are not similar to those to which the training data of the model were fit. Values of zero on this map represent areas where ranges of covariate data at these locations and ranges of covariate data to which the training data of the model were fit are marginally similar [(Elith et al., 2010)](https://doi.org/10.1111/j.2041-210X.2010.00036.x). 

<div class=indentation> 
    <i>Default:</i> No.
</div>

### **Make most dissimilar variable (MoD) map**
Determines whether to create a MoD map for the *Scenario*. The MoD map is a map of the most dissimilar variable. This map is similar to the **MESS Map** in that it shows regions where covariate ranges were most dissimilar from those used to fit the training data. However, this map shows which covariates used in the model was furthest from the range of the observations used for model training and where.

<div class=indentation> 
    <i>Default:</i> No.
</div>

> MESS and MoD maps are computed on continuous variables only. If the model includes categorical variables, those variables are excluded from the calculation and a warning is issued. If all model variables are categorical, MESS and MoD maps cannot be generated and will be skipped.

### **Mask restricted areas as NoData**


<div class=indentation> 
    <i>Default:</i> No.
</div>

<br>

## **Ensemble Options**

The **Ensemble Options** datasheet defines if and how the models should be ensembled to integrate outputs from multiple algorithms. 

### **Make probability ensemble map**
Defines whether an ensemble map should be created for the scenario. This would combine provided probability maps into a single probability ensemble map. The ensemble creation process is impacted by the provided inputs for the **Probability ensemble method**, **Normalize probability before ensemble**, and **Ignore No Data values during ensemble** arguments. 

<div class=indentation> 
    <i>Default:</i> Yes.
</div>

### **Probability ensemble method**
Determines the method for ensembling and can either be a mean or a sum of probability values from different algorithms. 

<div class=indentation> 
    <i>Default:</i> Mean
</div>

### **Normalize probability before ensemble**
Specifies whether each probability map should be normalized before ensembling. If set to "Yes", each probability map will be normalized so that values range between 0 and 100 before combining the map information for ensemble output. 

<div class=indentation> 
    <i>Default:</i> No.
</div>

### **Make binary ensemble map**
If set to "Yes", binary maps will be combined to create a single binary ensemble map. Provided inputs for the **Binary ensemble method** and **Ignore No Data values during ensemble** arguments will further impact the binary ensemble map created. 

<div class=indentation> 
    <i>Default:</i> No.
</div>

### **Binary ensemble method**
Defines the ensembling method as either "Mean" or "Sum", so the ensemble will be created using a mean or sum of the inputs. The mean or sum of multiple binary inputs will produce an ensemble that is not binary. 

 <div class=indentation> 
    <i>Default:</i> No.
</div>

### **Ignore No Data values during ensemble**
If set to "Yes", NoData values will be ignored during ensemble calculation (i.e., if one input map has a NoData value for a given cell, this value will be ignored and the output value for this cell is calculated from the cell's value in other input maps). If set to "No", NoData values will be included in ensemble calculation, meaning that if one input map has a NoData value in a given cell, the output ensemble map will have a NoData value for this cell. 

 <div class=indentation> 
    <i>Default:</i> Yes.
</div>

<br> 
