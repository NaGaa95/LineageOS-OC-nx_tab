# LineageOS-OC-nx_tab
**DISCLAIMER: USE AT YOUR OWN RISK!**

This kernel is dangerous and can possibly damage your console. 
USE AT YOUR OWN RISK. THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND.

Overclocking in general will shorten the lifespan of some hardware components.<br>
**YOU ARE RESPONSIBLE for any problem or potential damage**<br>
**Unofficial build - issues/bugs expected. Do not report any problems on the Switchroot server if you use this.**

## Features
- Custom CPU SLT Table (2601-2703 MHz)
- Custom GPU SLT/HiOPT Table (1267-1305 MHz)
- 64 CPU LUT Table (Erista & Mariko Supported)
- CPU UV Override 1-6 
- CPU High Freq vMin Override
- Increased SoC / CPU / GPU vMin
- Allow up to 1250 mV VDD2 
- LiHV Battery Upgrade Support 
- Nyxi Joycon Support


## How to use 
1. Download the latest [release](https://github.com/NaGaa95/LineageOS-OC-nx_tab/releases) and place it on your SD Card <br>
1.1 If you use eMMC boot, you need to manually extract `boot.scr` inside the `firmware-update` folder and place it in `Switchroot/android` folder on your SD card
   
2. Boot into recovery by pressing Vol + and flash the `OC.zip`

3. Enable Performance Mode in the Switch Configuration App

### **ANDROID.ini Configuration :**

 - `dvfsb=1`

 - `gpu_dvfsc=1`

 - `cpu_uv=` (1-6 - Recommended 4)

 - `cpu_hmin=` (Desired value in mV - Default 850)
<br><br>

⚠️ **ONLY FOR BATTERY UPGRADE - MAKE SURE YOUR BATTERY IS ABLE TO HANDLE 4.32V** ⚠️ <br>
- `lihv=1` (Set max charging voltage to 4.32v)
<br><br>
### **Optional :** <br>
- For RAM VDD2 Overvolt (+1175 mV) use my hekate fork available [here](https://github.com/NaGaa95/hekate/releases)

## Info

**Do not use this without setting CPU UV in your Android.ini file ⚠️** <br>

Be careful when using a high CPU UV preset with a low **`cpu_hmin`** value, as it can cause instability at **1963-2193 MHz**

On **Switch Lite**, GPU is limited to **1075 MHz**<br>
It may shut down when running on battery if the power draw is too high ⚠️ <br>

### **Commands (NEED ADB WITH ROOT ACCESS):** <br>
CPU Rate :<br>
`cat /sys/kernel/debug/tegra_dfll_fcpu/rate`

CPU Voltage :<br>
`cat /sys/kernel/debug/tegra_dfll_fcpu/output_mv`

GPU Freq :<br>
`cat /sys/devices/gpu.0/devfreq/57000000.gpu/cur_freq`

GPU Voltage :<br>
`cat /sys/kernel/debug/57000000.gpu/voltage`

RAM VDD2 :<br>
`cat /sys/kernel/debug/regulator/vdd-ddr/regulator/microvolts`

RAM VDDQ :<br>
`cat /sys/kernel/debug/regulator/vddio-ddr/regulator/microvolts`

## Sources : 
[android_kernel_nvidia_nvidia-nx](https://github.com/NaGaa95/android_kernel_nvidia_nvidia-nx)<br>
[android_kernel_nvidia_kernel-nx](https://github.com/NaGaa95/android_kernel_nvidia_kernel-nx)<br>
[android_kernel_nvidia_nvgpu](https://github.com/NaGaa95/android_kernel_nvidia_nvgpu)<br>
[android_device_nintendo_nx](https://github.com/NaGaa95/android_device_nintendo_nx)<br>
[android_hardware_nvidia_platform_t210_nx](https://github.com/NaGaa95/android_hardware_nvidia_platform_t210_nx)

## Acknowledgement
[CTCaer](https://github.com/CTCaer/) <br>
[Azkali](https://github.com/Azkali) <br>
[Meha](https://github.com/hanai3Bi) <br>
[b3711](https://github.com/halop/)
