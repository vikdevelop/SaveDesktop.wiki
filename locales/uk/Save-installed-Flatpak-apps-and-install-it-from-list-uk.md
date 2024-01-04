# Зберегти встановлені застосунки Flatpak і встановити його зі списку
Починаючи з версії 2.5, SaveDesktop дозволяє зберігати встановлені застосунки Flatpak і встановлювати їх зі списку. Як це працює?

### Збереження встановлених застосунків Flatpak
It is only possible to save a list of Flatpak applications installed in the system directory `/var/lib/flatpak/app`, and the home directory `~/.local/share/flatpak/app`. In the saved configuration archive, the list of installed Flatpak applications is labeled as `installed_flatpaks.sh` (for system directory) and `installed_user_flatpaks.sh` (for home folder).

### Встановлення застосунків Flatpak зі списку
Після імпорту збереженого файлу конфігурації та входу назад, **застосунки Flatpak почнуть встановлювати у фоновому режимі.**

_Якщо у вас виникли запитання, ви можете скористатися проблемами GitHub._
