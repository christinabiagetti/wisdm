---
layout: default
section: 5
title: Hyperparameter Tuning
permalink: reference/hyperparameter-tuning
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

# Hyperparameter Tuning

The **Hyperparameter** datafeed (node) groups the following *Scenario Datasheets*:
* Model
* Tuning (datafeed)
    * Random Forest [Tuning]
    * Boosted Regression Trees [Tuning]

In the SyncroSim UI, the **Hyperparameter Tuning** node can be accessed by double clicking on a **WISDM** *Scenario* or right-clicking on a **WISDM** *Scenario* and selecting **Open** from the context menu. Then select the **WISDM** tab.

> **Applicable Pipeline Stage:** Hyperparameter Tuning

## Model
Specifies which modeling algorithm to tune. Options are Boosted Regression Trees or Random Forest.

## Random Forest [Tuning]
The **Random Forest [Tuning]** *Datasheet* contains options for parameters to tune and parameter tuning values. For more information about Random Forest inputs, see the <a href="{{ site.baseurl }}/reference/models#heading06">Random Forest *Datasheet*</a>.

### Parameter 1 & Parameter 2
Specifies which parameter(s) to tune. At least one parameter needs to be provided, and the options are:
* <u>Number of variables sampled at split</u>:
* <u>Maximum number of nodes</u>
* <u>Number of trees</u>
* <u>Node size</u>

### Tuning values for parameter 1 & Tuning values for parameter 2
Specifies the parameter tuning values. Values need to be separated by a comma with no spaces (*e.g.* 0.01,0.0068,0.0037)

<br>

## Boosted Regression Trees [Tuning]
The **Boosted Regression Trees [Tuning]** *Datasheet* contains options for parameters to tune and parameter tuning values. For more information about Boosted Regression Trees inputs, see the <a href="{{ site.baseurl }}/reference/models#heading01">Boosted Regression Trees *Datasheet*</a>.

### Parameter 1 & Parameter 2
Specifies which parameter(s) to tune. At least one parameter needs to be provided, and the options are:
* <u>Learning rate</u>
* <u>Number of trees added per stage
* <u>Bag fraction</u>
* <u>Maximum number of trees</u>
* <u>Tree Complexity</u>

### Tuning values for parameter 1 & Tuning values for parameter 2
Specifies the parameter tuning values. Values need to be separated by a comma with no spaces (*e.g.* 0.01,0.0068,0.0037)

<br>
