# Annotation System
## Parts
Annotation system consist of three components; annotation creator chrome extension, annotation reader chrome extension, and annotation server.
### Annotation Creator Chrome Extension
This extension only creates annotations and sends them to annotation server. Annotation creation is done in "annotation.js" file and sending and receiving annotations are handled in "eventScript.js" file. The actions are triggered by page events (such as mouse-up or right-click events) on "eventScript.js" file. After detection of these events a message is transferred over chrome message protocol with a port number to create an annotation data (this is represented by create data (annotation) in the diagram). This data then transferred to "annotation.js" file by chrome messaging. There it is sent to annotation server with or without a token to perform a db writing operation. The creator extension is not responsible for any annotation reading and that's part of the next section.

![](https://eksiup.com/images/42/56/tk313961dxyr.png)

### Annotation Reader Chrome Extension


![](https://eksiup.com/images/12/97/pt3139624p6h.png)

### Annotation Server


![](https://eksiup.com/images/31/26/je3139633vpo.png)
