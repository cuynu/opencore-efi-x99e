# OpenCore EFI for X99E (v1.4)

![Hackintosh Preview Screenshot](https://gitlab.com/cuynu/opencore-efi-x99e/-/wikis/uploads/19dd8eb211d7542f61cad3e0f89eaa62/image.png)

> [!IMPORTANT]
> You are NOT recommended to use SMBIOS from this repository, it MUST be unique for every macOS installation !!!

# Download EFI : [GitLab](https://gitlab.com/cuynu/opencore-efi-x99e/-/archive/main/opencore-efi-x99e-main.zip) | [Selfhost](http://cuynutt.ddns.net/cuynu/opencore-efi-x99e/archive/main.zip) | [Disroot](https://git.disroot.org/cuynu/opencore-efi-x99e/archive/main.zip)

# :desktop_computer: Specification

| Component | Model |
|:--:|:--|
| CPU | Intel Xeon E5-2673v3 (12c/24t) (2.4 GHz)
| Motherboard | X99E3 (X99E) (v1.4) [Preview Picture](https://gitlab.com/-/project/56341767/uploads/fd26ad97c34c805429c1467924fee325/2025-04-20-11-48-47-030.jpg)
| Ram | 32GB (2 * 16) DDR3 ECC 1600 Samsung   
| Audio Chipset | ALC897     
| Chipset | Intel HM57
| WiFI & Bluetooth | -
| BIOS | X99E Ver:1.0 02/22/2024 17:32:57 |                          
| GPU | PowerColor RX570 8GB Hynix   
| OpenCore version | [1.0.4](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.4)      
| macOS version | 15.5 (24F74) x86_64
| SMBIOS | iMac15,1                                       

# What works
- [x] Audio (ALC897) with AppleALC
- [x] Ethernet RTL8111
- [x] USB Ports  
- [x] Sleep mode 
- Everything else... 

# Known issues
- Installation might fail with some SSDs, such as eekoo 120gb SSD.

# :apple: Tested macOS Versions
- [x] Sequoia 15.7.1
- [x] Sequoia 15.6
- [x] Sequoia 15.5
- [x] Ventura 13.7.8

# :gear: Usage (Credit : [Gabriel Maia](https://github.com/gabrielmaialva33))
1. Make your USB installer with [**this guide**](https://dortania.github.io/OpenCore-Install-Guide/installer-guide/)
2. Clone the repository and paste "BOOT" and "OC" directories into your's pendrive "EFI" folder
3. Download [**GenSMBIOS**](https://github.com/corpnewt/GenSMBIOS) to generate unique SMBIOS information. Run it and
   select **Generate SMBIOS**, as the model select **MacPro7,1**.
4. Open config.plist with [**ProperTree**](https://github.com/corpnewt/ProperTree) and go to PlatformInfo > Generic. Set
   MLB (Board Serial), SystemSerialNumber (Serial) and SystemUUID (SmUUID) to generated values. Change ROM to your
   network card's MAC address without the `:` character. [**How to get MAC Address?
   **](https://www.wikihow.com/Find-the-MAC-Address-of-Your-Computer)
5. Boot it!


# :star: Credits
- [[Bootloader] OpenCore](https://github.com/acidanthera/OpenCorePkg)
- [[Driver] OpenRuntime](https://github.com/acidanthera/OpenCorePkg)
- [[Driver] HFSPlus](https://github.com/acidanthera/OcBinaryData/blob/master/Drivers/HfsPlus.efi)
- [[Kext] Lilu](https://github.com/acidanthera/Lilu)
- [[Kext] VirtualSMC](https://github.com/acidanthera/VirtualSMC)
- [[Kext] WhateverGreen](https://github.com/acidanthera/WhateverGreen)
- [[Kext] AppleALC](https://github.com/acidanthera/AppleALC)
- [[Kext] NVMeFix](https://github.com/acidanthera/NVMeFix)
- [[Kext] Realtek RTL8111](https://github.com/Mieze/RTL8111_driver_for_OS_X)
- [[Kext] USBInjectAll](https://github.com/RehabMan/OS-X-USB-Inject-All)
- [[Kext] VoodooPS2Controller](https://github.com/acidanthera/VoodooPS2/releases)
- [[Kext] XHCI-unsupported](https://github.com/RehabMan/OS-X-USB-Inject-All)


