### Requirements

+ NodeJS (1.14+)
+ MariaDB

## Before start

### Node modules

Run `npm install`

### Configuration

You need to copy the config files from `/config/.defualt/` to `/config/` manually and then edit them as needed. However, if you don't, the program will copy them from the default folder by itself. This assumes that `/config/` should contain all the config files that are specified in `/config/.defualt/`.

The description of each field in the config file is available thanks to json schemas. However, here are some of the main fields to watch out for:

`auth.discord.token` - This token you will get from Discord developers resource in your bot application.

`db.dbtype` - What type of database should you use. Just use the `dev` option for development.

`preferences.cognitum.prefix` - This prefix will be the default for all guilds, unless explicitly specified in the database for a specific guild. Use it to call your bot.

`preferences.cognitum.debug` - Whether to print additional debug information such as database queries.

### Database

`npm run init-dev` - We use the default login and password values to access the local database. _We strongly discourage using default values for real usage._ To create default user and database in local database and accept latest state of database run this command.

`npm run init-dev:migrate` - Every time one of the models is changed and / or a migration is created, the database must be updated for all developers. To do this, run this command.

