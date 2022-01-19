# Log-in/Log-out and Sign-Up
## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/register` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
       * So that I can seamlessly access the site's functionality
 * When I enter invalid data on the sign-up form:
   * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
       * So that I can try again without needing to refill forms I entered valid data into.
## Log in
* As an unregistered/unauthorized user, I want to be able to log in to the website via a log-in form.
   * When I'm on the `/login` page:
      * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the log-in form.
        * So that I can seamlessly access the site's functionality
   * When I enter invalid data on the log-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my 
        password).
         * So that I can try again without needing to refill forms I entered valid data into.
## Demo User
* As an unregistered/unauthorized user, I would like an easy-to-find and clear button on the `/users/login` page to allow me to 
  visit the site as a guest without manually signing up or logging in.
   * When I'm on the `/login` page:
      * I can click on a Demo User button to log me in and allow me access as a normal user.
        * So that I can test the site's features and functionality without needing to stop and enter credentials.
## Log Out
* As a logged in user, I want to log out via an easy-to-find log out button on the navigation bar.
   * While on any page of the site:
      * I can log out of my account and be redirected to log-in form.

# Game Images
## Create Game Image
* As a logged in user I wanna be able to create a game image
  * When I am on the `/games/new` page:
     * I can create a game with an image and description
         * So I can share my favorite game with my friends

## Edit Game Image
* As a logged in user I wanna be able to edit the game image and/or description
  * When I am on the `/games/:gameId/edit` page:
    * I can update the content of the game
       * Just in case I made an error or new information comes out about the game

## View Game Image
* As a logged in or logged out user, I want to be able to view a selection of recent games
  * When I am on the `/games/` page:
    * I can view a list of game images
      * So that I can view and interact with other people's recent games
* As a logged in or logged out user I want to be able to view a specific game and its associated comments and likes
  * When I am on the `/games/:gameId` page:
    * I can view the description and image of the game as well as the comments and amount of likes
      * So I can develop an opinion on the game I am viewing

## Delete Game Image
* As a logged in user, I want to be able to delete a specific game I created
  * When I am on the `/games/` or `/games/:gameId` page:
    * I can delete the game if I am the creator
      * Just in case I change my mind or I don't like the game anymore

# Comments
## Create Comments
* As a logged in user I wanna be able to create a comment on a game
  * When I am on the `/games/:gameId` page:
     * I can create a comment
         * So I can share my thoughts about the game

## Edit Comments
* As a logged in user I wanna be able to edit a comment
  * When I am on the `/games/:gameId` page:
    * I can click a button to update the content of the comment
       * Just in case I made an error or have more to say

## View Comments
* As a logged in or logged out user, I want to be able to view a selection of recent comments
  * When I am on the `/games/:gameId` page:
    * I can view a list of comments
      * So that I can view and interact with other people's recent opinions on a game

## Delete Comments
* As a logged in user, I want to be able to delete a specific comment I created
  * When I am on the `/games/:gameId` page:
    * I can delete the comment if I am the creator
      * Just in case I change my mind or I don't like the comment anymore

# Likes
## Creating Likes
* As a logged in user, I want to be able to like game images
  * When I'm on the `/games/:gameId` or `/games` page: 
    * I can like game images
      * So I can let others know that I am interested in the game
## Viewing Likes
* As a logged in or logged out user, I want to be able to view the amount of likes on a game image
  * When I'm on the `/games/:gameId` page: 
    * I can view the numeric integer amount of likes that are on a specific game image
      * So I can determine if I want to play the game
## Deleting Likes
* As a logged in user, I want to be able to remove likes I have made on a game image
  * When I'm on the `/games/:gameId` or `/games` page: 
    * I can remove a like if I already had one on the game image
      * So if I change my mind about a game I can remove the like

# Follows
## Creating a follow
* As a logged in user, I want to be able to follow other users
  * When I'm on the `users/:id` page:
    * I can follow the specific user
      * So I can see related game images that user has interests in or has created
## Viewing follows
* As a logged in user, I want to be able to see how many users I am following and how many users others are following
  * When I'm on the `users/:id` page: 
    * I can view how many of users follow that user
    * I can view how many users are my followers
      * So I can see who is supporting me and how popular my page is
## Deleting Follows 
* As a logged in user, I want to be able to unfollow a user that I had previously followed
  * When I'm on the `users/:id` page: 
    * I can unfollow the specific user
      * So I will no longer see that users game images if I am no longer interested in that user

# Chirps
## Create Chirps
* As a logged in user I wanna be able to create a chirp on a game
  * When I am on the `/games/:gameId` page:
     * I can create a chirp
         * So I can share my thoughts about the game

## Edit Chirps
* As a logged in user I wanna be able to edit a chirp
  * When I am on the `/games/:gameId` page:
    * I can click a button to update the content of the chirp
       * Just in case I made a mistake or have more to say

## View Chirps
* As a logged in or logged out user, I want to be able to view a selection of recent chirps
  * When I am on the `/games/:gameId` page:
    * I can view a list of chirps
      * So that I can view and interact with other people's recent opinions on a game

## Delete Chirps
* As a logged in user, I want to be able to delete a specific chirp I created
  * When I am on the `/games/:gameId` page:
    * I can delete the chirp if I created it
      * In case I don't want anyone to see the chirp anymore
