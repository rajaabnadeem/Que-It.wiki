**User Stories**

## Demo User

As a **first-time user who just wants to demo QueÏt**, I want to **be able to
try out the site with a demo user login via a single button click on the login
and signup form**, so that I can **access QueÏt without having to go through
the trouble of creating a new account**.

### Questions
- What routes should we use?
    - We will use demo user button via the `/` route
    - We will login via a POST request at the `/account` route
- Will the demo user have limited access to the website?
- Will the demo user be prompted to setup an account?
    - Yes, when a demo user attempts an action that requires a full account
- How will the demo user login?
- Will the demo user have preset preferences?
    - Yes, but demo user will have option to change preferences
### Acceptance Criteria
1. **Given** that I'm a demo user and
    - **When** I'm on the `/` route
    - **Then** there will be a list of ques
1. **Given** that I'm not a demo user and
    - **When** I'm on the `/` route
    - **Then** I should see the login form
1. **Given** that I'm a demo user
    - **Then** I should not be able to make persistent changes to the database
1. **Given** that I'm a demo user and
    - **When** I attempt an action that requires a full account
    - **Then** I should be prompted to setup an account
1. **Given** that I'm not a demo user
    - **Then** I should be able to login as a demo user with a button
1. **When** I login as a demo user
    - **Then** my preferences will be predefined
    - **Then** I will have a short list of topics to choose from
    - :warning: **^^^SELECT ONE OR OTHER^^^** :warning:

---

## Logout

As a **logged-in user**, I want to **logout via a button on the navigation
bar**, so that I can **hide my account information to the rest of the users
on this device**.

### Questions
- What routes should we use?
    - User will be redirected to `/` route
- Will the user be logged out after a period of inactivity?
- Will the user be prompted to confirm logging out?
### Acceptance Criteria
1. **Given** that I'm a logged-in user
    - **Then** I should see a logout button
1. **When** the user press the logout button
    - **Then** the user will be prompted with a confirmation prompt
1. - **When** I press the :warning:confirm:warning: logout button
    - **Then** I should be redirected to the `/` route
1. **Given** that I'm a logged-in user and
    - **When** `REPLACE WITH AMOUNT OF TIME` of inactivity has elapsed
    - **Then** I should be automatically logged out

---

## See all the Que's

As a **logged-in user**, I want to **see all the ques that users have made
in QueÏt as a list on the homepage**, so that I can **see what are on other
users' minds**.

### Questions
- Can I interact with the ques, i.e., upvoting/downvoting, commenting, sharing?
- Should the ques be sorted, i.e., by date, by popularity, by genre?
- Will the user have the option to change sort order?
- How many ques do we show?
    - We will show `25` on page load
    - User can load more on button press
- How will questions be displayed?
    - Selected answer will be displayed with original question
    - Full thread can be displayed with comment button, below que and answer
### Acceptance Criteria
1. **Given** that I'm a logged-in user
    - **Then** I will be able to interact with ques in my feed
1. **Given** that I'm a logged-in user
    - **Then** I will see ques in order of specified parameter
1. **Given** that I'm a logged-in user
    - **Then** I should have the option to sort the ques in my feed by various parameters
1. **When** I log in as a user
    - **Then** I will only see `25` posts
1. **When** I press the `Load more...` button
    - **Then** I should load `25` more posts
1. **When** I press the `Load more...` button and
    - **Given** I have already loaded all relevant posts
    - **Then** I should diaplay message conveying there are no more posts
1. **Given** that I'm a logged-in user
    - **Then** ques will be displayed in a list with the que and answer easily visible
1. **Given** that I'm a logged-in user
    - **Then** I will be able to press a button to view a que's full comment thread

---

## Create a Que
​
As a **logged-in user**, I want to **create a que via a form at the top of the
homepage**, so that I can **tell others my current thoughts**.
### Questions
- What will the form fields be (e.g. title, category, que, etc..)?
- What route does the form post to?
- Once started, can the user cancel que creation before submission?
- Can the user attach images or other files to the form?
- Is there a max character count for the que and/or title?
- Is there a max file size if user can upload files?
- Where does the user get redirected to after creating the que ('/' or to the new que page)?
​
### Acceptance Criteria
- ****GIVEN**** the user is logged-in and
  - **WHEN** the user is on the '/' route
  - **THEN** there will be a button at the top of the page that, when clicked, loads a form to create a new que.
- **WHEN** the user submits the form
  - **THEN** the form posts to INSERT ROUTE
- **GIVEN** the user changes their mind and no longer wants to ask the que
  - **WHEN** the user clicks the cancel button
  - **THEN** the form is closed without being submitted and the user is redirected to '/'
- **WHEN** the user wants to attach files to make que clearer
  - **THEN** they will click on a button to select files from local machine and add to que
- **WHEN** the user has typed 500 characters in the body of the que
  - **THEN** a character limit will be shown and any additional characters typed will be ignored and not displayed
- **WHEN** the user clicks the button to submit the que
  - **THEN** they get redirected to the page that shows the newly created que.
