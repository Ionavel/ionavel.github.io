---
title: Libreboot on a ThinkPad T480
date: 2026-10-22
tags:
  - libreboot
  - coreboot
  - firmware
  - thinkpad
  - hardware
summary: Replacing the BIOS of my T480 with Libreboot.
showToc: true
draft: false
---

![ThinkPad T480 running Libreboot](cover.jpg)

In this post I explain how I installed **Libreboot** on my **ThinkPad T480**. Libreboot is a free firmware based on coreboot. It replaces the original Lenovo BIOS/UEFI.

I flashed it **externally**: I opened the laptop, connected a clip to the flash chip, and wrote the new firmware with a cheap **CH341A** USB programmer.

> [!warning]
> This can brick your laptop. Read the [official Libreboot T480 guide](https://libreboot.org/docs/install/t480.html) 

## What I used
**Hardware**

- ThinkPad T480 
- CH341A USB programmer, with the 3.3 V mod from my previous post: [Fixing the CH341A: a proper 3.3 V mod](/posts/ch341a-3v3-mod/)
- SOIC-8 test clip
- A USB stick
- A second computer to build and flash

**Software**

- [lbmk](https://codeberg.org/libreboot/lbmk) — Libreboot build system
- `flashprog` — to read and write the flash chip (built by lbmk)
- `ifdtool` — to inspect the ROM (also built by lbmk)
- `geteltorito` and `dd` — to make the Lenovo updater USB

## The plan

1. Prepare the build computer
2. Collect information from the laptop
3. Open the laptop and find the chip
4. First backup of the original firmware (BIOS 1.56)
5. **Downgrade** the Lenovo BIOS to 1.52
6. Second backup (BIOS 1.52)
7. Download and verify the Libreboot ROM
8. Insert the vendor files and my MAC address into the ROM
9. Check the ROM before flashing
10. Flash Libreboot
11. First boot

## 1. Prepare the build computer

First, I cloned the Libreboot build system:

```
git clone https://codeberg.org/libreboot/lbmk.git
```

![Cloning the lbmk repository](pasted-image-20261015011705.png)

Then I installed the dependencies. lbmk has a command for this:

```
sudo ./mk dependencies ubuntu
```

![Installing the lbmk dependencies](pasted-image-20261015012421.png)

lbmk uses Git internally, so it needs a Git name and email. I didn't want to change my global identity, so I created a small config **only for the `~/t-480/` folder**, using `includeIf`:

```
printf '[user]\n    name = lbmk\n    email = lbmk@localhost\n' > ~/.gitconfig-lbmk
git config --global --add includeIf."gitdir:~/t-480/".path ~/.gitconfig-lbmk
git config user.email
```

![Git identity set only for the t-480 folder](pasted-image-20261015013014.png)

Now I can build `flashprog`:

```
./mk -b flashprog
```

![Building flashprog with lbmk](pasted-image-20261015013107.png)

And find the binary:

```
find . -name flashprog -type f -executable
```

![Finding the flashprog binary](pasted-image-20261015013407.png)

The one I use for the rest of the post is:

```
./elf/flashprog/default/default/noconfig/flashprog
```

The path is long, so in the commands of this post I write only `flashprog` (and `ifdtool`).

## 2. Collect information from the laptop

Before opening the laptop, I ran some commands **on the T480** to save useful information.

**Exact model:**

```
sudo dmidecode -s system-product-name
```

![dmidecode showing the exact model](screenshot-from-2026-10-15-01-10-44.png)

**Current BIOS version** (1.56):

```
sudo dmidecode -s bios-version
```

![dmidecode showing BIOS version 1.56](screenshot-from-2026-10-15-01-10-09.png)

**MAC address of the Ethernet card.** I need it later, because the Libreboot ROM must contain the MAC address. The Ethernet interface is `enp0s31f6`:

```
ip -br link
```

![ip -br link showing the Ethernet interface (MAC hidden)](screenshot-from-2026-10-15-01-11-01-blur.png)

**Thunderbolt firmware version.** The T480 has a known Thunderbolt bug: old Thunderbolt firmware writes logs to its own small flash chip. When that chip is full, Thunderbolt and fast charging stop working. Libreboot says you must **update the Thunderbolt firmware before installing Libreboot** ([details](https://libreboot.org/docs/install/t480_thunderbolt_fix.html)). I checked my version with `fwupdmgr`:

```
fwupdmgr get-devices 2>/dev/null | grep -i -B2 -A8 thunderbolt
```

![fwupdmgr showing Thunderbolt firmware version 20.00](screenshot-from-2026-10-21-01-38-42.png)

My laptop already had version **20.00**, so I didn't need to update it.

## 3. Open the laptop and find the chip

I removed the bottom cover and **disconnected the internal battery**. I did it **every time** before connecting the clip.

The flash chip is a **Winbond W25Q128JVSQ** (16 MB, SOIC-8). On the board it is labelled **U49**. It is near the centre of the board, close to the RAM slot.

![Winbond W25Q128 flash chip (U49) on the T480 board](img_20261021_021427113.jpg)

I connected the test clip to the chip. Be careful with **pin 1**: the red wire of the cable must go to the pin 1 marking of the chip.

![SOIC-8 test clip on the flash chip, red wire on pin 1](img_20261021_023243268-blur.jpg)

The other end goes to the CH341A, connected by USB to my build computer.

![Test clip cable connected to the CH341A programmer](img_20261021_023310725-blur.jpg)

Now I check that `flashprog` can see the chip. If you run it with only `-p` (programmer) and no other option, it detects the chip and does nothing else:

```
sudo ./elf/flashprog/default/default/noconfig/flashprog -p ch341a_spi
```

![flashprog detecting the W25Q128.V chip](pasted-image-20261021023347.png)

It found `W25Q128.V` (16384 kB). Good connection.

## 4. First backup (Lenovo BIOS 1.56)

This is the most important step. If something goes wrong, this backup can save the laptop.

I created a backup folder:

```
mkdir -p ~/t-480/backup
cd ~/t-480/backup
```

![Creating the backup folder](pasted-image-20261021023431.png)

And I read the chip **three times** (`-r` = read):

```
sudo flashprog -p ch341a_spi -r stock-1.56-a.bin
sudo flashprog -p ch341a_spi -r stock-1.56-b.bin
sudo flashprog -p ch341a_spi -r stock-1.56-c.bin
```

![Reading the chip three times with flashprog](pasted-image-20261021024221.png)

Why three times? A bad clip connection can give a corrupted read **without any error message**. If the three files are identical, the read is reliable.

All three files are 16 MiB and have the same SHA-512 hash:

```
ls -l
sha512sum stock-1.56-*.bin
```

![Three 16 MiB backups with the same SHA-512 hash](pasted-image-20261021024502.png)

One more check: the **Intel Flash Descriptor signature**. On Intel machines, the flash image starts with a descriptor, and its signature is at offset `0x10`. It must be `5aa5 f00f` (`0x0FF0A55A`, little endian). If you see `ffff ffff` or `0000 0000`, the read is not correct.

```
xxd -s 16 -l 4 stock-1.56-a.bin
```

![Intel Flash Descriptor signature 5aa5 f00f in the backup](pasted-image-20261021024607.png)

Finally, the files were owned by root (because of `sudo`). I changed the owner and saved the hash:

```
sudo chown ionavel: stock-1.56-*.bin
sha512sum stock-1.56-a.bin > stock-1.56.sha512
```

![Changing the owner of the backups and saving the hash](pasted-image-20261021024820.png)

## 5. Downgrade the Lenovo BIOS to 1.52

The Libreboot guide asks for one specific Lenovo release: **`n24ur39w`** (BIOS 1.52). The reason is the **EC UART** support: coreboot uses the EC code of that release. My laptop had 1.56, so I followed the guide and **downgraded** to 1.52 with Lenovo's official updater.

### BIOS settings

Before running the Lenovo updater, I changed some settings in the BIOS (F1 at boot), as the Libreboot docs say.

**Startup:** UEFI/Legacy Boot → `Both`, Priority → `Legacy First`, CSM Support → `Yes`. The updater boots in legacy mode.

![BIOS Startup settings: Both, Legacy First, CSM enabled](img_20261021_222720631.jpg)

**Config → Thunderbolt 3:** Thunderbolt BIOS Assist Mode → `Disabled`.

![BIOS Thunderbolt BIOS Assist Mode disabled](img_20261021_222757408.jpg)

**Security → UEFI BIOS Update Option:** Flash BIOS Updating by End-Users → `Enabled`, Secure RollBack Prevention → `Disabled` (needed to install an older version), Windows UEFI Firmware Update → `Disabled`.

![BIOS UEFI BIOS Update Option settings](img_20261021_222825824.jpg)

The guide also says to disable Secure Boot: **Security → Secure Boot** → `Disabled`.

### Make the USB stick

I downloaded the Lenovo updater ISO:

```
wget https://download.lenovo.com/pccbbs/mobiles/n24ur39w.iso
```

![Downloading the Lenovo n24ur39w updater ISO](pasted-image-20261021213033.png)

This ISO is made for CDs. To use it on a USB stick, I extracted the bootable image with `geteltorito`:

```
geteltorito -o t480_bios_update.img n24ur39w.iso
```

![Extracting the boot image with geteltorito](pasted-image-20261021213153.png)

And I wrote it to the USB stick with `dd`:

```
sudo dd if=t480_bios_update.img of=/dev/sda bs=4M conv=fsync status=progress
```

![Writing the image to the USB stick with dd](pasted-image-20261021213321.png)

> [!warning]
> `/dev/sda` was my USB stick. **Check yours with `lsblk` first.** If you choose the wrong disk, `dd` will destroy its data.

### Run the updater

I booted the laptop from the USB stick (F12 → boot menu). The Lenovo menu appears. Option **2. Update system program**:

![Lenovo updater menu, option 2 Update system program](img_20261021_223142199.jpg)

Then some warnings. Press `Y` to all of them:

![Lenovo updater warnings](img_20261021_223207592.jpg)

This one says that I am installing an **older** version. That is what I want:

![Lenovo updater warning about installing an older version](img_20261021_223237031.jpg)

The charger must be connected (and the battery charged):

![Lenovo updater asking for the charger to be connected](img_20261021_223258539.jpg)

![Lenovo updater confirming the power check](img_20261021_223407014.jpg)

The update continues after a reboot:

![Update continuing after the reboot](img_20261021_223431641.jpg)

And the Lenovo flash tool writes the new BIOS. **Do not turn off the laptop here.**

![Lenovo flash tool writing the new BIOS](img_20261021_223613029.jpg)

## 6. Second backup (Lenovo BIOS 1.52)

Now the chip has the 1.52 firmware. I made a new backup, in the same way.

The first time, `flashprog` could not open the programmer:

```
Couldn't open device 1a86:5512.
Error: Programmer initialization failed.
```

![flashprog error: Couldn't open device 1a86:5512](pasted-image-20261022000444.png)

`1a86:5512` is the USB ID of the CH341A, so this error means the computer can't open the programmer. I don't remember exactly what I changed, but the first thing to check is the USB connection: unplug the CH341A and plug it in again.

After that, it detected the chip again:

![flashprog detecting the chip again](pasted-image-20261022000711.png)

Three reads:

```
sudo flashprog -p ch341a_spi -r stock-1.52-a.bin
sudo flashprog -p ch341a_spi -r stock-1.52-b.bin
sudo flashprog -p ch341a_spi -r stock-1.52-c.bin
```

![Reading the 1.52 firmware three times](pasted-image-20261022001759.png)

Same size (16777216 bytes):

![The three 1.52 backups have the same size](pasted-image-20261022002127.png)

Same hash:

![The three 1.52 backups have the same hash](pasted-image-20261022002314.png)

And the descriptor signature is correct:

![Descriptor signature correct in the 1.52 backup](pasted-image-20261022002441.png)

The last step is to move these files to the `backup` folder, together with the 1.56 backup.

## 7. Download and verify the Libreboot ROM

### Use the same version of lbmk and the ROM

The lbmk version must be **the same** as the ROM version. I updated the tags of my lbmk clone:

```
cd ~/t-480/lbmk
git fetch --tags
```

![Fetching the lbmk tags](pasted-image-20261022010126.png)

```
git tag | grep 26.10
```

![Listing the 26.10 tags](pasted-image-20261022010213.png)

The latest release was **26.10rev9**, so I used that tag:

```
git checkout 26.10rev9
git describe --tags
```

![Checking out lbmk tag 26.10rev9](pasted-image-20261022012732.png)

### Download the ROM

Libreboot publishes ready-made ROMs for the T480. There are two versions: `bios` (SeaBIOS) and `uefi`. I chose **uefi**.

![Libreboot release folder with the T480 bios and uefi ROMs](pasted-image-20261022011751.png)

I saved the URL and the file name in two variables:

```
B=https://www.mirrorservice.org/sites/libreboot.org/release/stable/26.10rev9/roms
F=libreboot-26.10rev9_lenovo_thinkpad_t480_16mb_uefi.tar.xz
```

![Saving the mirror URL and file name in variables](pasted-image-20261022011221.png)

Then I downloaded the ROM, its checksum, its signature and the Libreboot public key:

```
wget "$B/$F" "$B/$F.sha256" "$B/$F.sig" https://libreboot.org/lbkey.asc
```

![Downloading the ROM, checksum, signature and public key](pasted-image-20261022012136.png)

### Verify the ROM

Never flash a file without checking it. I did two checks:

1. The **SHA-256** hash: the file is not corrupted.
2. The **GPG signature**: the file really comes from Libreboot.

The key fingerprint is published on the Libreboot website:

![Libreboot key fingerprint on the website](pasted-image-20261022012036.png)

```
gpg --import lbkey.asc
sha256sum -c libreboot-26.10rev9_lenovo_thinkpad_t480_16mb_uefi.tar.xz.sha256
gpg --verify libreboot-26.10rev9_lenovo_thinkpad_t480_16mb_uefi.tar.xz.sig libreboot-26.10rev9_lenovo_thinkpad_t480_16mb_uefi.tar.xz
```

![SHA-256 OK and Good signature from GPG](pasted-image-20261022012246.png)

The result is `OK` and `Good signature`. GPG also shows a `WARNING: This key is not certified`. This is normal: it only means that I did not sign the key myself. The important part is that the fingerprint (`8BB1 F7D2 8CF7 696D BF4F 7192 5C65 4067 D383 B1FF`) is **the same** as the one on the website.

> [!note]
> Do these checks **before** the next step. `./mk inject` modifies the archive, so after that the hash will not match anymore.

## 8. Insert the vendor files and the MAC address

The release ROMs are **not complete**. For legal reasons, Libreboot can't distribute some Intel files (the Intel ME and the FSP). lbmk downloads them from the vendor and inserts them into the ROM. The ME is also neutralised (`me_cleaner`) and Intel Boot Guard is disabled (`deguard`).

The Libreboot docs say it clearly: if you flash a ROM without these files, **the machine will be bricked**.

With `setmac` I also write my original MAC address into the ROM:

```
./mk inject ~/t-480/libreboot-26.10rev9_lenovo_thinkpad_t480_16mb_uefi.tar.xz setmac XX:XX:XX:XX:XX:XX
```

![Running ./mk inject with setmac (MAC hidden)](pasted-image-20261022012811-blur.png)

It downloads the coreboot sources and the vendor files, so it takes some time. In my case it finished without errors.

Then I extracted the archive:

```
mkdir -p ~/t-480/rom
tar -xf ~/t-480/libreboot-26.10rev9_lenovo_thinkpad_t480_16mb_uefi.tar.xz -C ~/t-480/rom
```

![Extracting the injected ROM archive](pasted-image-20261022013816.png)

## 9. Check the ROM before flashing

I didn't want to trust the inject step blindly. So I checked the ROM myself.

First, the descriptor signature again (`5aa5 f00f`), and I located `ifdtool`:

```
cd ~/t-480/rom/bin/lenovo_thinkpad_t480_16mb_uefi
R=edk2_grub_seabios_lenovo_thinkpad_t480_16mb_uefi_libgfxinit_corebootfb.rom
xxd -s 16 -l 4 $R
find ~/t-480/lbmk/elf -name ifdtool -type f
```

![Descriptor signature of the final ROM and locating ifdtool](pasted-image-20261022014021.png)

Then I extracted all the regions of the ROM into a temporary folder. The T480 is a Skylake/Kaby Lake platform, so I used `-p sklkbl`:

```
mkdir -p /tmp/regions
cd /tmp/regions
ifdtool -p sklkbl -x ~/t-480/rom/bin/lenovo_thinkpad_t480_16mb_uefi/$R
```

![Extracting the ROM regions with ifdtool](pasted-image-20261022014120.png)

![ifdtool output listing the flash regions](pasted-image-20261022014310.png)

The important regions are:

| Region | What it is |
| --- | --- |
| 0 — Flash Descriptor | The map of the chip |
| 1 — BIOS | coreboot + the payloads (the Libreboot part) |
| 2 — Intel ME | The Intel Management Engine (inserted by `inject`) |
| 3 — GbE | Ethernet configuration, including the MAC address |

The `Error while writing: Bad address` messages are for regions 10–15. These regions don't exist on this chip, so they are empty files. It is not a problem.

Now I check two things:

```
ls -l
xxd -l 6 flashregion_3_gbe.bin
hexdump -C flashregion_2_intel_me.bin | head
```

![GbE region with the MAC (hidden) and Intel ME region starting with $FPT](pasted-image-20261022014346-blur.png)

- The **GbE** region starts with my MAC address (hidden in the screenshot). `setmac` worked.
- The **Intel ME** region is not empty: it is 1.1 MB and starts with the `$FPT` header. This means the vendor files were inserted. A ROM without them is the one that bricks the laptop.

I also copied the final ROMs to the backup folder:

```
cp ~/t-480/rom/bin/lenovo_thinkpad_t480_16mb_uefi/*.rom ~/t-480/backup/
```

![Copying the final ROMs to the backup folder](pasted-image-20261022015733.png)

## 10. Flash Libreboot

Last check that the programmer sees the chip:

![Last check that flashprog sees the chip](pasted-image-20261022015846.png)

And now, the real write (`-w` = write):

```
sudo flashprog -p ch341a_spi -w ~/t-480/rom/bin/lenovo_thinkpad_t480_16mb_uefi/edk2_grub_seabios_lenovo_thinkpad_t480_16mb_uefi_libgfxinit_corebootfb.rom
```

![Writing Libreboot to the chip with flashprog](pasted-image-20261022015917.png)

`flashprog` reads the chip, erases it, writes the new image and then **verifies** it. The final message is `VERIFIED`:

![flashprog finishing with VERIFIED](pasted-image-20261022021734.png)

## 11. First boot

I removed the clip, connected the battery again and turned on the laptop. The Libreboot logo appeared, and then Fedora started normally.

![Libreboot logo on the first boot](img_20261022_022138181.jpg)

## Conclusion

The laptop works with Libreboot, and everything works: Wi-Fi, suspend, charging and Thunderbolt.

The most important things for me were:

- **Make backups, and check them.** Three reads with the same hash.
- **Verify the ROM** before using it.
- **Don't trust the tools blindly.** With `ifdtool` I could see that the ROM had the Intel ME and my MAC address before flashing it.

## Links

- [Libreboot — ThinkPad T480 install guide](https://libreboot.org/docs/install/t480.html)
- [Libreboot — T480 Thunderbolt fix](https://libreboot.org/docs/install/t480_thunderbolt_fix.html)
- [lbmk on Codeberg](https://codeberg.org/libreboot/lbmk)
