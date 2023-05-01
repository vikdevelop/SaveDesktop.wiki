In most cases, the correct download folder is set. But it may happen that you don't have it set up correctly (in the XDG) and SaveDesktop will not be able to save the configuration because of this, and will give an error that the `None/SaveDesktop/archives` directory could not be created. How to fix it?

### 1. Open the file manager and find the download folder. This may be ~/Downloads (English), ~/Herunterladen (German), etc.
![savedesktop_download](https://user-images.githubusercontent.com/83600218/235369331-c0ff1961-8010-417c-b618-01aab26662ec.png)

If you not found Downloads folder in File manager, create it with this command:
```
mkdir ~/Downloads
```
### 2. Set the correct folder for downloading with this command:
```
xdg-user-dirs-update --set DOWNLOAD ~/download_dir
```
Instead of `download_dir` enter Downloads folder that you found in the File Manager.
### And now you have a download folder set up!
_If you have any questions, you can use Github issues._