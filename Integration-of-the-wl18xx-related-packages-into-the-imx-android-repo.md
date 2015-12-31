default aosp integration path mydroid/device/ti/
- default aosp:
  cd mydroid/device/ti
  - git clone git://git.omapzoom.org/platform/hardware/ti/wpan.git 
  - git checkout 34aa262bef0ee3b02ae7c8d030557a1a6472c3be

imx6 integration path mydroid/hardware/ti/
- imx6 aosp:
  cd mydroid/hardware/ti
  - git clone https://github.com/FIC-Release/wlan.git
  - git checkout -b wl1811 fic/wl1811
