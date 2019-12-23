# Recommendation System

With the rise of the internet recommend new content to users has become a very important part of the web. From Youtube to Amazon to Netflix many major companies are using the recommendation to expand their customer base and revenue. Sometimes the recommendation becomes as important as the product itself. Many of the e-commerce sites use recommendations as well. Even in social media like facebook and linkedin and twitter use recommendations to increase the user social network and keep them engaged.

So, since it has such an important role to play in how we interact on the web, how is it done? Recommendations used to be done in a statistical way using different algorithms and formulas, but now, since we use machine learning in every part of life, it is naturally used in recommendations. But we will not mention how it is done with deep learning since we have not used it in this project.

There are 2 ways to implement a recommendation system one is collaborative the other is content-based. We are going to use a little of both in this project. 

Collaborative methods use past information about users and items, match similar users with similar items. In this method, the system takes the past data and make a prediction of the likelihood a user will like an item and recommends them accordingly.

The content-based method use interaction between a user and an item plus additional information about the user like age, sex, job, etc. It creates a relation matrix using users and items feature and makes a recommendation based on that.

In our project, we mainly used the collaborative method. We looked user past, see what kind of classes the user took and make a prediction based on that. It was a little like content-based because we can think of the glossary of a course as its feature and the classes a user took and the people the user fallowed as user's feature.

Until here was general information about the recommendation system. From here on we will talk about the specifics in our project.

We will start with the requirements. 


3. The system shall generate recommendations about the new learning paths that the user can take
* 3.1 The system shall generate recommendations based on tags
* 3.2 The system shall generate recommendations based on users past courses taken
* 3.3 The system shall generate recommendations based on the people users follow
* 3.4 The system shall generate recommendations based on the learning paths user follows
* 3.5 The system shall generate recommendations based on the annotations the user made 
* 3.6 The system shall generate recommendations based on the annotations other user made

These were the original recommendations that were conceived at the beginning of the project. There were some changes along the way. The user is only able to follow other users in the system so the requirement 3.4 is out. And requirement 3.1 and 3.2 are used to create a single rating and then it is combined with 3.3. the requirements 3.5 and 3.6 were not implemented because of the time constraint. Currently, the annotation server is ready but we did not have the time to incorporate it into the recommenadation system.

So, we will only mention how we did 3.1, 3.2, and 3.3.

Here the were tags which are sometimes referred to as labels are actually is the glossary of the course. So, our main recommendation is done by using these items in the glossary which are items(labels, identifiers) from wikidata. What we do is, we get all the course that the user has taken, and make all of their glossary items into a set and take the glossary items of every course individually as a set make a comparison between this to set and try to find similarities.

Let's say the user has enrolled in three courses. Course 1 has glossary items temple(Q44539), religion(Q9174), historic site(Q1081138), Course 2 has glossary items Mesopotamia(Q11767), and castle(Q23413) course 3 has glossary items fish(Q152), lake(Q23397), and university(Q3918). These make a set of wikidata identifiers consist of Q44539 Q9174 Q1081138 Q11767 Q23413 Q152 Q23397 Q3918. And let's say there is another course that the user has not taken and has not created which has glossary items subterranea(Q863404), mystery(Q1247195), and city(Q515). Our system looks at these two sets of the wikidata identifiers and tries to generate a rating for the course mentioned last.

Now we will mention how this rating is generated. We use three different similarities to decide on one rating. These similarities as follow:

First, we use similarities between properties and objects they have. We get six parameters from this query: number of common distinct properties, number of all distinct properties, number of common distinct objects, number of all distinct objects, and number of common properties and objects(not distinct), number of all properties and objects.
Second, we use same query but instead of all the properties, we use the most common properties. We can change these from the most common properties to any properties we want. We can decide which properties to use. It returns the same parameters as the first query. Third, we look at the instance of property and try to find if two sets of identifiers have common properties and objects at higher levels in the tree. Here the returned parameters are the common ancestors and all the ancestors.

After we get all these parameters we turn them into ratios(number of common distinct properties/number of all distinct properties and so on and so for) and add up to create a rating. Then save them in the database and call the recommendation when necessary.

This is how we implemented the recommendation system.








