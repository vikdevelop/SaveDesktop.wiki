# Desament automàtic
### Com funciona?
A més de les còpies manuals, el SaveDesktop també us permet automatitzar aquest procés. Podeu triar entre aquestes opcions disponibles:
- **Diàriament**: 
  - Després d'iniciar la sessió al sistema, el SaveDesktop crea una còpia en rerefons de la configuració. Si torneu a iniciar la sessió, no crearà cap còpia atès que ja existeix una del mateix dia.
- **Setmanalment**:
  - El SaveDesktop crea una còpia de seguretat de la configuració cada dilluns en seleccionar aquest mode. Si no engegueu l'ordinador aquest dia, el SaveDesktop no en crearà cap còpia fins al dilluns següent.
- **Mensualment**:
  - En seleccionar aquest mode, el SaveDesktop crea una còpia el primer dia 1 del mes (p. ex. 1 d'octubre, 1 de novembre, etc.) i, de la mateixa forma que amb la còpia setmanal, si l'equip no està funcionant en aquest dia, no farà cap còpia fins al proper dia 1 del mes vinent.
- **Mai**:
  - No es crea cap còpia automàtica

### On es desen els fitxers de còpia automàtica?
La carpeta per defecte d'emmagatzematge és `/home/user/Baixades/SaveDesktop/archives`, però podeu triar una ruta personalitzada.

### Format del nom de fitxer
Si voleu crear còpies automàtiques amb altre nom diferent a `config_{}`, podeu fer-ho sense cap mena de problema.
El nom per defecte, com s'ha esmenat és `config_{}`. `{}` és una variable del SaveDesktop que assigna la data del dia actual. Si s'omet aquesta variable, arriba el dia de la còpia automàtica i ja existeix un fitxer amb el mateix nom, el SaveDesktop el sobreescriurà amb la configuració actual. En cas contrari, el SaveDesktop crea un fitxer nou de còpia.

_Si teniu cap dubte, utilitzeu el notificador d'incidències del GitHub._
