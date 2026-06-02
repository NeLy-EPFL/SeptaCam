# SeptaCam Installation Notes — Ubuntu 24.04 / Pylon 26

This file documents every deviation from the original README required to build and run
SeptaCam on Ubuntu 24.04 with Pylon 26. Follow these notes instead of the README for any
fresh install on a similar or newer environment.

## Environment
- **OS:** Ubuntu 24.04
- **Pylon:** 26.05.0 (installed via `.deb`)
- **OpenCV:** 4.9.0 (built from source)
- **GCC:** system default (≥ 11)
- **Machine / user context:** machine `dalco`, user `nely`

---

## 1. Pylon Installation

The README describes a `.tar.gz` extraction. Use the `.deb` package instead — it places
everything in `/opt/pylon` the same way, but handles shared-library registration automatically.

```bash
sudo dpkg -i pylon_*.deb
sudo apt-get install -f   # resolve any dependency issues
```

### 1a. USB kernel memory and udev rules

Run once after install to configure udev rules and raise the USB transfer buffer:

```bash
sudo /opt/pylon/share/pylon/setup-usb.sh
```

This creates `/etc/udev/rules.d/69-basler-cameras.rules` (gives non-root USB access) and
sets a per-device memory limit of 1000 MB via a kernel parameter.

To make the 1000 MB buffer **persistent across reboots without editing GRUB**, create a
systemd one-shot service:

```bash
sudo nano /etc/systemd/system/usb-memory.service
```

Contents:

```ini
[Unit]
Description=Set USB memory buffer for Basler cameras
After=network.target

[Service]
Type=oneshot
ExecStart=/bin/sh -c 'echo 1000 > /sys/module/usbcore/parameters/usbfs_memory_mb'
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable usb-memory.service
sudo systemctl start usb-memory.service
```

### 1b. Real-time thread priority (`/etc/security/limits.conf`)

Add **only** the `rtprio` line:

```
*    -    rtprio    99
```

> **WARNING — do NOT add `* hard nofile 4096`.**
> The pylon README recommends it, but that advice was written when the Linux default was 1024.
> Ubuntu 24.04 with systemd already defaults to **1,048,576** open files. Adding
> `hard nofile 4096` actively *reduces* the limit to 4096 and causes
> `WaitObject duplicate failed: Too many open files` when connecting 7 cameras.

Log out and back in for the `rtprio` change to take effect. To apply it in the current
terminal without re-logging in:

```bash
ulimit -r 99
```

Additionally, `run.sh` explicitly runs `ulimit -Sn unlimited` before starting the GUI.
This is necessary because fresh SSH sessions (and some desktop sessions) start with a
low soft file-descriptor limit even when the hard limit is 1,048,576. Pylon opens many
handles per camera and silently maps the resulting OS error to a USB connection failure.
Always launch the system via `run.sh` rather than calling `./GUI_BASLER_m` directly.

---

## 2. OpenCV

The README specifies OpenCV **4.0.0**, which fails to compile on GCC 11+ with an error in
the bundled ADE library (`ade/typed_value.h`).

**Fix:** Use OpenCV **4.9.0** — same build procedure, just check out the correct tag:

```bash
cd ~/opencv
git checkout 4.9.0
cd ~/opencv_contrib
git checkout 4.9.0
```

### Renamed / missing apt packages

The following packages from the README have new names on Ubuntu 22+:

| README name (old) | Correct name |
|---|---|
| `libtbb2` | `libtbb-dev` |
| `libdc1394-22-dev` | `libdc1394-dev` |

An extra dependency not mentioned in the README is required for the GUI:

```bash
sudo apt install libglu1-mesa-dev
```

### CMake invocation (summary)

```bash
mkdir -p ~/opencv/build && cd ~/opencv/build
cmake -D CMAKE_BUILD_TYPE=RELEASE \
      -D CMAKE_INSTALL_PREFIX=/usr/local \
      -D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib/modules \
      -D BUILD_TIFF=ON \
      -D WITH_TBB=ON \
      -D WITH_GTK=ON \
      -D WITH_DC1394=ON \
      ..
make -j8
sudo make install
```

---

## 3. Makefile

Use `MakefileUbuntu20` even on Ubuntu 24.04 — it is the correct one.

### Change: `PYLON_ROOT` path

```makefile
# Old (pylon 5)
PYLON_ROOT ?= /opt/pylon5

# New (pylon 6+)
PYLON_ROOT ?= /opt/pylon
```

Applied to both `MakefileUbuntu18` and `MakefileUbuntu20`.

### Build command

```bash
make -f MakefileUbuntu20 GUI_BASLER_m -j8
```

---

## 4. Path configuration (`C++_Source/constants.h`)

Edit these defines to match the local user and directory layout:

```cpp
#define INSTALL_DIR     "/home/nely/SeptaCam/"
#define OUTPUT_DIR      "/home/nely/data/"
#define SEQ_FILE        "/home/nely/SeptaCam/Code_Python/stimulation/seqFile.txt"
#define VID_BATCH_FILE  "/home/nely/SeptaCam/Code_Python/getVideos/videosBatch.txt"
#define MAKE_VIDEOS_FILE "/home/nely/SeptaCam/Code_Python/getVideos/makeVideos.py"
#define WINDOWS_SHARE   "/mnt/windows_share/"   // update if mount point differs
```

Also create the output directory before the first recording:

```bash
mkdir -p ~/data
```

---

## 5. Pylon API migration: pylon 5 → pylon 26

