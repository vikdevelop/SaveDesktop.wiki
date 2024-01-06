# Uložit nainstalované aplikace Flatpak a nainstalovat je ze seznamu
Od verze 2.5 umožňuje SaveDesktop ukládat nainstalované aplikace Flatpak a instalovat je ze seznamu. Jak to tedy funguje?

### Ukládání nainstalovaných aplikací Flatpak
Je možné ukládat seznam nainstalovaných aplikací Flatpak nainstalované ze systémového adresáře `/var/lib/flatpak/app`, a domovského adresáře `~/.local/share/flatpak/app`. V uloženém archivu konfigurace, seznam nainstalovaných aplikací Flatpak je označen jako `installed_flatpaks.sh` (pro systémový adresář) and `installed_user_flatpaks.sh` (pro domovskou složku)

### Instalace aplikací Flatpak ze seznamu
Po importu uloženého konfiguračního souboru a opětovném přihlášení se **na pozadí začnou instalovat aplikace Flatpak.**

_Máte-li jakékoliv otázky, můžete použít Github issues._
