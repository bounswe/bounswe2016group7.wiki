<h2>Summary</h2>

   Our project is based on the idea of creating a learning platform that unities learners and teachers. It will enable learners to reach various materials that the teacher provided for the topic. Both teachers and learners will have their profile accordingly, so that the explorers can not open a new topic page, can only contribute to the page via their comments and questions. 
 
   Individuals can reach the materials by searching related words and also be able to tag the contents which is also useful to facilitate semantic search and recommendations. Users can also make comments, rate the creator of the page, see their profiles and reach many information about them. 
   
   Maintaining a feedback system is also important for us. The progress of the student will be tracked to improve the  content as well as to provide feedback to the teacher.

   Furthermore, there will be a web and mobile client (android) model for this project.
 
<h2>Glossary</h2>
<b>System</b>: The software that is being developed.  
<b>User</b>: A person or a code segment that interacts with the system.  
<b>Member:</b> A user that is registered to the system.   
<b>Creator:</b> A member who has the privilege to add or modify the topics.  
<b>Explorer:</b> A member who is signed up to the system and does not have the privileges as the creator(They can still interact with the topics by commenting, rating etc.).  
<b>Commentor:</b> A member who comments on any discussion page of any topic.  
<b>Register (Sign up):</b> Providing an e-mail or a username and, a password and in return being accepted by the system as a member. Members have privilege interact with the content on the system.  
<b>Log in (Sign in):</b> Entering the e-mail or the username and, the password previously provided in order to act as a member.  
<b>Topic</b>: The main content on the system that is a page of short educational information, lecture or story.  
<b>Topic Pack</b>: A list of topics that can be created by the "Creator" of topics in that list. The topics in this list are usually about a single subject that is divided into smaller chunks.  
<b>Content</b>: A piece of information that is in the system including text, pictures, videos, etc.  
<b>Landing Page</b>: The main page that is displayed to a guest user(a user that is not signed up or logged in).  
<b>Rating</b>:  A simple positive/negative integer value assigned to any topic, comment or member that shows the consensus of other users about it.  
<b>Discussion Page/Tab</b>: A page/tab associated with every topic page in the system that the members can comment upon the topic, discuss related material and add further content as they please.  
<b>Quiz Page/Tab</b>:  A page/tab associated with every topic page in the system that contains short tests consisting of multiple choice questions on the topic so that the members can test their knowledge on the topic. 
<b>Review</b>: A special type of a comment.  
<b>Glossary</b>: A dictionary written by creator to declare some ambiguous words or terms.  

