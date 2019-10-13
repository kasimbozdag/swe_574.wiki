W3C Activity Stream

**Abstract**


this specification model is used to describe certain and completed activity using the JSON format.
it's used with vocabularies that specifies the structure of certain activities.

**Introduction**


activity is a semantic description of an action. activities can be expressed in a rich, human friendly but machine processable and extensible manner using JSON based syntax.

this also includes constructing of activity's natural language. Associating actionable information with various types of object.

**Relationship to other social standards**

**RelationShip to Json activity stream**
* Multi-lingual representation of activities
* Unification of "verb" and "objectType" to "type"
* Activity Types and object types are removed because they weren't core to social user cases.
* Introduction of the Link type for richly-described links
* Incorporation of audience targeting into the core spec
* The generalized "Undo" activity type, so all activities can be undone
* Consistent collection and paging representation
* Formalizing the namespace of the base vocabulary of object types and activity types
* Extensibility framework for other types and properties
* Compatibility with JSON-LD


### Sequence Diagrams


   ![Basic Sequence Diagram (4)-1](https://user-images.githubusercontent.com/26122094/66722647-0eb75600-ee19-11e9-8445-c4cd26a365a7.jpg)



![Basic Sequence Diagram (3)-1](https://user-images.githubusercontent.com/26122094/66722653-21318f80-ee19-11e9-82ed-fbf853df6fd1.jpg)