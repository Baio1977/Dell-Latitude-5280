[![Build OpenCore EFI & Release](https://github.com/Baio1977/Dell-Latitude-5280/actions/workflows/main.yml/badge.svg)](https://github.com/Baio1977/Dell-Latitude-5280/actions/workflows/main.yml)
[![](https://img.shields.io/badge/EFI-Release-informational?style=flat&logo=apple&logoColor=white&color=9debeb)](https://github.com/Baio1977/EFI-Varie-Hackintosh)
[![](https://img.shields.io/badge/Telegram-HackintoshLifeIT-informational?style=flat&logo=telegram&logoColor=white&color=5fb659)](https://t.me/HackintoshLife_it)

# Latitude-5280-Hackintosh

![Dell](./Screenshot/1.jpg)

## Specification:

- CPU: Intel® Core™ i5-7300U (Kaby Lake-r)
- Memory: 16GB DDR4-2600
- Harddrive: 500GB PCIe-NVMe M.2 SSD
- GPU: Intel HD 630
- WLAN: Intel dual-band 7265 Wireless 802.11ac (2 x 2) & Bluetooth 4.1
- Audio: Realtek HDA ALC225
- SD Card Reader
- Headphone / mic combo 

## BIOS 1.39.0 Settings:

The bios must be properly configured prior to installing macOS.
In Security menu, set the following settings:

-  `Virtualization > Intel Virtualization Technology`: must be **Enabled**
-  `Virtualization > Intel VT-d Feature`: must be **Enabled**
-  `Secure Boot > Secure Boot`: must be **Disabled**
-  `Intel SGX -> Intel SGX Control`: must be **Disabled**
    
## Working:

- Audio
- GPU acceleration
- Intel Wireless / Bluetooth
- Native CPU power management
- SD card reader
- HDMI video and sound 
   
## Not Work:

## SSDT Full Hack

![Dell](./Screenshot/2.png)
![Dell](./Screenshot/3.png)

## Credits

- [GenI2C](https://github.com/Baio1977/GenI2C) using the app was crucial for enabling the trackpad and touchpad.
- [AlpsHID](https://github.com/Baio1977/AlpsHID) for enabling the trackpad and touchpad(gesture)
- [Apple](https://apple.com) for macOS.
- [Acidanthera](https://github.com/acidanthera) for OpenCore and all the lovely hackintosh work.
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/config-laptop.plist/icelake.html) For great and detailed guides.
- [Hackintoshlifeit](https://github.com/Hackintoshlifeit) Support group for installation and post installation.
