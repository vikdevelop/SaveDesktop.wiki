# Telepített Flatpak alkalmazások mentése és listából telepítése
Since version 2.5, SaveDesktop allows you to save installed Flatpak applications and install them from a list. So how does it work?

### Saving installed Flatpak applications
It is only possible to save a list of Flatpak applications installed in the system directory `/var/lib/flatpak/app`, not in the home directory `~/.local/share/flatpak/app`. In the saved configuration archive, the list of installed Flatpak applications is labeled as `installed_flatpaks.sh`.

### Installing Flatpak applications from the list
After importing the saved configuration file and logging back in, **the Flatpak applications will start installing in the background.**

_Ha bármi kérdésed lenne, használd a Github Issues-t._
