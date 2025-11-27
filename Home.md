# Radar Gesture Recognition – Yocto Integration Guide
Author: [Jim](https://github.com/yunjinli), [Evin](https://github.com/DREADNAUGHT160)
## Introduction
This tutorial quickly goes through how to deploy your trained neural network on Zukimo board by integrating your customized recipes into the base project.

## Prerequisite
It is highly recommended to go through the [official tutorial](https://gitlab.com/dreamchip/zukimo_bsp-zukimo-distro) from Dreamchip to build the base image to make sure you are familiar with the standard yocto workflow.

## Clone Repo

```bash
git clone --recursive https://github.com/BKinf365/ZuSE-KI-mobil.git
```

You can see that under ```applications```.
```
applications/
└── zukimo_base_project/ ## Base Yocto project from Dreamchip, we don't run anything here, just as a reference.
└── arm-core-radar-gesture-detection-demo/ ## Our radar gesture detection demo based on zukimo_base_project.
└── ...
```
You can simply check the diff between the demo and the base project to see what has changed. However, we will now go through some key steps on how to build this demo step-by-step.

---

## Create your own recipes under existing layers

### Create place to put recipes
In our case it is radar-related application, so we create ```recipes-radar```.
```
cd repos/meta-zukimo
mkdir recipes-radar
## Under this folder, we will put all the radar related application
```

### Create your own recipe following the structure. In our case it is ```radar‑gesture‑recognition``` 
```
.../repos
    └── meta-zukimo/
        └── recipes-radar/
            └── radar-gesture-recognition/
                ├── files/              # models, CMakeLists.txt, run script, etc.
                └── radar-gesture-recognition.bb
```

* Keep radar‑related components neat under `recipes-radar/`.
* Point `SRC_URI` in the `.bb` either to the local `files/` directory or to an external git tag.
---

## Configure the build directory

```bash
cd zukimo_bsp
source oe-init-build-env build-zukimo   # creates build dir & drops you inside
```

### a) Ensure the layer is in **`bblayers.conf`**

```diff
BBLAYERS ?= " \
    ${TOPDIR}/../sources/poky/meta \
    ...
+   ${TOPDIR}/../sources/meta-zukimo \
"
```

### b) Modify the zukimo-image-base.bb to include the new recipes

```diff
## ZuSE-KI-mobil/applications/arm-core-radar-gesture-detection-demo/repos/meta-zukimo/recipes-core/images/zukimo-image-base.bb

IMAGE_INSTALL:append = "            \
    gstreamer1.0-plugins-good       \
    packagegroup-core-full-cmdline  \
    packagegroup-zukimo-core        \
    packagegroup-zukimo-dev-base    \
    packagegroup-zukimo-dev-ext     \
    packagegroup-zukimo-system      \
    packagegroup-zukimo-net         \
    gen-revision-file               \
+   receiver                        \
+   python3                         \
+   python3-pickleshare             \
+   python3-numpy                   \
+   radar-gesture-recognition       \
"

```

---

## Build the image

```bash
source setup-env --machine zukimo        # If you haven't done
source setup-env                         # If you haven't done
```

```bash
bitbake zukimo-image-base
`make build images tftp nfs`
```

Yocto will compile the deme, and bake them straight into the image.

---

## 5. Flash & boot

Find the raw results in `build*/tmp/deploy/images/*`:

* U-Boot: `u-boot.bin`
* Kernel: `Image`
* Device-tree: `devicetree/*.dtb`
* Initrd: `*-initramfs-*.cpio.xz.u-boot`
* Rootfs: `*rootfs.tar.gz`

Put everything inside `build*/tmp/deploy/images/*` to the SD-Card and plug in to the zukimo board.

---

## Run the inference demo on‑device
First, connect your host to zukimo's J8.
On your host, connect via UART
```bash
tio /dev/ttyUSB1
```
When you see the shell from ```root@zukimo:~#``` then you are in.

```bash
root@zukimo:~# cd radar_gesture_inference
root@zukimo:~/radar_gesture_inference# ./run_c
```

*(If installed elsewhere, adjust the path or add a wrapper script in `$PATH`.)*

