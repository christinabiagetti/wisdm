---
layout: default
section: 1
title: Covariates
permalink: reference/covariates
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
            <a href="{{site.baseurl}}{{ section.url }}"> &emsp;{{ section.title }} </a>
        {% else %}
            <a class="selected" href="{{site.baseurl}}{{ section.url }}"> &emsp;{{ section.title }} </a>
        {% endif %}
    {% endfor %}
</div>

# **Covariates**

The **Covariates** node is a *Project Datasheet*.

In the SyncroSim UI, it can be accessed by double clicking on a **WISDM** *Project* or by right-clicking on a **WISDM** *Project* and selecting **Open** from the context menu, and navigating to the *WISDM* tab. This information can be input directly or imported from a CSV, Excel, or JSON file (right-click anywhere in the **Covariates** *Datasheet* and select Import). If importing the data into SyncroSim, it must contain the column headers shown in the *Datasheet* and the corresponding information. To edit the table in Excel with pre-populated column names, right-click anywhere in the *Datasheet* and select Export All. Save the file, and SyncroSim will automatically open it for you to edit.

Optional columns are initially hidden. To enable/disable any of the optional columns, right-click anywhere in the *Datasheet* and click the column name. A check mark in a blue box appears next the column name when it is enabled, and that column will appear/disappear in the *Datasheet*.

<br>

### **Covariate Name**
Provides a name for the covariate. The *Covariate Name* is used by the **Site Data** *Datasheet* under the [**Variable Reduction**](variable-reduction#heading01) tab.  

### **Is Categorical**
*Optional*. Determines whether the covariate is factor-based. 

<div class=indentation> 
    <i>Default:</i> No.
</div>

### **Description**
*Optional*. Provides a description of the covariate.

### **ID**
*Optional*. Sets the site IDs for each covariate.

### **Color**
*Optional*. Defines a color for each covariate.

<img align="middle" style="padding: 3px" width="570" src="{{ site.baseurl }}/assets/images/walkthrough/3i-project-covariates-menu.png">

<br>
