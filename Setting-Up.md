# Requirements
- Bash 5.0.17+ (Older versions may also work, but this is not guaranteed)
- A Linux distribution

# Installation
Extract the tar and place the linux-autosetup folder wherever you want.

# Configuration
*This script assumes a working directory where linux-autosetup.sh is located.*

Configuration files should be located in the ./config directory. Your download may come with premade config files that you can use as guidelines for setting up your own. Since they are sourced into the main script, note that they can be treated as normal Bash scripts.

## Creating a Config File
You can make a config file from scratch or copy from one of the examples in the link above and place it in the config folder. The sections below describe what and how you can add to the config file.  

Config files are read as as actual Bash scripts, so you can add a .sh extension to your file if you'd like it to automatically recognize the syntax - this is not required, though.  

## Configuration Options
With the exception of ```DEFAULT_APP_INSTALL_COMMAND```, all configuration options have proper fallbacks and are completely optional to include in your config.


App Config Options:  
- ```APP_BACKUP_DIR``` defaults to ```"./app-backups"```. This tells the script where the application backups should be located.
- ```APP_INSTALL_BACKUPS``` is ```""``` as a fallback. This tells the script whether or not it should prompt the user when installing app backups.  
```""``` gives another pre-prompt for the user to choose one of the following:  
```"-1"``` - never install backups.  
```"1"``` - always install backups.  
```"0"``` or otherwise - prompt user to install backups for every app with backups detected.
- ```DEFAULT_APP_BACKUP_TYPE``` defaults to ```"COPY"```. This is the default backup type used for apps that do not have a specified backup type. See the entry on ```"backupType"``` in [Adding Apps](#adding-apps) for more information on this option.
- ```DEFAULT_APP_INSTALL_COMMAND``` should be set by the user. This is the default command used when the install_command parameter is omitted. See more information on how this can be set up in [Adding Apps](#adding-apps).

Archive Config Options:  
- ```ARCHIVE_BACKUP_DIR``` defaults to ```"./archives"```. This indicates where archives should be located.
- ```DEFAULT_ARCHIVE_BACKUP_TYPE``` defaults to ```"COPY"```. This is the default backup type used for archives that do not have a specified backup type. See the entry on ```backupType``` in [Adding Archives](#adding-archives) for more information on this option.

Miscellaneous Config Options:  
- ```DUMP_DIR``` fallbacks to ```"./dump"```. This tells the script where to dump old backups.  
```"$HOME/.local/share/Trash/files/linux-autosetup/dump"``` is a viable alternative path if dumping to Trash is preferred.

## Adding Apps
App objects can be initialized by using the following command in the config file:  
```App "appname" "install_command" "backup_type:COPY,HARDLINK" "backup_path1" "backup_path2" ...```

**The only required parameter is ```"appname"```. All other parameters can be omitted, or skipped by using an empty string ```""```.

- ```"appname"``` - name of the app. This can be anything that does not have special characters or spaces, which also means that the quotes are not required. This is the string used as substitution for ```$app```, however, so be sure to provide the correct name if it is used for any commands (e.g ```apt install github-desktop``` might come from ```apt install "$app"```, ```App github-desktop```).
- ```"install_command"``` - installation command used when installing app. If empty, the app defaults to ```DEFAULT_APP_INSTALL_COMMAND```. This string is evaluated as an actual command, so users can put virtually anything in this parameter, including calling script functions like appname.install (may be useful for things like making sure certain dependencies are installed before another command). The following are some script functions that may be of interest:
  - ```appname.install``` or ```

## Adding Archives

## Adding App Groups and Archive Groups

## Event Functions
