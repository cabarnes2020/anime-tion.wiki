# Login
***
As an unauthorized user, I want to be able to login to the website via a Modal form, so that I can access my private information.

## Questions 
* Will the user enter a username or an email address to login?
   * User will login via email and password
* What routes should we use for login?
   * User will login via /login route (maybe form at top page ) 
* Where should the user be redirected after login?
   * User will be redirected to the / homepage
* Will we allow OAuth authentication via a third party?
  * Not in MVP -- This is a bonus feature
* What happens if the user doesn't exist yet?
   * Show the message above the login form "Sorry the email or password was incorrect."
* What happens if the user enters the wrong password?
  * Show the message above the login form "Sorry the email or password was incorrect."
* Should this story include allowing a user to reset their password?
  * no as email correspondence is out of scope. 
* Should logging in use session-based or use token-based authentication?
  * This application will use JWT authentication. 

## Acceptance Criteria

* Given that I'm a logged-out user and when I'm on the /login route
   * Then there will be a login form with an email and password field and a "Login" button to submit the form.
*  When I am on the / homepage
   * Then there will be the top 5 most liked anime as well as a list of random anime
* When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
  * Then at the top of the form, I will see a red message "Sorry the email or password was incorrect."
* When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
  * Then at the top of the form, I will see a red message "Sorry the email or password was incorrect."
* When I try to fill out the form with a valid email and password and press Enter or press the "Login" button
  * Then I will be redirected to the homepage at the / route.
* Given that I am a logged-in user, when I refresh the homepage at the / route
  * Then I will still be logged in
* When I view my homepage
  * Then I will view a list of my vaults
  * Then I will see my profile picture
  * Then I will view a portion of the screen dedicated to my favorite screen

# Sign-Up
***
 As an unauthorized user, I want to be able to sign up for the website via a signup form modal

## Questions
* How long should the user session last?
  * 1 week
* What information are we collecting from the user?
  *  First Name, Last Name, Email Address, Photo, Password
* Will we confirm their password during signup?
  * Yes
* What does the UX look like? What does the form look like? How simple is it?
  * UX will be a pop up modal allowing for toggle between signup and login 
* Where should the user be redirected after signup? 
  * User will be redirected back to the homepage 
* What makes each user unique. 
  * Email should be what makes user unique, as well as username.
  * Show the message, "Sorry, that email address or username already exists."
* What are the password requirements?
  * At least 6 characters, must include 1 Uppercase, 1 Lowercase, 1 Number
* What happens if the user's password isn't strong enough?
  * Assuming the password and password confirm fields are right above the submit button, stay on the same page, and show the message, "Sorry, the password you entered does not meet our requirements."
* Am I allowing sign up via OAuth?
  * Not during MVP, potential bonus 
* Do we need a confirmation email? 
  * No, as email correspondence is out of scope.
* What routes should we use for sign up?
  * User will sign up via /api/signup route 
  * If sign up is successful, user will be redirected to /homepage

## Acceptance Criteria
* Given that I'm a user who has not yet signed up and when I'm on the /signup route
  * Then there will be a signup form with username, email, and password field and a "Sign Up" button to submit the form (bio, first name, last name??)
* When I try to fill out the form with an email or username that already exists with a valid password and press Enter or the "Sign Up" button
  * Then, at the top of the form, I will see a red message "Sorry, that email address or username already exists."
* When I try to fill out the form with a password shorter than 6 characters and/or missing the specific character requirements
  * Then, at the top of the form, I will see a red message "Sorry, password must be at least 6 characters long and contain one of each of the following characters: uppercase, lowercase, number."
* When I try to fill out the form with a valid email, username, and password and press Enter or the "Sign Up" button
  * Then, I will be redirected to the homepage at / route
* Given that I am a user that just signed up, when I refresh the homepage at / route
  * Then, I will still be logged in

# Log Out
***
As a user, I want to be able to log out of my account at my leisure. When I click the "Logout" button/link on the navigation bar, I want to be able to hide my account information from the rest of the users on this device.

## Questions
* Will the user have access to the logout button on each page or just on their profile or homepage?
* * Possibly a dropdown on profile/dashboard and homepage
* What routes should we use for logout?
* * /logout
* Where should the user be redirected after logging out?
* * User should be redirected to the root


## Acceptance Criteria
* Given that I'm a user who is currently logged in
  * When I'm on the / homepage route
  * Then there will be a Logout button/link on the navigation bar that I can click at my leisure, so I will be able to hide my account 
    information
