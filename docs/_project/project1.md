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

The **Covariates** tab is a *Project Datasheet*.

In the SyncroSim UI, it can be accessed by right-clicking on a **WISDM** *Project*, selecting *Open* from the context menu, and navigating to the *WISDM* tab.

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

To enable/disable any of these options, right-click in the top-left corner of the table and select the option. A check mark in a blue box appears next the option when it is enabled, and a column for that option will appear in the table.

<img align="middle" style="padding: 3px" width="470" src="{{ site.baserul  }}/assets/images/walkthrough/3i-project-covariates-menu.png">

<br>