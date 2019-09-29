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

### **Model**

| Term          | Type          | Description    |
| :------------- |:-------------| :--------------|
| @context      | Property | The context that determines the meaning of the JSON as an Annotation.The Annotation must have 1 or more @context values and http://www.w3.org/ns/anno.jsonld must be one of them. If there is only one value, then it must be provided as a string. |
| id      | Property      |   The identity of the Annotation.An Annotation must have exactly 1 IRI that identifies it. |
| type | Relationship      |    The type of the Annotation.An Annotation must have 1 or more types, and the Annotation class must be one of them. |
| Annotation| Class      |    The class for Web Annotations.The Annotation class must be associated with an Annotation using type.|
| body| Relationship|    The relationship between an Annotation and its Body.There should be 1 or more body relationships associated with an Annotation but there may be 0.|
| target| Relationship|    The relationship between an Annotation and its Target.There must be 1 or more target relationships associated with an Annotation.|

### **Examples**

```ruby
EXAMPLE 1: Basic Annotation Model
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno1",
  "type": "Annotation",
  "body": "http://example.org/post1",
  "target": "http://example.com/page1"
}
```
```ruby
EXAMPLE 2: External Web Resources
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno2",
  "type": "Annotation",
  "body": {
    "id": "http://example.org/analysis1.mp3",
    "format": "audio/mpeg",
    "language": "fr"
  },
  "target": {
    "id": "http://example.gov/patent1.pdf",
    "format": "application/pdf",
    "language": ["en", "ar"],
    "textDirection": "ltr",
    "processingLanguage": "en"
  }
}
```
```ruby
EXAMPLE 3: Multiple Bodies or Targets
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno9",
  "type": "Annotation",
  "body": [
    "http://example.org/description1",
    {
      "type": "TextualBody",
      "value": "tag1"
    }
  ],
  "target": [
    "http://example.org/image1",
    "http://example.org/image2"
  ]
}
```
```ruby
EXAMPLE 4: Choice
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno10",
  "type": "Annotation",
  "body": {
    "type": "Choice",
    "items": [
      {
        "id": "http://example.org/note1",
        "language": "en"
      },
      {
        "id": "http://example.org/note2",
        "language": "fr"
      }
    ]
  },
  "target": "http://example.org/website1"
}
```



**Reference**: [W3C Web Annotation Data Model](https://www.w3.org/TR/annotation-model/)
