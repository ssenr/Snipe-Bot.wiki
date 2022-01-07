Initially, I made this bot exclusively for a [friend's](https://discord.gg/6GvBupJWGp) server, but I decided to upload it in GitHub in case someone else happens to stumble upon, and want to use the code.

This section is for anyone who is happy with the current state of the bot and wants to use it in their server. _I won't be going over hosting or any other specific things, there are numerous youtube videos and articles going over such topics. This is SnipeBot specific._


***


### Pre-requisites/Dependencies:

_Things that you need in order to run and edit the code locally_

_For an updated list of the dependencies (as this project nears it's end) look under the "dependencies" section of the [package.json file](https://github.com/Soucouyant/Snipe-Bot/blob/master/package.json)._

[Node.JS](https://nodejs.org/en/) [Event based JavaScript]

_After this is installed, you will now be able to run JavaScript files within the terminal or PowerShell (given commands of course)_

[JetBrain WebStorm](https://www.jetbrains.com/webstorm/) [My preferred IDE for JavaScript, it has many useful tools that help correct and debug code smoothly, **it is paid, but I used the trial version for most of the project**]

[Discord.JS](https://discord.js.org/#/) [NodeJS module that allows for easy interaction with the DiscordAPI]

_Before writing this bot, I had very little knowledge of JavaScript, much less NodeJS. Even with limited knowledge, I was able to comb through the documentation of the various libraries I used and learned a lot while doing so. While a lot of my code was taken from others and shaped into my own, I was still able to write my own original blocks of code using just the documentation! My reason for picking DiscordJS out of all the libraries out there is because it's well documented and has a large and nice community behind it!_

[Mongoose](https://mongoosejs.com/) [Essential for database querying and overall usage (connection and what-not)]

**If you are unfamiliar with package managers, or installing things via PowerShell and not an .exe installer, follow these steps:**

1. Open up a terminal (Windows PowerShell, or if you installed WebStorm, you can use the included terminal near the bottom)
2. Type npm install 'dependency'
3. replace 'dependency' with the name of the package, i.e. discord.js or mongoose

_If you want to know why this works, you can research more, but NodeJS comes with a package manager, which allows it to install these published modules._

***

### How to actually run the code

Firstly, you need to invite the bot to your server. The video I followed to setup and create the bot was this video by [freecodecamp.org](https://www.youtube.com/watch?v=SPTfmiYiuok). The video is thorough, and well-made. The video was made for python and repl.it users, but the beginning/introduction section about the developer portal is the same for any library.

Secondly, you're going to need a _config.json_ file. I briefly talked about this in the [Hidden Vars](https://github.com/Soucouyant/Snipe-Bot/wiki/Hidden-Vars) section. But I used this file to hide many of the information that I deemed too sensitive to share on GitHub (connection ID's, tokens, etc.). You can use [this](https://pastebin.com/SDAfXGab) file, and replace the fields with the information for your usage.

_Also, make sure, to change the locations for the require() statements, as they are  specific for my computer. Some of them won't have to be changed, as they reference the project and not the overall location within the User folder, however, sometimes I would get strange bugs in which they couldn't be referenced so I was forced to use the absolute path within my computer._

Now, after you've checked and replaced all the required information, you have to run the [deply-commands.js](https://github.com/Soucouyant/Snipe-Bot/blob/Revamped/deploy-commands.js) file. When you run this, it registers the new slash (/) commands to your discord server and with your discord bot. You only need to run this when a new command is added, so it register's it. _This is not a file you need to keep running on launch, only once to register will do._

After you've done all of that, you are now ready to launch the discord bot. Run the [index.js](https://github.com/Soucouyant/Snipe-Bot/blob/Revamped/index.js) to start it, as long as the file is running the bot will continue to run.

_Note there are some cases where it may crash, I've tried to debug the code as best as possible, and use try/catch blocks to help the bot keep running even after an error, but this will only go so far. You cannot remedy or work-around defective code, you can only try to fix or change it._

***

While I may not have been very detailed, I hope you understand how to use the bot. If there are any questions, feel free to message me on discord at [duran#1141] or join the [Sonder](https://discord.gg/6GvBupJWGp) discord and @ me there, I'll probably respond.