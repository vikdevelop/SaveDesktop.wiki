# Import konfigurace v rozhraní CLI
## Saving configuration

**This feature is available from version: `3.3`**

If you prefer command-line interface (CLI) before graphical user interface (GUI), SaveDesktop in addition to saving configuration in the GUI, allows you save configuration in the CLI.

### So how to proceed?

**1. Open a terminal**

You can open it from the applications menu, or by using the Ctrl+Alt+T keyboard shortcut.

**2. Type the command to import the configuration**

Enter the following command in the terminal:
- if you have SaveDesktop installed as a Flatpak package, use the following:

     ```
     flatpak run io.github.vikdevelop.SaveDesktop --save-now
     ```

- if you have SaveDesktop installed as a Snap or native package, use:
     ```
     savedesktop --save-now
     ```

When using this method, it uses parameters from the GUI, specifically parameters from the periodic saving mode, such as filename format and selected folder for periodic saving files. You can save the configuration with this method whenever you want, regardless of the selected periodic saving interval.

## Importing configuration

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
  saveesktop --import-config /path/to/filename.sd.tar.gz
  ```

**Poznámka**:
- místo `/path/to/filename.sd.tar.gz` zadejte cestu ke konfiguračnímu archivu, který chcete importovat, například: `/home/user/Downloads/myconfig.sd.tar.gz`

_Máte-li jakékoliv otázky, můžete použít Github issues._
