Throughout the code I use four variables that are hidden from the viewer. The things that are hidden, are sensitive information like connection tokens; but, I also stored some ID's in there because they looked ugly.

To hide the hidden variables I used a file called _config.json_.

Here is the structure of the config file: 

`{

***

  "clientId": "bot id",

  "guildId": "discord server id",

  "token": "discord bot token",

  "connectionString": "mongodb cluster id"

}`