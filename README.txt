# Yocto 
## Development environment
Open the folder in VS Code, then run "Dev Containers: Reopen in Container" (see .devcontainer/).
The `make` commands are then run inside the devcontainer.

Then move to the yocto directory (binaire/yocto) to run the various commands.

## Info

poky :
`git clone git://git.yoctoproject.org/poky --branch scarthgap-5.0.13 --single-branch`

meta-raspberrypi :
`git clone git://git.yoctoproject.org/meta-raspberrypi --branch scarthgap --single-branch`

meta-openembedded-core : 
`git clone git://git.openembedded.org/meta-openembedded --branch scarthgap --single-branch`

meta-mender :
`git clone git://git.openembedded.org/meta-mender --branch scarthgap --single-branch`

meta-mender-community :
`git clone https://github.com/mendersoftware/meta-mender-community.git --branch scarthgap --single-branch`

meta-lts-mixins :
`git clone https://git.yoctoproject.org/meta-lts-mixins --branch scarthgap/u-boot --single-branch`

Source the yocto environment (poky).
Two build folders are possible (builds/build-rpi or builds/build-qemu)
```
source layers/poky/oe-init-build-env builds/build-rpi/
```

Add a new layer
```
# be in the build folder
bitbake add-layer ../../layers/<layer-name>
```


Compile the image in the devcontainer
```
bitbake robot-image
```

Generate the SDK in the devcontainer
```
bitbake -c populate_sdk robot-image
```

Launch qemu in the devcontainer
```
  cd ${build_folder}
  runqemu slirp no graphic
```

Quit a qemu application
Ctrl + A then X

Flash an image
Location: build-rpi/tmp/deploy/images/raspberrypi3-64-robot/core-image-minimal-raspberrypi3-64.wic.bz2
Flash command:
```
sudo -s
lsblk => find out where the device is
umount "device location" => example: sudo umount /dev/sda?
bzcat "image name" > "device location"
sudo dd if="builds/build-rpi/tmp/deploy/images/raspberrypi3-64-robot/robot-image-raspberrypi3-64.rootfs.wic" of="/dev/sdc" status=progress
```

## Mender configuration (OTA updates)

### What is Mender?
Mender is an open-source Over-The-Air (OTA) update system for embedded Linux. It allows you to:
- Securely deploy updates remotely
- Automatically roll back on failure
- Manage fleets of devices
- Track the status of deployments

### Mender architecture
Mender uses a dual-partition (A/B) system:
- Partition A: active system
- Partition B: backup partition used for updates
- On failure, the system can reboot on the previous partition

### Integration steps done

1. **Add the Mender layers in bblayers.conf**
   - `meta-mender-core`: core Mender features
   - `meta-mender-raspberrypi`: Raspberry Pi specific support

2. **Configuration in local.conf**
   The following variables were added:
   - `INHERIT += "mender-full"`: enables all Mender features
   - `MENDER_ARTIFACT_NAME`: artifact version (to increment for each new release)
   - `MENDER_DEVICE_TYPE`: device type (raspberrypi3-64)
   - `MENDER_STORAGE_TOTAL_SIZE_MB`: total size of the SD card (128GB)
   - `MENDER_BOOT_PART_SIZE_MB`: size of the boot partition (256MB)
   - `MENDER_DATA_PART_SIZE_MB`: size of the data partition (20GB)
   - `RPI_USE_U_BOOT = "1"`: enables U-Boot (bootloader required by Mender)
   - `IMAGE_FSTYPES`: generates a mender-sdimg image instead of rpi-sdimg

### Build with Mender

Build the image with Mender:
```bash
source layers/poky/oe-init-build-env builds/build-rpi/
bitbake robot-image
```

The generated images are located in:
- `builds/build-rpi/tmp/deploy/images/raspberrypi3-64/robot-image-raspberrypi3-64.mender-sdimg` (SD image with Mender)
- `builds/build-rpi/tmp/deploy/images/raspberrypi3-64/robot-image-raspberrypi3-64.mender` (artifact for OTA)

### Flash the Mender image on the SD card

```bash
sudo -s
lsblk  # identify the device (e.g. /dev/sdc)
umount /dev/sdc*  # unmount all partitions
sudo dd if=builds/build-rpi/tmp/deploy/images/raspberrypi3-64-robot/robot-image-raspberrypi3-64.sdimg of=/dev/sda bs=1G status=progress && sync
```

### OTA deployment with Mender

#### Option 1: hosted Mender Server (hosted.mender.io)

1. Create an account on https://hosted.mender.io
2. Get the Tenant Token from the Mender console
3. Edit `layers/robot/config/local.conf`:
```
MENDER_SERVER_URL = "https://hosted.mender.io"
MENDER_TENANT_TOKEN = "your-token-here"
```
4. Rebuild the image
5. Deploy the `.mender` artifact through the Mender web interface

#### Option 2: local Mender server

1. Install Mender Server locally (Docker):
```bash
git clone https://github.com/mendersoftware/mender-server.git
cd mender-server
./run up -d
```
2. Configure in local.conf:
```
MENDER_SERVER_URL = "https://your-server-ip"
```

#### Option 3: standalone mode (no server)

To test locally without a Mender server:
1. Copy the `.mender` artifact to the device
2. Run on the Raspberry Pi:
```bash
mender-update install robot-image-raspberrypi3-64-1.0.0.mender
reboot
```

### Increment the version for an update

Before each new OTA build, edit `local.conf`:
```
MENDER_ARTIFACT_NAME = "robot-image-1.0.1"  # Increment the version
```

### Check on the device

Once booted, check the Mender status:
```bash
mender show-artifact  # Shows the installed version
mender -version       # Mender client version
```

### Partition layout with Mender

With Mender, the SD card has the following layout:
- `/dev/mmcblk0p1`: boot partition (256MB)
- `/dev/mmcblk0p2`: rootfs A partition (active system)
- `/dev/mmcblk0p3`: rootfs B partition (update)
- `/dev/mmcblk0p4`: data partition (persistent data)


bitbake robot-image -cdo_populate_sdk -Snone
bitbake robot-image -cdo_populate_sdk -Sprintdiff

bitbake-layers  add-layer  ../../layers/meta-openembedded/meta-oe/