​​
---
​
## Edit a Que
​
As a **logged-in user**, I want to **be able to edit my own ques that I created
and show others that I edited it**, so that I can **better convey my thoughts
and let others know that my thoughts may have changed**.
​
As a **logged-in user**, I want to **see if ques that other users made have
been edited**, so that I can **see if there was a difference in their original
que**.
​
### Questions
- Where will the option to edit the que be?
- What fields can the user edit? (if the user can change the title entirely, is it still the same question)?
- Will the user be allowed to delete the old que (in whole or part) or only be allowed to add to it, prefixed by a keyword that indicates their new thoughts (like 'EDIT:' or 'UPDATE:')?
- Can the user delete old files or add new files?
- Who gets notified when user edits post (followers, users who up/downvoted or answered/commented, or just everyone)?
- what route does the edit post to?
- Where does the user get redirected to after submitting edit?
​
​
### Acceptance Criteria
​
- **GIVEN** the user is currently on the page of a queue that they own
  - **WHEN** the user clicks the button to edit that que
  - **THEN** they will be redirected to INSERT ROUTE where they make and submit the desired edits.
- **GIVEN** the user is at the edit que route
  - **THEN** the title of the question will have focus diabled so the user cannot edit that property.
- **WHEN** the user tries to edit the body of the que
  - **THEN** they can only add to the previous answer and the addition will be prefixed by 'EDIT:'
- **WHEN** the user's edit is successfully submitted
  - **THEN** user is redirected back to que page and all other users who upvoted, downvoted, commented, or followed are notified of the change.
​
---

## Delete a Que

As a **logged-in user**, I want to **be able to delete my own que**, so that I
can **retract my thoughts from the rest of the users so none of the users in
QueÏt can see it anymore, including myself**.

### Questions
- Will all users have access to this?
- Where will the user access the “delete a que” feature from?
- What route will we use
- Where does the user redirect to after deleting a que

### Acceptance Criteria

GIVEN the user is currently on the page of a queue that they own
* WHEN the user clicks the button to delete that queue
  - * THEN they will be redirected to DELETE ROUTE where they will be asked to confirm the deletion of their queue

* WHEN the user’s que is successfully deleted
  - * THEN they will be redirected to homepage (‘/‘)

---

## Upvote a Que

As a **logged-in user**, I want to **be able to upvote a que**, so that I
can **convey my appreciation for a que to all other users**.

### Questions
- Do all users have access to this feature?
- Will the downvote count be displayed on the page?
- Will downvoting be an asynchronous feature?
- Will demo users have access to this feature?

### Acceptance Criteria
1. Given I am a logged-in user
    * When I click the downvote button
    * Then my vote will be added to the downvote count
2. When I click the downvote button
    * Then the count will be updated without the page reloading
3. When I remove my downvote
    * Then the count will be updated reflecting the removed vote without the page reloading
4. Given I am a demo user
    * When I click the upvote button
    * Then I will receive a notification/be redirected to account set up page

---
## Downvote a Que
As a **logged-in user**, I want to **be able to downvote a que**, so that I
can **convey my dislike for a que to all the other users**.
### Questions
- Do all users have access to this feature?
- Will the downvote count be displayed on the page?
- Will downvoting be an asynchronous feature?
- Will demo users have access to this feature?
### Acceptance Criteria
1. **Given** I am a logged-in user
    - **When** I click the downvote button
    - **Then** my vote will be added to the downvote count
1. **When** I click the downvote button
    - **Then** the count will be updated without the page reloading
1. **Given** I am a demo user
    - **When** I click the upvote button
    - **Then** I will recieve notification/be redirected to account set up page

---

## Unvote
As a **logged-in user**, I want to be able to **remove an upvote/downvote** so that I **can retract my opinion on a que.**
### Questions
- Do all users have access to this feature?
- How does the user unvote?
- Will the unvote be decremented from the upvote or downvote count displayed on the screen?
- Will unvoting be an asycnhronous feature?
### Acceptance Criteria
1. **Given** I am a logged in user
    - **When** I  re-click the upvote/downvote button
    - **Then** my vote will be removed from the up or downvote
1. **When** When I unvote
    - **Then** the new vote count will load without the page reloading
## See number of upvotes for a Que

As a **logged-in user**, I want to **be able to see the number of upvotes for a
single que**, so that I can **see how many other users liked this que**.

### Questions
- What routes should we use?
- Will the user be able to see the names of the other users who have upvoted it?
- How will the number of votes be displayed?
- How will we let the user know if they have voted for a specific que?
- Should we include filtering votes by time for relevance?
- Should we include number of downvotes?
### Acceptance Criteria
1. **Given** that I'm a logged-in user
    - **Then** I will be able to see the correct number of upvotes for a que.
1. **Given** that I'm a logged-in user
    - **Then** I will be able to view a list of users that have upvoted a que
1. **When** a user upvotes a que
    - **Then** the que will be highlighted
1. **When** a user chooses a time frame
    - **Then** the number of upvotes will only include relevant votes
1. ****
---

## User Profile Page

As a **logged-in user**, I want to **be able to see all the ques that I
created**, so that I can **browse through all my thoughts I shared with the
other users on QueÏt**.

As a **logged-in user**, I want to **be able to see all the ques for a single
user other than myself**, so that I can **browse through all the thoughts for
the user that I'm interested in knowing more about at the moment**.

### Questions
- What routes should we use?
- Will all ques be publicly visible on a user's profile page, i.e., can a user hide a que?
- Will the profile page display a user summary? <br>
E.g. Total votes given, total votes received, total ques
- Will the summary be publicly visible?
- Will it show ques a user has voted for?
- Will a user be able to sort the list of ques?
- Will a user be able to delete data associated with their account?
### Acceptance Criteria
1. **Given** that I'm a logged-in user and
    - **When** I'm on the `/users/:id` route
    - **Then** there will be a list of ques
1. **Given** that I'm a logged-in user
