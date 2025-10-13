# OpenCore EFI for X99E (v1.4)

![Hackintosh Preview Screenshot](https://gitlab.com/cuynu/opencore-efi-x99e/-/wikis/uploads/299527289964d94f0361ab66ce156aae/Screenshot_2025-10-13_at_22.07.48.png)

> [!WARNING]
> You are NOT recommended to use SMBIOS from this repository, it MUST be unique for every machine !!!

# Download EFI : [GitLab](https://gitlab.com/cuynu/opencore-efi-x99e/-/archive/main/opencore-efi-x99e-main.zip) | [Selfhost](http://cuynutt.ddns.net/cuynu/opencore-efi-x99e/archive/main.zip) | [Disroot](https://git.disroot.org/cuynu/opencore-efi-x99e/archive/main.zip)

# Specifications

| Components | Info |
|:--:|:--|
| CPU | Intel Xeon E5-2673v3 (12c/24t) (2.4 GHz)
| Motherboard | X99E3 (X99E) (v1.4) [Preview Picture](https://gitlab.com/-/project/56341767/uploads/fd26ad97c34c805429c1467924fee325/2025-04-20-11-48-47-030.jpg)
| Ram | 32GB (2 * 16) DDR3 ECC 1600 Samsung   
| Audio Chipset | ALC897     
| Chipset | Intel HM57
| LAN | Realtek RTL8111
| WiFI & Bluetooth | -
| BIOS | X99E Ver:1.0 02/22/2024 17:32:57 |                          
| GPU | PowerColor RX570 8GB Hynix   
| OpenCore version | [1.0.4](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.4)      
| macOS version | 15.7.1 (24G231) x86_64
| SMBIOS | iMac15,1                                       

# What works
- [x] Boot (ofc)
- [x] Audio (ALC897) with AppleALC
- [x] Ethernet RTL8111
- [x] USB Ports (*6) 
- [x] Sleep mode / Wake
- [x] Coding stuff :>
- So far everything....

# Known issues
- Installation might fail with some SSDs, such as eekoo 120gb SSD.

# Tested macOS versions
- [x] Sequoia 15.7.1
- [x] Sequoia 15.6
- [x] Sequoia 15.5
- [x] Ventura 13.7.8

# Installation
- Made the USB installer with the instruction from Dortania : [Creating the USB](https://dortania.github.io/OpenCore-Install-Guide/installer-guide/)
- Copy the pre-bulit "EFI" folder from this repository to the USB that is containing installer you just created.
- Restart machine, enter the boot menu with F11
- Select Recovery boot entry (settings icon that is yellow colored)
- When booted to macOS installer, go to Disk Utility -> Format the disk you wanted to install then quit Disk Utility
- Use the reinstall macOS option and select the disk you just formatted and wait for it to install
- Copy the pre-bulit "EFI" folder from this repository to the EFI partition of your disk, so it's can boot without USB
- Enjoy !

# Credits
- [OpenCore](https://github.com/acidanthera/OpenCorePkg)
- [OpenRuntime](https://github.com/acidanthera/OpenCorePkg)
- [HFSPlus](https://github.com/acidanthera/OcBinaryData/blob/master/Drivers/HfsPlus.efi)
- [Lilu](https://github.com/acidanthera/Lilu)
- [VirtualSMC](https://github.com/acidanthera/VirtualSMC)
- [WhateverGreen](https://github.com/acidanthera/WhateverGreen)
- [AppleALC](https://github.com/acidanthera/AppleALC)
- [NVMeFix](https://github.com/acidanthera/NVMeFix)
- [Realtek RTL8111](https://github.com/Mieze/RTL8111_driver_for_OS_X)
- [USBInjectAll](https://github.com/RehabMan/OS-X-USB-Inject-All)
- [VoodooPS2Controller](https://github.com/acidanthera/VoodooPS2/releases)
- [XHCI-unsupported](https://github.com/RehabMan/OS-X-USB-Inject-All)


