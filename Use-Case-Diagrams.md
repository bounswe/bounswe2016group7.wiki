![Use Case Diagram](https://www.lucidchart.com/publicSegments/view/ca0483af-701c-47ea-be83-09929d3c868a/image.png)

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