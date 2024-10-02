## Getting all firmwares
[`wget2`](https://github.com/rockdaboot/wget2) can pull down all the firmwares and such in a threaded way: `wget2 --report-speed bytes --progress bar -m -D enginedj.com,enginedj.inmusiccdn.com,cdn.inmusicbrands.com https://enginedj.com/`

## Modifying firmware
Ref: [`mpcimg`](https://github.com/TheKikGen/MPC-LiveXplore/blob/master/imgmaker/mpcimg) - Can extract the firmware and recompress it

### Updating firmware
#### PC Application
1. Download a updater application from [Engine DJ](https://enginedj.com/downloads)
2. Use [`7zip`](https://www.7-zip.org/) to extract the `exe`
3. Replace `update.img` in the extracted files with your firmware to flash
4. Run application while the device is in [Firmware Update Mode](#accessing-firmware-update-mode)

#### With a USB
NOTE: Only tested on the Prime Go (likely the same for all Engine OS)
1. Boot the device
2. TODO: Document

Currently working on my own firmware modification utility that will allow easy plugin support for automated modifications.

## Accessing firmware update mode
### Prime Go
1. Have device off
2. Hold `< Load` and `Load >`, then press power button. Continue holding until firmware upload image appears.
3. Use the desktop updater to flash the device.