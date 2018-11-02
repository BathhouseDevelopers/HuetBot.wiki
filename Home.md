Welcome to the HuetBot wiki!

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