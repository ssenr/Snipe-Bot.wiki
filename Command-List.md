An updated list of commands can be found in the [commands](https://github.com/Soucouyant/Snipe-Bot/tree/Revamped/commands) folder. Please refer to either the code (if you can understand it) or the wiki (this specific page) if there are any new additions, I will try my best to update the wiki.

Also you can refer to the commit history for a change list, as I'm pretty descriptive with my commit messages (I would like to think so at least.)

Currently, there are only 4 commands that can be deployed, they are:
* logClear
* ping
* prune
* snipe

#### ** Please note that there is no permission system yet, meaning that anyone can use these commands!**


***
### Definitions

**logClear**

_logClear_ is a server/database management command, it allows the user to input an integer (num of hours), and if any logs are older than the given hours then they are deleted. _This is slightly broken, it doesn't work 100% of the time. You're best bet is to delete the logs themselves in the database, but I'll implement a better database management solution as soon as the model is fully revamped._

**ping**

_ping_ is the first command I implemented, it's used as a test command for it's simplicity. All it does is return _"pong"_ to the user who used the command. I use it to test latency and connectivity. _If you're interested at all in it's history, when I used to store everything I did in the [index.js](https://github.com/Soucouyant/Snipe-Bot/blob/master/index.js) file, I used it to test if discord's new interactions (commands) were worth using or not. In the revamped version, I use a different method of command handling, so it's now in it's own file!_

**prune**

_prune_ is another test command, but I also use it as an organization tool. All it does is clear 1-99 messages given an integer input. Since testing can get kind of messy, I use it to clean all the _failed interaction_ messages I get. _Note: Prune will not clear messages from the database, only from the discord server._

**snipe**

_snipe_ is the bot's flagship function! When used, it returns the most recent deleted message. If there are none available, it returns "There is nothing to snipe!".