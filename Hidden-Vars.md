Throughout the code I use four variables that are hidden from the viewer. The things that are hidden, are sensitive information like connection tokens; but, I also stored some ID's in there because they looked ugly.

To hide the hidden variables I used a file called _config.json_. Here is an [example](https://pastebin.com/SDAfXGab) of how my config.json file was structured.

Since I'm utilizing NodeJS, I can use `require()` to identify what modules or functions to include in my code (_note this is file specific, require() does not transcend multiple files_). Normally, `require()` would be used to identify necessary modules (ex. [on the ready event](https://github.com/Soucouyant/Snipe-Bot/blob/Revamped/events/ready.js), require() is used to specify what the variable `mongoose` refers to.). However, in my case, I assume config.json to be a module, and specify it's location to find and use the desired variable.
