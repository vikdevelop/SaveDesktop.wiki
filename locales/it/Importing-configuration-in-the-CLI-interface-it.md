# Importazione della configurazione nell'interfaccia CLI
**Questa funzionalità è disponibile dalla versione: `3.2.2`**

Oltre a importare la configurazione nella GUI, SaveDesktop ti consente anche di importare la configurazione nell'interfaccia a riga di comando (CLI), che puoi utilizzare nel caso in cui il tuo ambiente desktop si guasti.

### Quindi, come procedere?
**1. Apri un terminale**

Puoi aprirlo dal menu delle applicazioni o utilizzando la scorciatoia da tastiera Ctrl+Alt+T.

**2. Digita il comando per importare la configurazione**

Immettere il seguente comando nel terminale:
- se hai SaveDesktop installato come pacchetto Flatpak, utilizza quanto segue:

      ```
      flatpak run io.github.vikdevelop.SaveDesktop --import-config /path/to/filename.sd.tar.gz
      ```

- se hai SaveDesktop installato come Snap o pacchetto nativo, utilizza:
      ```
      savedesktop --import-config /percorso/del/nomefile.sd.tar.gz
      ```
      
**Nota**:
- invece di `/path/to/filename.sd.tar.gz`, inserisci il percorso dell'archivio di configurazione che desideri importare, ad esempio: `/home/user/Downloads/myconfig.sd.tar.gz`

_Se hai domande, puoi usare GitHub issues._
