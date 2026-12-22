---
layout: default
section: 6
title: Models
permalink: reference/models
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
            <a href="#heading01"> &emsp;&emsp;&emsp;Boosted Regression Trees</a>
            <a href="#heading02"> &emsp;&emsp;&emsp;GLM</a>
            <a href="#heading03"> &emsp;&emsp;&emsp;GLM - LASSO</a>
            <a href="#heading04"> &emsp;&emsp;&emsp;GAM</a>
            <a href="#heading05"> &emsp;&emsp;&emsp;Maxent</a>
            <a href="#heading06"> &emsp;&emsp;&emsp;Random Forest</a>
            <a href="#heading07"> &emsp;&emsp;&emsp;Model Outputs</a>
        {% endif %}
    {% endfor %}
</div>

# **Models**

The **Models** datafeed (node) groups the following *Scenario Datasheets*:
* Boosted Regression Trees (BRTs)
* Generalized Additive Model (GAM)
* Generalized Linear Model (GLM)
* Generalized Linear Model - LASSO
* Maxent
* Random Forest
* Model Outputs

In the SyncroSim UI, the **Models** node can be accessed by double clicking on a **WISDM** *Scenario* or right-clicking on a **WISDM** *Scenario* and selecting **Open** from the context menu. Then select the **WISDM** tab.

<br>

<p id="heading01"> <h2><b>Boosted Regression Trees</b></h2> </p>

