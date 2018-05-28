**Calculating csgo money**
***
_using, this has not been tested on live servers, and have only been used with -insecure tag in launch options_

# What is it
This is a tool that can help you mange money in csgo.
simply put, it will calulate the next upcoming 3 rounds as seen in this picture:
## How it looks
![Console picture ](https://i.imgur.com/TL6RrRb.png)
**This does not know whether or not you lost last round**

But what it can help you with - should you buy that pistol / smoke, or force buy since you have to safe for the next 2 rounds.

## How it works
Vavle made [State Integration](https://developer.valvesoftware.com/wiki/Counter-Strike:_Global_Offensive_Game_State_Integration) allowing programs to get information about the game, you might have seen keyboards change color depending on player health. How it works is 'gamestate_intergration.cfg' will broadcast information with `"uri" "http://localhost:3000"` this means programs can listen to port 3000 and read information from the gamestate intergration, this allows the program to i.g: read player money. 

This is using a library made by [rakijah](https://github.com/rakijah/) see the library [here](https://github.com/rakijah/CSGSI)

# Setup
## Download
First download the newest build from the release page
## Getting the config
after unziping 'CsgoGameState_Calc_money' locate the file the 'gamestate_integration_test.cfg' and place it in `\Steam\steamapps\common\Counster-Strike Global Offensive\csgo\cfg`

[Like this](https://i.imgur.com/G4U208z.png)
## setting launch options
Next you need to add it to your launch options. 
* Open the Steam client navigate to library 
* Right click Counter-Strike Global Offensive and click Properties
* Set Launch options and paste: `-exec gamestate_intergration.cfg` _You might want to add -insecure to disable vac_

It should look like this 

![1](https://i.imgur.com/rxtx4bu.png)

# Starting it!
When the setup is all done this is how you start it:
* Run the program
* Start CS
* The program will now wait for you to connect to a server