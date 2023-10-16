# Guarde las aplicaciones instaladas de Flatpak e instálelas desde la lista
Desde la versión 2.5, SaveDesktop permite guardar las aplicaciones de Flatpak instaladas e instalarlas desde una lista. ¿Cómo funciona?

### Guardar las aplicaciones instaladas de Flatpak
Solo es posible guardar una lista de las aplicaciones instaladas de Flatpak en el directorio del sistema `/var/lib/flatpak/app`, no en el directorio de inicio `~/.local/share/flatpak/app`. En el archivo de configuración, la lista de aplicaciones instaladas de Flatpak está etiquetada como `installed_flatpaks.sh`.

### Instalar las aplicaciones de Flatpak de la lista
Tras importar el archivo de configuración guardado y volver a conectarse, **las aplicaciones de Flatpak comenzarán a instalarse en segundo plano.**

_Si tiene alguna duda, utilice el notificador de incidencias de GitHub._
