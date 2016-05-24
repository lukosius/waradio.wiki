# Features

* Basic music player functions (play/pause, mute and etc.)
* Browse radio stations by genre and country
* Favorites management
* Program settings
* Hotkeys

# Possible improvements

* Change UI from the default MetroUI
* Add functions to favorites list that would allow user to manage their favorite stations
* Add ability to change hotkeys
* Add search input to main window where it would be visible and not only available through hotkey command

# Thoughts...

If I started creating this application from scratch I would:

* not use SQLite because I found tons of problems trying to test app
* write own library to read Icecast/Shoutcast streams insted of using WMP
