# Carpuride W904 / W903 — Firmware Flashing & Brick Recovery Guide

A practical, tested guide for updating and **un-bricking** Carpuride W904 / W903 dash-cam CarPlay/Android Auto units.

These units are built on an **Allwinner SoC** (reports as `V536` / `sun8iw20`) running **TinaLinux (OpenWrt, kernel 4.9)**, with **SPI-NOR** storage. The firmware is shipped as an **Allwinner IMAGEWTY** image (the file starts with the ASCII bytes `IMAGEWTY`).

> ⚠️ **The official PhoenixCard method can brick your unit. Read Section 0 before doing anything. A bricked unit is recoverable over USB via FEL — see Section 3.**

---

## 0. Read this first — warnings

- **If your unit still boots, keep the exact `.img` you intend to flash.** That file is your recovery image.
- **Use stable power** during any flash — the car charger or a solid 5V/2A+ supply, never a weak USB port.
- **Match the firmware to YOUR variant.** On the W904 4K-camera model the tags matter, and they encode a **different physical camera sensor**:

| Tag (in filename / Settings) | Board | Front camera sensor |
|---|---|---|
| `T86PRO1` / `CPAPAARC` | t86pro1 | **GC4653** |
| `T86B1` / `CPAPAAMC` | t86b1 | **GC2093** |

  These are **not interchangeable for the camera.** Flashing the wrong variant can leave the camera not working even if the unit otherwise boots.

  **Real-world note:** on a W904 4K unit, the `CPAPAAMC` (T86B1 / GC2093) firmware did **not** drive the camera; only the native `CPAPAARC` (T86PRO1 / GC4653) build worked. Check **Settings → Firmware version** for your `Type` / `Configuration` and match it.

- **The single most dangerous mistake:** pulling power while the screen is black *mid-update*. With the raw-image method (Section 1) a black screen can be mid-write, not "done". Interrupting it bricks the unit.

---

## 1. Method A — Raw image on an SD card (the one that usually works)

This relies on the **running system's updater** reading the `.img` from a normal SD card. It only works while the unit still boots.

1. Format an SD card as **FAT32** (or exFAT).
2. Copy the firmware **`.img`** file to the **root** of the card. Do **not** use PhoenixCard — just copy the file.
3. Insert the card into the powered-on unit. It detects the file and starts updating — you'll see a **green progress bar**.
4. **Wait. Do not remove the card or cut power.** Let it finish completely and reboot to the UI on its own.
5. Only after it has fully booted back to the interface, remove the card.

---

## 2. Method B — PhoenixCard burn card (often does NOT boot — try only if A fails)

The official "burn card" method. In practice it frequently produces a card the unit **will not boot from** (black screen, no green bar), even when PhoenixCard reports "Burn Success". Reported failing on 32 GB and 64 GB cards, on both PhoenixCard 3.10 and 4.2.7. Try it, but don't be surprised if it doesn't work.

1. Use **PhoenixCard 4.2.7** (newer than the 3.10 vendors often send — it handles large/SDXC cards better). Get it from a reputable source and scan it.
2. Format the card, then open PhoenixCard **as Administrator** (Windows).
3. Select the card, select the `.img`, set **Write Mode = Product**, click **Burn**.
4. Insert the card into the unit, apply power, wait for the **green progress bar**, let it finish.
5. If the unit just shows a **black screen and never boots from the card**, this method is not working on your unit — use Method A, and if already bricked, go to Section 3.

> On Linux you can use **OpenixCard** instead of PhoenixCard to write the burn card.

---

## 3. Brick recovery — FEL over USB (revives a fully bricked unit)

**Key fact:** the Allwinner SoC has **FEL recovery mode** baked into the chip's BootROM. As long as the chip gets power, FEL is available, which makes the unit almost impossible to truly brick. This is how you recover even a black, dead unit.

Symptoms this fixes: unit is black, won't boot, no SD-card method works, but it still draws power.

### What you need
- A PC (Linux is easiest; Windows works with PhoenixSuit)
- The unit's **USB-C** port → USB cable to the PC
- The correct **full `.img`** for your variant (IMAGEWTY format)

### Linux recovery (recommended)

Install tooling (Arch / CachyOS shown; adapt for your distro):

```
yay -S sunxi-tools xfel openixsuit-bin
```

