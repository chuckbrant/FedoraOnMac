# Fedora Linux on MacBook Pro A1502 (Early 2015)

A complete step-by-step guide for installing Fedora Linux on a **MacBook Pro 13" Early 2015 (MacBookPro12,1 / A1502)** as the sole operating system — no macOS, no dual boot.

**Hardware this guide targets:**
- Model: MacBook Pro 13-inch, Early 2015 (A1502)
- CPU: Intel Core i5-5257U (Broadwell, 5th gen)
- GPU: Intel Iris Graphics 6100 (integrated only — this is *not* the dGPU model)
- RAM: 8 GB
- Storage: 256 GB PCIe SSD (Apple proprietary connector)
- WiFi/BT: Broadcom BCM43602 (PCI ID: `14e4:43ba`)
- Camera: Broadcom ISP over PCIe (NOT a standard USB camera)
- Ports: 2× USB-A, 2× Thunderbolt 2, HDMI, MagSafe 2, SD card slot
- No T2 chip, no Apple Silicon — standard Intel EFI

---

## What Works, What Needs Drivers, What Doesn't

| Component | Status |
|---|---|
| Boot / EFI | ✅ Works (needs rEFInd for reliability) |
| CPU / RAM | ✅ Works |
| NVMe SSD | ✅ Works (needs kernel params for suspend) |
| Intel Iris 6100 GPU | ✅ Works (i915) |
| HDMI out | ✅ Works |
| SD card reader | ✅ Works |
| USB-A ports | ✅ Works |
| Keyboard | ✅ Works (fn key behavior configurable) |
| Trackpad | ✅ Works (tap-to-click, gestures) |
| Headphone jack / mic | ✅ Works |
| Fan control | ✅ Works (mbpfan package) |
| Bluetooth | ✅ Works |
| Built-in speakers | ⚠️ Needs DKMS audio driver |
| WiFi (BCM43602) | ⚠️ Needs RPM Fusion proprietary driver |
| FaceTime HD camera | ⚠️ Needs DKMS driver + firmware |
| Suspend / resume | ⚠️ Needs kernel parameters |
| MagSafe charge LED | ❌ Always off in Linux |
| Thunderbolt 2 protocol | ❌ Not fully supported |
| H.264 hardware decode | ⚠️ Needs codec swap |

---

## Prerequisites

- A USB drive, **8 GB or larger**
- Temporary internet for the MacBook during post-install setup — **WiFi won't work immediately**. Use one of:
  - Android phone via USB tethering (easiest — Linux detects it as ethernet automatically)
  - iPhone via USB tethering (requires `ipheth` driver — Android is simpler)
  - USB-to-Ethernet adapter
- A second computer (Mac, Linux, or Windows) to create the bootable USB

---

## Step 0 — Check Battery Health Before You Begin

A 2015 MacBook battery has a rated lifespan of **1000 charge cycles**. Before investing time in a full Linux setup, confirm the battery is worth keeping — a degraded battery is cheap and easy to replace now, far harder to deal with after the fact.

There are three ways to check, ordered by when you can do them.

### Option A — From macOS (most detailed — do this before wiping)

Open Terminal in macOS and run:

```bash
system_profiler SPPowerDataType | grep -E "Cycle Count|Condition|Maximum Capacity|Full Charge"
```

Or open **Apple menu → About This Mac → System Report → Power**. Look for:

| Field | Healthy value |
|---|---|
| Cycle Count | Under 1000 |
| Condition | Normal |
| Maximum Capacity | Above ~80% |

**Condition meanings:**
- `Normal` — battery is healthy
- `Replace Soon` — capacity is declining, plan for replacement
- `Replace Now` / `Service Battery` — replace before or immediately after install

> If you see anything other than `Normal`, order a replacement battery now. The Early 2015 A1502 uses the **A1582** battery (the 2013/2014 A1502 uses the A1493 — different part). iFixit sells them with the required pentalobe and tri-wing screwdrivers included. Replacement is straightforward (about 20 minutes).

**Check for battery swelling before you open the case.** A swollen battery on this model pushes upward against the trackpad from below, which causes symptoms that look like separate hardware failures: random reboots, unresponsive keyboard, and an erratic or non-tracking trackpad — all at once. If you're experiencing any of these before install and suspect a software or driver problem, check the battery first. Turn the machine over: if the bottom case is bowing or the trackpad has unusual resistance, the battery is swollen and should be replaced before continuing.

---

### Option B — Apple Diagnostics (no OS needed)

Hold **`D`** immediately at power-on (before the chime fades). Apple's built-in hardware test runs automatically.

A failing battery will produce error code **`PPT004`** or similar. This is a pass/fail check only — no percentage or cycle count. Use Option A for real detail.

---

### Option C — From the Fedora Live USB (after booting, before installing)

If macOS is already gone, boot the Fedora USB (see Step 4) and run from the live environment before clicking "Install to Hard Drive":

```bash
upower -i $(upower -e | grep battery)
```

Look at:
- `energy-full` vs `energy-full-design` — ratio is your health percentage
- `charge-cycles` — number of full cycles used

For raw numbers and a calculated health percentage:

```bash
# Health percentage
FULL=$(cat /sys/class/power_supply/BAT0/charge_full)
DESIGN=$(cat /sys/class/power_supply/BAT0/charge_full_design)
echo "Battery health: $(awk "BEGIN {printf \"%.1f%%\", ($FULL/$DESIGN)*100}")"

# Cycle count
cat /sys/class/power_supply/BAT0/cycle_count
```

If health is below ~80%, order the **A1582** battery before or alongside proceeding with this guide. The install will work fine — this is just about whether the hardware is worth the effort.

---

## Before You Wipe: Update the Mac Firmware

Apple ships this Mac's firmware (EFI boot ROM, SMC, and the Apple SSD's firmware) **only inside macOS updates**. Linux's firmware updater (`fwupd` / LVFS) has no Apple firmware, so once macOS is erased the firmware stays at whatever version it was. Update it first:

1. In macOS, open **Software Update** and install everything up to the last macOS this model supports, **macOS Monterey 12.7.x**, plus any remaining security updates. Keep the charger connected; the firmware is flashed during the restart, which may show a progress bar or a long black screen. Don't interrupt it.
2. Record the versions afterwards:
   ```bash
   system_profiler SPHardwareDataType | grep -E "Model Identifier|System Firmware Version|OS Loader Version|SMC Version"
   ```
   The model should read `MacBookPro12,1`. Run Software Update again until it reports nothing left, then note the System Firmware Version (Boot ROM).
