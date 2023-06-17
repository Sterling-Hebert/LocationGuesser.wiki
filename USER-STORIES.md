### Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/` page or landing page:
    * I would like to be able to enter my email, preferred profile picture, username, and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

### Log in 
  * When I enter the site or try to travel to any part of the website when not logged in, Ill be redirect onto the `/` page or landing page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-up form.
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
* As a logged in user, The Main menu will contain a logout button or exit at the bottom.

### Demo User
  * As an unregistered and unauthorized user, I can click on a Demo User button to log me in and allow me access as a normal user.


### Main menu
* Main menu with contain the following menu selections: 
 * Play:
   * When clicked, redirect to the game-mode page that contains the three types of location guesser games: World, United States, and Random.
 * Social:
   * When clicked, redirect to the social page that contains selections for group finder and my group.
 * Statistics:
   * Show the current user's stats page including: games played, average score, and highest score per game mode. 
* Leader Boards:
   * Show the current user's stats combined against all other players on separate page: two columns with rankings for highest scores and highest games played. 
* Exit:
   * When clicked logs the current user out and redirect them to the either the "/" route or landing page.
    * When click


### In-depth Play tab:
* The play tab will house a separate page that holds the three game types container. The user then can click on the game mode they want to play. Once clicked, the game will start with round one. 
* The game stays on round one until the player makes a guess, then they'll be moved to round two, and so on up to 5. (Thinking of adding a 1 minute timer to deter cheating.)
* Once the player finishes 5 round they'll be given an average round score and final score. This final score is what will be stored in the Scores table. 
* After the score card, the user will see a pop-up asking whether they want to play again or go back to game modes.

### In-depth Social tab:
* User can travel to the social page where they can choose between 3 menu options: looking for group, view my group, and create a group.
* Each have their own page:
 * LFG: user's can view different groups via looking for groups page, when you select a group, a page appears that contains the group's users listed with their respected stats and a join button.
 * VMG: Group view page renders a page that contains the group's users listed with their respected stats and a join button if you haven't joined a group.
 * CAG: Page to create your own group, each group has a name and group banner.

### In-depth Stats Tab:
* User can travel to the stats page where they can see their games played, highest score, and average score per game mode.

### In-depth Leader-board Tab:
* Users can travel to the leader board page where they can see their total games played modes combined, highest score in all modes, and highest average scored mode compared to all players.

### General UI
* Each page when have a "back" button to return the user to the previous page.
* These are all the pages engraved into the site:
 * Landing ("/")
 * Main ("/Main-menu")
 * Game Modes ("/modes")
  * The different game mode pages: 
    * World game: ("/modes/world")
    * United States game: ("/modes/united-states")
    * Famous Places game: ("/modes/famous-places")
 * Social ("/social")
  * 4 pages total:
    * Create Group ("/social/groups/create")
    * View Groups ("/social/groups/explore")
    * My Group ("/social/groups/my-group" || "/id")
    * My Group edit ("/social/groups/my-group/edit" || "/id/edit") (if you own said group)
 * Global Leader Board ("/global-board")
 * Personal Stats ("/stats")