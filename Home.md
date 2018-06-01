**Calculating csgo money**
***
_using, this has not been tested on live servers, and have only been used with -insecure tag in launch options_

# What is it
This is a tool that can help you manage money in csgo. simply put, it will calculate the next upcoming 3 rounds as seen in the picture below. the “<-” tells you what rounds you’re currently at. The table is to help you ‘should I save?’ So the round 1 to 3 shows how much money you would have if you did not buy for the 3. rounds.
“Next Round loss:” shows what money you can expect to get if you lose the current round.

## How it looks
![Console picture ](https://i.imgur.com/zDmnueR.png)

But what it can help you with - should you buy that pistol / smoke, or force buy since you have to save for the next 2 rounds.

## How it works
Vavle made [State Integration](https://developer.valvesoftware.com/wiki/Counter-Strike:_Global_Offensive_Game_State_Integration) allowing programs to get information about the game, you might have seen keyboards change color depending on player health. How it works is 'gamestate_intergration.cfg' will broadcast information with `"uri" "http://localhost:3000"` this means programs can listen to port 3000 and read information from the gamestate intergration, this allows the program to i.g: read player money. 

This is using a library made by [rakijah](https://github.com/rakijah/) see the library [here](https://github.com/rakijah/CSGSI)

# Setup
## Download
First download the newest build from the release page
## Getting the config
after unziping 'CsgoGameState_Calc_money' locate the file the 'gamestate_integration_Money.cfg' and place it in `\Steam\steamapps\common\Counster-Strike Global Offensive\csgo\cfg`

[Like this](https://i.imgur.com/8nuu1Gj.png)
## setting launch options
Next you need to add it to your launch options. 
* Open the Steam client navigate to library 
* Right click Counter-Strike Global Offensive and click Properties
* Set Launch options and paste: `-exec gamestate_integration_Money.cfg` _You might want to add -insecure to disable vac_

It should look like this 

![1](https://i.imgur.com/f7r2t19.png)

# Starting it!
When the setup is all done this is how you start it:
* Run the program
* Start CS
* The program will now wait for you to connect to a server
