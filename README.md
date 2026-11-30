# Iotics Controller Add-on  
![Iotics Dashboard](https://github.com/iotics-live/iotics-Controller/blob/master/iotics/Images/screenshot-003.png?raw=true)  

## About  
The **Iotics Controller Add-on** simplifies sharing and managing your Home Assistant OS with an intuitive user interface. Designed to make Home Assistant accessible to all household members, Iotics emphasizes user control and privacy to deliver a seamless, secure smart home experience.  

---

## Features  
- **Multiple Instance Support** – Manage multiple Home Assistant instances from a single platform.  
- **User Permissions** – Assign and customize access levels to ensure privacy and security for all users.  
- **Personalized Dashboards** – Build tailored dashboards for individual users' needs.  
- **Customizable Interface** – Fine-tune the UI to match your preferences and style.  
- **History & Statistics** – Monitor device usage and analyze historical trends for better insights.  
- **Event Notifications** – Stay up-to-date with real-time alerts and updates on key events.  
- **Local and Private** – Operates entirely locally, keeping your data secure and private.  
- **Secure Remote Access** – Access your smart home remotely with confidence and peace of mind.  

---

## Installation *(Iotics requires both the add-on and the companion app to function)*  
- **Method 1: Installation via Companion App *(Recommended)***  
When you download and install the companion app, it automatically scans for existing Home Assistant servers upon its initial launch. If a server is detected, the app provides an option to install the Home Assistant add-on directly, automating the setup process. Download the Iotics Companion App:  

   - **[Download on the App Store](https://apps.apple.com/us/app/iotics-for-home-assistant/id1534768325)**  
   - **[Get it on Google Play](https://play.google.com/store/apps/details?id=live.iotics.iotics&pli=1)**  
   - **[Explore it on AppGallery](https://appgallery.huawei.com/app/C106708521)**  

- **Method 2: Installation via Home Assistant Add-ons**  
1. **Add the Iotics Repository**  
   - Open **Settings > Add-ons > Add-on Store**, click the menu (three dots), and select **Add repository**.  
   - Enter the repository URL:  
     ```text
     https://github.com/iotics-live/iotics-Controller
     ```  

2. **Install the Iotics Controller**  
   - Locate the Iotics Controller in the list of available add-ons and click on it.  
   - Click **Install** to start the installation process. (Installation time may vary based on network speed.)  

3. **Start the Iotics Controller Add-on**  
   - Once installation is complete, start the add-on from the Home Assistant interface.  

4. **Download the Iotics Companion App**  

     - **[Download on the App Store](https://apps.apple.com/us/app/iotics-for-home-assistant/id1534768325)**  
     - **[Get it on Google Play](https://play.google.com/store/apps/details?id=live.iotics.iotics&pli=1)**  
     - **[Explore it on AppGallery](https://appgallery.huawei.com/app/C106708521)**  

---

## Beta Notice  
The Iotics Controller Add-on is currently in **open beta** and supports the Home Assistant Operating System (HAOS) exclusively. It serves as the backend for the Iotics mobile and tablet applications.  

---

## Requirements

**Iotics only works on Home Assistant Operating System (HAOS).** It is an add-on, and add-ons exist only on HAOS. It does not work with Home Assistant installed on its own without HAOS (Home Assistant Container / Docker, or Home Assistant Core).

## Supported devices

From version 0.13.3 the Iotics Controller needs a 64-bit Home Assistant OS system:

- 64-bit ARM (aarch64): Home Assistant Green and Yellow, Raspberry Pi 3 / 4 / 5 with the 64-bit Home Assistant OS, ODROID-N2 / C4 / M1 and similar
- 64-bit Intel / AMD (amd64): mini PCs, NUCs and virtual machines

**32-bit devices are not supported.** This means 32-bit ARM systems (armhf / armv7), for example Raspberry Pi 1, Zero and 2, a Raspberry Pi 3 or 4 running the 32-bit Home Assistant OS, ODROID-XU4 and ASUS Tinker Board. These installations stay on version 0.12.122 and are not offered newer versions. Home Assistant itself no longer supports 32-bit systems.

---

## Support  
We’re here to help! If you have any feedback, ideas, or issues, please reach out:  

- **Feature Suggestions** – Got an idea to improve Iotics? [Submit your suggestions here](https://github.com/iotics-live/iotics-Controller/issues/new?assignees=&labels=enhancement&template=feature_request.md&title=).  
- **Bug Reports** – Encountered a problem? [Report bugs here](https://github.com/iotics-live/iotics-Controller/issues/new?assignees=&labels=bug&template=bug_report.md&title=).  
- **Docker Image** – Prefer Docker? [Download the Iotics Controller image from Docker Hub](https://hub.docker.com/r/iotics/iotics-controller).  

Stay connected and help us improve **Iotics**!  

