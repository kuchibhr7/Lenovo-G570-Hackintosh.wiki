IMAC SMBIOS DOESN'T WORK PROPERLY, DON'T EVER TRY TO GET SUPPORT, IT'S UNUSABLE
# Notes/observations:
- Legacy systems can't boot GPT. But, OpenCore can only boot GPT boot drives and thus, duetpkg will be used automagically by OpenCorePkg.
- Press the power button twice to boot laptop from a shutdown if you have ADV+NWL BIOS
- Post installation, disable SIP and use the BootInstallx64.command found in "Utilities" to patch the boot drive 
    so that the laptop can be booted without the USB drive.
The above step is important as (in my experience) the NVRAM patch works only when the EFI is in the boot drive, but not when booting off of USB.
- To fix sleep, use XOSI SSDT. However, sleep acts weird. When the device is woke up post sleep, it boots back to BIOS and then to OS.
(Maybe it doesn't know the boot drive UUID?) 
I WON'T FIX SLEEP
- All SSDTs are compiled. No prebuilts were used.
Fixed SMBusPCI, NumLockIndicator, ECRW on YogaSMC with battery notifier when Conservative mode is enabled (Thanks to oc-little guide)
- Thanks to 1Revenger1 for ultimate fixes to the Synaptics touchpad. However, Touchpad is wonky for a while after booting. Eventually works good.
- Mapped USB for Catalina, USE USBMAP TO EDIT THE IOCLASS FOR VERSIONS LOWER THAN CATALINA!!
- Too many controls to control brightness. I gave up eliminating the others since I stopped bothering.
- Display artefacts exist, even after patches. Even EDID patching didn't help.
- Occasional freezes when multitasking heavily, so, tread lightly (ig?)
- Tried to fix resolution during picker but gave up.
- Inbuilt Keyboard does not work in OpenCore boot menu. Internal trackpad and external keyboard/mouse work fine. 
- Resolution and inbuilt keyboard works properly if OpenCore is booted from EDK DUET older than 2020. (See cheatsheet below)
# <img src="https://raw.githubusercontent.com/NeoBlizzard-verbose/Lenovo-G570-Hackintosh/main/Quick%20Table-1_EDIT_1.png">
- Boot chime enabled. Using VoodooHDA as it has internal mic working. Mic port is still dead and I don't have any interest to write custom AppleALC codec