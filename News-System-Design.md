## News System

In this project, news system is developed using Django and Signals framework. This system works together with the Activity Stream Server. The purpose of the news is to make users aware of their followers actions and to create a social environment. With news page, users can see;

- which courses did the users they follow enrolled.
- which courses did the users they follow completed.
- which courses did the users they follow created.
- which sections did the users they follow added.
- which user followed them.
- which topics did the users they follow created.


Signals framework works as a middle man between the database and Django. When a data is saved, created or deleted, signals get an event that carries the data and the sender.For example; when a course is created, a signal is sent to signals framework, carrying course data and the sender data. After receiving the signal, course data is transformed into json-ld by model ActivityStream_JSON. After the transformation is verified, the json-ld is sent to the Activity Stream server. 

<img width="684" alt="Screen Shot 2019-12-23 at 13 48 58" src="https://user-images.githubusercontent.com/26122094/71353876-5e3d9f00-258b-11ea-9ed4-12991e98c4a3.png">

This model is created to make the activity streams easier to display on the front end.Also with the help of this model, we can verify if the activity stream json-ld is up to standards and will the website be able to use this json-ld.The validation is done by comparing json-ld fields to the models fields. If any is missing, than the json-ld is not in the correct format.



To receive the news, we make a call to the Activity Stream Server.The get call is made on 'actor' or 'object'. First we get a list of users that we follow, then make a get request based on 'actor', which is given the users.
After receiving the json-ld list, this list is parsed in to a model list. This model list is then used to display the news.

<img width="758" alt="Screen Shot 2019-12-23 at 13 49 29" src="https://user-images.githubusercontent.com/26122094/71353868-5aaa1800-258b-11ea-8036-8743b67854be.png">

<img width="786" alt="Screen Shot 2019-12-23 at 13 49 24" src="https://user-images.githubusercontent.com/26122094/71353874-5d0c7200-258b-11ea-94e9-8909ab393323.png">


This image demonstrates the user creating a new course and how it is being processed and sent to activity stream servers



<img width="933" alt="Screen Shot 2019-12-23 at 12 54 14" src="https://user-images.githubusercontent.com/26122094/71353844-4ebe5600-258b-11ea-8a1f-831030e6b99d.png">




This image explains the news page. How the user can gets other users activities and displays them.




<img width="963" alt="Screen Shot 2019-12-23 at 12 05 23" src="https://user-images.githubusercontent.com/26122094/71353858-541ba080-258b-11ea-8e62-324693a14530.png">






