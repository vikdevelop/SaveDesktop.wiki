# Salva le app Flatpak installate e installale dall'elenco
Dalla versione 2.5, SaveDesktop consente di salvare le applicazioni Flatpak installate e installarle da un elenco. Quindi, come funziona?

### Salvataggio delle applicazioni Flatpak installate
It is only possible to save a list of Flatpak applications installed in the system directory `/var/lib/flatpak/app`, and the home directory `~/.local/share/flatpak/app`. In the saved configuration archive, the list of installed Flatpak applications is labeled as `installed_flatpaks.sh` (for system directory) and `installed_user_flatpaks.sh` (for home folder).

### Installazione delle applicazioni Flatpak dall'elenco
Dopo aver importato il file di configurazione salvato ed aver effettuato nuovamente l'accesso, **le applicazioni Flatpak inizieranno l'installazione in background.**

_Se hai domande, puoi usare GitHub issues._