The **Boosted Regression Trees** *Datasheet* contains information about the Boosted Regression Tree (BRT) algorithm, which is a machine-learning model and is described in and uses code from [Elith et al., 2008](https://doi.org/10.1111/j.1365-2656.2008.01390.x) and [Valavi et al., 2021](https://esajournals.onlinelibrary.wiley.com/doi/full/10.1002/ecm.1486). Arguments for this model correspond with model fitting inputs for the gbm.step function in the [dismo R package](https://cran.r-project.org/web/packages/dismo/dismo.pdf), and defaults were set based on Valavi et al., 2021.

### **Fitting method**
The BRT fitting process can either be more user-specified or default-based. This argument allows the user to specify whether default values or user-specified values should be used in the fitting process for BRT. If this argument is set to "Use defaults and tuning", the code will tune the learning rate and number of trees to find values that fit a model to the full dataset and all CV splits.  If the argument is set to "Use values provided below", tuning does not occur and only the values provided in the below arguments will be used for model fitting.

<div class=indentation> 
    <i>Default:</i> Use defaults and tuning
</div>

### **Learning rate**
A number between 0 and 1 that sets the weight applied to individual trees. A small learning rate means that each tree will have a smaller contribution to the overall model.

<div class=indentation> 
    <i>Default:</i> 0.001.
</div>

### **Number of trees added per stage**
Sets the number of initial trees, or trees added to the previously grown trees per round of model tuning.

<div class=indentation> 
    <i>Default:</i> 50.
</div>

### **Tree Complexity**


<div class=indentation> 
    <i>Default:</i> 1.
</div>

### **Bag fraction**
Sets the proportion of observations used in selecting variables.

<div class=indentation> 
    <i>Default:</i> 0.75.
</div>

### **Maximum number of trees**
Sets the maximum number of trees to fit before stopping.

<div class=indentation> 
    <i>Default:</i> 10,000.
</div>
<br>

<p id="heading02"> <h2><b>Generalized Linear Model (GLM)</b></h2> </p>

The **Generalized Linear Model** *Datasheet* contains information about the Generalized Linear Model (GLM) algorithm options.

### **Select best predictors**
Determines whether to the GLM should use internal statistical methods to determine which predictors are significant to the model and remove predictors that are unimportant for the *Scenario*. If *Select best predictors* is set to "No", the GLM will use all predictors offered to it. 

<div class=indentation> 
    <i>Default:</i> No.
</div>

### **Simplification method**
Defines how the predictors are chosen for the GLM. Two options are available: "AIC" (Akaike Information Criterion) or "BIC" (Bayesian Information Criterion). AIC and BIC measure how well the GLM fits the data based on the covariates selected during the covariate selection step, and evaluates changes to the criteria when adding or dropping covariates. For more information about these criteria, see [Aho, Derryberry, & Peterson](https://doi.org/10.1890/13-1452.1).

<div class=indentation> 
    <i>Default:</i> AIC.
</div>

### **Consider squared terms**
Determines whether the GLM should consider relationships between the predictors and the response in a non-linear relationship by squaring the predictor values. 

<div class=indentation> 
    <i>Default:</i> No.
</div>

### **Consider interactions**
Determines whether the GLM should take into account interactions among covariates during the modeling process. 

<div class=indentation> 
    <i>Default:</i> No.
</div>

<br>

<p id="heading02"> <h2><b>Generalized Linear Model (GLM) - LASSO</b></h2> </p>

The **Generalized Linear Model - LASSO** *Datasheet* contains information about the Generalized Linear Model (GLM) algorithm options.

### **Consider squared terms**
Determines whether the GLM should consider relationships between the predictors and the response in a non-linear relationship by squaring the predictor values. 

<div class=indentation> 
    <i>Default:</i> No.
</div>

### **Consider interactions**
Determines whether the GLM should take into account interactions among covariates during the modeling process. 

<div class=indentation> 
    <i>Default:</i> No.
</div>

<br>

<p id="heading04"> <h2><b>Generalized Additive Model</b></h2> </p>

The **Generalized Additive Model** is an algorithm similar to the GLM model but allows for nonlinearity in the fitted functions and is described in [Valavi et al., 2021](https://esajournals.onlinelibrary.wiley.com/doi/full/10.1002/ecm.1486). 

### **Smoothing method**
"Thin plate regression splines with shrinkage-to-zero" sets smooth terms to shrinkage smoothers in which a small multiple of the identity matrix is added to the smoothing penalty, so that strong enough penalization will shrink all coefficients of the smooth to zero. This approach allows smoother terms to effectively be penalized out of the model during smoothing parameter estimation. 

### **Basis dimension (k)**


### **Penalty selection method**


<div class=indentation> 
    <i>Default:</i> REML.
</div>

<br>

<p id="heading05"> <h2><b>Maxent</b></h2> </p>

The **Maxent** *Datasheet* contains information about the Maxent algorithm, a machine learning technique that minimizes relative entropy between the probability density of the species and of the environment.

### **Memory allocation (MB)**
Sets the memory that should be allocated to the Maxent algorithm, in megabytes.

<div class=indentation> 
    <i>Default:</i> 512 MB.
</div>

### **Number of processing threads**
Sets the number of processing threads used for the Maxent algorithm. If this argument is not specified, the number of processing threads for Maxent will be set relative to the number of cores on the machine on which the **Scenario** is being run.

<div class=indentation> 
    <i>Default:</i> SyncroSim multiprocessing settings.
</div>

### **Automatic feature selection**
 

<div class=indentation> 
    <i>Default:</i> Yes. If any of the *Use ...* feature type options listed below have Yes or No select (not blank), the default is No.
</div>

### **Use hinge feature type**


<div class=indentation> 
    <i>Default:</i> Yes, if *Automatic feature selection* is No.
</div>

### **Use linear feature type**


<div class=indentation> 
    <i>Default:</i> Yes, if *Automatic feature selection* is No.
</div>

### **Use quadratic feature type**


<div class=indentation> 
    <i>Default:</i> Yes, if *Automatic feature selection* is No.
</div>

### **Use product feature type**


<div class=indentation> 
    <i>Default:</i> Yes, if *Automatic feature selection* is No.
</div>

### **Use threshold feature type**


<div class=indentation> 
    <i>Default:</i> Yes, if *Automatic feature selection* is No.
</div>

### **Regularization multiplier**


<div class=indentation> 
    <i>Default:</i> 1.
</div>

### **Enable clamping**


<div class=indentation> 
    <i>Default:</i> Yes.
</div>

### **View maxent user interface during run**
Determine whether to show the Maxent user interface. 

<div class=indentation> 
    <i>Default:</i> No.
</div>

### **Save maxent formatted input/output files**
Determines whether to save Maxent's input and output files to the library folders.

<div class=indentation> 
    <i>Default:</i> No.
</div>

<br>

<p id="heading02"> <h2><b>Random Forest</b></h2> </p>

The **Random Forest** *Datasheet* contains information about the Random Forest (RF) algorithm - a machine-learning ensemble classifier. More information about Random Forest can be found in the [randomForest R package documentation](https://cran.r-project.org/web/packages/randomForest/randomForest.pdf).

### **Evaluate covariate importance**
Determines whether the RF algorithm should evaluate covariate importance during the modeling process by calculating the change in fit statistics for trees that include each covariate. 

<div class=indentation> 
    <i>Default:</i> Yes.
</div>

### **Calculate casewise importance**
Determines whether the RF algorithm should calculate the importance of each covariate during the classification process and measure how significantly covariates influence the output. For more information about covariate and casewise importance in the RF algorithm, see [Classification and Regression with Random Forest](https://haoen-cui.github.io/SOA-Exam-PA-R-Package-Documentation/randomForest/reference/randomForest.html). 

<div class=indentation> 
    <i>Default:</i> No.
</div>

### **Number of variables sampled at split**
*Optional*. Sets the number of variables randomly sampled as candidates in each split of the random forest.

### **Maximum number of nodes**
Sets the maximum number of nodes the RF algorithm can have.

<div class=indentation> 
    <i>Default:</i> 1.
</div>

### **Number of trees**
Sets the number of trees for the RF algorithm. 

<div class=indentation> 
    <i>Default:</i> 1000.
</div>

### **Node size**
Sets the size of the terminal nodes. A larger node size causes smaller trees to be grown and will take less time.

<div class=indentation> 
    <i>Default:</i> 1.
</div>

### **Normalize votes**
Determines whether each decision tree's vote should be divided by the total number of votes to ensure that the sum of the votes is 1. Votes will be expressed as fractions.

<div class=indentation> 
    <i>Default:</i> Yes.
</div>

### **Calculate proximity**
Determines whether proximity measures should be calculated. Proximity measures are based on the frequency that pairs of data points are in the same terminal nodes.

<div class=indentation> 
    <i>Default:</i> No.
</div>

### **Sample with replacement**
Determines whether each decision tree should be trained on a bootstrap sample of the data, so some observations can be repeated or left out.

<div class=indentation> 
    <i>Default:</i> No.
</div>

<br>

<p id="heading07"> <h2><b>Model Outputs</b></h2> </p>

> **Applicable Pipeline Stages:** all model stages, Apply Model

### **Model RDS**
Defines the names of the model .rds files (which hold R objects) for algorithms that have completed execution.

<br>