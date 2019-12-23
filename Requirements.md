# Definitions & Abbreviations
* **Visitor:** Person who enters the website.
* **User:** A general user of the system, can be both learner and teacher
* **Classroom:** Teaching or learning domain.
* **Topic:** Collection of related courses.
* **Teacher:** A user that is the creator of a specific course.
* **Learner:** A user that enrolled in a course.
* **Course:** Consists of a course title, course description, course image, sections, and labels.
* **Section:** Distinct part of the course, resources, and learning paths are under sections.
* R**esources:** Any downloadable external material or link that can be used in that section (pdf, scripts, photos, etc.)
* **Lecture:** Contains image(s), video(s) and text content.
* **Quiz:** A collection of questions.
* **Glossary:** Collection of distinctive explanations regarding the elements described within the course
* **User Profile:** Consists of user email, name, profile picture, created course list, enrolled course list.


# New Requirements
## User Requirements

1. User shall be able to annotate the contents of the webpage anonymously or personally
* 1.1. User shall be able to annotate the text in the webpage anonymously or personally
    * 1.1.1 User shall be able to annotate text using CSS selector anonymously or personally
    * 1.1.2 User shall be able to annotate text using Xpath selector anonymously or personally
    * 1.1.3 User shall be able to annotate text using a specific word anonymously or personally
    * 1.1.4 User shall be able to delete personal annotation.
    * 1.1.5 User shall not see other people's personal annotations.
* 1.2. User shall be able to annotate the images
    * 1.2.1 User shall be able to annotate an image as a whole
    * 1.2.2 User shall be able to annotate a part of an image
* 1.3. Annotation server shall be accessible to 3rd party applications with W3C Web Annotation Standards. 
2. User shall be able to see the activity stream
* 2.1 User shall be able to see activities about himself 
* 2.2 User shall be able to see activities about the learning paths he enrolled
* 2.2 User shall be able to see activities about the people he follows
3. Users shall be able to see recommendations
* 3.1 User shall be able to see recommendations about learning paths
* 3.2 User shall be able to see recommendations about people to follow
4. Users shall be able to follow
* 4.1 Users shall be able to follow other people
* 4.2 Users shall be able to follow learning paths other people published

<br/><br/><br/>
## System Requirements
1. The system shall provide an annotation server for annotation
* 1.1 The system shall allow annotation creation
* 1.2 The system shall allow annotation retrieval
* 1.3 The system shall provide a plugin for creating and retrieving annotations
2. The system shall create activities based on user actions
* 2.1 The system shall create activities about learning paths
   * 2.1.1 The system shall create activities when a new learning path is created
   * 2.1.2 The system shall create activity when a learning path is changed
   * 2.1.3 The system shall create activity when there is new content on the learning path
   * 2.1.4 The system shall create an activity when a learning path has become unavailable
   * 2.1.5 The system shall create an activity when a learning path has become available
* 2.2 The system shall create an activity when users follow users
* 2.3 The system shall create an activity when users follow learning paths
3. The system shall generate recommendations about the new learning paths that the user can take
* 3.1 The system shall generate recommendations based on tags
* 3.2 The system shall generate recommendations based on users past courses taken
* 3.3 The system shall generate recommendations based on the people users follow
* 3.4 The system shall generate recommendations based on the learning paths user follows
* 3.5 The system shall generate recommendations based on the annotations the user made 
* 3.6 The system shall generate recommendations based on the annotations other user made

# Requirements
## 1. Visitor Requirements

* 1.1. Visitors shall be able to see the landing, topics, courses, signup, login pages.
* 1.2. Visitors shall be able to search for topics or courses.
* 1.3. The visitor shall be able to sign up as a user.
* 1.4. Username, e-mail, and password is required for sign up.
* 1.5. Username and e-mail must be unique.
* 1.6. Username and password are required for login.

## 2. User Requirements
* 2.1. Users shall be able to search for topics or courses.
* 2.2. Users shall be able to click on a topic/course and see the list of courses/course details such as its short-description and image.
* 2.3. Users shall see his/her own user profile.
* 2.4. User statistics shall be displayed in the classroom dashboard.
* 2.5. Users shall be able to create a course with a title and short-description.
* 2.6. Users shall be able to update owned courses.

   * 2.6.1. Users shall be able to edit an existing course's short-description and title.
   * 2.6.2. Users shall be able to add or delete the glossary related to the course.
   * 2.6.3. Users shall be able to add, edit, reorder or delete a section related to the course.
   * 2.6.4. Users shall be able to add, edit or delete a resource related to the section.
   * 2.6.5. Users shall be able to add, edit, reorder or delete a lecture or quiz to the related section.
* 2.7. Users shall be able to search titles and labels from wiki data content by using related APIs and see the results.
* 2.8. Users shall be able to create a Glossary for a course from keyword-API matchings
* 2.9. Users shall be able to see a quiz when the quiz is started.
* 2.10. Users shall be able to restart the quiz.
* 2.11. Users shall be able to search keywords from topics, courses or labels.
* 2.12. Users shall be able to browse and explore any course through topics, labels and search results.
* 2.13. Users shall be able to follow any course that they are interested in.
* 2.14. Users shall be able to take on a section of any course.
* 2.15. Users shall be able to see the results of the quizzes that they took.
* 2.16. Users shall be able to repeat a quiz if he/she fails.
* 2.17. Users shall be not able to pass a quiz without reaching the success criteria of the quiz.
* 2.18. A learner shall not be able to enter to the next steps of a Learning-Path without passing the current step if it is a linked section.
* 2.19. Quiz-Session shall be finished when the passing score is fulfilled.
* 2.20. Users shall be notified to be successful or not when Quiz-Session is finished
* 2.21. Users shall be notified when Section is completed
* 2.22. A user shall be able to exit the Section/Course at anytime
* 2.23. Progress of a user in a Section is not deleted when the learner exited from the Section.

3. Course Requirements

* 3.1. A course must have a title and topic.
* 3.2. A course may have a label.
* 3.3. A course must have an image.
* 3.4. A course must be visible by users if it is published.
* 3.5. A course must have at least one section and this Section must have a Lecture or Quiz if it is published.
* 3.6. A course may have a glossary.
* 3.7. A section may have resources.
* 3.8. A course can have more than one section, resources, lecture, and quiz.
* 3.9. A learning path is consecutive collection of lectures and quizzes. No upper limit for lectures and quizzes.
* 3.10. Written, visual, audio material can be used in lectures and quizzes.
* 3.11. A quiz must have at least one question.
* 3.12. A question must have at least one answer.
* 3.13. Quizzes should have success criteria. Criteria can be a score of that quiz or just participating in the quiz.
4. System Requirements

* 4.1. The application shall be deployed to the internet.
* 4.2. Application shall be usable via a browser.
* 4.3. The system will use Python as the programming language, Django as the framework.
* 4.4. The system will use PostgreSQL as a database.

