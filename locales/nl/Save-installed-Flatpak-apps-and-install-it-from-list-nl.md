Since version 2.5, SaveDesktop allows you to save installed Flatpak applications and install them from a list. So how does it work?

### Saving installed Flatpak applications
It is only possible to save a list of Flatpak applications installed in the system directory `/var/lib/flatpak/app`, and the home directory `~/.local/share/flatpak/app`. In the saved configuration archive, the list of installed Flatpak applications is labeled as `installed_flatpaks.sh` (for system directory) and `installed_user_flatpaks.sh` (for home folder).

### Installing Flatpak applications from the list
After importing the saved configuration file and logging back in, **the Flatpak applications will start installing in the background.**

_If you have any questions, you can use Github issues._
