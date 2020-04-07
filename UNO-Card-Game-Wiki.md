# 1. Team and Title Details
Team Members:
* Shaheem Siddiqui (100072122)
* Cheryl Chia Siaw Yu (100079424)

We are working on the game called "UNO" Card Game.

# 2. Overview of the Gameplay.
This game program is one of a shedding-type card game, known as UNO. It is originally played in real life since the 1900s. This game may seemed frayed or antiquated, however, this game is popular even to this day, whether by playing in real life or online virtual game. UNO card game mainly aims for the first player to finish the game by achieving 500 points, depending on the number of cards the other players have in hand, but this game also creates a relationship or bond between players, which justifies this team to choose this fun and friendly game. Therefore, our target platform is for both family and friends to enjoy and play UNO card game online for both fun and strong bonding experiences with one another. 
UNO card game play should be basic and simple for players to understand the game flow, while for audio style should be classic, soothing and fun for players to enjoy their time during the game, preventing them from having headaches from the any heavy beats of the music in the game.

# 3. Game screens and flow.
This Diagram Summarizes the basic flow of the user interface in our game from start to end of the program.
[[https://github.com/ShaheemSiddiqui/UNO-Card-Game/blob/master/Game-Screen-and-Flow/MainProgram.JPG|alt=Main Program]]
As seen in the figure above, The main menu links all the screens together. Once the game is started for the first time the user is prompted to enter a nickname which will be used as a display name in online games. Then the user is taken to the main menu. In the main the user can choose to play online, play with computer, view game rules, view match history, change their nickname or mute the music. Once the user clicks on one of these options they are taken to the respective screen. The loading screens are used in between the main game screens while the game is loading moving from one screen to another. Following are some of the screens mentioned above:

**Loading Screen**
[[https://github.com/ShaheemSiddiqui/UNO-Card-Game/blob/master/Game-Screen-and-Flow/Loading.JPG|alt=Loading Screen]]

**Loading Match History Screen**
[[https://github.com/ShaheemSiddiqui/UNO-Card-Game/blob/master/Game-Screen-and-Flow/LoadingMatchHistory.JPG|alt=Loading Match History]]

**Searching for Games Screen**
[[https://github.com/ShaheemSiddiqui/UNO-Card-Game/blob/master/Game-Screen-and-Flow/SearchingForGames.JPG|alt=Searching for Games]]

**Creating Offline Game Screen**
[[https://github.com/ShaheemSiddiqui/UNO-Card-Game/blob/master/Game-Screen-and-Flow/CreatingOfflineGame.JPG|alt=Creating Offline Game]]

**Closing Game Screen**
[[https://github.com/ShaheemSiddiqui/UNO-Card-Game/blob/master/Game-Screen-and-Flow/Closing.JPG|alt=Closing Screen]]

**Main Menu Screen**
[[https://github.com/ShaheemSiddiqui/UNO-Card-Game/blob/master/Game-Screen-and-Flow/MainMenus.JPG|alt=Main Menu]]

**Nickname Adding or Changing Screen**
[[https://github.com/ShaheemSiddiqui/UNO-Card-Game/blob/master/Game-Screen-and-Flow/Nickname.JPG|alt=Nickname]]

**Match History Screen**
[[https://github.com/ShaheemSiddiqui/UNO-Card-Game/blob/master/Game-Screen-and-Flow/MatchesHistory.JPG|alt=Match History]]

**Gameplay Screen**
[[https://github.com/ShaheemSiddiqui/UNO-Card-Game/blob/master/Game-Screen-and-Flow/GamePlay.JPG|alt=GamePlay]]

**Instructions Screens**
[[https://github.com/ShaheemSiddiqui/UNO-Card-Game/blob/master/Game-Screen-and-Flow/Instruction1.JPG|alt=Instruction 1]]
[[https://github.com/ShaheemSiddiqui/UNO-Card-Game/blob/master/Game-Screen-and-Flow/Instruction2.JPG|alt=Instruction 2]]
[[https://github.com/ShaheemSiddiqui/UNO-Card-Game/blob/master/Game-Screen-and-Flow/Instruction3.JPG|alt=Instruction 3]]
[[https://github.com/ShaheemSiddiqui/UNO-Card-Game/blob/master/Game-Screen-and-Flow/Instruction4.JPG|alt=Instruction 4]]
[[https://github.com/ShaheemSiddiqui/UNO-Card-Game/blob/master/Game-Screen-and-Flow/Instruction5.JPG|alt=Instruction 5]]
[[https://github.com/ShaheemSiddiqui/UNO-Card-Game/blob/master/Game-Screen-and-Flow/Instruction6.JPG|alt=Instruction 6]]
[[https://github.com/ShaheemSiddiqui/UNO-Card-Game/blob/master/Game-Screen-and-Flow/Instruction7.JPG|alt=Instruction 7]]

# 4. User Interface
* All the **loading screens** are displayed while the player waits for the game to load. The theme music continues to play on this screen. Loading screens include Loading Screen, Loading Match History Screen, Searching for Games Screen, Creating Offline Game Screen and Closing screen


# 5. Gameplay

* In this online UNO card game, each player will receive seven cards, the top card of the draw pile will be on play in the middle of the screen as the start of the game. 

* There are different types of cards that can be on play as a start game (1st card of discard pile): 
1. Skip card : Player 2 starts to play according to the color
2. Reverse card : Player 4 starts to play according to the color
3. Wild card : Player 1 picks a color and starts to play according to the color the player chose
4. Rest of the cards with just numbers and color : Player 1 starts and have to match either by number, color, symbol/action cards (Skip, reverse, draw 4 and draw 2 cards)
5. Draw '4' or draw '2' card : The card will be shuffled with the draw pile, as draw '4' and draw '2' cards are not allowed to be on play yet. Then the top card of the draw pile (any cards from points 1 to 4) will be placed as the start of the play.
Rules as shown in the image below:

![Rule2](https://github.com/ShaheemSiddiqui/UNO-Card-Game/blob/master/Rules%20and%20Outcomes/Rules2.jpg)

* The process of the game will start in clockwise, unless a reverse card is played, it will reversed the game and turned into anti-clockwise and vice versa.
 
* Any player can draw a card if refuse to or don’t have any cards that matches the card on play (as shown in image below):
1. if the card the player draws is a match, they can either play it or let the next player play.
2. If the card doesn’t match, the player will continue to draw cards from draw pile until the player gets the match

![Rule3](https://github.com/ShaheemSiddiqui/UNO-Card-Game/blob/master/Rules%20and%20Outcomes/Rules3.jpg)

* Players can only play one card at a time and not more than one (Example: Card with a number '4' of two different colors on play)

* Player who has one card left should shout “UNO!” by pressing the key 'U' immediately, or else penalty will be given to the player by drawing two more cards. This can be shown in the image below.

![Rule4](https://github.com/ShaheemSiddiqui/UNO-Card-Game/blob/master/Rules%20and%20Outcomes/Rules4.jpg)

# 6. Assets:

List of assets in online UNO game needed: 
1. Basic fun background
2. Cards (Cover, different numbers with different colors, Skip action card with different colors, Reverse action card with different colors, wildcard of four different colors, draw '2' with different colors and draw '4' of four different colors)
3. Objects (Example: draw pile)
4. AI bots (Substitutes as player)
5. Background music (Classic, soothing and fun vibe or soft beats)
6. Basic special effects (card turns or present on screen)