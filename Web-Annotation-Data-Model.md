# **Web Annotation Data Model Standard**

Annotations are mainly used to link resources and create associations between them. 
The Web Annotation Data Model specification is created to ease the use of annotations on different platforms and structures across all kind of devices and software platforms, through the use of a structured model and a format. 

Annotations are used  in many different parts of the web. Some examples include; commenting, reviews, social network mentions, photograph mentions. The Web Annotation Data Model standartizes the expression of annotations so that they can be shared across different platforms while maintaining the wide range of complex expression requirements. Also, Web Annotation Data Model standard maintains and accomplishes the simplicity to allow the ease of use.

An Annotation includes set of connected resources, which includes a body, target and their relation. This relation is not consistent and may change depending on the type of annotation. However, the full model contains additional functionality, which includes; embedded content, selecting arbitrary segments of resources, syting hints, etc.This Standartized Model Of Web Annotation Data Model explains the serialization of the resource oriented data structure, which could be used across many different protocols.This model is serialized as JSON. 


### **Web Annotation Principles**
Following basic principles are used to define The Web Annotation Data Model:

* An Annotation is a rooted, directed graph that shows a relationship between resources.
* An Annotation consists of two primary resources, Bodies and Target.
* These primary resources must participate in a relationship.
* Annotations have 0 or more Bodies and 1 or more Targets.
* Bodies or Targets may have their own relationships and properties, mainly used for descriptive purposes.