Pylon 6 removed all USB-specific camera classes. Everything moved to `Universal` equivalents.
The following changes were applied to `C++_Source/NIR_Imaging_BASLER.cpp`
(and must be applied to `frame_grabber.cpp`, `NIR_Imaging_BASLER_sg.cpp`, and
`NIR_Imaging_BASLER_unstable.cpp` if those files are ever compiled):

### 5a. Include headers

```cpp
// Old
#include <pylon/usb/BaslerUsbInstantCamera.h>
#include <pylon/usb/BaslerUsbInstantCameraArray.h>

// New
#include <pylon/BaslerUniversalInstantCamera.h>
#include <pylon/BaslerUniversalInstantCameraArray.h>
```

### 5b. Namespace

```cpp
// Old
using namespace Basler_UsbCameraParams;

// New
using namespace Basler_UniversalCameraParams;
```

### 5c. Class names

| Old | New |
|---|---|
| `CBaslerUsbInstantCameraArray` | `CBaslerUniversalInstantCameraArray` |
| `CBaslerUsbGrabResultPtr` | `CBaslerUniversalGrabResultPtr` |

---

## 6. `TransferLoopThreadPriority` out-of-range fix

In pylon 5 the `TransferLoopThreadPriority` stream grabber node accepted values up to 99.
In pylon 26 the node's maximum is **0**. Trying to set it to `TRANSFER_PRIORITY` (80)
throws `OutOfRangeException: Value = 80 must be equal or smaller than Max = 0`.

**Fix** — clamp to the node's own maximum in both `NIR_Imaging_BASLER.cpp` and
`frame_grabber.cpp`:

```cpp
// Old
_transferPriority->SetValue(TRANSFER_PRIORITY);

// New
_transferPriority->SetValue(std::min((int64_t)TRANSFER_PRIORITY,
                                     _transferPriority->GetMax()));
```

When the max is 0, the value is set to 0 (feature effectively disabled); no exception is
thrown. Thread scheduling priority is still handled by the `rtprio` limits.conf entry.

---

## 7. `cameras_setROI` bug fix

The original `cameras_setROI` function had two bugs:

1. **Parameters were ignored** — the function read width/height/offsets from the global
   arrays `width[i]`, `height[i]`, `offX[i]`, `offY[i]` (which were stale, not the new
   values passed in).
2. **Wrong set order** — it set `OffsetX/Y` before `Width/Height`. The camera firmware
   rejects this because `OffsetX + Width > MaxWidth` when the old width is still in effect.

**Fix applied:**

```cpp
// 1. Reset offsets to 0 so Width/Height can be set to any valid value
_offsetX->SetValue(0);
_offsetY->SetValue(0);

// 2. Set dimensions from the function parameters (not stale globals)
_width->SetValue(newWidth);
_height->SetValue(newHeight);

// 3. Set offsets from the function parameters
_offsetX->SetValue(newOffsetX);
_offsetY->SetValue(newOffsetY);

// 4. Update global state arrays so the rest of the code sees the new dimensions
width[i]  = newWidth;
height[i] = newHeight;
offX[i]   = newOffsetX;
offY[i]   = newOffsetY;
```

---

## 8. `defaultROI.json` guard in `cameras_connect()`

The original code called `cameras_setROI` unconditionally for every connected camera,
which crashed with a JSON null-dereference if a camera's serial number was not present
in `Config/defaultROI.json`.

**Fix:** check membership before calling, and print a clear warning:

```cpp
if (!defaultROI.isMember(guid)) {
    cerr << "WARNING: Serial " << guid
         << " not found in defaultROI.json. "
         << "Add it to Config/defaultROI.json before recording." << endl;
    continue;
}
```

### `Config/defaultROI.json` format

One entry per camera serial number:

```json
{
    "40001976": { "Width": 960, "Height": 480, "OffX": 512, "OffY": 392 },
    "40002330": { "Width": 960, "Height": 480, "OffX": 512, "OffY": 392 }
}
```

When adding a new camera, add its serial here before running the software.

---

## 9. USB hardware requirements

All 7 cameras must be connected to **USB 3.0 (SuperSpeed)** ports. USB 2.0 ports are
insufficient for the required bandwidth and will cause transfer errors.

Verify with:

```bash
lsusb -t
```

All Basler cameras should appear on buses showing `5000M` speed. Any camera on a `480M`
bus is on a USB 2.0 port and must be moved to a USB 3.0 port (usually marked with the
SS logo or a blue connector).

---

## 10. Pre-flight checklist for a fresh install

- [ ] `sudo dpkg -i pylon_*.deb && sudo apt-get install -f`
- [ ] `sudo /opt/pylon/share/pylon/setup-usb.sh`
- [ ] Create `/etc/systemd/system/usb-memory.service` (see §1a) and enable it
- [ ] Add `* - rtprio 99` to `/etc/security/limits.conf` (**do not** add `nofile 4096`)
- [ ] Log out and back in
- [ ] Build OpenCV 4.9.0 with `make -j8 && sudo make install`
- [ ] Edit `C++_Source/constants.h` paths for the new user
- [ ] `mkdir -p ~/data`
- [ ] Verify all cameras on USB 3.0 ports with `lsusb -t`
- [ ] Ensure all 7 serial numbers are in `Config/defaultROI.json`
- [ ] `make -f MakefileUbuntu20 GUI_BASLER_m -j8`
- [ ] `./GUI_BASLER_m`
