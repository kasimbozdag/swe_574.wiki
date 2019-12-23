## News System

In this project, news system is developed using Django and Signals framework. This system works together with the Activity Stream Server. The purpose of the news is to make users aware of their followers actions and to create a social environment. With news page, users can see;

- which courses did the users they follow enrolled.
- which courses did the users they follow completed.
- which courses did the users they follow created.
- which sections did the users they follow added.
- which user followed them.
- which topics did the users they follow created.


Signals framework works as a middle man between the database and Django. When a data is saved, created or deleted, signals get an event that carries the data and the sender.For example; when a course is created, a signal is sent to signals framework, carrying course data and the sender data. After receiving the signal, course data is transformed into json-ld by model ActivityStream_JSON. After the transformation is verified, the json-ld is sent to the Activity Stream server. 

To receive the news, we make a call to the Activity Stream Server.The get call is made on 'actor' or 'object'. First we get a list of users that we follow, then make a get request based on 'actor', which is given the users.
After receiving the json-ld list, this list is parsed in to a model list. This model list is then used to display the news.