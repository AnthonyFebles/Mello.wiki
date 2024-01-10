# Users

## Sign Up 


* As an unregistered and unauthorized user, I would want to be able to sign-up from the home login/sign-up page 
   * When i’m on the login/signup page I would like to:
     * I would like to enter my email, username, and password on a form for signing up or logging in 
     * I would like to be redirected to /main once successfully logged in 
       * So that I can seamlessly interaction with the functionality of the site
   * When I enter Invalid data on the sign-up form:
     * I would like the website to throw an error to inform me of the validations I failed to pass and repopulate the form with my username or email but not my password (for security reasons)
       * So that I can try again without needing to refill forms I entered valid data into

## Login

* As a registered and unauthorized user, I want to be able to log-in to the website I would like to be able to log-in to the website from the login/signup page
  * When I’m on the login/sign-up page:
    * I would like to be able to enter my email, username and password into a form for signing up or logging in 
    * I would like to be redirected to the home landing page once I have successfully logged into the site 
       * So that I can interact with features of the site 
  * When I enter invalid data in the log-in/ sign-up form:
    * I would like the website to throw an error to inform me of the validations I failed to pass and repopulate the form with my username or email but not my password (for security reasons)
       * So that I can try again without needing to refill forms I entered valid data into


## Demo User 

* As a registered and unauthorized user, I want to be able to log-in/ sign-up to the website I would like to be able to log-in/ sign-up to the website from the login/signup page
   * When I’m on either the sign-up/login page:
     * I can click on the demo user button to log me in and allow me access to the page as if i was a normal user 
       * So that i can test the sites features and functionality without needing to stop and enter credentials 
## Log Out 

* As a logged in user, I want to log out via clicking an easy to find logout button on the navigation bar 
   * While on any page:
      * I can Log out of my account and be redirected to sign-in/ sign out page 
        * So that I can easily log out keep my information secure

# Kanban Boards

 ## Create Kanban Boards

* As a Logged in user, I want to be able to create a new Kanban Board 
   * When I’m on the /boards page:
     * I can create and submit a new Kanban Board 
       * So I can use the Kanban boards functionality for my own personal or professional use.


## View Kanban Boards
	
* As a logged in user, I want to be able to view existing Kanban Broads 
  * When I’m on the api/boards/session page:
    * I can view all existing Kanban Boards
      * So I can use the Kanban boards functionality for my own personal or professional use



## Update Kanban Boards 

* As a logged in user, I want to be able to Update existing Kanban Boards
   * When I’m on the api/boards/:boardId page:
     * I can update a specific Kanban board
       * So I can update boards for personal or professional reasons 

## Deleting Kanban Boards

* As a Logged in user, I want to be able to Delete existing Kanban Boards
  * When I’m on the api/boards/session page:
    * I can Delete a specific Kanban Board 
      * So I Delete boards for personal or professional reasons.


# Lists
## Create Board List 

* As a Logged in user, I want to be able to create a new Board list
   * When I’m on the api/boards/:boardId/lists page:
     * I can create and submit a new Board List
       * So I can use the board lists functionality for my own personal or professional use

## View Board List 
	
* As a logged in user, I want to be able to view existing Broads list 
   * When I’m on the api/boards/:boardId/lists page:
      * I can view all existing Board List 
         * So I can use the board lists functionality for my own personal or professional use



## Update Board List

* As a logged in user, I want to be able to Update existing Board’s list
   * When I’m on the api/boards/:boardId page:
     * I can update a specific board list
       * So I can update a board specific list for personal or professional reasons 


##  Deleting Board List
* As a Logged in user, I want to be able to Delete existing Board List
  * When I’m on the api/boards/session page:
    * I can Delete a specific Board List 
      * So I Delete board specific list for personal or professional reasons

## _**Potential added features**_


# Cards 
## Create Cards

* As a Logged in user, I want to be able to create a new Card
  * When I’m on the api/lists/:listId/cards page:
    * I can create and submit a new Card
      * So I can use the cards functionality for my own personal or professional use

## View Cards
	
* As a logged in user, I want to be able to view an existing Card
   * When I’m on the api/lists/:listId/cards page:
     * I can view all existing Card
       * So I can use the cards functionality for my own personal or professional use



## Update Cards

* As a logged in user, I want to be able to Update an existing Card
  * When I’m on the api/lists/:listId/cards page:
    * I can update a specific Card
      * So I can update a specific Card for personal or professional reasons 


## DeletingCards
* As a Logged in user, I want to be able to Delete an existing Card
  * When I’m on the page:
    * I can Delete a specific Card
      * So I Delete a specific Card for personal or professional reasons

# Comments 



## Create a Comment

* As a Logged in user, I want to be able to create a new Comment
  * When I’m on the api/cards/:cardId/comment page:
    * I can create and submit a new Comment
      * So I can use the comments functionality for my own personal or professional use

## View a Comment
	
* As a logged in user, I want to be able to view an existing Comment
  * When I’m on the api/cards/:cardId/comment page:
    * I can view all existing Comment
      * So I can use the comments functionality for my own personal or professional use



## Update a Comment

* As a logged in user, I want to be able to Update an existing Comment
  * When I’m on the api/cards/:cardId/comment page:
     * I can update a specific Comment
       * So I can update a specific Comment for personal or professional reasons 


## Deleting a Comment
 * As a Logged in user, I want to be able to Delete an existing Comment
   * When I’m on the api/cards/:cardId/comment page:
     * I can Delete a specific Comment
        * So I Delete a specific Comment for personal or professional reasons





