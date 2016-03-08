<h3>What are "User Stories"?</h3>
In software development and product management, a user story is a description consisting of one or more sentences in the everyday or business language of the end user or user of a system that captures what a user does or needs to do as part of his or her job function. User stories are used with agile software development methodologies as the basis for defining the functions a business system must provide, and to facilitate requirements management. It captures the "who", "what" and "why" of a requirement in a simple, concise way, often limited in detail by what can be hand-written on a small paper notecard.

A user story encapsulates the action of one function making it possible for software developers to create a vertical slice of their work.  
<b>Source:</b> https://en.wikipedia.org/wiki/User_story

***
<h2> Example User Stories </h2>

<h3> Sharing </h3>

* As a social media user, I want to share a course on social media so that my friends can see it and be informed and maybe they want to take that course too.
    + I should be able to share on Facebook
    + I should be able to share on Twitter

<h3> Rating and Badges / Reviews </h3>

* As an attentive user, I want to rate a course page so that well organized and deserving courses can be seen on top of the searches and prioritized over courses having the same topic.

     + Rating should be over 5.
     + Rate should be Integer.
     + I should not be able to rate a course for twice.

* As an attentive user, I want to rate a user page so that a person who gives lectures in a professional way or a dedicated person who contributes and comments to discussions can be seen on top of the searches and prioritized over the other lecturers.

     + Rating should be over 5.
     + Rate should be Integer.
     + I should not be able to rate a user for twice but I can change my rate.

* As a typical user, I want to write a review about a course/user so that I can express my experience and people can have an idea about the course/user by reading my review.

     + I should be able to write only one review.

* As a typical user, I want to be able to upvote a review so that review has got a place on the top reviews of the course/user on its page and people can have a more accurate guideline about that course/user.
 
     + I should be able to upvote a review once.

<h3> Semantic Search </h3>
  
* As a typical user, when I search “Why is solar power is good?” I want to be able to see the related courses like clean energy, environmental pollution or global warming. Therefore, I can see recommended courses without making a new search.

     + There should be at most 10 courses.
     + Courses must be ordered by their similarities 
     + Seek bar should be on main page.
     + Results should be opened on a search page.

<h3> Searching / Search Filtering / Course Tags</h3>

* As a typical user I want to search a topic on seek bar whenever I want so that I can reach a material related to my topic.

     + Result should be open on a search page.
     + Seek bar should be on every page.


* As a typical user I want my search findings to be filterable, so that I can select the form of the material I want to see(i.e. when searching for cooking, one might want to see only video lectures etc.).

     + There should be Check boxes on the left of the main page.
     + Filters should be in categories (Date Filter, Rate Filter ... ) .

* As a teacher, I want to associate questions with my material so that people who ask that questions to the search engine can find my lectures with the related questions.

     + Only instructor can associate questions to his course.

* As an instructor, I should be able to tag my course with topics and basics of it so that when a student searches with that tag it can see my course more top of the list.

     + Only instructor should give tags to his course.

<h3> User Main Page </h3>

* As a typical user I want to register/log in to system so that I can use my profile.

    + I should register with a unique e-mail and a at least 8 character alphanumeric password.
    + I should log in with a mail adress or username and a password if I registered.

* As a typical user, I want to be able to create a user profile so that people can see my information, profile picture, my rating and have an idea about me.

    + I should be able to assign a unique username.
    + I should be able to edit my info.
    + My rating should be seen on my user page.
    + I should be able to upload profile picture .jpeg , .png.

* As a teacher, I want to be both instructor and student on same profile so that I don't waste my time switching users and also I don't force my self to keep track of these two profiles.
    
    + User profile should be generic.

* As a lecturer of a course, I want a section on my profile page about my other courses that I'm giving so that my students from that course can see and access to my other courses.
   
    + My courses should be sorted by date.
    + I can go to that course page by clicking on it.

* As a student, I want a section on my profile page about my other courses that I'm taking so that I can see what I have learned so far or switch between my courses easily.
   
    + My courses should be sorted by date.
    + I can go to that course page by clicking on it.

* As an academician, I want to be able to upload my CV to the website so that people can see my academic researches in more details.
  
    + I should be able to upload .pdf
    + The link should be seen in my profile info

<h3> Course Main Page </h3>

* As a teacher, I want to be able to write a basic description of my course on its main page and upload an icon to it so that students who come to my course can see what is in this course and what is course about or it has quizzes or homework.

     + I should be edit the information.
     + Icon should be uploaded as .ico , .jpeg

* As a typical user, before enrolling a course, I want to see what are the requirements for the course so that, I can avoid to take a course which needs detailed knowledge about the topic.

     + Advance courses must includes required knowledge
     + If the course has a previous course, it must be indicated.

* As an instructor, I should be able to upload different types of course material to the main page; therefore, the students  can reach various materials. 

     + It should support document files like .pdf, .ppt, .doc,
     + It should support multimedia files like .mp4, .mp3,
     + This materials should also be accessible from the mobile application

* As a typical user, I should be able to see and reach to the Instructor by clicking the Instructor link on the Course Page so that I can contact him or get information about him easier.

     + Link should be under the course title on the page.
     + Its punto should be adequate to see but not to disturb whole page.

* As a student I want to be able to see top review about that course on its page so that I can understand this is a great course and people got experienced after they finished it or not.

     + I should see reviews and who typed them as a box list under the course description.

* As a teacher I want to be able to add and list my Lectures on the course page so that my students can keep track of the lectures more easily.

     + It should be listed by lecture date.
     + I can delete a lecture.

