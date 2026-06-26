# Carpuride W904 / W903 — Firmware Flashing & Brick-Recovery Guide

A practical, **tested** guide for updating and **un-bricking** Carpuride W904 / W903 dash-cam
CarPlay / Android Auto units.

These units are built on an **Allwinner SoC** (reports as `V536` / `sun8iw20`) running
**OpenWrt / TinaLinux (kernel 4.9)** with **SPI-NOR** storage. The firmware ships as an
**Allwinner IMAGEWTY** image (the file literally begins with the ASCII bytes `IMAGEWTY`).
Although the image uses an Android-style `bootimg` (kernel + ramdisk) for packaging — which
makes some tools warn about "Android firmware" — **these are NOT Android devices**. The OS
underneath is Linux 4.9 / TinaLinux.

> ⚠️ The official PhoenixCard "burn card" method can fail to boot and, with the **wrong
> variant**, can brick your unit. Read the variant section first. A bricked unit is almost
> always recoverable over USB via **FEL** — see [Brick recovery](#brick-recovery-via-fel-over-usb).

---

## ⚠️ Check your variant first

**Flashing the wrong variant = dead camera (and possibly a bricked screen).** On the W904 4K
model the filename / Settings tags encode a **different physical camera sensor**. They are
**not interchangeable**.

Check **Settings → Firmware version** on the unit for your `Type` / `Configuration`, then match
it exactly:

| Unit (Settings → Firmware version) | Firmware to use | Camera sensor | Status |
|---|---|---|---|
| **T86PRO1** / `CPAPAARC` | `…CPAPAARC…M61-OTA.img` | **GC4653** | ✅ **Tested, confirmed working** |
| **T86B1** / `CPAPAAMC` | `…CPAPAAMC…DXDZ.img` | **GC2093** | ⚠️ **UNTESTED on matching hardware** |

> **About the `CPAPAAMC` / T86B1 build:** Carpuride sent this to me by mistake for my
> **PRO1** unit, and flashing it **BRICKED my screen**. It is included here **only** for people
> who *genuinely own a T86B1 / CPAPAAMC unit* — for them it should be the correct image. If you
> have a PRO1, **do not** flash it. When in doubt, flash the `CPAPAARC` build that matches the
> confirmed-working PRO1 hardware.

Both images are attached to the [Releases](#download-firmware) page.

---

## Method A — Raw `.img` on a FAT32 card (the one that usually works)

This uses the **running system's updater** to read the `.img` from a normal SD card. It only
works while the unit still boots.

1. Format an SD card as **FAT32** (or exFAT).
2. **Copy** the firmware `.img` to the **root** of the card. **Do not burn it** with
   PhoenixCard — just copy the file.
3. Insert the card into the powered-on unit. It detects the file and starts updating — you'll
   see a **green progress bar**.
4. **Wait. Do not remove the card or cut power.** Let it finish completely and reboot to the UI
   on its own.
5. Only after it has fully booted back to the interface, remove the card.

> 🛑 **The single most dangerous mistake:** pulling power while the screen is black *mid-update*.
> With the raw-image method a black screen can mean *mid-write*, not "done". Interrupting it
> bricks the unit. Use stable power (car charger or a solid 5V/2A+ supply), never a weak USB port.

---

## Method B — PhoenixCard 4.2.7 (Product mode)

The official "burn card" method, using **PhoenixCard 4.2.7** (newer than the 3.10 vendors often
ship — it handles large/SDXC cards better). PhoenixCard is attached to the
[Releases](#download-firmware) page.

1. Format the card, then open **PhoenixCard as Administrator** (Windows).
2. Select the card, select the `.img`, set **Work Type = Product**, click **Burn**.
3. Insert the card into the unit, apply power, wait for the **green progress bar**, let it finish.

![PhoenixCard 4.2.7 in Product mode reporting "Burn Sucess"](img/phoenixcard_burn.png)

> **Honest note:** this method **did not boot** for me (black screen, no green bar, even though
> PhoenixCard reported "Burn Sucess"). **However, I was using the wrong-variant firmware at the
> time**, so the bad variant — not the method — may well be the real cause. If Method A is
> unavailable, it's still worth trying with the *correct* variant.
>
> On Linux you can use **OpenixCard** instead of PhoenixCard to write a burn card.

---

## Brick recovery via FEL over USB

**Key fact:** the Allwinner SoC has **FEL recovery mode** baked into the chip's BootROM. As long
as the chip gets power, FEL is available — which makes these units almost impossible to *truly*
brick. This revives a black, dead unit that no SD-card method can fix.

### Cable — read this

- You need a **USB-A → USB-C** cable (PC's USB-A port to the unit's USB-C).
- **A USB-C → USB-C cable does NOT enumerate FEL.** If `lsusb` never shows the device, your cable
  is almost certainly the problem.

### Linux recovery (recommended)

Install tooling (Arch / CachyOS shown; adapt for your distro):

```bash
yay -S sunxi-tools xfel openixsuit-bin
```

**1. Force the unit into FEL** with no soldering — write the FEL-boot helper to an SD card.
Replace `/dev/sdX` with your card (check `lsblk` first so you don't hit the wrong disk):

```bash
wget https://github.com/linux-sunxi/sunxi-tools/raw/master/bin/fel-sdboot.sunxi
sudo dd if=fel-sdboot.sunxi of=/dev/sdX bs=1024 seek=8 && sync
```

**2. Insert that card into the dead unit and connect USB-A → USB-C to the PC.** The PC should
detect the FEL device:

```bash
lsusb | grep 1f3a
# Bus 001 Device 0xx: ID 1f3a:efe8 Allwinner Technology sunxi SoC OTG connector in FEL/flashing mode
```

![Desktop notification: USB Device Detected — Allwinner sunxi SoC OTG connector in FEL/flashing mode](img/fel_detected.png)

**3. Confirm communication with the SoC:**

```bash
sudo xfel version
# AWUSBFEX ID=0x00181600(V536) ...
```

**4. Launch OpenixSuit.** On some Wayland / amdgpu systems the GUI shows a white window or
crashes on GTK — launch it with the WebKit GPU renderer disabled and forced to X11:

```bash
xhost +SI:localuser:root
sudo env HOME=/root DISPLAY=$DISPLAY WAYLAND_DISPLAY= GDK_BACKEND=x11 \
  WEBKIT_DISABLE_DMABUF_RENDERER=1 WEBKIT_DISABLE_COMPOSITING_MODE=1 \
  LIBGL_ALWAYS_SOFTWARE=1 openixsuit-app
```

**5. In OpenixSuit:**

- **Allwinner IMG Flash → Select Firmware** → pick the full `.img` for **your variant**.

  ![OpenixSuit firmware loaded — V536, SPI-NOR, UART PH7/PH8 @ 115200](img/openixsuit_firmware.png)

- Confirm the **Device List** shows the **FEL Device (0x00181600)** as **Ready**.
- **Flash Configuration:** `Keep Data Flash`. **Options:** `Verify Downloaded Image` **ON**.
  **Post Flash Action:** `Auto Reboot`.

  ![OpenixSuit ready — FEL device Ready, Keep Data Flash, Verify on, Auto Reboot](img/openixsuit_ready.png)

- **Start Flash.** **Do not disconnect** until it reaches **100% / Flash complete** and every
  partition verifies.

  ![OpenixSuit at 100% — all partitions Completed, Flash complete](img/openixsuit_complete.png)

If OpenixSuit fails with **"Timed out while waiting for DRAM initialization"**, the unit was
**not cleanly in FEL**. Re-trigger FEL (fel-sdboot card + USB-A→USB-C), confirm `sudo xfel version`
shows the SoC again, then flash again.

After it auto-reboots, reconnect the LCD panel (the MIPI connector, if you removed it), apply
car-charger power, and it should boot.

### Windows recovery

Same idea using **PhoenixSuit**:

1. Put the unit in FEL (fel-sdboot card + USB-A→USB-C).
2. Install the FEL USB driver — use **Zadig** to install the **WinUSB** driver on the
   `1f3a:efe8` device.
3. Load the `.img` and flash.

---

## Download firmware

The firmware images and the PhoenixCard tool are **not stored in git** (too large) — they are
attached as **assets on the [Releases page](../../releases)**.

> 📦 **[➡️ Go to Releases](../../releases)** *(placeholder — update to your repo's Releases URL)*

| Asset | What it is |
|---|---|
| `903_T86PRO1_…CPAPAARC_…M61-OTA.img` | Firmware for **T86PRO1 / CPAPAARC** (GC4653 camera) — **tested, working** |
| `T86B1_…CPAPAAMC_…DXDZ.img` | Firmware for **T86B1 / CPAPAAMC** (GC2093 camera) — **untested on matching hw** |
| `PhoenixCard_v4.2.7.zip` | PhoenixCard 4.2.7 flashing tool + Windows USB drivers |

⚠️ Pick the `.img` that matches **your** unit's `Type` / `Configuration` — see
[Check your variant first](#️-check-your-variant-first).

---

## Firmware internals (for the curious)

- The image is an **Allwinner IMAGEWTY** container; unpack it with `awutils` / `OpenixCard`.
- Inside: Allwinner `boot0` / `u-boot`, an **Android-style `bootimg`** (kernel + ramdisk), a
  **squashfs** rootfs, and an `ext4` / extend area. The Android-style packaging is why some
  tools warn about "Android firmware" — the OS underneath is **OpenWrt / TinaLinux (Linux 4.9)**,
  not Android.
- The variant tag (`cpapaarc` / `cpapaamc`) lives in the build descriptor (`image.cfg`). The
  **actual camera difference is in the device tree** — a different sensor driver
  (`gc4653_mipi` vs `gc2093_mipi`).
- The rootfs is a **vendor-modified squashfs** (bumped version field) that standard
  `unsquashfs`, `squashfs-tools-ng`, and even `sasquatch` refuse to open — so offline editing
  of the UI / rootfs is effectively locked without the vendor SDK.
- **Debug UART is on PH7 (TX) / PH8 (RX) @ 115200** if you want a serial console on the live
  TinaLinux system.

![Carpuride W904 mainboard — Allwinner SoC, AXP210 PMIC, WiFi module, MIPI connectors](img/board_allwinner.jpg)

---

## Quick reference

| Situation | Do this |
|---|---|
| Unit boots, want to update | **Method A** (raw `.img` on FAT32 card, let it finish) |
| Method A unavailable / vendor insists | **Method B** (PhoenixCard Product mode) — may not boot |
| Unit bricked / black screen | **FEL** + OpenixSuit / PhoenixSuit over USB |
| Wrong camera after flash | You flashed the wrong variant — reflash the `.img` matching your `Type` / `Configuration` |

**Golden rules:** match your variant • use stable power • never pull power on a black screen
mid-flash • a USB-A→USB-C cable + FEL can save you.

---

## Contributing / more variants

This started from a single real **W904 4K (T86PRO1 / CPAPAARC)** recovery. The goal is to grow
it into a proper **W903 / W904 firmware repository**.

**If you have firmware for other variants** (different `Type` / `Configuration` tags, other
board revisions, W903 builds), please help:

- Open an **Issue** with your unit's exact `Settings → Firmware version` details, or
- Open a **Pull Request** adding your variant to the table above and your `.img` as a Release
  asset.

Bug reports, corrections, and additional tested results are all welcome.

---

## Credits

- Huge thanks to reddit user **BurlyShlurb** for sending the correct (`CPAPAARC`) firmware.
- Recovery and tooling notes verified on a real W904 4K (T86PRO1) unit.

See [`NOTICE.md`](NOTICE.md) for licensing / ownership and the full no-warranty disclaimer.
The full original write-up with baked-in screenshots is in
[`docs/Carpuride_W904_guide.pdf`](docs/Carpuride_W904_guide.pdf).