3. Check the firmware against Apple's known-good version:
   ```bash
   /usr/libexec/firmwarecheckers/eficheck/eficheck --integrity-check
   ```
   It should report no changes.

**After Fedora is installed** you can still read the version: `sudo dmidecode -s bios-version` (it should match what you noted). Running `fwupdmgr refresh && fwupdmgr get-updates` is still worth it for other devices such as USB docks, but it won't offer Mac firmware.

**If macOS is already erased:** start Internet Recovery (hold **Command+Option+R** at power-on), install Monterey onto an **external USB drive**, boot it, and run Software Update there. The firmware updates still apply to the Mac itself. Then erase the external drive.

---

## Before You Wipe — Deauthorize Apple ID

If you have an Apple ID signed in on this Mac, deauthorize it **before** erasing the drive. macOS ties purchases and iCloud data to hardware authorizations, and once the drive is wiped you cannot do this retroactively.

In macOS:
1. **Apple menu → System Preferences → Apple ID → Overview → Sign Out** — this deregisters the machine from iCloud, Find My Mac, and iMessage
2. **iTunes / Music → Account → Deauthorize This Computer** — frees one of your 5 device slots for Apple purchases

If you skip this, your Apple ID is effectively still tied to the hardware by serial number until you sign in on another device and remove it from account.apple.com. It's not a blocker — just easier to do now.

---

## Step 1 — Download Fedora

