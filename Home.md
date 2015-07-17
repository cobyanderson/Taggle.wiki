Objective:
A one-shot charades game where players make faces to match prompts and send selfies, trying to get other players to guess the prompt.

Audience:
Younger generation, teenagers , college students, fun-loving adults
Very social Audience, must be willing to take weird selfies of themselves and send to friends.
Only takes little bits of time throughout the day
Audience that has little or no money to just spend

Experience:
Opening the app will initially lead to the sign in screen. After signing in, the user is guided through a practice game with Taggle, the mascot. At the end of the tutorial Taggle is "be unable to guess your face" and takes the user to their empty friends list, prompting them to add some. From here the user can choose to add friends by username (and hopefully invite with Facebook) and then start games. A game lasts three rounds. The user who starts the game is given a prompt and takes a picture. Their partner then must accept the game by clicking "Start" on their games screen. The partner is shown the photo along with four multiple choice answers and must choose the correct one. Once he chooses an answer, the correct answer appears on the picture. The match score changes, and the cycle starts over. However, the receiving player will receive a screen showing picture guessed on and what their friend said. The game is similar to snapchat and Draw Something.
Technical
External Services:
Parse
Facebook Integration (possibly if time)
Apple Face Recognition (not likely needed)

Screens:
Main games screen - houses all games current, requested, and recently ended games - also has access to setting and add friends
New Game Screen - allows the user to choose from a list or search friends to start games with, has add friends button
Add Friends Screen - allows users to enter the username of other players to request friendship (maybe facebook later) and to accept friend requests
Settings Screen: Allows users to chang their password, view the credits and license (if we have one), sign out, and change their profile picture (if I decide to do profile pics).
The Acting Screen - 
Displays the prompt the actor must react to and lets them take a picture.
The Camera Confirmation Screen (if needed and easy?) -
Lets the user confirm that the picture they took is the one they want to send
The Guessing Screen - 
Shows the four possible answers and the picture to the guesser and allows them to choose
The Reveal Screen (might could be held until the very end of the game?) -
Shown to each player one the picture has been guessed on and is just the Guessing screen with the answer appearing at the top

View/View Controllers/ Classes
Data Models 
MVP Milestones
- make program that randomly pulls choices from a bank of words and create google form asking for more!: 1
- Think about classes needed on Parse and create them: 1
- Make main pages and settings button, add friends button, and add games button, make buttons segue to the pages: 2
- Make sectioned table view for the main screen: 1
- fill table view with fake games and make them segue to a camera that displays a prompt above the camera screen, takes a picture, and asks to confirm it: 2
- make the guessing screen where the prompt and three wrong answers will appear, the user will touch the one, their answer is recorded, and the correct answer is displayed: 3
- create the receiving screen that the sender gets to see what the guesser guessed: 2
- Find a way to connect users within games and send pictures that cause notifications: 3
- make the new game screen and game requests section: 2
- create the parse log in screen: 1
- create the add friends section: 2
- create the settings page: 1

? - create the ended games section: 1
? - implement "share with friends"
? - use FB log in