* Given that I am a user that is logged in, when I click the Logout button/link
  * Then, I will be redirected to the /homepage and my account information will be hidden

# Demo User
***
As a first time user who wants to demo ANIMEtion, I would like to peruse the site with a demo user login via a single button click on the login and signup form, so that I can access ANIMEtion without creating a new account.

# Questions
* Will the user use an email address or username to login?
  * The user will login with the email demo@aa.io and the password "password"
* What will the  demo user have access to?
  * The demo user will have access to the list of anime, and some reviews of the anime

# User-Profile
***
As a logged-in user, I want to create vaults, so that I can group anime that I would like to watch later.

## Questions
* What information is shown on the profile page?
  * User-name, image, favorite anime, list of vaults.
* Will the user be able to be directed to their favorite anime?
  * Yes, the user, and other users, will be able to click a link that directs them to the user's favorite anime.
* Are all profiles public and visible to anyone?
  * No. Only logged in individuals can see profiles
* What routes should we use for user pages?
  * The following format: 'users/:userId'
* How does a user logout a group?
  * A logout button will be provided on the nav bar of the app.

## Acceptance Criteria
* Logged in users can view their profile page as well as other users profile pages
* The user's vaults that they have created will be shown on their page
* User can see profile information like user name and profile picture
* User's favorite anime will be rendered as a link to that anime's page

# Search
***
As a visitor to ANIMEtion, I want to be able to look for anime that I want to watch or have heard of 

## Questions 
* Will not logged in users be able to search for anime?
  * Yes, logged out users will be able to search for anime.
* How will a user search for anime? 
  * On the homepage, there will be a search bar that logged in and out users can use
* Is there a character limit on search?
  * Yes 150 Characters 
* What is shown after a user searches? 
  * List of anime components that reflect the user's search. 
* What is shown on the search page?
  * Before search bar is used, a list of most liked anime on the app
  * A random list of anime that is in the app. 
  * App logo 
  * yes they will be automatically added as an attendee on creation of the event 
* Will the search be case sensitive? 
  * No
* How will the search results be presented?
  * It will be shown in a list ordered by alphabetical order
* What information will be shown in the search results?
  * The anime component will contain a picture of the anime and the title
* Will a user have to click on a search button? 
  * No the search will work like a filter table updating as the user keys up 

## Acceptance Criteria 
* Users can search by name of anime
* Users can search by name of production house
* Logged in and out users will both be able to use this feature

***

# Likes
As a logged-in user, I want to have the ability to show my appreciation for an anime by liking it.

## Questions
* How do I like an anime?
  * There will be a button that can be clicked to like an anime
* Where can I like an anime?
  * A like button will be rendered on the anime page component
* Can I like an anime if I am not logged in?
  * No, only logged in users will be able to like an anime
* How will I know I liked the anime?
  * An animation will be rendered on click, and the number of likes on the anime will be updated

## Acceptance Criteria
 * User can visit an anime page and like it
 * User will be able to see that they liked the image when number of likes is updated

# Reviews

As a logged-in user, I want to write reviews and see other reviews users have written.

## Questions

* Where can a user write a review?
  * The user can write a review on the page of the anime they are reviewing.
* Can the user rate the anime?
  * No, the users will not be able to rate an anime.
* Can I write a review if I'm not logged in?
  * Only logged in users will be able to write reviews
* Will other users be able to see the reviews I have written?
  * Only other logged in users will be able to see the reviews that are written
 
## Acceptance Criteria

* When clicking the write a review button, users will be able to write a review  
* After filling out the review, all other users will be able to see that review instantly including the user that created it


# Anime pages

As a logged-in user, I want to be able to click on an anime card component that takes me to an anime page.

## Questions

* What can the user see on the anime page?
  * The user will be able to view information related to the anime, the number of likes an anime has, reviews and an embedded trailer video of that anime.
* Can logged out users see the anime page?
  * Yes, the only thing that logged out users will not be able to see are reviews and likes associated with that anime
* What can logged in users do on the anime page?
  * Logged in users will be able to like an anime as well as leave a review on the anime.
 
## Acceptance Criteria

* Logged in and out users will be able to see general information about an anime and an embedded video of the trailer of the anime 
* Logged out users will not be able to see reviews and likes for the anime.
* Logged in users will be able to create a review as well as use the like functionality for an anime.
