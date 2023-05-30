### Jak funguje pravidelné ukládání v SaveDesktop?
Kromě ručního ukládání umožňuje SaveDesktop také periodické ukládání konfigurace pracovní plochy. Můžete si vybrat z následujících možností:
- **Denně**: 
  - Po přihlášení do systému se SaveDesktop spustí na pozadí a zálohuje konfiguraci. Pokud se pak v tento den znovu přihlásíte, nebude to dělat znovu, protože pro tento den již byla vytvořena.
- **Týdně**:
  - Pokud je vybrána možnost "Týdně", SaveDesktop provede zálohu konfigurace každé pondělí. Pokud počítač v tento den není spuštěn, SaveDesktop ji následující den neprovede.
- **Měsíčně**:
  - Pokud je vybrána možnost "Měsíčně", SaveDesktop provede zálohu první den v měsíci, např. 1. května, 1. června, 1. prosince atd. Stejně jako u "Weekly", pokud počítač v tento den není spuštěn, SaveDesktop ji následující den neprovede.
- **Nikdy**:
  - Nic se neděje

### Kam se ukládají soubory pravidelného ukládání?
Soubory pravidelného ukládání jsou uloženy v adresáři `/home/user/Downloads/SaveDesktop/archives`.

_Pokud máte nějaké dotazy, můžete použít nástroj pro nahlašování problémů GitHub._.