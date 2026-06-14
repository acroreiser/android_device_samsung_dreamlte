# TWRP device tree for Samsung S8 aka dreamlte

## Kernel source 
Available at https://github.com/acroreiser/android_kernel_samsung_universal8895

## How to build
This was tested and it's fully compatible with [minimal manifest twrp](https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp).
1. Set up the build environment following instructions from [here](https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp/tree/twrp-12.1#getting-started)
2. In the root folder of cloned repo you need to clone the device tree:
```bash
git clone -b twrp-12.1 git@github.com:acroreiser/android_device_samsung_dreamlte.git device/samsung/dreamlte
```
3. To build:
```bash
export ALLOW_MISSING_DEPENDENCIES=true && . build/envsetup.sh && lunch omni_dreamlte-eng && mka recoveryimage -j8
```

