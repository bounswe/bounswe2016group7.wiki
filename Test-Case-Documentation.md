| Test Case 1  |  |
|---|---|
| Design Date | 26/04/2016 |
| Test Title | Register to System  |
| Purpose  | To test if an unregistered individiual can register to the system. |
| Preconditions | - Email must be valid.|
||- Password must be at least 6 characters.|
||- User name should not be in use.  |
|Post Conditions|- There is a new user in the system. |  

| Test Steps | Data | Expected Results |
|---|---|---|
|1.User enters website.|url = "http://www.group7project.com"|1.Homepage is displayed.|
|2.User clicks "Sign Up".|---|2.System should provide a registration form to the user.|
|3.User enters his username.|Username = "osmanThEdestroyer"|3.Green tick appears near the field.|
|4.User enters his e-mail address.|Email = osmanDestroyeR@det.net|4.Green tick appears near the field.|
|5.User enters his password.|Password = "316269"|5.Green tick text appears near the field.|
|6.User enters his password again for confirmation.|Password_again = "316269"|6.Green tick text appears near the field when passwords match.|
|7.User clicks "OK".|---|7.System sends an email to the user.|
|8.User checks his email, clicks on verification link.|---|8.Succesfull Verification page appears.|
***

| Test Case 2  |  |
|---|---|
| Design Date | 26/04/2016 |
| Test Title | Login to System  |
| Purpose  | To test if a registered individiual can login to the system. |
| Preconditions | - User must have an account.|
|Post Conditions|- User is logged in and can use the functions dedicated to a logged in user. |  

| Test Steps | Data | Expected Results |
|---|---|---|
|1.User enters website.|url = "http://www.group7project.com"|1.Homepage is displayed.|
|2.User clicks "Login".|---|2.Username and password field appear.|
|3.User enters username.|Username = "osmanThEdestroyer"|3.Green tick appears near the field.|
|4.User enters password.|Password = "316269"|4.Green tick appears near the field.|
|5.User clicks "Login" again.|---|5.Successful login prompt displayed|
***
| Test Case 3  |  |
|---|---|
| Design Date | 26/04/2016 |
| Test Title | Log out from System  |
| Purpose  | To test if a registered and logged in individiual can log out of the system. |
| Preconditions | - User must have an account.|
| | - User must be logged in|
|Post Conditions|- User is logged out of the system. |  

| Test Steps | Data | Expected Results |
|---|---|---|
|1.User clicks "Log Out".|---|1.Message box appears, confirming log out. "Yes" or "No" buttons appear.|
|2.User clicks "Yes".|---|---|

***
| Test Case 4  |  |
|---|---|
| Design Date | 26/04/2016 |
| Test Title | Create a new Topic as a Creator  |
| Purpose  | Creator wants to create a new topic. |
| Preconditions | User must be logged in.|
|| User must be a Creator.|
|| User must on his Profile Page.|
|Post Conditions| Topic is created.|
|| Topic is added under the section of "My Topics" of the Creator.|

| Test Steps |Data |Expected Results |
|---|---|---|
|Creator clicks "Create New Topic".|---|Create Topic page is displayed.|
|Creator writes Title|Title = "What you know about Kebab?"|---|
|Creator writes Material|Material = "TTTurkey is the homeland of the Kebab"|---|
|Creator selects question number|question number = 1|---|
|Creator writes question and answers|question = "Where is the home land of the Kebab?" answer1 = "Turrkey" answer2="USA" answer3="Uganda"|---|
|Creator selects true answer|true answer = "1st"|---|
|Creator clicks done|---|Topic is created, Topic page is displayed.|
***
| Test Case 5  |  |
|---|---|
| Design Date | 26/04/2016 |
| Test Title | Edit A Quiz Question  |
| Purpose  | Creator wants to edit a question that he/she wrote previously |
| Preconditions | User must be logged in.|
|| User must be a Creator.|
|| User must wrote a quiz question previously.|
|Post Conditions| Quiz question is changed|

| Test Steps |Data |Expected Results |
|---|---|---|
|Creator enters his topic.|Topic = "What you know about Kebab?"|Topic page is displayed.|
|Creator clicks "Edit"|---|Edit Topic page is displayed.|
|Creator selects question number that he/she wants to edit| question number = 2|Information of Question 2 appears|
|Creator edits answer1| answer1 changed to "Turkey" from "Turrkey" |---|
|Creator cliks "Done"|---|Quiz is edited, Topic Page is displayed| 
***
| Test Case 6  |  |
|---|---|
| Design Date | 26/04/2016 |
| Test Title | Edit Material Tab of A Topic  |
| Purpose  | Creator wants to edit material that he/she wrote previously |
| Preconditions | User must be logged in.|
|| User must be a Creator.|
|| User must wrote information to Material|
|Post Conditions| Material tab is changed|

| Test Steps |Data |Expected Results |
|---|---|---|
|Creator enters his topic.|Topic = "What you know about Kebab?"|Topic page is displayed.|
|Creator clicks "Edit"|---|Edit Topic page is displayed.|
|Creator edits Material| Sentence in the Material "TTTurkey is the homeland of the Kebab" to "Turkey is the homeland of the Kebab" |---|
|Creator cliks "Done"|---|Material is changed, Topic Page is displayed| 
***
| Test Case 7  |  |
|---|---|
| Design Date | 26/04/2016 |
| Test Title | Delete a discussion as a Creator  |
| Purpose  | Creator wants to delete a discussion under one of his/her topic. |
| Preconditions | User must be logged in.|
|| User must be a Creator.|
|| User must on his Topic Page|
|Post Conditions| Discussion is deleted|
|| All comments under that discussion is not valid anymore for any user.|

