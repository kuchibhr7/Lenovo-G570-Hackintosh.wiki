## Desktop and General
### OpenCore Booting
- [✔️] Correct OS choices shown in OpenCore Menu/GUI
- [✔️] Keyboard shortcuts working (only USB external keyboard, not native PS/2)
- [✔️] NVRAM working (No log during boot saying NVRAM not found)
- [✔️] Security (especially SIP) use Menu Bar SIP Detector
- [✔️] FileVault (Not recommended) (Use USB keyboard to enter passcode ASAP)
- [✔️] Multibooting

### Display
- [✔️] Display via HDMI
- (window borders may be shown incorrectly on a monitor)
- [❌] Display via VGA
- [✔️] Resolution
- [✔️] Refresh rates
- [✔️] Multimonitor displays
- [✔️] Backlight setting

### Graphics Acceleration
#### Dedicated GPU:
- [❌] Radeon HD 6370M [Tested by incycledream]
- [?] NVIDIA GeForce GT 410M [not tested]
#### iGPU
- [✔️] Intel HD3000
- [✔️] QE/CI (full acceleration requires both Quartz Extreme and Core Image)
- [✔️] VDA (Video Decode Acceleration framework)
- [❌] Metal (Not supported on the Intel HD 3000)


### Audio
- [✔️] Audio out (Audio MIDI Setup)
- [-] Audio in
- [-] Sidepanel audio connectors (audio out ok, audio in dead)
- [?] Audio over HDMI
- [✔️] Audio quality (on par with Linux)
- [✔️] Speaker (built-in)
- [✔️] Microphone (built-in) (Works with VoodooHDA)

### Sleep & Power
- [✔️] Manual Sleep (Apple menu -> Sleep)
- [?] Auto Sleep (System preferences -> Energy Saver) (I remember my Hackintosh random rebooting after this, so, unsure...)
- [✔️] Wake by keyboard
- [❌] Wake by mouse/trackpad
- [✔️] Sleep by Press and hold power button for 1.5 seconds
- [✔️] Shutdown (from Apple menu)
- [✔️] Restart (from Apple menu)
- [❌] Sleep by close lid
- [?] Sleep by close lid with external display
- [?] Wake by open lid
- [✔️] Battery Conservation mode (Using YogaSMC)

### Battery
- [✔️] Showing percentage
- [✔️] Showing capacity/health
- [✔️] Charge plug/unplug detected

### CPU
- [-] CPU Power Management Optimizing Power Management
To check with IORegistryExplorer
- [✔️] Temperatures and stability with 100% CPU
Using CPUX (dot) net

### Drive
- [✔️] SATA SSD
- [✔️] TRIM support (System Information -> SATA -> SSD drive)

### Keyboard
- [✔️] Option/Command correctly mapped in macOS
For PC Keyboards swap in: System preferences -> Keyboard -> Modifier Keys
- [✔️] Fn keys working (YogaSMC)

### USB
- [✔️] Use USBMap

### External devices
- [✔️] USB 2 ports
- [✔️] SD Card Reader (Works and detected as native on Catalina)
- [✔️] Camera (Photo Booth, Facetime, Zoom)

### Trackpad
- [✔️] Basic functions
- [✔️] Gestures
  Wonky for a while post-boot.

### Ethernet
- [✔️] Gigabit LAN (System preferences -> Network -> Ethernet -> Advanced -> Hardware -> Speed should be 1000baseT)

### Wifi & Bluetooth
- [✔️] Wifi transmission speed (Option Click -> Wifi menu bar icon -> check Tx Rate)
- [✔️] Bluetooth devices (trackpad, mouse, keyboard, headset)
- [  ] AirDrop (test with iDevices)

### OS Features
- [✔️] iMessage, FaceTime, App Store, iTunes Store
- [?] DRM support (iTunes Movies, Apple TV+, Amazon Prime and Netflix, and others)