# Telepített Flatpak alkalmazások mentése és listából telepítése
A 2.5-ös verzió óta a SaveDesktop lehetővé teszi a telepített Flatpak alkalmazások mentését és a listából történő telepítését. Hogyan is működik?

### A telepített Flatpak alkalmazások mentése
A telepített Flatpak alkalmazások listája csak a `/var/lib/flatpak/app` rendszerkönyvtárba menthető, a `~/.local/share/flatpak/app` főkönyvtárba nem. A mentett konfigurációs archívumban a telepített Flatpak alkalmazások listája `installed_flatpaks.sh` címkével van ellátva.

### Flatpak alkalmazások telepítése a listából
A mentett konfigurációs fájl importálása és újbóli bejelentkezés után **a Flatpak alkalmazások telepítése megkezdődik a háttérben.**

_Ha bármi kérdésed lenne, használd a Github Issues-t._
