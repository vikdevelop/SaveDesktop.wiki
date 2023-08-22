### Co potřebujete?
- ručně přiřazené IP adresy zařízení, které chcete synchronizovat, aby se IP adresa neměnila při každém zapnutí počítače, je možné nastavit v nastavení routeru:
  - [pro směrovače Asus](https://www.asus.com/support/FAQ/1000906/)
  - [pro směrovače Tp-link](https://www.tp-link.com/us/support/faq/170/).
  - [pro směrovače Tenda](https://www.tendacn.com/faq/3264.html)
  - [pro směrovače Netgear](https://kb.netgear.com/25722/How-do-I-reserve-an-IP-address-on-my-NETGEAR-router).
  - Pokud výše uvedené směrovače nemáte, otevřete nastavení směrovače (URL: [V části DHCP server vyhledejte něco ve tvaru "Manually assign an IP to the DHCP list" nebo "Static IP" apod. (192.168.1.1](http://192.168.1.1) nebo příbuzné).
- pokud chcete vybrat synchronizační soubor z jiné než domovské složky, musíte pro správnou funkčnost povolit přístup k souboru v aplikaci Flatseal (souvisí s verzí Flatpak (Sandbox))
- zkontrolujte, zda je složka pro pravidelné ukládání stejná jako složka pro synchronizační soubor.
### Nastavení synchronizace v aplikaci SaveDesktop
V počítači 1 a počítači 2 otevřete aplikaci SaveDesktop a přepněte na stránku Sync. V počítači 1 klikněte na tlačítko "Nastavit synchronizační soubor", vyberte synchronizační soubor a zvolte interval periodické synchronizace. Poté zkopírujte adresu URL pro synchronizaci a v počítači 2 klikněte na tlačítko "Připojit se k jinému počítači" a zadejte zkopírovanou adresu URL pro synchronizaci z počítače 1.

Pokud chcete synchronizovat konfiguraci DE z počítače 2 do počítače 1, postupujte stejně.

**Aby se změny projevily, je nutné se odhlásit ze systému**.

## Periodická synchronizace
Můžete si vybrat mezi následujícími položkami:
- Denně
- Týdenní (synchronizace probíhá každé úterý)
- Měsíční (synchronizace probíhá každý druhý den v měsíci)</str>