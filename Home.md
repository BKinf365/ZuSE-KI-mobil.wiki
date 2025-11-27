# Radar Gesture Recognition – Yocto Integration Guide
Author: [Evin Biju Thaikkattil](https://github.com/DREADNAUGHT160)

## 1. Clone the DreamChip BSP _(includes Poky + layers)_

```bash
mkdir ~/yocto
cd ~/yocto
git clone https://gitlab.com/dreamchip/zukimo_bsp-meta-zukimo.git zukimo_bsp
```

The clone already bundles **Poky**, **meta‑openembedded**, and **meta‑zukimo** inside `sources/`, so no extra layer fetches are required.

---

## 2. Add the *radar‑gesture‑recognition* recipe inside **meta‑zukimo**

```
zukimo_bsp/
└── sources/
    └── meta-zukimo/
        └── recipes-radar/
            └── radar-gesture-recognition/
                ├── files/              # models, CMakeLists.txt, run script, etc.
                └── radar-gesture-recognition.bb
```

* Keep radar‑related components neat under `recipes-radar/`.
* Point `SRC_URI` in the `.bb` either to the local `files/` directory or to an external git tag.

---

## 3. Configure the build directory

```bash
cd zukimo_bsp
source oe-init-build-env build-zukimo   # creates build dir & drops you inside
```

### 3 a) Ensure the layer is in **`bblayers.conf`**

```diff
BBLAYERS ?= " \
    ${TOPDIR}/../sources/poky/meta \
    ...
+   ${TOPDIR}/../sources/meta-zukimo \
"
```

### 3 b) Pull the application into the rootfs

Append the package to your image in `conf/local.conf` **or** in your custom image recipe:

```conf
IMAGE_INSTALL:append = " radar-gesture-recognition "
```

---

## 4. Build the image

```bash
bitbake core-image-minimal        # or your custom image recipe
```

Yocto will compile the demo, package the model/binaries, and bake them straight into the image.

---

## 5. Flash & boot

Write the generated `.wic` / `.sdimg` / `.bin` to your SD‑card or onboard flash and boot the target hardware with the Infineon radar board attached (USB CDC‑ACM typically enumerates as `/dev/ttyACM0`).

---

## 6. Run the inference demo on‑device

```bash
root@target:~# cd radar_gesture_inference
root@target:~/radar_gesture_inference# ./run_c
```

*(If installed elsewhere, adjust the path or add a wrapper script in `$PATH`.)*

---

## 7. Quick sanity‑check list

| Checkpoint             | What to verify                              |
|------------------------|---------------------------------------------|
| **Layer path**         | `meta-zukimo` listed once in `bblayers.conf` |
| **Recipe name**        | Consistently `radar-gesture-recognition`    |
| **File installs**      | `do_install()` drops model + **run_c** into one dir |
| **Permissions**        | `run_c` marked executable in `do_install()` |
| **Device node**        | Radar kit shows via `ls /dev/ttyACM*`       |

---

Happy baking & gesturing!  
