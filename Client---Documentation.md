General architectural overview - Android application


Please, for further detailed documentation, check the code manually.


### TUTORIAL ACTIVITY
 - Registers the user using the device email.
 - Registers the user to google cloud message service for receiving notifications
 - Provide a simple 2-pages fragment which provides to the user the choice between some movie genres
 - Upload of genres (if user selects)

### MAIN ACTIVITY
composed by:

### PROPOSAL FRAGMENT
    - Downloads and shows movie proposals and draws result with Material Design cards
### TASTES FRAGMENT
    - Downloads and shows users' taste list with Material Design cards
    - Gives user the possibility of search for movies/genres/artists and add to taste
### WATCHED FRAGMENT
    - Downloads and shows users' already-watched movie list
    - Provides to the user the possibility to add a movie into taste list

### PREFERENCES ACTIVITY
 - Shows preferences (settings) of the user
 - Uploads preferences of user

