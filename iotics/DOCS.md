## About

Share & control your Home Assistant OS with iotics' intuitive user interface. iotics aims to introduce Home Assistant to home members while preserving user control and privacy.


![iotics dashboard](https://github.com/iotics-live/iotics-Controller/blob/master/iotics/Images/screenshot-003.png?raw=true)
![iotics user selection](https://github.com/iotics-live/iotics-Controller/blob/master/iotics/Images/screenshot-001.png?raw=true)

## Features

- Multiple instance support
- User share permissions
- Personalized dashboards
- Customizable UI
- History & statistics
- Event notifications
- Local and private
- Secure remote access

## Installation

The installation of this add-on is pretty straightforward and not different in
comparison to installing any other Home Assistant add-on.

1. Click the Home Assistant My button below to add the add-on on your Home
   Assistant instance. [![Open your Home Assistant instance and show the dashboard of a Supervisor add-on.](https://my.home-assistant.io/badges/supervisor_addon.svg)](https://my.home-assistant.io/redirect/supervisor_addon/?repository_url=https%3A%2F%2Fgithub.com%2Fiotics-live%2Fiotics-Controller&addon=iotics+Controller)
2. Click the "Install" button to install the add-on.
3. Start the "iotics Controller" add-on.
4. Login to the iotics admin interface and complete the setup process.

## Default admin interface credentials (beta)
- Username: admin
- Password: password
- Port: 4443

Notice: This add-on currently serves as a backend for the iotics mobile & tablet applications. A webapp version is currently under development.

## Requirements

**Iotics only works on Home Assistant Operating System (HAOS).** It is an add-on, and add-ons exist only on HAOS. It does not work with Home Assistant installed on its own without HAOS (Home Assistant Container / Docker, or Home Assistant Core).

## Supported devices

From version 0.13.3 the Iotics Controller needs a 64-bit Home Assistant OS system:

- 64-bit ARM (aarch64): Home Assistant Green and Yellow, Raspberry Pi 3 / 4 / 5 with the 64-bit Home Assistant OS, ODROID-N2 / C4 / M1 and similar
- 64-bit Intel / AMD (amd64): mini PCs, NUCs and virtual machines

**32-bit devices are not supported.** This means 32-bit ARM systems (armhf / armv7), for example Raspberry Pi 1, Zero and 2, a Raspberry Pi 3 or 4 running the 32-bit Home Assistant OS, ODROID-XU4 and ASUS Tinker Board. These installations stay on version 0.12.122 and are not offered newer versions. Home Assistant itself no longer supports 32-bit systems.

## Support

- if you have a suggestion, why not let us know [here](https://github.com/iotics-live/iotics-Controller/pulls). 
- if you want to help us squash those pesky bugs, feel free to report your findings [here](https://github.com/iotics-live/iotics-Controller/issues). 

## Authors & contributors

The setup of this repository is done by The iotics team

[issue]: https://github.com/hassio-addons/addon-plex/issues
[reddit]: https://reddit.com/r/homeassistant

