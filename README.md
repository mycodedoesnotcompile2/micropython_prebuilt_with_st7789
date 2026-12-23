MicroPython builds with st7789 fast C driver
---------------------------------
MicroPython builds with the [@russhughes "st7789_mpy" fast C library](https://github.com/russhughes/st7789_mpy/) inside :
* For different targets:
  - Almost all [`esp32`](https://micropython.org/download/?port=esp32) targets and variants
  - ...and more targets to come in close future  
* With **different editions** for almost each target:
  - The **standard one without frozen modules** from "st7789_mpy", containing **only the driver**.
  - And the **frozen edition, having `FROZEN` in the release file name**, [incorporating frozen modules](https://github.com/russhughes/st7789_mpy/tree/master#customize-frozen-python-modules). Some targets do not have a frozen edition as the resulting firmware is too large for the flash size.  


[Builds](https://github.com/mycodedoesnotcompile2/micropython_prebuilt_with_st7789/blob/main/.github/workflows/main.yml) are automatically done when there is a new stable MicroPython release <ins>**or**</ins> a new commit for the st7789_mpy (checked daily).   
Releases are [here](https://github.com/mycodedoesnotcompile2/micropython_prebuilt_with_st7789/releases/latest).

Copyright and license
---------------------
- All trademarks, service marks, trade names, and product names referenced or displayed in this repository are the property of their respective owners. No ownership rights or affiliation with any such rights holders are implied.  
- Same licence as all material used for this project
