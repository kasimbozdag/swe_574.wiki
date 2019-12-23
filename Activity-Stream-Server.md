## activity stream server
  Activity stream server has been developed using Nodejs as a server side language and integrated with firebase realtime database, firebase offers scalability for such database to be integrated with several server side programming languages. 

The main goal was to develop activity stream server in order to be integrated with Ocial website, ocial website allows its user to do wide range of activities such as creating a learning path, follow a learning path, follow a teacher, unfollow a teacher, doing a certain action to a learning path which was created by the same user. However, theses activities should be stored as JSON-LD using activity stream server to eventually be stored in the firebase real time database. 

## system design of activity stream server:

sequence diagram of making a POST http request by front end in order to store activity stream of a certain user:

![activityStream](https://raw.githubusercontent.com/mdo91/learningPlatform/master/Untitled%20Diagram.png)

AS the sequence diagram illustrates the post request should be as following:

```
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "summary": "kasim updated muscle car to be  cars for breaking through mountains  ",
  "type": "update",
  "actor": "http://example/userprofile/kasim",
  "object": "http://example.com/courseId324",
  "published" : "2015-02-10T15:04:55Z"
}
```
The following json response is retrieved as a successful insertion in fireBase:

```
{
   "responseCode":"0",
   "responseDescription":"Activity has been created successfully"
}
```
 