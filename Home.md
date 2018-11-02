# Infrastructure

App is a .Node application with two .node modules
* /web.js - web admin https://[app]/adm
* /bot.js - Bot

They use
* TelegramAPI
* DropboxAPI

# Storage
## Database
App uses Heroku MongoDB.
Module - storage2.js
i have tried too setup GridFS with Mangoose to store Files but could not finish
## Files
Files are stored in DropBox in subfolders corresponding to .nextFile([subFolder name]) request
Files for Telki and Mems have names "[N].jpg" case sensitive, [N] w/o 0-prefix, starting from 1.jpg
## Settings
Settings are stored in Heroku MongoDB, collection "Settings"

## deployment

App is being deployed from GitHub>Master to Heroku in Heroku admin console