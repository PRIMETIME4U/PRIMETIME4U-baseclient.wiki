This system should suggest to our users the movies on the schedule that match better with their tastes. The first problem of a system like this is that “to work” in needs the users tastes and initally maybe the user don’t add much tastes like movies, actors, directors or genres. This is known as cold start and of course our system is affected by this too. 
To find at least some tastes of every user we added the option for the user to select the genres liked when he first open the application. This is fairy enough to can suggest at least the movies of genres liked by the user creating a list of tastes where the first ones are the ones wich match the genres like by the user. This is already something more than a random system. 
A problem can be to understand if the informations that we scraped of every movie on the internet and that we have in our DB are reliable, but finding most of them on IMDB.com suggest that they should be.

We considered that the users will add periodically some tastes which will be marked with some coefficients that we believe could be refined:

every Actor added will receive 1 mark;
every Movie added will receive 1 mark or will receive a negative mark if “untasted” from the proposal section:

every actor of the movie will receive 0.2 marks that will be added to the marks already received;
every genre of the movie will receive 0.15 marks that will be added to the marks already received;
ehe same thing as for the actors happens for the director and the writers with a 0.1 marks added
Iif the movie is untasted the above marks will be negative so we can also decrease the marks given to an actor or a genre. This helps to profile user’s tastes and understand what he could doesn’t like. For example if he untaste 5 drama movies, it is quite probable that  drama genre will have a negative mark considering our marking system.

Every Genre added will receive 1 mark;
If we untaste some movies from the taste section then all the marks given will be taken away.

The idea beyond this first “algorithm” it’s quite simple but still can be quite efficient if we have already some tastes created with the rules written above. The system analize every movie watching also the user’s taste. It assign a mark to every movie adding more elements to get this mark. Every movie of the schedule have initially have 0 marks.
The algorithm firstly  watch which genres liked by the user match with the movie ones, if there are any, adding them to the movie marks. Then it analyzes the actors, director and writers of the movie finding wich ones are also in the user’s tastes. For every element that matches it add their marks in the user’s profile to the respective movie.
