[Diagram Project Link](https://www.lucidchart.com/invitations/accept/a536e2f1-8660-4474-8533-3c12c84ecd3a)

![](https://www.lucidchart.com/publicSegments/view/1870a95e-2f95-456f-b648-bc20feec013b/image.png)

##Use Cases

###Use Case 1: Registration

* Actors: Guest
* Purpose: Registration (Sign-Up)
* Preconditions:
     + Guest must have a valid email address.
     + Organization mail is needed if guest wants to be a creator.
     + Guest must choose a proper unique username.
     + Guest must have a password.
* Action Items:
     + Guest clicks to sign-up button on the main page.
     + Sign-up page is shown.
     + Guest types his/her mail, username and password.
     + Guest pushes to sign-up complete button.
* Post-conditions:
     + Account will be created and validation mail is sent to e-mail adress.

###Use Case 2: Log-in

* Actors: Registered User
* Purpose: Log-in to site
* Preconditions:
     + User must be registered to the site.
     + Validation mail must be checked.
* Action Items:
     + User clicks to the log-in button.
     + Log-in page is shown.
     + User types his/her username and password.
     + User pushes log-in complete button.
     + System checks the information.
* Post-conditions:
     + If username and password checks true, user logs in to system.
     + User is directed to home page.
     + If username and password doesn't check, system tells user that this information is not valid.

###Use Case 3: Guest Basic Search

* Actors: Guest
* Purpose: Searching a query
* Preconditions: None
* Action Items:
     + Guest opens the website.
     + Guest types the query on search bar.
     + Guest clicks Search button.
     + System returns with a result page.
* Post-conditions:
     + If there is a result, it is shown in result page in a list.
     + When guest wants to click to a result. Sign-up page appears and system tells guest that only registered users can open a result.

###Use Case 4: Registered User Basic Search

* Actors: Registered User
* Purpose: Searching a query
* Preconditions: 
     + User must logged in to system.
* Action Items:
     + User types the query on search bar.
     + User clicks Search button.
     + System returns with a result page.
* Post-conditions:
     + If there is a result, it is shown in result page in a list.
     + When user clicks to a result he/she is directed to the page he/she wants.

###Use Case 5: Creating a Topic

* Actors: Creator
* Purpose: Creating a Topic
* Preconditions: 
     + Creator must be logged in.
* Action Items:
     + Creator clicks his profile button.
     + Profile page is shown.
     + Creator clicks Create a New Topic button.
     + Creation page is shown.
     + Creator types a title.
     + Creator adds material,discussion,tag and quiz as he/she wants.
     + Creator clicks create completion button.
     + System takes information and processes it.
* Post-conditions:
     + Topic is created and added to the list of creator.
     + If creation is ended up in success, creator is directed to the topic page.

###Use Case 6: Editing a Topic

* Actors: Creator
* Purpose: Editing a Topic
* Preconditions: 
     + Creator must be logged in.
     + Creator must have created his/her own topic.
* Action Items:
     + Creator clicks his profile button.
     + Profile page is shown.
     + Creator clicks a topic from his/her topic list.
     + Topic page is shown.
     + Creator clicks edit button.
     + Edit page is shown.
     + Creator edits material,discussion,tag and quiz as he/she wants.
     + Creator clicks edit completion button.
     + System takes information and processes it.
* Post-conditions:
     + Topic is edited and changed as creator wants.
     + If edition is ended up in success, creator is directed to the topic page.

###Use Case 7: Deleting a Topic

* Actors: Creator
* Purpose: Deleting a Topic
* Preconditions: 
     + Creator must be logged in.
     + Creator must have created his/her own topic.
* Action Items:
     + Creator clicks his profile button.
     + Profile page is shown.
     + Creator clicks a topic from his/her topic list.
     + Topic page is shown.
     + Creator clicks delete button.
     + System asks creator that he/she is sure to delete this topic.
     + Creator clicks confirm button.
     + System takes the order and processes it.
* Post-conditions:
     + Topic is deleted and removed from creators topic list.
     + Topic is no more shown in every other list that it used to be.
     + If deletion is ended up in success, creator is directed to the profile page.

###Use Case 8: Adding a Comment on a Discussion

* Actors: Registered User
* Purpose: Adding a Comment on a Discussion
* Preconditions: 
     + User must be logged in.
     + User must be on the discussion page.
* Action Items:
     + User clicks discussion tab.
     + Discussion tab is shown.
     + User fills the blank area on the bottom of the comment list.
     + User pushes to comment button.
     + System takes the input and processes it.
* Post-conditions:
     + Comment is added to end of the list.
     + Topic is added to user's commented on list.
     + If addition is ended up in success discussion tab is shown again.

###Use Case 9: Deleting a Comment on a Discussion

* Actors: Registered User
* Purpose: Deleting a Comment on a Discussion
* Preconditions: 
     + User must be logged in.
     + User must be on the discussion page.
     + User must have added a comment.
* Action Items:
     + User clicks discussion tab.
     + Discussion tab is shown.
     + User pushes to delete button near to his/her comment.
     + System asks that he/she is sure about deleting the comment.
     + User clicks confirm button.
     + System takes the order and processes it.
* Post-conditions:
     + Comment is deleted from list.
     + Topic is removed user's commented on list if that was the last comment he/she added on discussion.
     + If deletion is ended up in success discussion tab is shown again.

###Use Case 10: Rating a Comment on a Discussion

* Actors: Registered User
* Purpose: Rating a Comment on a Discussion
* Preconditions: 
     + User must be logged in.
     + User must be on the discussion page.
     + There must be some comments on the page.
* Action Items:
     + User clicks discussion tab.
     + Discussion tab is shown.
     + User pushes the rate over 5 on a comment.
     + System takes the rate and processes it.
* Post-conditions:
     + Comment is rated.
     + If user's rate changes the total rate of the comment, rate is changed.

###Use Case 11: Rating a Creator

* Actors: Registered User
* Purpose: Rating a Creator
* Preconditions: 
     + User must be logged in.
     + User must be on a creator profile page.
* Action Items:
     + User clicks to a creator's profile page.
     + Profile page is shown.
     + User rates over five and pushes to rate button near to the creator name.
     + System takes the rate and processes it.
* Post-conditions:
     + Creator is rated.
     + If user's rate changes the total rate of the creator, rate is changed.