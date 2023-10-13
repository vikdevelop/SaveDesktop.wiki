# Desa el programari Flatpak per ser instal·lat des d'una llista
Des de la versió 2.5, el SaveDesktop us permet desar el programari Flatpak existent i instal·lar-ho des d'una llista. Com funciona això?

### Desat del programari Flatpak instal·lat
És possible crear una llista del programari Flatpak existent a la carpeta `/var/lib/flatpak/app` del sistema, però no a el que es trobi a `~/.local/share/flatpak/app`. Al fitxer de configuració desat, la llista del programari Flatpak està etiquetat com a `installed_flatpaks.sh`.

### Installing Flatpak applications from the list
After importing the saved configuration file and logging back in, **the Flatpak applications will start installing in the background.**

_Si teniu cap dubte, utilitzeu el notificador d'incidències del GitHub._