Force the unit into FEL with no soldering — write the FEL-boot helper to an SD card. Replace `/dev/sdX` with your card (check `lsblk` first so you don't hit the wrong disk):

```
wget https://github.com/linux-sunxi/sunxi-tools/raw/master/bin/fel-sdboot.sunxi
sudo dd if=fel-sdboot.sunxi of=/dev/sdX bs=1024 seek=8 && sync
```

Insert that card into the dead unit and connect **USB-C to the PC**. The PC should detect the FEL device:

```
lsusb | grep 1f3a
# Bus 001 Device 0xx: ID 1f3a:efe8 Allwinner Technology sunxi SoC OTG connector in FEL/flashing mode
```

Confirm communication with the SoC:

```
sudo xfel version
# AWUSBFEX ID=0x00181600(V536) ...
```

Flash the full image with **OpenixSuit**. On some Wayland/amdgpu systems the GUI shows a white window or crashes on GTK — launch it with the WebKit GPU renderer disabled:

```
xhost +SI:localuser:root
sudo env HOME=/root DISPLAY=$DISPLAY WAYLAND_DISPLAY= GDK_BACKEND=x11 \
  WEBKIT_DISABLE_DMABUF_RENDERER=1 WEBKIT_DISABLE_COMPOSITING_MODE=1 \
  LIBGL_ALWAYS_SOFTWARE=1 openixsuit-app
```

In OpenixSuit:

1. **Allwinner IMG Flash** → **Select Firmware** → pick the full `.img` for **your variant**.
2. Confirm **Device List** shows the FEL device as **Ready**.
3. **Flash Configuration:** `Keep Data Flash`. **Options:** `Verify Downloaded Image` ON. **Post Flash Action:** `Auto Reboot`.
4. **Start Flash.** Do not disconnect until it reaches **100% / Flash complete** and each partition verifies.

If OpenixSuit fails with **"Timed out while waiting for DRAM initialization"**, the unit was not cleanly in FEL. Re-trigger FEL (fel-sdboot card + USB-C), confirm `sudo xfel version` shows the SoC, then flash again.

After it auto-reboots, reconnect the LCD panel (the MIPI connector, if you removed it), apply car-charger power, and it should boot.

### Windows recovery
Same idea using **PhoenixSuit**: put the unit in FEL (fel-sdboot card), install the FEL USB driver (e.g. Zadig → WinUSB on the `1f3a:efe8` device), load the `.img`, flash.

---

## 4. Notes on the firmware internals (for the curious)

- The image is an **Allwinner IMAGEWTY** container; you can unpack it with `awutils` / `OpenixCard`.
- Inside: Allwinner `boot0` / `u-boot`, an Android-style `bootimg` (kernel + ramdisk), a **squashfs** rootfs, and an `ext4`/extend area. The Android-style packaging is why some tools warn about "Android firmware" — the OS underneath is **OpenWrt/TinaLinux (Linux 4.9)**, not Android.
- The variant tag (`cpapaarc` / `cpapaamc`) lives in the build descriptor (`image.cfg`). The actual camera difference is in the **device tree** — different sensor driver (`gc4653_mipi` vs `gc2093_mipi`).
- The rootfs uses a **vendor-modified squashfs** (bumped version field) that standard `unsquashfs`, `squashfs-tools-ng`, and even `sasquatch` refuse to open — so offline editing of the UI/rootfs is effectively locked without the vendor SDK.
- Debug UART is on **PH7 (TX) / PH8 (RX) @ 115200** if you want a serial console on the live OpenWrt system.

---

## 5. Quick reference

| Situation | Do this |
|---|---|
| Unit boots, want to update | **Method A** (raw `.img` on FAT32 card, let it finish) |
| Method A unavailable / vendor insists | **Method B** (PhoenixCard Product mode) — may not boot |
| Unit bricked / black screen | **Section 3** — FEL + OpenixSuit / PhoenixSuit over USB |
| Wrong camera after flash | You flashed the wrong variant — reflash the `.img` matching your `Type` / `Configuration` |

**Golden rules:** match your variant • use stable power • never pull power on a black screen mid-flash • FEL can save you.

---

*Guide based on a real W904 4K (T86PRO1 / CPAPAARC) recovery. Screenshots and firmware hosting: [ADD YOUR LINK HERE].*
