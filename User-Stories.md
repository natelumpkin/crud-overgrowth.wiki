# User Stories

## Users (Auth feature)

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log In

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent questions.
      * So that I can easily log out to keep my information secure.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Questions (Full CRUD)

### Create Questions

* As a logged in user, I want to be able to post new questions.
  * On the landing page ('/') or when viewing any question, an "Ask a Question" button is displayed underneath the navbar
  * Clicking the button brings me to '/questions/ask' in a page to create a new Question
  * When I'm on the `/questions/ask` page:
    * I can write and submit a new Question, including Title, Details, and Solutions Tried
    * I can write questions in complex rich text format, with the ability to add code blocks and other styling
      * So that I can find the solution to a difficult coding problem from my peers

### Viewing Questions

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent questions.
  * When I'm logged in or logged out and on the `/` page:
    * I can view the posts feed of the most recent questions of all users
      * So that I can find answers to questions similar to ones I might have, or help answer questions from other users

* As a logged in _or_ logged out user, I want to be able to view a specific question and its associated answers.
  * When I'm on the `/questions/:id` page:
    * I can view the content of the question, as well as all of its the associated answers.
      * So that I can read and interact with the coding questions of my peers, find solutions to coding problems I might have, and help answer questions from other users.

### Updating Questions

* As a logged in user, I want to be able to edit my Question by clicking an Edit button associated with the Question anywhere that Question appears.
  * When I'm on the '/' landing page, or on a '/questions/:questionId' page that belongs to me:
    * I can click "Edit" to make permanent changes to any question I have posted.
      * So that I can fix any errors I make in my question, or clarify the question in response to user feedback.

### Deleting Questions

* As a logged in user, I want to be able to delete my Questions by clicking a Delete button associated with the Question anywhere that Question appears.
  * When I'm on the '/' landing page, or on a '/questions/:questionId' page that belongs to me:
    * I can click "Delete" to permanently delete a Post I have posted.
      * So that when I realize I don't need the answer to a question, I can easily remove it.

# Answers (Full CRUD)

### Create Answers

* As a logged in user, I want to be able to post new answers in response to other users' questions
  * When viewing any question, a "Your Answer" input form is automatically displayed beneath it, which supports rich text editing
  * Clicking the "Post Your Answer" button brings me to a confirmation page with a list of tips and suggestions that I can use to improve my answer
      * So that I can help my peers find the solution to complex coding problems they are struggling with

### Viewing Answers

* As a logged in _or_ logged out user, I want to be able to view the answers other users have posted in response to questions.
  * When I'm logged in or logged out and on the `/` page:
    * I can see the number of answers posted in response to any question
      * So that I can see if a question similar to a problem I am working on already has an answer

* As a logged in _or_ logged out user, I want to be able to view a specific question and its associated answers.
  * When I'm on the `/questions/:id` page:
    * I can view the content of the question, as well as all the associated answers.
      * So that I can read and interact with the coding questions of my peers, find solutions to coding problems I might have, or help answer questions from other users.

### Updating Answers

* As a logged in user, I want to be able to edit my answer by clicking an Edit button associated with the answer anywhere that answer appears.
  * When I'm viewing an answer that belongs to me:
    * I can click "Edit" to make permanent changes to any question I have posted.
      * So that I can fix any errors I make in my answer, or clarify the answer in response to other users' feedback.

### Deleting Questions

* As a logged in user, I want to be able to delete my answers by clicking a Delete button associated with the answer anywhere that answer appears.
  * When I'm viewing any answer that belongs to me:
    * I can click "Delete" to permanently delete an answer I have posted.
      * So that when I change my mind on posting an answer, I can easily delete it.

## Votes (Bonus CRD Feature)

### Viewing Votes

* As a logged in or logged out user, I want to be able to see the total score a question or answer has received
  * When I'm viewing any question or answer where ever it appears:
    * All of a question's or answer's combined upvotes and downvotes are summed and displayed next to it
      * So that I can determine if a question or answer is satisfactory to other users
 
* As a logged in user, I want to be able to see if I have voted on a question or answer
  * When I'm viewing any question or answer:
    * The status of my vote is indicated by the up or down button next to the question or answer
    * If I have upvoted an answer or question, the up arrow is highlighted, and vice versa
      * So that I can clearly understand if I have votes on a post

### Adding Votes

* As a logged in user, I want to be able to vote on a question or answer
  * When I'm viewing a question or associated answers on its own page '/questions/:questionId':
    * An upvote and downvote arrow is displayed next to the question or answer
    * Clicking the arrow adds my upvote or downvote to that question or answer
      * So that I can show appreciation for well formed questions and answers, or questions and answers which are useful to me

### Deleting Votes

* As a logged in user, I want to be able remove a vote a post
  * When I'm viewing any question or associated answers on its own page '/questions/:questionId':
    * The upvote or downvote arrow of my vote is highlighted on the vote interface
    * Clicking the opposite arrow removes my vote from that post
      * So that I can change my mind on votes

## Tags (Bonus CRD Feature)

### Adding Tags

* As a logged in user, I want to be able to add tags to my own questions
  * When creating or editing a question, I can search for available tags and add them to my questions
  * Each tag is clearly labelled, and includes information about what the tag covers
  * If no prior tag has been created for this topic, a new tag is automatically made
    * So that users knowledgeable in a certain area can find my question and quickly answer it, or so that when the question is answered, other users can find answered questions in a certain subject

### Removing tags

* As a logged in user, I want to be able to remove tags from my own questions
  * When editing a question, I can remove a tag from my question
    * So that if I change my mind about what area a question covers, I can easily remove it

### Viewing Tags

* As a logged in or logged out user, I want to be able to view the tags of a particular question
  * When viewing questions wherever it is displayed, I can see a question's tags clearly displayed underneath it
    * So that I can understand what subjects a particular question is tackling before deciding to read or answer it

* As a logged in or logged out user, I can filter questions based on tags
  * When viewing questions on the all questions page, I can add tags to the search bar, to filter viewed questions by those tags
    * So that I can find questions or answers according to a subject I cam interested in

## Search (Bonus Feature)

Filter by title, body, and tag

## User Profile (Bonus Feature)

View user questions, answers, votes, and tags
View user information such as biography, location, website