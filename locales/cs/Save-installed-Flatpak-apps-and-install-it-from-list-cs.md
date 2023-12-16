# Uložit nainstalované aplikace Flatpak a nainstalovat je ze seznamu
Od verze 2.5 umožňuje SaveDesktop ukládat nainstalované aplikace Flatpak a instalovat je ze seznamu. Jak to tedy funguje?

### Ukládání nainstalovaných aplikací Flatpak
Je možné ukládat do seznamu pouze aplikace nainstaloané v systémovém adresáři `/var/lib/flatpak/app`, nikoli v domovském adresáři `~/.local/share/flatpak/app`). V uloženém konfiguračním archivu je seznam nainstalovaných aplikací Flatpak označen jako `installed_flatpaks.sh`.

### Instalace aplikací Flatpak ze seznamu
Po importu uloženého konfiguračního souboru a opětovném přihlášení se **na pozadí začnou instalovat aplikace Flatpak.**

_Máte-li jakékoliv otázky, můžete použít Github issues._