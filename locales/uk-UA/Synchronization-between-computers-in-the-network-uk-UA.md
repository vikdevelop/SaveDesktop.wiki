# Синхронізація між комп'ютерами в мережі
## Як його налаштувати?
### Що вам потрібно?
**On computer 1:**
- вручну призначені IP-адреси ваших пристроїв, які ви хочете синхронізувати, щоб IP-адреса не змінювалася при кожному включенні комп'ютера. It is possible to set it via:

  **Router settings:**
  - [для роутерів Asus](https://www.asus.com/support/FAQ/1000906/)
  - [для роутерів Tp-link](https://www.tp-link.com/us/support/faq/170/)
  - [для роутерів Tenda](https://www.tendacn.com/faq/3264.html)
  - [для роутерів Netgear](https://kb.netgear.com/25722/How-do-I-reserve-an-IP-address-on-my-NETGEAR-router)
  - якщо у вас немає перерахованих вище роутерів, відкрийте налаштування роутера (URL: [192.168.1.1](http://192.168.1.1) або пов'язані з ними) і шукайте в розділі DHCP сервера щось у формі «Вручну призначити IP списку DHCP» або «Статичний IP» і т.д.
  
  **`system-config-printer` package:**
  - if you don't want to set the IP address manually from the router interface, and if you have a printer and installed `system-config-printer` package, check if you ticked the option "Shared" by clicking Printer tab on the header bar. If not, please tick it and reboot the system. [Here](https://github-production-user-asset-6210df.s3.amazonaws.com/83600218/272054218-ff17c19b-98f5-41fe-8f34-40de275f0da4.png) is a screenshot, what it's supposed to look like.
  
- якщо ви хочете вибрати файл синхронізації з іншої, крім домашньої тек , вам потрібно дозволити доступ до файлу в застосунку Flatseal для належної функціональності (пов'язаної з версією Flatpak (Sandbox))
- перевірте, чи тека для періодичного збереження збігається з текою для файлу синхронізації

**On computer 2:**
- Check if you are connected to the same network as computer 1.

### Встановити синхронізацію в застосунку SaveDesktop
<a href="https://www.youtube.com/watch?v=QccFR06oyXk"><img src="https://github.com/vikdevelop/SaveDesktop/assets/83600218/a4f8da24-7183-49e1-9a58-82092a42f124" height="32"></a>

On computer 1 and 2, open the SaveDesktop application and switch to the Sync page. On computer 1, click on the button "Set up the sync file", select the synchronization file (your periodic saving file), and select a periodic synchronization interval. Then copy the URL for synchronization, and on computer 2, click on the button "Connect with other computer" and enter the copied URL for synchronization from computer 1.

Якщо ви хочете синхронізувати конфігурацію DE з 2 комп'ютера на 1 комп'ютер, виконайте ту ж процедуру.

**Щоб зміни набули чинності, необхідно вийти з системи**

## Періодична синхронізація
Ви можете вибрати один з наступних пунктів:
- Щодня
- Щотижня (синхронізація відбувається щовівторка)
- Щомісяця (синхронізація відбувається кожен другий день місяця)
- Вручну (можна синхронізувати конфігурацію з меню в рядку заголовка, натиснувши на три точки)
- Never (nothing's happening)

_Якщо у вас виникли запитання, ви можете скористатися проблемами GitHub._