Download the latest **Fedora Workstation** ISO from [fedoraproject.org](https://fedoraproject.org/workstation/download/).

As of this writing the current version is **Fedora Workstation 45** (~2.7 GB).

Verify the checksum after download:
```bash
# On macOS
shasum -a 256 Fedora-Workstation-Live-45-*.x86_64.iso
# Compare against the CHECKSUM file from the Fedora download page
```

---

## Step 2 — Create the Bootable USB

### On macOS

```bash
# List disks to find your USB drive (look for the size matching your drive)
diskutil list

# Unmount the USB (replace N with your disk number)
diskutil unmountDisk /dev/diskN

# Write the ISO — use /dev/rdiskN (raw) for speed, it's ~6× faster
sudo dd if=Fedora-Workstation-Live-45-*.x86_64.iso \
        of=/dev/rdiskN \
        bs=1m \
        status=progress

# Eject when done
diskutil eject /dev/diskN
```

> ⚠️ **Double-check the disk number** before running `dd`. Writing to the wrong disk is unrecoverable.

**GUI alternative:** Download [Fedora Media Writer](https://fedoraproject.org/en/workstation/download/) for macOS and use the "Custom image" option.

### On Linux

```bash
# Find your USB device
lsblk

# Write ISO (replace sdX with your USB device — NOT a partition like sdX1)
sudo dd if=Fedora-Workstation-Live-45-*.x86_64.iso \
        of=/dev/sdX \
        bs=4M \
        status=progress \
        conv=fsync
```

---

## Step 3 — Install rEFInd (Do This Before Wiping macOS)

Apple's EFI implementation is quirky. Without rEFInd, GRUB will likely fail to present a boot menu after install, leaving you unable to boot. Install rEFInd **from macOS** before you wipe it.

1. Download the rEFInd binary ZIP from [rodsbooks.com/refind/getting.html](https://www.rodsbooks.com/refind/getting.html)
2. Unzip it to your Desktop
3. Open **System Preferences → Security & Privacy → Privacy** and temporarily allow apps from anywhere, OR disable SIP:
   - Restart, hold `Cmd+R` to enter macOS Recovery
   - Open Terminal in Recovery
   - Run: `csrutil disable`
   - Reboot back into macOS
4. Open Terminal in macOS and run:
   ```bash
   cd ~/Desktop/refind-bin-*/
   ./refind-install
   ```
5. Reboot — you should see the rEFInd boot picker with a graphical menu

rEFInd auto-detects EFI bootloaders. After Fedora is installed, it will appear in the rEFInd menu automatically.

---

## Step 4 — Boot the Live USB

1. Plug in your USB drive
2. Power on (or restart) the MacBook
3. Immediately hold the **Option (⌥)** key
4. When the boot picker appears, select **EFI Boot** (the orange drive icon)
5. At the GRUB menu, select **"Start Fedora-Workstation-Live"**

If the screen goes black after selecting the live environment, press `e` at the GRUB menu and add `nomodeset` to the kernel line temporarily to get in. This is usually not needed on the A1502 (Intel GPU only), but noted just in case.

---

## Step 5 — Install Fedora

> **Test before you commit.** The live environment is a fully running Fedora install. Before clicking "Install to Hard Drive," spend 5–10 minutes using it — open a terminal, check that the keyboard and trackpad feel right, confirm the display looks normal. This costs nothing and rules out a hardware problem before the drive is wiped.

1. Click **Install to Hard Drive** from the live desktop
2. Select your language and keyboard layout
3. Under **Installation Destination**, select the internal SSD
4. Choose **"Automatic"** partitioning — Anaconda will create:
   - 512 MB EFI partition (FAT32)
   - 1 GB `/boot` (ext4)
   - 8 GB swap
   - Remaining space as root (Btrfs — keep the default)

   > Fedora defaults to **Btrfs** for root. Keep it — it gives you automatic snapshots and rollback capability, and it's well-tested in Fedora.

5. Click **"Reclaim Space"** and confirm you want to wipe the drive (this is permanent — macOS will be gone)
6. Set up your user account and begin installation
7. Reboot when prompted, remove the USB when asked

---

## Step 6 — First Boot & Getting Online

After reboot, rEFInd should show a Fedora entry — select it.

You will not have WiFi yet. Connect your Android phone via USB and enable **USB tethering** (Settings → Network & Internet → Hotspot & Tethering → USB Tethering). Linux detects it as an ethernet interface automatically — no driver install needed.

Confirm you have internet:
```bash
ping -c 3 fedoraproject.org
```

---

## Step 7 — WiFi: Broadcom BCM43602

The BCM43602 uses the `brcmfmac` driver in mainline Linux, but 5 GHz is unreliable. The proprietary `akmod-wl` driver from RPM Fusion gives full dual-band operation.

### Identify the chip

```bash
lspci -vnn | grep -i network
# Expected: Network controller [0280]: Broadcom Inc. BCM43602 802.11ac [14e4:43ba]
```

### Install RPM Fusion and the driver

```bash
# Enable RPM Fusion (nonfree)
sudo dnf install \
  https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm

# Install the Broadcom driver and kernel headers
sudo dnf install akmod-wl kernel-devel-$(uname -r)

# Wait for the kernel module to build (~1–2 min)
sudo akmods --force
```

### Blacklist conflicting open-source drivers

```bash
sudo tee /etc/modprobe.d/broadcom-wl.conf << 'EOF'
blacklist b43
blacklist b43legacy
blacklist brcmsmac
blacklist brcmfmac
blacklist ssb
blacklist bcma
blacklist bcm43xx
EOF
```

### Load wl at boot

```bash
echo "wl" | sudo tee /etc/modules-load.d/wl.conf
sudo reboot
```

After reboot, WiFi should appear in GNOME's network menu. If wl is built but WiFi still doesn't appear:
```bash
sudo modprobe wl
```

### Fix MAC address randomization (prevents reconnection failures)

```bash
sudo tee /etc/NetworkManager/conf.d/wifi-rand-mac.conf << 'EOF'
[device]
wifi.scan-rand-mac-address=no
[connection]
wifi.cloned-mac-address=permanent
EOF
sudo systemctl restart NetworkManager
```

### "Can see networks but authentication always fails" (kernel 6.10+ wpa_supplicant conflict)

As of kernel 6.10, `wpa_supplicant` conflicts with this Broadcom chip — you can see SSIDs but every connection attempt fails as if the password is wrong (even when it isn't). The fix is switching NetworkManager's WiFi backend to `iwd`:

```bash
sudo dnf install iwd

# Stop and permanently disable wpa_supplicant
sudo systemctl stop wpa_supplicant
sudo systemctl mask wpa_supplicant

# Tell NetworkManager to use iwd instead
sudo tee /etc/NetworkManager/conf.d/wifi-backend.conf << 'EOF'
[device]
wifi.backend=iwd
EOF

sudo systemctl enable iwd.service
sudo reboot
```

If WiFi breaks again after a subsequent reboot, the mask may not have fully taken. Run the `systemctl mask` and backend config steps again and reboot once more.

---

### 5 GHz / WPA3 fix (if 5 GHz networks don't appear after connecting)

```bash
# For a specific network:
nmcli connection modify "YourNetworkName" wifi-sec.key-mgmt wpa-psk wifi-sec.pmf disable
nmcli connection up "YourNetworkName"
```

---

## Step 8 — Audio: Built-in Speakers

Headphone jack and microphone work immediately. **Built-in speakers do not** — the CS8409 codec bridges to a MAX98706 amplifier that needs an out-of-tree driver.

```bash
# Install build dependencies
sudo dnf install git gcc kernel-devel make patch wget dkms

# Clone and install the driver
git clone https://github.com/davidjo/snd_hda_macbookpro.git
cd snd_hda_macbookpro/

# -i flag installs via DKMS so it rebuilds automatically on kernel updates
sudo ./install.cirrus.driver.sh -i

sudo reboot
```

After reboot, open **Settings → Sound** and select "Built-in Audio" — speakers should now work.

**Optional:** Install **Easy Effects** (from GNOME Software) and load a speaker EQ profile to compensate for the small laptop drivers — the difference is noticeable.

---

## Step 9 — FaceTime HD Camera

The camera on this model is a Broadcom ISP chip (`14e4:1570`) connected over PCIe — it is **not** a USB UVC device and does not work with standard video drivers. It needs the `facetimehd` DKMS driver.

### Install the driver

```bash
sudo dnf install dkms kernel-devel gcc make

git clone --depth 1 https://github.com/patjak/bcwc_pcie.git
sudo cp -r bcwc_pcie /usr/src/facetimehd-0.7.0.1
sudo dkms add facetimehd/0.7.0.1
sudo dkms build facetimehd/0.7.0.1
sudo dkms install facetimehd/0.7.0.1
```

### Download firmware (legal — fetched from Apple's servers)

```bash
git clone --depth 1 https://github.com/patjak/facetimehd-firmware.git
cd facetimehd-firmware
sudo ./facetimehd-firmware-install.sh
```

### Load the module and make it persistent

```bash
sudo modprobe facetimehd
ls /dev/video0   # should appear

echo "facetimehd" | sudo tee /etc/modules-load.d/facetimehd.conf

# Add to initramfs so it loads early
echo 'add_drivers+=" facetimehd "' | sudo tee /etc/dracut.conf.d/facetimehd.conf
sudo dracut --force
```

Test the camera:
```bash
sudo dnf install cheese
cheese
```

---

## Step 10 — Fan Control

```bash
sudo dnf install mbpfan
sudo systemctl enable --now mbpfan
```

`mbpfan` is in the official Fedora repos. It reads from `coretemp` and controls the fan via `applesmc` — both modules load automatically on Apple hardware.

Verify:
```bash
lsmod | grep -e applesmc -e coretemp
systemctl status mbpfan
```

**Optional tuning** — edit `/etc/mbpfan.conf`:
```ini
[general]
min_fan1_speed = 2000
max_fan1_speed = 6200
low_temp = 63
high_temp = 66
max_temp = 86
polling_interval = 7
```

Restart after any config change: `sudo systemctl restart mbpfan`

---

## Step 11 — Keyboard & Trackpad

### Fix fn key behavior

By default, F1–F12 act as special keys (brightness, volume, etc.) without pressing Fn. To flip this so F1–F12 behave as standard function keys by default:

```bash
echo 2 | sudo tee /sys/module/hid_apple/parameters/fnmode
echo 'options hid_apple fnmode=2' | sudo tee /etc/modprobe.d/hid_apple.conf
```

Values: `0` = media keys default, `2` = function keys default.

### Trackpad

Tap-to-click and natural scroll are configurable in **Settings → Mouse & Touchpad**, or via terminal:

```bash
gsettings set org.gnome.desktop.peripherals.touchpad tap-to-click true
gsettings set org.gnome.desktop.peripherals.touchpad natural-scroll true
```

Three-finger gestures work natively via GNOME's libinput integration.

---

## Step 12 — Suspend / Resume & Kernel Parameters

The Apple NVMe controller does not properly reinitialize after suspend without fixes. Apply these kernel parameters:

```bash
sudo grubby --update-kernel=ALL --args="\
  nvme_core.default_ps_max_latency_us=0 \
  nvme.noacpi=1 \
  mem_sleep_default=s2idle \
  acpi_backlight=native \
  video.use_native_backlight=1 \
  i915.enable_dpcd_backlight=1"

sudo reboot

seems broken, undo
sudo grubby --update-kernel=ALL --remove-args="\ nvme_core.default_ps_max_latency_us=0 nvme.noacpi=1 mem_sleep_default=s2idle acpi_backlight=native video.use_native_backlight=1 i915.enable_dpcd_backlight=1"
```

These parameters:
- `nvme_core.default_ps_max_latency_us=0` + `nvme.noacpi=1` — fix NVMe wake-from-sleep
- `mem_sleep_default=s2idle` — use the most compatible suspend mode
- `acpi_backlight=native` + `video.use_native_backlight=1` + `i915.enable_dpcd_backlight=1` — fix brightness controls

### Fix spurious wakeups (lid close immediately waking)

```bash
sudo tee /etc/systemd/system/suspend-fix.service << 'EOF'
[Unit]
Description=Disable LID0 and XHC1 wakeup on suspend
Before=sleep.target

[Service]
Type=oneshot
ExecStart=/bin/sh -c "echo LID0 > /proc/acpi/wakeup; echo XHC1 > /proc/acpi/wakeup"
RemainAfterExit=yes

[Install]
WantedBy=sleep.target
EOF

sudo systemctl enable suspend-fix.service
```

---

## Step 13 — Screen & Keyboard Backlight

**Screen brightness:** `Fn+F1` / `Fn+F2` work after the kernel parameters from Step 12 are applied.

**Keyboard backlight:**
```bash
sudo dnf install brightnessctl
brightnessctl -d "smc::kbd_backlight" set 50%
brightnessctl -d "smc::kbd_backlight" set 0    # off
```

---

## Step 14 — Power Management (Optional but Recommended)

Fedora ships `power-profiles-daemon` by default. If you want TLP for more granular battery control, replace it:

```bash
sudo dnf remove power-profiles-daemon
sudo dnf install tlp tlp-rdw
sudo systemctl enable --now tlp
```

TLP works automatically after installation with good defaults. Run `sudo tlp-stat` to view current power state.

---

## Step 14b: Fast Boot (Optional)

The goal: power button to login screen as fast as this Mac allows. On this guide's setup the boot runs through four stages, and each can add dead time:

**Apple firmware → rEFInd → GRUB → Fedora (kernel, then services)**

Measure first and after, so you know what each change bought:

```bash
systemd-analyze                     # time in kernel and userspace (Apple's firmware may not report its share)
systemd-analyze blame | head -n 10  # slowest services first
```

### 1. Apple firmware: stop it looking for macOS

With macOS gone, the firmware can sit on a blank screen for 15 to 30 seconds looking for the old startup disk before it hands over.

- Check the boot order from Fedora. rEFInd (or Fedora, if you later drop rEFInd) should be first:

  ```bash
  sudo efibootmgr                     # shows BootOrder and the entries
  sudo efibootmgr -o XXXX,YYYY        # set the order, using the numbers it listed
  ```

- If it still pauses: hold **Option** at power-on, highlight the rEFInd (or "EFI Boot") entry, and press **Control+Enter**. That makes it the permanent startup disk. Doing it from macOS Recovery with `bless` works too.
- Do not reset NVRAM (Command+Option+P+R) afterwards: it clears this boot order and brings the delay back.

### 2. rEFInd: shorten its picker

rEFInd shows its own menu with a countdown (20 seconds unless changed), which is usually the biggest single delay. Edit its config on the EFI partition:

```bash
sudo nano /boot/efi/EFI/refind/refind.conf
```

- `timeout 1` waits one second; `timeout -1` boots the default at once, and holding a key at power-on still brings up the menu.
- `default_selection "Fedora"` (any word from the Fedora entry's name) so the right entry is the default.

### 3. GRUB: cut its countdown

Fedora's GRUB waits 5 seconds on the kernel list.

```bash
sudo nano /etc/default/grub         # change GRUB_TIMEOUT=5 to GRUB_TIMEOUT=1
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

Keep it at **1**, not 0, on this Mac: if a kernel update breaks the Broadcom `wl` driver (Step 7) or the camera module (Step 9), that one second is the chance to pick the previous kernel. (With the JetKVM attached, the key can be pressed remotely.)

### 4. Fedora: don't wait for Wi-Fi

Boot can stall waiting for the network before the login screen. Unless something at startup needs the network (NFS or SMB mounts), Wi-Fi can connect in the background instead:

```bash
sudo systemctl disable NetworkManager-wait-online.service
```

### 5. Trim what `systemd-analyze blame` shows

Common ones on a laptop, safe to turn off if you don't use them:

```bash
sudo systemctl disable --now ModemManager.service   # cellular modems: this Mac has none
sudo systemctl disable --now cups.service           # printing: only if you never print
```

Optional and minor: cap the journal in `/etc/systemd/journald.conf` with `SystemMaxUse=50M`. It keeps logs small; the effect on boot time is small.

**What to expect:** the internal SSD is a fast PCIe drive (on this 2015 model it is AHCI, not NVMe), so roughly 8 to 12 seconds from GRUB to the login screen is a reasonable target. Record the `systemd-analyze` numbers before and after in the checklist below.

Sources: [Fedora: GRUB timeout](https://discussion.fedoraproject.org/t/after-the-last-update-grub-timeout-was-set-to-5-seconds/90538), [Fedora: NetworkManager-wait-online holds up boot](https://discussion.fedoraproject.org/t/networkmanager-wait-online-service-holds-up-boot/172609), [Fedora: slow boot, NetworkManager and plocate](https://discussion.fedoraproject.org/t/slow-boot-network-manager-and-plocate/179850), [Thomas-Krenn: reducing boot time with GRUB_TIMEOUT](https://www.thomas-krenn.com/en/wiki/Reduction_of_Linux_boot_time_-_Adjust_GRUB_TIMEOUT), [Defaults that slow down Linux boot](https://www.grzegorzdrozd.pl/2026/05/defaults-that-slow-down-linux-boot/), [Fedora boot time](https://www.slavisa-jovanovic.com/post/fedora-boottime/).

---

## Step 15 — Hardware Video Decode

Intel Iris 6100 supports hardware-accelerated H.264. Fedora ships a driver that doesn't expose the right VA-API for this GPU. Fix it:

```bash
# Enable RPM Fusion free (if not already done)
sudo dnf install \
  https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm

# Swap the driver
sudo dnf remove libva-intel-media-driver
sudo dnf install libva-intel-driver libavcodec-freeworld
```

> **To do:** this GPU decodes only H.264 in hardware, and YouTube sends VP9 or AV1 by default. See [To Do: enhanced-h264ify](#to-do).

---

## Step 16 — Bluetooth

Bluetooth uses the same BCM43602 chip. With `akmod-wl` blacklisting `brcmfmac`, Bluetooth continues to work through the `btusb` driver independently.

Verify it's working:
```bash
rfkill list
systemctl status bluetooth
```

If Bluetooth is soft-blocked: `rfkill unblock bluetooth`

Pairing works normally via **Settings → Bluetooth**.

---

## Verification Checklist

After completing all steps, verify each component:

```bash
# Battery health
FULL=$(cat /sys/class/power_supply/BAT0/charge_full)
DESIGN=$(cat /sys/class/power_supply/BAT0/charge_full_design)
echo "Battery health: $(awk "BEGIN {printf \"%.1f%%\", ($FULL/$DESIGN)*100}")"
cat /sys/class/power_supply/BAT0/cycle_count   # cycles used

# WiFi
nmcli device status

# Audio (speakers)
paplay /usr/share/sounds/freedesktop/stereo/complete.oga

# Camera
ls /dev/video0
ffmpeg -f v4l2 -i /dev/video0 -vframes 1 /tmp/test.jpg && echo "Camera OK"

# Fan control
systemctl status mbpfan
cat /sys/devices/platform/applesmc.768/fan1_input   # should show RPM

# Keyboard backlight
brightnessctl -d "smc::kbd_backlight" g

# Suspend (test)
systemctl suspend
# Wake with power button — should resume within a few seconds

# Hardware video decode
vainfo | grep H264
```

---

## Troubleshooting

**GRUB doesn't appear after install / boots to black screen**
rEFInd was not installed before wiping macOS. Boot from the live USB, chroot into the installed system, and run `grub2-install` targeting the EFI partition. Or reinstall rEFInd from a live environment.

**WiFi shows in network list but can't connect**
Run `sudo modprobe wl` and check `dmesg | grep wl` for errors. Ensure all conflicting modules are blacklisted per Step 7.

**No sound from speakers after audio driver install**
In **Settings → Sound → Output**, make sure "Built-in Audio" with "Analog Stereo Output" or "Speaker" is selected, not headphones.

**Screen goes black on lid close but doesn't sleep**
Recheck the suspend-fix service is enabled: `systemctl is-enabled suspend-fix.service`

**Camera not found at /dev/video0**
Run `sudo modprobe facetimehd` and check `dmesg | tail -30` for firmware load errors. Confirm firmware files are in `/usr/lib/firmware/facetimehd/`.

**Fn keys not working as expected**
Confirm `fnmode` setting persisted: `cat /sys/module/hid_apple/parameters/fnmode`

---

## Step 17 — Desktop Customization (macOS-like GNOME)

Fedora Workstation ships GNOME, which is already the closest Linux desktop to macOS — minimal window chrome, gesture-driven, clean app launcher. These steps bring it closer visually and behaviorally.

### Install tools

```bash
sudo dnf install gnome-tweaks gnome-extensions-app

# Inter font (closest free equivalent to macOS San Francisco)
sudo dnf install rsms-inter-fonts

# Flameshot (macOS-style screenshot with annotation)
sudo dnf install flameshot
```

### Install WhiteSur theme and icons

```bash
# Download WhiteSur GTK theme
git clone https://github.com/vinceliuice/WhiteSur-gtk-theme.git /tmp/WhiteSur-gtk-theme
cd /tmp/WhiteSur-gtk-theme && ./install.sh

# Download WhiteSur icon theme
git clone https://github.com/vinceliuice/WhiteSur-icon-theme.git /tmp/WhiteSur-icon-theme
cd /tmp/WhiteSur-icon-theme && ./install.sh
```

### Install GNOME extensions

```bash
# Install extension manager CLI helper
sudo dnf install gnome-shell-extension-tool

# Dash-to-Dock (persistent Mac-style dock at the bottom)
sudo dnf install gnome-shell-extension-dash-to-dock

# AppIndicator (system tray in top bar)
sudo dnf install gnome-shell-extension-appindicator

# Enable extensions
gnome-extensions enable dash-to-dock@micxgx.gmail.com
gnome-extensions enable appindicatorsupport@rgcjonas.gmail.com
```

> Some extensions require a GNOME Shell restart: press `Alt+F2`, type `r`, press Enter (X11 only). On Wayland, log out and back in.

### Apply theme and fonts

```bash
# Set GTK theme
gsettings set org.gnome.desktop.interface gtk-theme 'WhiteSur-Light'

# Set icon theme
gsettings set org.gnome.desktop.interface icon-theme 'WhiteSur'

# Set font
gsettings set org.gnome.desktop.interface font-name 'Inter 11'
gsettings set org.gnome.desktop.interface document-font-name 'Inter 11'
gsettings set org.gnome.desktop.interface monospace-font-name 'Source Code Pro 10'
```

### Configure Dash-to-Dock (Mac-like behavior)

```bash
# Position at bottom, auto-hide, Mac-style click behavior
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'BOTTOM'
gsettings set org.gnome.shell.extensions.dash-to-dock autohide true
gsettings set org.gnome.shell.extensions.dash-to-dock intellihide true
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 48
gsettings set org.gnome.shell.extensions.dash-to-dock click-action 'minimize-or-previews'
gsettings set org.gnome.shell.extensions.dash-to-dock show-trash false
```

### Miscellaneous tweaks

```bash
# Show battery percentage
gsettings set org.gnome.desktop.interface show-battery-percentage true

# Enable tap-to-click and natural scroll (if not already set)
gsettings set org.gnome.desktop.peripherals.touchpad tap-to-click true
gsettings set org.gnome.desktop.peripherals.touchpad natural-scroll true

# Workspaces on all monitors (like macOS Spaces)
gsettings set org.gnome.mutter workspaces-only-on-primary false

# Button layout: close/minimize/maximize on left, Mac-style
gsettings set org.gnome.desktop.wm.preferences button-layout 'close,minimize,maximize:'
```

---

## Step 18 — Applications & Home Lab Connectivity

### Tailscale (most important — joins your home lab overlay network)

Your home lab runs a Tailscale overlay (`taild799e.ts.net`). Once the MacBook joins as a node, every device — Proxmox, NASes, Mac mini, Home Assistant — is reachable by Tailscale hostname from anywhere, without VPN config or port forwarding.

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo systemctl enable --now tailscaled
sudo tailscale up
```

A browser window opens to authenticate. After that, `tailscale status` shows all your nodes.

---

### Remmina — Remote Desktop / Screen Sharing client

Remmina handles VNC (Mac mini Screen Sharing), RDP, and SSH in one app with saved connection profiles.

```bash
sudo dnf install remmina remmina-plugins-vnc remmina-plugins-rdp
```

To connect to the Mac mini via Screen Sharing:
- Protocol: **VNC**
- Server: `mac-mini-hostname.taild799e.ts.net` (or LAN IP)
- Port: `5900`
- Use the macOS Screen Sharing password set in **System Settings → Sharing → Screen Sharing**

JetKVM requires no install — access it via browser at its LAN or Tailscale IP.

---

### Claude Code

```bash
# Install Node.js first (required)
sudo dnf install nodejs npm

# Install Claude Code
npm install -g @anthropic-ai/claude-code

# Verify
claude --version
```

Claude Code in a terminal on the MacBook can SSH into Proxmox, manage LXC containers, interact with Home Assistant, and control the Mac mini — same as on your current Mac.

---

### Media Applications

```bash
# Enable Flatpak (Fedora Workstation has this by default, but confirm)
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo

# Spotify
flatpak install flathub com.spotify.Client

# Jellyfin Media Player (better than browser for transcoding negotiation)
flatpak install flathub com.github.iwalton3.jellyfin-media-player

# Chromium (better YouTube codec support than Firefox on Fedora)
sudo dnf install chromium
```

> **YouTube note:** Step 15 already installs `libavcodec-freeworld` which enables hardware-accelerated H.264 decode. Combined with Chromium, YouTube 4K playback works well on the Intel Iris 6100.

---

### Codec extras for media playback

```bash
# Full multimedia codec support (MP3, AAC, FLAC, various video formats)
sudo dnf install \
  gstreamer1-plugins-good \
  gstreamer1-plugins-bad-free \
  gstreamer1-plugin-openh264 \
  ffmpeg
```

---

## Step 19 — iCloud Contacts & Calendar

GNOME has native CardDAV (contacts) and CalDAV (calendar) support. You can sync your iCloud contacts and calendar directly — no browser required.

### Prerequisites: generate an app-specific password

Apple requires an app-specific password when 2FA is enabled (which it almost certainly is). Generate one at **appleid.apple.com → Sign-In and Security → App-Specific Passwords**. You'll use this instead of your Apple ID password below.

### iCloud Calendar (CalDAV)

```bash
# Install GNOME Calendar if not already present
sudo dnf install gnome-calendar
```

Then in **Settings → Online Accounts → Add Account**, there is no iCloud option by default. Add it manually via GNOME Calendar or Thunderbird (see below).

**Manual CalDAV setup in Thunderbird (recommended — most reliable):**

```bash
sudo dnf install thunderbird
```

In Thunderbird → Calendar → New Calendar → On the Network → CalDAV:
- URL: `https://caldav.icloud.com`
- Username: your Apple ID email
- Password: the app-specific password generated above

Thunderbird will auto-discover your iCloud calendars. They sync bidirectionally — events you add on the MacBook appear on your iPhone and Mac mini.

### iCloud Contacts (CardDAV)

```bash
# GNOME Contacts reads from CardDAV sources
sudo dnf install gnome-contacts
```

GNOME Contacts doesn't have a built-in CardDAV setup UI. Use Thunderbird (which handles both):

In Thunderbird → Address Book → New Address Book → CardDAV:
- URL: `https://carddav.icloud.com`
- Username: your Apple ID email
- Password: app-specific password

Or add it via the terminal with **vdirsyncer** for a command-line sync approach:

```bash
pip install vdirsyncer

# Configure ~/.config/vdirsyncer/config
cat > ~/.config/vdirsyncer/config << 'EOF'
[general]
status_path = "~/.local/share/vdirsyncer/status/"

[pair icloud_contacts]
a = "icloud_contacts_local"
b = "icloud_contacts_remote"
collections = ["from b"]
conflict_resolution = "b wins"

[storage icloud_contacts_local]
type = "filesystem"
path = "~/.local/share/contacts/"
fileext = ".vcf"

[storage icloud_contacts_remote]
type = "carddav"
url = "https://carddav.icloud.com"
username = "your@apple.id"
password = "your-app-specific-password"
EOF

vdirsyncer discover icloud_contacts
vdirsyncer sync icloud_contacts
```

### iCloud Mail (IMAP)

iCloud Mail works with any standard IMAP client:

| Setting | Value |
|---|---|
| IMAP server | `imap.mail.me.com` |
| IMAP port | `993` (SSL) |
| SMTP server | `smtp.mail.me.com` |
| SMTP port | `587` (STARTTLS) |
| Username | your full iCloud email |
| Password | app-specific password |

Add this in Thunderbird's account setup and it works like any other IMAP account.

---

## Remote Access Setup (SSH for Assisted Install)

If you want to SSH into the Fedora machine from another computer to run the post-install steps remotely (e.g., via Claude Code), do this immediately after first boot:

```bash
# 1. Enable SSH server
sudo systemctl enable --now sshd

# 2. Find your IP address
ip addr show | grep 'inet '

# 3. Set a root password (Fedora locks root by default)
sudo passwd root

# 4. Allow root SSH login temporarily
sudo sed -i 's/#PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
sudo systemctl restart sshd
```

Then from your other machine, copy your SSH public key over:
```bash
ssh-copy-id root@<fedora-ip>
```

After that you can SSH in as root and run all remaining steps remotely.

### Cleanup — disable root SSH when done

Once the install is complete, lock root SSH back down:

```bash
sudo sed -i 's/PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config
sudo systemctl restart sshd
```

This is safe to do after `ssh-copy-id` since your regular user can still SSH in and use `sudo`.

---


### Keep mac running with lid closed


Yes, you can keep a 13-inch MacBook Pro (A1502) running with the lid closed, though the exact method depends on whether you are running macOS or Linux (such as Fedora).

On Linux (Fedora / GNOME)

Because you are likely using Linux on your A1502, you can override the lid-close sleep behavior via systemd-logind so it stays awake even without an external monitor or power cable attached:
1. Open a terminal and edit the logind configuration file:bash
sudo nano /etc/systemd/logind.conf
Use code with caution.
2. Find the following lines, uncomment them (remove the #), and set them to ignore:ini
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
Use code with caution.
3. Save the file (Ctrl+O, Enter, Ctrl+X) and apply the changes (note: this will log you out of your current desktop session):bash
sudo systemctl restart systemd-logind
Use code with caution.
(Tip: If you use GNOME Tweaks, you can also toggle off "Suspend when laptop lid is closed" under the General tab, though editing logind.conf works reliably at the system level even when no external display is plugged in.)

On macOS (Clamshell Mode)

If you are booting into macOS, Apple restricts lid-closed operation to Clamshell Mode, which requires three conditions to be met simultaneously:
• Power: Connected to a MagSafe 2 power adapter.
• Display: Connected to an external monitor.
• Peripherals: Connected to an external keyboard and mouse/trackpad (USB or Bluetooth).
(If you want to run macOS with the lid closed on battery or without an external monitor, you will need a third-party utility like Amphetamine or the terminal command sudo pmset -a disablesleep 1—just remember to re-enable sleep afterward so it doesn't overheat in a bag.)

Thermal Caveat

The A1502 pulls intake air through the side vents and exhausts heat out the rear hinge vent, while also dissipating some heat through the aluminum keyboard deck. Under light loads (SSH, headless server tasks, audio playback), running with the lid closed is completely fine, though heavy sustained CPU loads will cause the fans to spin up faster than usual.
Are you planning to use the A1502 headless on battery or docked to an external monitor? Let me know if you also want help configuring the screen backlight to turn off automatically when the lid shuts on Linux.





## To Do

- [ ] **Install [enhanced-h264ify](https://github.com/alextrv/enhanced-h264ify) in the browser** (Chromium and Firefox; MIT licence).
  - **Why:** the Iris 6100 (Broadwell) can hardware-decode H.264 but not VP9 or AV1. YouTube serves VP9 or AV1 by default, so playback falls back to the CPU, which runs hot and spins up the fan. The extension blocks the codecs you choose (VP9 and AV1, maybe VP8), so YouTube serves H.264 and Step 15's VA-API decode is used.
  - **Trade-off:** YouTube only offers H.264 up to 1080p, so 1440p and 4K disappear. That's fine on the 2560x1600 Retina screen for most viewing.
  - **Check it worked:** YouTube "Stats for nerds" should show `avc1` as the codec, and `intel_gpu_top` (package `igt-gpu-tools`) should show Video activity while CPU use stays low.
  - **Then:** correct the YouTube note under Media Applications, which currently says 4K plays well. 4K on YouTube is VP9 or AV1 only, so on this GPU it is decoded by the CPU.

Items from [lakotamm's A1502 Fedora guide](https://github.com/lakotamm/Macbook_Pro_Early_2015_A1502_Linux_Fedora) (Fedora 44, kernel 7.1) not yet covered here:

- [ ] **Fix `suspend-fix.service` (Step 12).** Writing a name to `/proc/acpi/wakeup` *toggles* it, so running the service before every sleep (`WantedBy=sleep.target`) flips LID0 and XHC1 on and off on alternate suspends. Run it once at boot instead (`WantedBy=multi-user.target`), as lakotamm does, and check with `cat /proc/acpi/wakeup` that LID0 shows `*disabled`.
- [ ] **Decide deep sleep vs s2idle (Step 12).** We set `mem_sleep_default=s2idle`; lakotamm uses `deep` on AC and battery (via TLP `MEM_SLEEP_ON_*=deep`) and says deep sleep only works after the LID0 fix. Test both and compare battery drain overnight. With the Broadcom card in deep sleep, the Wi-Fi driver may need reloading after resume.
- [ ] **Tune TLP (Step 14)** from [lakotamm's tlp.conf](https://github.com/lakotamm/Macbook_Pro_Early_2015_A1502_Linux_Fedora/blob/main/tlp.conf): `conservative` governor on battery, `PCIE_ASPM_ON_BAT=powersupersave`, Wi-Fi power saving on battery, sound power saving, and a GPU cap (800 MHz) in the power-saver profile.
- [ ] **Undervolt with [throttled](https://github.com/erpalma/throttled)** using [lakotamm's throttled.conf](https://github.com/lakotamm/Macbook_Pro_Early_2015_A1502_Linux_Fedora/blob/main/throttled.conf): CPU core/cache/uncore -50 mV, GPU -30 mV. Cooler, quieter, longer battery. Back off the values if anything crashes.
- [ ] **Compare mbpfan settings (Step 10)** with [lakotamm's mbpfan.conf](https://github.com/lakotamm/Macbook_Pro_Early_2015_A1502_Linux_Fedora/blob/main/mbpfan.conf) (min 0, max 5000 rpm, 56/70/105 °C, 1 s polling). Set `max_fan1_speed` from `cat /sys/devices/platform/applesmc.768/fan1_max` rather than guessing.
- [ ] **Camera power: [facetimehd-toggle](https://github.com/lakotamm/facetimehd-toggle) (Step 9).** Keeps the FaceTime camera off at boot and before sleep, with a manual on switch, and handles its PCIe ASPM. Without it the CPU can't reach its deep idle states (C6/C7), which costs about 1 to 2 W at idle.
- [ ] **Battery charge limit:** [applesmc-next](https://github.com/netlinux-ai/applesmc-next) (the netlinux-ai fork works with kernel 7.1+) plus the [Battery Health Charging](https://github.com/maniacx/Battery-Health-Charging/) GNOME extension, to stop at e.g. 80% when mostly plugged in.
- [ ] **Speakers (Step 8):** lakotamm reports the built-in speakers working on kernel 7.1 and tunes them with an [Easy Effects](https://github.com/wwmm/easyeffects) profile ([Speakers.json](https://github.com/lakotamm/Macbook_Pro_Early_2015_A1502_Linux_Fedora/blob/main/Speakers.json)). Recheck whether Step 8's out-of-tree driver is still needed on a current kernel, then add the profile.
- [ ] **Measure idle power** with `powertop` and check the CPU reaches C6/C7 (lakotamm: about 5.5 W idle, 8 W office work once it does).
- [ ] **Consider running the display at 1080p** (scaled) if GNOME drops frames at 2560x1600; lakotamm found it smoother and better on battery.
- [ ] **Optional hardware swaps** (lakotamm did both): a third-party NVMe SSD with an adapter (the Apple SSD's lack of link power management blocks C6/C7) and an Intel AX210 Wi-Fi card with an adapter (replaces the Broadcom BCM43602 and all of Step 7).
- [ ] **Firmware up to date?** Follow [Before You Wipe: Update the Mac Firmware](#before-you-wipe-update-the-mac-firmware) and record the Boot ROM, OS Loader and SMC versions here.
- [ ] **Optional, not recommended by default:** `mitigations=off` for a few percent more speed, at the cost of CPU security protections.

Items from [vitaliebumbu's Fedora 44 guide](https://github.com/vitaliebumbu/fedora-macbook-pro-2015). It is for the **15-inch** Mid-2015 (MacBookPro11,4, Haswell), so check each against our 13-inch MacBookPro12,1 first. Its fan, charger, audio EQ and GRUB notes don't carry over. These do:

- [ ] **Fix the `fnmode` values in Step 11.** The kernel's `hid_apple` values are `0` = Fn disabled, `1` = media keys by default (Fn for F1-F12), `2` = F1-F12 by default (Fn for media), `3` = auto. Our "0 = media keys default" is wrong; use `1` for macOS-like behaviour (vitaliebumbu's [hid_apple.conf](https://github.com/vitaliebumbu/fedora-macbook-pro-2015/blob/main/keyboard/hid_apple.conf)) and rebuild the initramfs.
- [ ] **Fix the Bluetooth note in Step 16.** The BCM43602 is Wi-Fi only; Bluetooth is a separate Broadcom USB device (`lsusb` shows Apple `05ac:82xx`) on `btusb`. If Bluetooth is sometimes missing after boot, use their [delayed `btusb` load](https://github.com/vitaliebumbu/fedora-macbook-pro-2015/blob/main/docs/bluetooth-and-boot.md) (blacklist early load, autosuspend off, load 15 s after login) with our own USB path.
- [ ] **Wi-Fi power saving off (Step 7).** Their BCM43602 lost all networks in the Power Saver profile; fixed with NetworkManager `wifi.powersave=2` ([snippet](https://github.com/vitaliebumbu/fedora-macbook-pro-2015/blob/main/wifi/90-macbook-wifi-powersave.conf)) and a TuneD power-saver profile that keeps Wi-Fi power saving off. Note: they run the open `brcmfmac` driver, not `wl`; worth retesting `brcmfmac` on a current kernel before installing `akmod-wl`.
- [ ] **Camera (Step 9): use their patched driver and sleep service.** Their [facetimehd fork](https://github.com/vitaliebumbu/fedora-macbook-pro-2015/tree/main/camera) fixes frozen frames and was verified via DKMS on kernel 7.2 (60 frames at 30 fps); upstream `bcwc_pcie` may not build on 7.x. Add `facetimehd-unload.service` (unload before sleep, reload after). Combine with facetimehd-toggle above.
- [ ] **SD card reader random disconnects** (Apple `05ac:8406`): repeated USB reconnects caused connect/disconnect sounds. Their [udev rule + script](https://github.com/vitaliebumbu/fedora-macbook-pro-2015/blob/main/docs/cardreader.md) turn off USB3 link power saving on that one port. Check `journalctl -k | grep -i "usb.*disconnect"` first.
- [ ] **macOS screenshot shortcuts** for Step 17: Command+Shift+3 (screen), +4 / +5 (selection), +Option+4 (window). [install.sh](https://github.com/vitaliebumbu/fedora-macbook-pro-2015/blob/main/screenshots/install.sh).
- [ ] **Vitals GNOME extension** (Step 17): temperatures, fan speed and power in the top bar. Useful while tuning fans and undervolting. [Their settings](https://github.com/vitaliebumbu/fedora-macbook-pro-2015/blob/main/docs/vitals.md).
- [ ] **mpv with hardware decoding** for local video ([mpv.conf](https://github.com/vitaliebumbu/fedora-macbook-pro-2015/blob/main/mpv/mpv.conf)), to use Step 15's H.264 decode outside the browser.
- [ ] **Optional:** slower two-finger scrolling with [gascroll](https://github.com/vitaliebumbu/fedora-macbook-pro-2015/blob/main/docs/touchpad.md) if scrolling feels too fast; lid-suspend policy and idle timeouts ([suspend.md](https://github.com/vitaliebumbu/fedora-macbook-pro-2015/blob/main/docs/suspend.md)); MagSafe plug/unplug chime ([power-chime](https://github.com/vitaliebumbu/fedora-macbook-pro-2015/tree/main/audio/power-chime)); automatic cache cleanup timers ([storage.md](https://github.com/vitaliebumbu/fedora-macbook-pro-2015/blob/main/docs/storage.md)).
- [ ] **Fast boot (Step 14b):** firmware boot order, rEFInd `timeout`, GRUB to 1 s, NetworkManager-wait-online off; note `systemd-analyze` before and after here.

## References

- [snd_hda_macbookpro](https://github.com/davidjo/snd_hda_macbookpro) — CS8409 audio driver
- [bcwc_pcie (facetimehd)](https://github.com/patjak/bcwc_pcie) — FaceTime camera driver
- [facetimehd-firmware](https://github.com/patjak/facetimehd-firmware) — camera firmware installer
- [mbpfan](https://github.com/linux-on-mac/mbpfan) — fan control daemon
- [rEFInd bootloader](https://www.rodsbooks.com/refind/) — EFI boot manager
- [RPM Fusion](https://rpmfusion.org) — Broadcom driver source
- [Arch Linux Wiki: Mac](https://wiki.archlinux.org/title/Mac) — excellent general Linux-on-Mac reference
- [lakotamm/Macbook_Pro_Early_2015_A1502_Linux_Fedora](https://github.com/lakotamm/Macbook_Pro_Early_2015_A1502_Linux_Fedora) — Fedora-specific A1502 notes
