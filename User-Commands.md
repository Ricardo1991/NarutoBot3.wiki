Here is a list of the commands a user can request to the bot.

***

# !**anime** *[args]*

This one will search MyAnimeList.net for the anime present in the args.
To search for user profiles instead, add -u (for example, !anime -u Ricardo1991)

# !**help**

Bot Help. Prints the text defined in the bot

# !**rules**

Bot/Channel rules. Prints the text defined in the bot

# !**roll**

Generate a number from 1 to 100

# !**greetme** *[args]*

Define a greeting the bot will say on channel when you join. If no args are present, it will toggle your greeting on/off

# !**greetmenow**

Greets you right now. Good to test if !greetme was set up properly

# !**toF** *[args]*

Convert temperature in Celsius to Fahrenheit

# !**toC** *[args]*

Convert temperature in Fahrenheit to Celsius

# !**time** *[args]*

Show time in specific timezone. Available arguments are IST, MSK, FET, EET, CET, WER, GMT, BRT, ART, AST, VET, EST, CST, MST, PST, AKDT

# !**wiki** *[args]*

Links to a wiki search with the selected arguments

# !**youtube** *[args]*

Searches YouTube for a specific video. Only show the top result

# !**poke**

Pokes a random user in the chat room

# !**trivia**

Display a random trivia

# !**nick** *[args]*

Generate a random Nick. Arguments can be
* **sl** - *switch random letters with numbers*
* **rn** - *add random numbers to the end*
* **ru** - *add some random uppercase*
* **iq** - *add a "ique" suffix to the nick*
* **random** - *add some of the above modifications at random*

# !**kill** *[args]*

Print a random string "killing" the argument. If no argument is present, kills a random user

# !**lastkill**

Shows info about the last kill used by the bot

# !(q)uote *[args]*

Adds, searches or shows a quote

Arguments can be

* add *[text]* - adds text to the quote list
* *[text]* - prints a quote with the words specified
* #*[number]* - prints quote with that number
* *[nothing]* - prints a random quote

# !(c)hoose *[arg1 arg2 ....]*

Picks one of the arguments at random. Arguments are separated by space bars or by commas

# !(s)huffle *[arg1 arg2 ....]*

Reorders each argument at random

# !(f)unk *[link]*

If no link is provided, one random link to a song is printed.
If a link is provided, that link is added to the song list

# ~~!(g)iphy *[query]*~~

Gives a random Gif result, using the giphy search engine    
Removed on release 4.10

# !mirror

Toogles mirror mode on/off. Mirror mode makes your commands sent as private messages to the bot to be answered on the bot's main Channel 

# !tell *[destiny]* *[message]*

Sends a message to a user when he joins the bot channel. That message will appear every time the user joins until he discards it with !acknowledge 

# !seen *[nick]*

Tells the user when was the last time the "nick" user did something on the channel

# !filmot *[arg]*

Shows a imgur link in filmot format. If no arg is present, it converts the previous imgur link seen on chat.

# !addcmd *[name]* *[format]*

Adds a custom command to be used as ![name]. Allows the use of <target>, <user>, <random> on format.