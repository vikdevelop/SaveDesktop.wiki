# Guarde las aplicaciones instaladas de Flatpak e instálelas desde la lista
Desde la versión 2.5, SaveDesktop permite guardar las aplicaciones de Flatpak instaladas e instalarlas desde una lista. ¿Cómo funciona?

### Guardar las aplicaciones instaladas de Flatpak
It is only possible to save a list of Flatpak applications installed in the system directory `/var/lib/flatpak/app`, and the home directory `~/.local/share/flatpak/app`. In the saved configuration archive, the list of installed Flatpak applications is labeled as `installed_flatpaks.sh` (for system directory) and `installed_user_flatpaks.sh` (for home folder).

### Instalar las aplicaciones de Flatpak de la lista
Tras importar el archivo de configuración guardado y volver a conectarse, **las aplicaciones de Flatpak comenzarán a instalarse en segundo plano.**

_Si tiene alguna duda, utilice el notificador de incidencias de GitHub._
