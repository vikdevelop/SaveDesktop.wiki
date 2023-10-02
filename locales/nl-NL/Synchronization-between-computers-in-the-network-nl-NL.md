## How to set up it?
### What's your needing?
- manually assigned IP addresses of your devices that you want to sync so that the IP address does not change every time the computer is turned on, it is possible to set up in your router settings (or [from terminal](https://www.wikihow.com/Assign-an-IP-Address-on-a-Linux-Computer)):
  - [for Asus routers](https://www.asus.com/support/FAQ/1000906/)
  - [for Tp-link routers](https://www.tp-link.com/us/support/faq/170/)
  - [for Tenda routers](https://www.tendacn.com/faq/3264.html)
  - [for Netgear routers](https://kb.netgear.com/25722/How-do-I-reserve-an-IP-address-on-my-NETGEAR-router)
  - if you don't have the above routers, open your router settings (URL: [192.168.1.1](http://192.168.1.1) or related) and search in the DHCP server section something in the shape of "Manually assign an IP to the DHCP list" or "Static IP", etc.
  - if you don't want to set the IP address manually from the router interface, and if you have a printer and installed `system-config-printer` package, check if you ticked the option "Shared" by clicking Printer tab on the header bar. If not, please tick it and reboot the system. [Here](https://github-production-user-asset-6210df.s3.amazonaws.com/83600218/272054218-ff17c19b-98f5-41fe-8f34-40de275f0da4.png) is a screenshot, what it's supposed to look like.
- if you want to select synchronization file from other than home folder, you need to allow access to file in Flatseal app for proper functionality (related to Flatpak (Sandbox) version)
- check if the folder for periodic saving is same as folder for synchronization file
### Set synchronization in SaveDesktop app
On computer 1 and computer 2, open SaveDesktop application and switch to Sync page. On computer 1 click on button "Set up the sync file", select synchronization file and select periodic synchronization interval. Then copy the URL for synchronization and on computer 2, click on button "Connect with other computer" and enter copied URL for synchronization from computer 1.

If you want to sync DE configuration from computer 2 to computer 1, follow the same procedure.

**For the changes to take effect, it is necessary to logout from system**

## Periodic synchronization
You can choose between the following items:
- Daily
- Weekly (synchronization takes place every Tuesday)
- Monthly (synchronization takes place every second day in the month)
- Manually (it is possible to sync configuration from the menu in the header bar by clicking on the three dots)

_If you have any questions, you can use GitHub issues._