| Test Steps |Data |Expected Results |
|---|---|---|
|Creator enters his topic.|Topic = "What you know about Kebab?"|Topic page is displayed.|
|Creator clicks "Discussion Tab"|---|Discussion tab is displayed.|
|Creator clicks delete button on the discussion|Discussion = "I dont like this topic, and i spam this discussion for no reason"|Creator is asked that he/she is sure about it.|
|Creator cliks confirm|---|Discussion is deleted, Discussion tab is displayed.| 
***
| Test Case 8  |  |
|---|---|
| Design Date | 26/04/2016 |
| Test Title | Delete a comment as a Creator  |
| Purpose  | Creator wants to delete a comment under one of his/her topic. |
| Preconditions | User must be logged in.|
|| User must be a Creator.|
|| User must on his Topic Page.|
|Post Conditions| Comment is deleted.|
|| Comment under that discussion is not valid fot that user anymore.|

| Test Steps |Data |Expected Results |
|---|---|---|
|Creator enters his topic.|Topic="What you know about Kebab?"|Topic page is displayed.|
|Creator clicks "Discussion Tab"|---|Discussion tab is displayed.|
|Creator clicks the discussion|Discussion = "Wow, where can I find that taste?"|Comments under this discussion is displayed.|
|Creator deletes the comment|Comment = "You will never find it ha ha"|Creator is asked that he/she is sure|
|Creator cliks confirm|---|Comment is deleted, Discussion is displayed.|
***
| Test Case 9  |  |
|---|---|
| Design Date | 26/04/2016 |
| Test Title | Add A Quiz Question As Creator  |
| Purpose  | Creator wants to add a quiz question to his/her topic. |
| Preconditions | User must be logged in.|
|| User must be a Creator.|
|| User must be on his/her topic's quiz tab.|
|Post Conditions| Question is added under the quiz tab of the related topic.|

| Test Steps |Data |Expected Results |
|---|---|---|
|Creator clicks "Add Question".|---|"Add Question Page" is displayed.|
|Creator writes the question|Question: "Which country currently emits the most greenhouse gasses?"|---|
|Creator writes the choices|Choices: "USA" "China" "Russia" "India"|---|
|Creator specifies the correct answer|Correct answer: USA|---|
|Creator clicks done|---|Question is added, quiz tab of the topic is displayed.|
***
| Test Case 10  |  |
|---|---|
| Design Date | 26/04/2016 |
| Test Title | Add A Discussion  |
| Purpose  | User wants to add a discussion to a topic. |
| Preconditions | User must be logged in.|
|| User must be on the related topic's discussion tab.|
|Post Conditions| Discussion is added under the discussion tab of the related topic.|

| Test Steps |Data |Expected Results |
|---|---|---|
|User clicks "Add Discussion".|---|"Add Discussion Page" is displayed.|
|User writes his/her opinions/questions|Discussion: Climate change is impossible.|---|
|User clicks done|---|Discussion is added, discussion tab of the topic is displayed.|
***
| Test Case 11  |  |
|---|---|
| Design Date | 26/04/2016 |
| Test Title | Add A Comment to A Discussion  |
| Purpose  | User wants to add a comment to a discussion of a topic. |
| Preconditions | User must be logged in.|
|| User must be on the related topic's discussion tab.|
|Post Conditions| Comment is added under the related discussion, under discussion tab of the related topic.|

| Test Steps |Data |Expected Results |
|---|---|---|
|User clicks "Reply" button above the related discussion.|---|"Add Comment Page" is displayed.|
|User writes his/her comments/answers.|Comment: It is possible because...|---|
|User clicks done|---|Comment is added, discussion tab of the topic is displayed.|
***
| Test Case 12  |  |
|---|---|
| Design Date | 27/04/2016 |
| Test Title | Rate a creator  |
| Purpose  | User wants to rate a creator |
| Preconditions | User must be logged in.|
|| User must be on the related creator.|
|Post Conditions| Average rating is displayed as star on the rated creator.|

| Test Steps |Data |Expected Results |
|---|---|---|
|User clicks "Rate" button above the related creator.|---|"Rate Bar" is displayed.|
|User selects a number|3|---|
|User clicks ok|---|Creator is rated, and average rating of him/her is displayed.|
***
| Test Case 13  |  |
|---|---|
| Design Date | 27/04/2016 |
| Test Title | Rate a comment of a discussion  |
| Purpose  | User wants to rate a comment of a discussion of a topic. |
| Preconditions | User must be logged in.|
|| User must be on the related topic's discussion tab.|
|Post Conditions| Comment is rated under the related discussion, under discussion tab of the related topic, and average rating is displayed as stars.|

| Test Steps |Data |Expected Results |
|---|---|---|
|User clicks "Rate" button near the related comment.|---|"Rate Bar" is displayed.|
|User selects a number|4|---|
|User clicks ok|---|Comment is rated, average rating is displayed near the comment,and discussion tab of the topic is displayed.|
***
| Test Case 14  |  |
|---|---|
| Design Date | 27/04/2016 |
| Test Title | Rate a topic  |
| Purpose  | User wants to rate a topic |
| Preconditions | User must be logged in.|
|| User must be on the related topic's page.|
|Post Conditions| Average rating is displayed as star on the rated topic.|

| Test Steps |Data |Expected Results |
|---|---|---|
|User clicks "Rate" button above the related topic.|---|"Rate Bar" is displayed.|
|User selects a number|5|---|
|User clicks ok|---|Topic is rated, and its average rating is displayed.|