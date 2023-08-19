_THIS INSTRUCTIONS ARE RELATED TO VERSION 2.9, THAT IS STILL BETA VERSION._
***

## How to set up it?
### What's your needing?
- static IP addresses of your devices that you want to sync (it is possible to set it in your router interface or system settings)
- correct periodic saving filename format (not to be there `{}`) to be able SaveDesktop will overwrite the original backup file with the new backup file, more info is [here](https://github.com/vikdevelop/SaveDesktop/wiki/Periodic-saving#filename-format)
- if you want to select synchronization file from other than home folder, you need to allow access to file in Flatseal app for proper functionality (related to Flatpak (Sandbox) version)
### Set synchronization in SaveDesktop app
On computer 1 and computer 2, open SaveDesktop application and switch to Sync page. On computer 1 click on button "Set up the sync file", select synchronization file and select periodic synchronization interval. Then copy the URL for synchronization and on computer 2, click on button "Connect with other computer" and enter copied URL for synchronization from computer 1.

If you want to sync DE configuration from computer 2 to computer 1, follow the same procedure.

**For the changes to take effect, it is necessary to logout from system**

## Periodic synchronization
You can choose between the following items:
- Daily
- Weekly (synchronization takes place every Tuesday)
- Monthly (synchronization takes place every second day in the month)

_If you have any questions, you can use GitHub issues._