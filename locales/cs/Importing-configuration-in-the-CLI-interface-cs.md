# Import konfigurace v rozhraní CLI
**Tato funkce je k dispozici od verze: `3.2.2`**

Kromě importu konfigurace v grafickém uživatelském rozhraní umožňuje SaveDesktop také importovat konfiguraci v rozhraní příkazového řádku (CLI), které můžete použít v případě, že se vaše desktopové prostředí rozbije.

### Jak tedy postupovat?
**1. Otevřete terminál**

Můžete jej otevřít z nabídky aplikací nebo pomocí klávesové zkratky Ctrl+Alt+T.

**2. Zadejte příkaz pro import konfigurace**

Do terminálu zadejte následující příkaz:
- Pokud máte SaveDesktop nainstalovaný jako balíček Flatpak, použijte následující příkaz:

 ```
 flatpak run io.github.vikdevelop.SaveDesktop --import-config /path/to/filename.sd.tar.gz
 ```

- pokud máte SaveDesktop nainstalovaný jako Snap nebo nativní balíček, použijte: 
  ```
  saveesktop --import-config /cesta/do/jméno souboru.sd.tar.gz
  ```

**Poznámka**:
- místo `/path/to/filename.sd.tar.gz` zadejte cestu ke konfiguračnímu archivu, který chcete importovat, například: `/home/user/Downloads/myconfig.sd.tar.gz`

_Máte-li jakékoliv otázky, můžete využít Github issues._
