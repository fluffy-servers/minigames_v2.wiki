# Downloading from Github
It's recommended to get the current gamemodes from the master branch. From the main Github page, click the green code button, and then download as zip. You can also just click [here](https://github.com/fluffy-servers/minigames_v2/archive/master.zip).

![Example of downloading the gamemodes from the Github](https://i.imgur.com/yhBdMjj.png)

For a different branch (for upcoming content), select the branch from the dropdown on the top left, and then download as above.

Occasionally, we release a stable build of Minigames. You can find and download these from the releases page [here](https://github.com/fluffy-servers/minigames_v2/releases).

# Installing
Copy all of the gamemode folders into **steamapps/common/GarrysMod/garrysmod/gamemodes**

If you're trying to test a game with bots, please note that these gamemodes will not show up in the menu. To select a gamemode, use the console command `gamemode`, eg:

`gamemode fluffy_suicidebarrels`

You can then start a game as normal. If you don't have human players to test with, type `bot` to add a dumb bot to the game.

# Database Setup
If you're not setting up a proper server, you can safely skip this step. To disable the database completely, type `mg_db_enabled 0` in the server console.

For storing data, Minigames uses [MySQLOO](https://github.com/FredyH/MySQLOO) to connect to a MySQL database. Please ensure that you have MySQLOO installed if you want to use a database.

To configure the database connection, create a `db_config.lua` inside `fluffy_mg_base/gamemodes`. This file should look like the following:

```
GM.DB_IP = (ip address)
GM.DB_USERNAME = (username)
GM.DB_PASSWORD = (password)
GM.DB_DATABASE = (database)
```

To create the database tables, type `lua_run GAMEMODE:CreateDBTables()` in your server console. (concommand coming soon!)

