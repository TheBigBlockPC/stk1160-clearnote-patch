# ClearNote Linux Driver (STK1160)

A modified version of the Linux STK1160 USB video capture driver that adds support for the Optelec ClearNote document camera (`0932:0300`).

The ClearNote uses an STK1160-compatible USB register interface and a Philips SAA7114 analog video decoder. The standard Linux driver does not implement the board-specific initialization required by this device and probes a different decoder address.

This modification reuses the existing Linux video capture implementation and the existing `saa7115` decoder module. No proprietary Windows driver is required at runtime.

## how it's created

This patch to the driver is created using AI (codex and ChatGPT) with the [REA](https://github.com/morluto/rea) to reverse engeneer the old software and modify the linux driver to work properly.

## Compatibility

| Property | Value |
| --- | --- |
| Device | Optelec ClearNote |
| USB vendor ID | `0x0932` |
| USB product ID | `0x0300` |
| Video interface class/subclass/protocol | `FF/FF/FF` (vendor-specific) |
| Video decoder | Philips SAA7114 |
| Decoder I²C address (7-bit) | `0x21` |
| Decoder I²C write address (8-bit) | `0x42` |
| Original software video input | S-Video |
| Original software video standard | NTSC-M |
| Linux capture interface | V4L2 |
| Kernel module | `stk1160` |
| Decoder module | `saa7115` |
| Tested kernel | Ubuntu `7.0.0-44-generic` Raspberry PI OS |
| Tested architecture | `x86_64` `ARM64`|

Working video capture on the above configuration was reported by the project tester. Other kernels, architectures and ClearNote hardware revisions have not been verified. In particular, compatibility with Raspberry Pi OS is not established by this test.

## Build

These instructions assume this repository contains the complete modified `drivers/media/usb/stk1160/` source directory, including its original Makefile and headers. Run the build commands from that directory (the repository root if the files are stored there).

### 1. Install dependencies

On Ubuntu or Debian:

```bash
sudo apt update
sudo apt install build-essential linux-headers-$(uname -r) v4l-utils ffmpeg
```

Ensure the headers and module version information for the running kernel are available:

```bash
uname -r
ls -l /lib/modules/$(uname -r)/build
```

Use a compiler compatible with the one used to build the running kernel. The source in this repository is based on the Ubuntu kernel driver used for the tested configuration; other kernel versions may require source adjustments.

### 1.1 Optional (for weak hardware like raspberryy pi)
```
sed -i 's/^#define STK1160_NUM_PACKETS .*/#define STK1160_NUM_PACKETS 32/' stk1160.h
```

### 2. Compile the kernel module

```bash
make -C /lib/modules/$(uname -r)/build \
    M="$PWD" CONFIG_VIDEO_STK1160=m modules
```

The build should produce `stk1160.ko`. A complete Linux kernel rebuild is not required.

Verify the module metadata and USB aliases:

```bash
modinfo ./stk1160.ko
modinfo -F alias ./stk1160.ko
modinfo -F vermagic ./stk1160.ko
```

The aliases should include `0932:0300` and the original STK1160 device `05e1:0408`.

### 3. Load the modified driver temporarily

Close any video capture applications and disconnect the ClearNote before replacing the running module.

```bash
sudo modprobe -r stk1160
sudo modprobe saa7115
sudo modprobe videobuf2-vmalloc
sudo modprobe videobuf2-v4l2
sudo insmod ./stk1160.ko input=4
```

Reconnect the ClearNote and power on the camera arm using its own power supply. Inspect the kernel log:

```bash
sudo dmesg | tail -100
```

The modified driver reports `ClearNote GPIO reset applied` and, on successful decoder attachment, `ClearNote decoder attached`.

For verbose diagnostics, load the module with `debug=1 i2c_debug=1` in addition to `input=4`.

If loading fails because of signature enforcement, check Secure Boot with `mokutil --sb-state` (install `mokutil` if needed). Sign the custom module using a trusted/enrolled key according to your distribution's procedure. A kernel ABI or symbol-version mismatch requires rebuilding against the correct kernel headers; signing will not resolve that mismatch.

### 4. Optional persistent installation

Install into an updates directory rather than overwriting the distribution's module:

```bash
sudo install -D -m 0644 stk1160.ko \
    /lib/modules/$(uname -r)/updates/clearnote/stk1160.ko
sudo depmod -a
modinfo -n stk1160
```

Verify that `modinfo -n` points to the custom module. With the device disconnected, unload the old module and load the replacement:

```bash
sudo modprobe -r stk1160
sudo modprobe stk1160 input=4
```

Reconnect the device. Rebuild and reinstall the module for each new kernel version. Persistent installation does not bypass module-signature requirements.

## Video capture

Find the correct V4L2 device:

```bash
v4l2-ctl --list-devices
```

The following examples assume `/dev/video0`; change this if necessary.

```bash
v4l2-ctl -d /dev/video0 --list-inputs
v4l2-ctl -d /dev/video0 --set-input=4
v4l2-ctl -d /dev/video0 --set-standard=NTSC-M
```

Input 4 is the existing STK1160 S-Video selection. The ClearNote's original Windows configuration specifies S-Video and NTSC-M.

Display the video:

```bash
ffplay -f v4l2 -i /dev/video0
```

To test frame delivery independently of the player:

```bash
timeout 15s v4l2-ctl -d /dev/video0 \
    --stream-mmap=4 --stream-count=100 \
    --stream-to=/dev/null --verbose
```

## Technical documentation

All functional modifications are confined to `stk1160-core.c` in the generated patch. The existing I²C transfer implementation, SAA711x decoder driver, USB streaming and V4L2 capture implementation are reused.

### 1. USB device identification

The standard device entry is retained. The following entry is added to the USB ID table:

```c
{ USB_DEVICE_AND_INTERFACE_INFO(0x0932, 0x0300, 0xff, 0xff, 0xff) },
```

The interface class match restricts binding to vendor-specific interfaces, rather than matching the USB audio interface indiscriminately. The ClearNote video interface is `MI_00`; audio is `MI_01`.

A helper, `stk1160_is_clearnote()`, checks the USB vendor and product IDs and gates board-specific changes. Other supported STK1160 devices retain their existing initialization and input selection paths.

### 2. Decoder address

The stock driver probes decoder address `0x25` (wire write address `0x4A`). The ClearNote instead uses `0x21` (wire write address `0x42`).

```c
static unsigned short clearnote_addrs[] = {
    0x21, I2C_CLIENT_END
};
```

The ClearNote-specific address list is passed to the existing `v4l2_i2c_new_subdev()` call using `saa7115_auto`. The existing list remains in use for other devices. The Linux `saa7115` module already supports the SAA7114.

### 3. Board-specific initialization sequence

After the existing I²C adapter registration and before video decoder probing, the modified driver executes the following sequence. USB register writes are checked for errors; failed writes abort the probe through the I²C cleanup path.

| Order | Bridge register | Value | Purpose |
| --- | --- | --- | --- |
| 1 | `0x0000` | `0x60` | Initial GPIO data state |
| 2 | `0x0002` | `0x60` | Board-specific GPIO configuration |
| 3 | — | — | Wait 100 ms |
| 4 | `0x0000` | `0x20` | Final GPIO data state |
| 5 | `0x0202` | `0x0F` | I²C clock divider |
| 6 | `0x02FF` | `0x00` | Standard I²C controller mode |

Equivalent code (error checks omitted here for readability):

```c
stk1160_write_reg(dev, 0x0000, 0x60);
stk1160_write_reg(dev, 0x0002, 0x60);
msleep(100);
stk1160_write_reg(dev, 0x0000, 0x20);
stk1160_write_reg(dev, 0x0202, 0x0f);
stk1160_write_reg(dev, 0x02ff, 0x00);
```

The GPIO sequence was identified through static analysis of the original Windows minidriver and subsequently validated by hardware I²C tests. The 100 ms delay is a tested implementation choice, not a recovered timing specification. The electrical function of individual GPIO pins remains unknown.

A failed ClearNote decoder attachment aborts probing with `-ENODEV`, rather than proceeding without the decoder.

### 4. Preserve GPIO configuration

The normal bridge initialization table writes `STK1160_GCTRL + 2` (`0x0002`). This entry is skipped for ClearNote devices to preserve the board-specific GPIO configuration.

In `stk1160_select_input()`, the normal GPIO write to `STK1160_GCTRL` (`0x0000`) is skipped for ClearNote devices. Decoder input routing remains handled by the existing code. This prevents generic STK1160 input selection from undoing the board-specific initialization.

### 5. USB register protocol

The existing STK1160 register helpers work without modification. Register access uses USB vendor control transfers on endpoint zero:

| Field | Register read | Register write |
| --- | --- | --- |
| `bmRequestType` | `0xC0` | `0x40` |
| `bRequest` | `0x00` | `0x01` |
| `wValue` | `0x0000` | Register value |
| `wIndex` | Register address | Register address |
| `wLength` | 1 | 0 |

The standard hardware I²C read command `0x20` and write command `0x01` were verified against the decoder. No alternative I²C mode, GPIO-driven I²C implementation or EEPROM access is required by this patch.

### 6. Hardware validation

From a reset device, I²C reads timed out before controller initialization. Initializing only the controller resulted in all-zero data. After applying the board-specific GPIO sequence, the decoder at `0x21` returned meaningful data and accepted writes.

Observed decoder values:

| Register | Value |
| --- | --- |
| `0x00` (identification index 0) | `0x01` |
| `0x02` | `0x00` |
| `0x1F` (status) | `0xC8` |

The SAA711x indexed identification procedure returned:

```text
Chip signature: 1f7114d0e0000000
Detected: SAA7114
```

The resulting modified kernel driver was reported to provide working video output. The tests do not establish which individual GPIO transitions are strictly necessary or whether other ClearNote revisions require different initialization.

## Uninstall / restore the original driver

Disconnect the ClearNote and stop capture applications. If the driver was only loaded temporarily:

```bash
sudo modprobe -r stk1160
sudo modprobe stk1160
```

If the optional persistent installation was used:

```bash
sudo modprobe -r stk1160
sudo rm -f /lib/modules/$(uname -r)/updates/clearnote/stk1160.ko
sudo depmod -a
sudo modprobe stk1160
modinfo -n stk1160
```

The distribution's original driver is retained throughout this procedure.

## Upstream and license

This project is derived from the Linux kernel STK1160 driver, originally authored by Ezequiel Garcia and other contributors. Original copyright and license notices in the source files must be retained.

- [Upstream STK1160 driver](https://github.com/torvalds/linux/tree/master/drivers/media/usb/stk1160)
- [Upstream SAA711x decoder driver](https://github.com/torvalds/linux/blob/master/drivers/media/i2c/saa7115.c)
- [Linux kernel licensing rules](https://docs.kernel.org/process/license-rules.html)
- [Linux external module build documentation](https://docs.kernel.org/kbuild/modules.html)

The modified driver is distributed under GPL version 2, consistent with the Linux kernel licensing requirements and the applicable original file licenses. See `LICENSE` for the GPLv2 text. This project is provided without warranty and is not an official Optelec or upstream Linux release.
