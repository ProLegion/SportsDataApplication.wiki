![Imgur](https://i.imgur.com/VEQSCVn.jpg)
# Project Summary
Our project is intended to be a useful application, that will allow for input of player data, the ability to create teams, include saving and loading functionality and use algorithms to weight and generate batting orders, shift lineups and play calls based off the players stats. The sports that will initially be included in the project will be Baseball, Hockey, and Football(American). 

# Primary Goals
* Create a player, and give personalized stats
* Create a team, that consists of players
* The Team will also track wins/losses
* Save Team/Player Files
* Load Team/Player Files
* Generate Rosters, Field Positions, and Line Ups
* Save the rosters to a formatted File 

# Secondary Goals
* Create a GUI for the program
* Compare teams against each other(i.e. ranked labs)

***

# Breakdown

## Player Object
* Store Name
* Store Number
* Store Offensive "Rank"
* Store Defensive "Rank"

* Have functions to read/return/change data
* Contain overloaded constructors

## Team Object
* Contains an Array of Players
* Tracks wins/losses
* Tracks games played

***

## Saving
### Player
* Save player data in a way it can be looked through

### Team
* Save the list of players, maybe reference to player files.

## Loading 
### Player
* Create a player, and fill with data from file

### Team
* Create a team with and fill with the players

***
## Algorithms
* Balance skilled players around weaker players
* For Football, look at field position in relation to downs, scores, which players are on the field and time left
 