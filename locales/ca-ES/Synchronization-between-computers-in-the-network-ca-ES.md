# Sincronització entre ordinadors de la xarxa
## Com es configura?
###  Quins són els requisits?
**A l'ordinador 1:**
- Assigneu una IP manual als equips que voleu sincronitzar perquè aquesta no canviï cada vegada que els inicieu. Això és possible mitjançant:</str>
  <str key="router_settings">**Configuració de l'encaminador:**
  - [Asus](https://www.asus.com/support/FAQ/1000906/)
  - [Netgear](https://kb.netgear.com/25722/How-do-I-reserve-an-IP-address-on-my-NETGEAR-router)
  - [Tenda](https://www.tendacn.com/faq/3264.html)
  - [Tp-link](https://www.tp-link.com/us/support/faq/170/)
  - Si no teniu cap d'aquests fabricants, proveu accedint des d'un navegador com ara el Firefox a l'adreça del vostre dispositiu (URL: [192.168.1.1](http://192.168.1.1) o similars) i cerqueu dins la secció *DHCP* quelcom semblant a «IP estàtica», «exclusió DHCP», etc. O bé contacteu amb el fabricant de l'aparell o el proveïdor de la vostra connexió a Internet.

  **`system-config-printer` package:**
  - if you don't want to set the IP address manually from the router interface, and if you have a printer and have installed `system-config-printer` package, check if you ticked the option "Shared" by clicking the Printer tab on the header bar. If not, please tick it and reboot the system. [Here](https://github-production-user-asset-6210df.s3.amazonaws.com/83600218/272054218-ff17c19b-98f5-41fe-8f34-40de275f0da4.png) is a screenshot, what it's supposed to look like.
- if you want to select a synchronization file from another folder than your home folder, you need to allow access to the file in the Flatseal app for proper functionality (related to the Flatpak (Sandbox) version)
- check if the folder for periodic saving is the same as the folder for the synchronization file

**On computer 2:**
- Check if you are connected to the same network as computer 1.

### Set synchronization in the SaveDesktop app
On computer 1 and 2, open the SaveDesktop application and switch to the Sync page. On computer 1, click on the button "Set up the sync file", select the synchronization file, and select a periodic synchronization interval. Then copy the URL for synchronization, and on computer 2, click on the button "Connect with other computer" and enter the copied URL for synchronization from computer 1.

If you want to sync the DE configuration from computer 2 to computer 1, follow the same procedure.

**For the changes to take effect, it is necessary to logout from system**

## Periodic synchronization
You can choose between the following items:
- Daily
- Weekly (synchronization takes place every Tuesday)
- Monthly (synchronization takes place every second day in the month)
- Manually (it is possible to sync configuration from the menu in the header bar by clicking on the three dots)
- Never (nothing's happening)

_If you have any questions, you can use GitHub issues._