* As a student I want to be able to mark a lecture of a course as 'done' so that I can remember where was I even after some time.
  
     + There should be a check box near to lecture title
     + Title background should turn into green when a checked 'done'.

<h3> Discussion Page </h3>

* As a typical user I should be able to create new discussions or questions so that I can brain-storm it with other students or our instructor can answer it .
    + I should be able to delete my question
    + I should be able to tag my question with a lecture or a topic of the course.

* As an instructor, when a student have a question , he/she should be able to ask to the discussion platform, where students can reply; so, I can save time and students can brainstorm.

    + When I make a comment, it should be in a different color. 
    + I should be able to delete comments which has false information.  

* As a user I want to be able to add pictures, videos or documents that support my replies in discussion pages, so that I can express myself more clearly.

* As an Instructor I want to be able to choose a comment as an answer or write a comment as the answer of that question, so that students can see that question is solved and approved by me.
    
    + Background color of the answer should be green.
    + Title of the Topic should be edited to "Solved" when answers is given.

* As a class mate, I want to be able to tag my friend in a comment when I want him to see it so that he can get notified about it and see it.
    
    + Name should be colored blue when it is tagged.
    + It should linked to that users main page.

<h3> Mobile Application </h3>

* As a mobile user, I want to be able to reach the website on my phone so that I can keep track of the course even I don"t have a computer by my side.

     + It should support Android. 

* As a typical user, I want to have a mobile application to get notified instantly when someone writes to the discussion that I created.

     + It should be supported on Android,
     + It should be able to give notifications,
     + It should check for an update every 15-minutes.

<h3> Self-Tests & Quizzes / Projects </h3>

* As a university student, I want to take self-tests after I study the material so that I can measure my understanding of the topic.
  
* As a university student, I want to see the answers of the tests after I take them so that I can see my mistakes and misunderstandings.

* As a student I want to be able to submit my homework or project to the course page so that my instructor can evaluate me.
   
     + It should support .zip, .doc files.

<h3> Glossary </h3>

* As a teacher I want to create a glossary page spesific to my lecture/material so that my students can easily look up the definitions and useful information on the concepts I mention in my lecture/material.

<h3> Recommendations </h3>

* As a typical user I want to be able to see recommendations regarding my current progress and interest in materials without searching(i.e. the recommendations should be on the main page of the project under the searchbar) so that I can explore related content easily.

     + There should be at most 10 trending courses.
     + They should be seen as boxes on main page.

* As a typical user I want to be able to see trending courses on the main page so that I can track popular topics and courses.
     
     + There should be at most 10 trending courses.
     + They should be seen as boxes on main page.

* As a typical user I want to see search recommendations when I'm typing on seek bar so that I can find what I was trying to mean.

     + There should be at most 10 recommendations.
     + There should be seen under the seek bar as a list.

<h3> Categorization </h3>

* As a musician, I want all the content about music to be categorized so that I can see all the materials and lectures about music processionally.

     + It should be on the left side of the page and sorted , listed.
     + I should hide it with a button.
     + It should grow to the right when I clicked on a main category to show sub categories.

<h3> Feedback / Communications / Notifications </h3>

* As a typical user I want a notification section so that whenever I tagged on a discussion or my instructor has a announcement I can immediately notified. 

* As a student I want feedback of my homework and project so that I can see my grade and overall evaluation and informe

     + Feedback should be sent by e-mail. 

* As a typical user I want to contact any other user by just a click of a button/link, either via messaging or integrated e-mail system, so that I can be productive and keep up to date with my fellow users.

* As a company manager, I want to have a system (easier than the mailing system) to communicate with my associates any time and when my workers have a question, they may reach each other easily on that system.

* As a personal trainer, i am having trouble to track the improvement of my clients or whether they are applying their program correctly or not. My phone does not stop ringing and also could not be very efficient for me to do my job. That's why i want a website to create my clients' profiles and they can text me by using that website. So that when they text me, i can see their profile and remember their progress. They should also be able to fill their daily program so that i can see whether they are applying it correctly or not.

* As a creative director, when my series is on TV, there should also be instant comments the lower right corner of the screen. A website and a messaging system should be available in order to do that. People can comment both anonymously or can create a user profile. By this, our producers and i can see what kind of interactions we will get on every scene and improve the series accordingly.

<h3>Other Examples</h3>

* As a regular citizen, I want an on line hospital system so that i will not have to go to hospital again to get my test results and see the doctor again to have some medication. When the doctor looks at my test results, he/she should write my prescription  on the internet and i should be able to get them via using some password or just my id number.

* As a basketball player, I want to enhance my shooting technique so that I can help my team win.

    + It should provide videos of top NBA shooters such as Stephen Curry and articles about shoot mechanic.
    + It should keep track of my progress.

* As a basketball coach, I want to add some materials on zone press so that my players can train themselves on free days.

    + There should be YouTube support so that the videos could be watched on app.
    + It should have a tracking system by which I can detect which of my players do not work on the tutorial.

* As a home trainer, I would like to learn new moves on fitness so that I do not have to go to the gym.

    + It should provide links of the materials for offline usage.
    + It should provide a recommendation link on before and after the workout nutrition based on my cuisine.


* As a university student, I want to see if the materials are available in my local language so that I don't waste time looking at the materials whose languages I don't speak.


* As a CmpE student, I would like to be able to see previous years projects of a lecture and to be able download the best one that is written by the students so that i can study more projects related to that lecture.