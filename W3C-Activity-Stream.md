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

**JSON-LD**


The serialized JSON form of an Activity Streams 2.0 document must be consistent with what would be produced by the standard JSON-LD 1.0 Processing Algorithms and API [JSON-LD-API] Compaction Algorithm using, at least, the normative JSON-LD @context definition provided here. Implementations may augment the provided @context with additional @context definitions but must not override or change the normative context. Implementations may also use additional properties and values not defined in the JSON-LD @context with the understanding that any such properties will likely be unsupported and ignored by consuming implementations that use the standard JSON-LD algorithms. See the Extensibility section for more information on handling extensions within Activity Streams 2.0 documents.

JSON-LD uses the special @context property to define the processing context. The value of the @context property is defined by the [JSON-LD] specification. Implementations producing Activity Streams 2.0 documents should include a @context property with a value that includes a reference to the normative Activity Streams 2.0 JSON-LD @context definition using the URL " https://www.w3.org/ns/activitystreams". Implementations may use the alternative URL " http://www.w3.org/ns/activitystreams" instead. This can be done using a string, object, or array.

**Context with a string**

```{```
  ```"@context": "https://www.w3.org/ns/activitystreams",```
  ```"summary": "A note",```
  ```"type": "Note",```
  ```"content": "My dog has fleas."```
```}```

**Context with an object**

`{`
  `"@context": {`
     `"@vocab": "https://www.w3.org/ns/activitystreams",`
     `"ext": "https://canine-extension.example/terms/",`
     `"@language": "en"`
  `},`
  `"summary": "A note",`
  `"type": "Note",`
  `"content": "My dog has fleas.",`
  `"ext:nose": 0,`
  `"ext:smell": "terrible"`
`}`


**Context with an array**

`{`
  `"@context": [`
     `"https://www.w3.org/ns/activitystreams",`
     `{`
      `"css": "http://www.w3.org/ns/oa#styledBy"`
     `}`
  `],`
  `"summary": "A note",`
  `"type": "Note",`
  `"content": "My dog has fleas.",`
  `"css": "http://www.csszengarden.com/217/217.css?v=8may2013"`
`}`


**Example of various types of activity representation**
*Minimal Activity:**
 Figure below Expresses the statement 'http://www.test.example/martin' created 'http://example.org/foo.jpg'. No additional detail is given.


`{`
  `"@context": "https://www.w3.org/ns/activitystreams",`
  `"summary": "Martin created an image",`
  `"type": "Create",`
  `"actor": "http://www.test.example/martin",`
  `"object": "http://example.org/foo.jpg"`
`}`


**Basic activity with some additional detail**

*Figure below Expresses the statement "Martin Smith added an article to the blog 'Martin's Blog' at 3:04 PM UTC on February 10, 2015." Some additional details about the article, actor and target blog are given using properties defined by the Activity Streams 2.0 Vocabulary.

`{`
  `"@context": "https://www.w3.org/ns/activitystreams",`
  `"summary": "Martin added an article to his blog",`
  `"type": "Add",`
  `"published": "2015-02-10T15:04:55Z",`
  `"actor": {`
   `"type": "Person",`
   `"id": "http://www.test.example/martin",`
   `"name": "Martin Smith",`
   `"url": "http://example.org/martin",`
   `"image": {`
     `"type": "Link",`
     `"href": "http://example.org/martin/image.jpg",`
     `"mediaType": "image/jpeg"`
   `}`
  `},`
  `"object" : {`
   `"id": "http://www.test.example/blog/abc123/xyz",`
   `"type": "Article",`
   `"url": "http://example.org/blog/2011/02/entry",`
   `"name": "Why I love Activity Streams"`
  `},`
  `"target" : {`
   `"id": "http://example.org/blog/",`
   `"type": "OrderedCollection",`
   `"name": "Martin's Blog"`
  `}`
`}`

### Sequence Diagrams


   ![Basic Sequence Diagram (4)-1](https://user-images.githubusercontent.com/26122094/66722647-0eb75600-ee19-11e9-8445-c4cd26a365a7.jpg)



![Basic Sequence Diagram (3)-1](https://user-images.githubusercontent.com/26122094/66722653-21318f80-ee19-11e9-82ed-fbf853df6fd1.jpg)