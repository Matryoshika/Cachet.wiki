# Config
Cachet's config is simple yet quite efficient.

### S:Timer
This timer is a string in the HH:MM:SS format.
Cachet runs continously in the background, checking everyone's playtime. Whenever a player's playtime reaches this timer, they will we awarded _n_ amounts of Prestige points. This amount can be 0 if there are no advancements finished as described below.

### S:"Advancement List"
This is a list of strings, one string per row, of advancements that will add 1 Prestige point to the player every time the player's playtime reaches the "Timer".
For now, Cachet only supports advancements, but GameStages and possibly other quest mods will possibly be added at a further date.

### I:"Ticking Time"
This config is how often Cachet will go through all the online players, and add to the counter in each's data.
Default value of 20 (ticks) means that it will go through the player-list every second, and add 1 second's worth to each players counter.
A value of 60 would run every 3 seconds, and add 3 seconds to each player's data, etc.
If Cachet is causing some performance issues, then you can consider setting this to a larger number.

### S:Notification
This is the string that will be sent to the player's chat when they recieve a Prestige point.
It supports minecraft-formatting using the "§" symbol, and the amount of points given to the player can be written as %s, which will then be automatically formatted to the correct amount.