<h2>Requirements</h2>
<h3>1.Functional Requirements</h3>
<h4>1.1. Sign Up/ Sign In Requirements</h4>
&emsp;1.1.1. New users shall be able to sign-up using a valid e-mail address, a username and a password.  
&emsp;1.1.2. There shall not be any payment during registration.  
&emsp;1.1.3. Registered users shall be able to sign-in using their usernames and passwords after they activate their &emsp;accounts via email.  
&emsp;1.1.4. Registered users shall be able to change their password at any time.  
&emsp;1.1.5. User shall be able to reset password when necessary.  
&emsp;1.1.6. The system shall ask for a valid organization or domain email for creating a "Creator" type of user.  
<h4>1.2. User Profile Requirements</h4>  
&emsp;1.2.1. Every user shall have their own profile page where they can access and see information below.    
&emsp;&emsp;1.2.1.1. Users shall be able to upload a profile picture.  
&emsp;&emsp;1.2.1.2. Users shall be able to change their profile picture later on.  
&emsp;&emsp;1.2.1.3. Users shall see their progress on quizzes related topics.  
&emsp;1.2.2. Creator type users shall have exclusive information below on profile page.  
&emsp;&emsp;1.2.2.1. Creator type users shall see their rating over 5.  
&emsp;&emsp;1.2.2.2. Creator type users shall see their topics they created.  
&emsp;&emsp;1.2.2.3. Creator type users shall see badges to identify them.  
&emsp;&emsp;1.2.2.4. Creator type users shall see a button to create a new topic.  
&emsp;1.2.3. Every user shall be able to rate "Creator" type users via profile page.  
&emsp;1.2.4. Every user shall be able to write review about a "Creator".  
&emsp;1.2.5. Top reviews sorted by average rating, shall be on the Creator's user page.  
&emsp;1.2.6. The system shall have a badge system to distinguish active "Creators" with more than 5 topics.   
<h4>1.3. Search Requirements</h4> 
&emsp;1.3.1. Users and guests shall be able to search topics semantically.  
&emsp;1.3.2. There shall be a search result page.   
&emsp;&emsp;1.3.2.1. Result page shall show topic headers as a list.  
&emsp;&emsp;&emsp;1.3.2.1.1. Every result shall be linked to its topic page.  
&emsp;&emsp;&emsp;1.3.2.1.2. Every result shall display the creator of it.  
&emsp;&emsp;&emsp;1.3.2.1.3. Every result shall display the first 60 characters of the material of the topic.  
&emsp;&emsp;&emsp;1.3.2.1.4. Every result shall display containing tags related to the query.     
&emsp;&emsp;&emsp;1.3.2.1.5. Every result shall display the creation date.  
&emsp;&emsp;1.3.2.3. Result page shall have a filter section on the side of page.  
&emsp;&emsp;&emsp;1.3.2.3.1. Result page shall have a date filter.   
&emsp;&emsp;&emsp;1.3.2.3.2. Result page shall have a rating filter.  
&emsp;1.3.3. Users shall be able to search by "Creator" or topic name.       
<h4>1.4. Topic Requirements</h4>  
&emsp;1.4.1. Creator type users shall be able to create topics or topic packs.  
&emsp;1.4.2. Creator type users shall be able to delete or modify their own existing topics and topic packs.    
&emsp;&emsp;1.4.2.1. Creator type users shall be able to add or remove an existing topic to an existing topic pack.  
&emsp;1.4.3. Users shall be able to rate the topics over 5.    
&emsp;1.4.4. Users shall be able to check topics as "interested" to add it to their list in their main page.   
&emsp;1.4.5. Every topic shall have a main page consisting of 3 tabs.  
&emsp;&emsp;1.4.5.1. Every topic shall have a materials tab.  
&emsp;&emsp;&emsp;1.4.5.1.1 Materials tab shall include documents(.word,.pdf,.pptx(max. 20MB each)) that is added by &emsp;&emsp;&emsp;creator of topic.    
&emsp;&emsp;&emsp;1.4.5.1.2 Materials tab shall be able to be edited by Creator.  
&emsp;&emsp;&emsp;1.4.5.1.3 Materials tab shall have pictures maximum 20MB.  
&emsp;&emsp;&emsp;1.4.5.1.4 Materials tab shall have Youtube videos (via youtube API).  
&emsp;&emsp;&emsp;1.4.5.1.4 Content in materials tab must not exceed 2 pages(Or 6000 characters as text). 
&emsp;&emsp;&emsp;1.4.5.1.5 Creator can select whether the content in materials tab shall be revealed immediately or with a certain delay(10 mins, 1 hr, 24 hrs, 100 comments, 200 comments).  
&emsp;&emsp;1.4.5.2. Every Topic shall have a  discussion tab.  
&emsp;&emsp;&emsp;1.4.5.2.1. Discussion tab shall display all comments as a list box.  
&emsp;&emsp;&emsp;&emsp;1.4.5.2.1.1. Comments shall be rateable over 5.  
&emsp;&emsp;&emsp;&emsp;1.4.5.2.1.2. Comments shall contain username of Commentor as a link to user profile.  
&emsp;&emsp;&emsp;&emsp;1.4.5.2.1.3. Comments shall have profile picture of Commentor.  
&emsp;&emsp;&emsp;&emsp;1.4.5.2.1.4. Comments shall have a date/time information.  
&emsp;&emsp;&emsp;&emsp;1.4.5.2.1.5. Comments shall have a rate information.  
&emsp;&emsp;&emsp;1.4.5.2.2. Creator of that topic shall be able to hide comments.  
&emsp;&emsp;&emsp;1.4.5.2.3. Users shall be able to add new comments.  
&emsp;&emsp;&emsp;1.4.5.2.4. Users shall be able to hide their comments.  
&emsp;&emsp;1.4.5.3. Every Topic shall have a quiz tab.  
&emsp;&emsp;&emsp;1.4.5.3.1 Quizzes shall consist of multiple choice questions.  
&emsp;&emsp;&emsp;1.4.5.3.2 Users shall be able to see their scores after clicking the evaluate button at the end.  
&emsp;&emsp;&emsp;1.4.5.3.3.Creator type users shall be able to edit quizzes tab.  
&emsp;&emsp;&emsp;1.4.5.3.4.Topic packs shall take every single quiz of the topic it includes into consideration while   &emsp;&emsp;&emsp;calculating the overall score/completion rate.     
&emsp;1.4.6. Creator type users shall be able to tag the topics they create.  
&emsp;1.4.7. Every topic shall have a description.  
&emsp;1.4.8. Every topic shall have a glossary.  
&emsp;1.4.9. Creator shall be able to edit glossary.  
<h4>1.5. Main Page Requirements</h4>
&emsp;1.5.1 When site is opened by guest user main page shall be displayed.  
&emsp;1.5.2 Main page shall contain a header with a search bar, with filtering options.  
&emsp;1.5.3 Main page shall contain a toolbar with login - signup buttons.  
&emsp;1.5.4 Main page shall contain a list of top topics sorted by average rating.  
&emsp;1.5.5 Main page shall contain a list of top creators sorted by average rating.  
&emsp;1.5.6 Main page shall contain a list of categories.    
&emsp;&emsp;1.5.6.1 Tags shall become categories if they are frequently searched or used.  
&emsp;1.5.7 Main page shall contain a link to the profile page of logged in user.  
&emsp;1.5.8 Main page shall contain a list of recommended topics to the user.  
&emsp;1.5.9 Main page shall contain topics that the user commented on as a list. 
<h4>1.6. Mobile App Requirements</h4>
&emsp;1.6.1. Mobile App shall have all functions that website has.    
<h4>1.7. Recommendation Requirements</h4>
&emsp;1.7.1. Recommendations shall be based on tags on topics.  
&emsp;1.7.2. The system shall recommend new topics based on what tags the topic user interacted with.  
&emsp;1.7.3. The system shall show a link to a topic pack if the topic that is being viewed is included in a topic pack   &emsp;with multiple topics.   
<h3>2.Non-Functional Requirements</h3>  
<h4>2.1. Portability</h4>  
&emsp;2.1.1. The website should support the modern web browsers(chrome, opera, safari etc.) and internet explorer +11  
&emsp;2.1.2. The mobile application should support Android OS 4.0 or higher.  
&emsp;&emsp;2.1.2.1. The application should support the most recent API level.  
<h4>2.2. Flexibility</h4>  
&emsp;2.2.1. The software shall be designed in a modular pattern so that new features could be introduced efficiently.  
<h4>2.3. Modifiability</h4>  
&emsp;2.3.1. Developers shall be able to update the software in order to solve the problems of users and customers.  
&emsp;2.3.2. The system shall have an administration that can be used to monitor users and topics.   
<h4>2.4. Security</h4>  
&emsp;2.4.1. There should be a mechanism to protect private information and database from unwanted people.  
&emsp;2.4.2. Accessing personal data of a user shall require authentication of the user.  
<h4>2.5. Reliability</h4>  
&emsp;2.5.1. The system shall be available %99.9 of the time.  
&emsp;2.5.2. The system shall be restarted in at most 2 hours in an event of failure. 