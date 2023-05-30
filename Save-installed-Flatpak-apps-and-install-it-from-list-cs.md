Od verze 2.5 umožňuje SaveDesktop ukládat nainstalované aplikace Flatpak a instalovat je ze seznamu. Jak to tedy funguje?

### Uložit nainstalované aplikace Flatpak
Seznam aplikací Flatpak nainstalovaných v systémovém adresáři `/var/lib/flatpak/app`, nikoli v domovském adresáři `~/.local/share/flatpak/app`, je možné ukládat pouze do seznamu. V uloženém konfiguračním archivu je seznam nainstalovaných aplikací Flatpak označen jako `installed_flatpaks.sh`.

### Instalace aplikací Flatpak ze seznamu
Po importu uloženého konfiguračního souboru a opětovném přihlášení se **na pozadí začnou instalovat aplikace Flatpak**.

_Pokud máte nějaké dotazy, můžete použít nástroj pro nahlašování problémů GitHub._.