# Sincronizzazione tra computer in rete
## Come configurarlo?
### Di cosa hai bisogno?
- Assegnare manualmente gli indirizzi IP dei dispositivi che si desidera sincronizzare in modo che l'indirizzo IP non cambi ogni volta che si accende il computer, è possibile configurare nelle impostazioni del router (or [from terminal](https://www.wikihow.com/Assign-an-IP-Address-on-a-Linux-Computer)):
   - [per router Asus](https://www.asus.com/support/FAQ/1000906/)
   - [per router Tp-link](https://www.tp-link.com/us/support/faq/170/)
   - [per router Tenda](https://www.tendacn.com/faq/3264.html)
   - [per router Netgear](https://kb.netgear.com/25722/How-do-I-reserve-an-IP-address-on-my-NETGEAR-router)
   - se non disponi dei router sopra indicati, apri le impostazioni del router (URL: [192.168.1.1](http://192.168.1.1) o correlato) e cerca nella sezione del server DHCP qualcosa sotto forma di "Assegna manualmente un IP nell'elenco DHCP" o "IP statico", ecc.
   - if you don't want to set the IP address manually from the router interface, and if you have a printer and installed `system-config-printer` package, check if you ticked the option "Shared" by clicking Printer tab on the header bar. If not, please tick it and reboot the system. [Here](https://github-production-user-asset-6210df.s3.amazonaws.com/83600218/272054218-ff17c19b-98f5-41fe-8f34-40de275f0da4.png) is a screenshot, what it's supposed to look like.
- se si desidera selezionare un file di sincronizzazione da una cartella diversa dalla cartella Home, è necessario consentire l'accesso al file nell'app Flatseal per il corretto funzionamento (relativo alla versione Flatpak (Sandbox))
- controlla se la cartella per il salvataggio periodico è la stessa cartella per il file di sincronizzazione
### Imposta la sincronizzazione nell'app SaveDesktop
Sul computer 1 e sul computer 2, apri l'applicazione SaveDesktop e passa alla pagina di sincronizzazione. Sul computer 1 fare clic sul pulsante "Imposta file di sincronizzazione", selezionare il file di sincronizzazione e selezionare l'intervallo di sincronizzazione periodica. Quindi copia l'URL per la sincronizzazione e sul computer 2, fai clic sul pulsante "Connetti con un altro computer" e inserisci l'URL copiato per la sincronizzazione dal computer 1.

Se desideri sincronizzare la configurazione DE dal computer 2 al computer 1, segui la stessa procedura.

**Affinché le modifiche abbiano effetto è necessario disconnettersi dal sistema**

## Sincronizzazione periodica
Puoi scegliere tra i seguenti articoli:
- Quotidiano
- Settimanale (la sincronizzazione avviene ogni martedì)
- Mensile (la sincronizzazione avviene ogni secondo giorno del mese)
- Manualmente (è possibile sincronizzare la configurazione dal menu nella barra dell'intestazione cliccando sui tre punti)

_Se hai domande, puoi usare GitHub issues._
