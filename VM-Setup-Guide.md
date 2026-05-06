# Setting Up Ubuntu 24.04 on Oracle VM VirtualBox

This guide walks you through creating a Linux virtual machine for bsu-tool development on a Windows host (not tested on macOS, but the Linux VM setup steps should be similar). The VM will run Ubuntu 24.04 LTS and be configured for USB packet capture and analysis with Wireshark and tshark.

---

## 1. Download and Install VirtualBox and Extension Pack

If you don't have VirtualBox installed, follow these steps:

1. Go to [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads).
2. Choose platform-specific package to download under "VirtualBox Platform Packages" (e.g., "Windows hosts").
3. Run the installer with default settings. It will install virtual network adapters — accept any prompts about network changes.
4. Reboot if prompted.
   - **NOTE:** The Python support offered in the installation is optional. If you want to control VirtualBox via Python scripts instead of using the GUI, you'll need to install pywin32. Instructions are here: [https://pypi.org/project/pywin32/](https://pypi.org/project/pywin32/).

Install the **VirtualBox Extension Pack** (if not already installed). This is required for USB 2.0/3.0 passthrough:

1. Download the Extension Pack file — it must match your VirtualBox version exactly (e.g., if you have VirtualBox 7.2.8, download the Extension Pack for 7.2.8).
   - NOTE: The main download page (listed above) lists the latest version (7.2.8), if you need an older version to match an older version of VirtualBox, go here [https://www.virtualbox.org/wiki/Download_Old_Builds](https://www.virtualbox.org/wiki/Download_Old_Builds), or update your VirtualBox to the latest version (recommended) and get the matching Extension Pack off the main downloads page.
2. Run the downloaded file — VirtualBox will open and prompt you to install it.
3. Accept the license and let it complete.

---

## 2. Download Ubuntu 24.04

1. Go to [https://releases.ubuntu.com/noble/](https://releases.ubuntu.com/noble/).
2. Download the **Ubuntu 24.04 LTS** `.iso` file.
3. Save it somewhere you can find it.

---

## 3. Create the Virtual Machine

1. Open VirtualBox and click **New**.
2. Configure the basics:
   - **Name:** bsu-tool-dev (or whatever name you prefer)
   - **Folder:** leave as default
   - **ISO Image:** browse to the Ubuntu `.iso` you downloaded ealier
   - You can choose to **Proceed with Unattended Installation** — this will automate the installation process and save time, but it can be buggy.
     - NOTE: Unattended installation was problematic on testing. Recommend avoiding it for now.
   - If you don't use unattended installation, ensure the following are set correctly:
     - **OS:** Linux
     - **OS Distribution:** Ubuntu
     - **OS Version:** Ubuntu 24.04 LTS (64-bit)
3. If using unattended installation, enter your user details now:
   - **Username:** your choice (e.g., `bsu-dev`)
   - **Password:** your choice (remember this, you'll need it to log in)
4. Specify virtual hardware:
   - **Memory:** 4096 (4GB) minimum
   - **Processors:** 2 minimum
5. Specify virtual hard disk:
   - Select **Create a Virtual Hard Disk Now**
   - **Size:** 40 GB (Ubuntu only needs ~10 GB, but this allows wiggle room for captures, analysis, dev tools, etc)
   - Leave **Pre-allocate Full Size** unchecked (it will grow as needed)
   - **Type:** VDI (VirtualBox Disk Image); should be selected by default.
6. Click **Finish**
7. If you selected unattended installation, the VM will be created and start booting from the Ubuntu `.iso`. You should see the Ubuntu installer start up in the VM window.
   - It should install Guest Additions automatically as part of the unattended installation process. If it doesn't (or problems occur), you can install them manually after the OS installation completes.
   - The VM display settings aren't always adequately configured by default. If unattended installation fails or the display is not working correctly, you'll want to power off the VM and continue with step 4.

---

## 4. Configure VM Settings

Select your new VM in the list and click **Settings**, then select **Expert** tab (may appear different depending on your VirtualBox version) to configure the following:

### Display

- **Video Memory:** set to 128 MB
- **Graphics Controller:** VBoxSVGA
  - NOTE: VirtualBox shows an "invalid setting" warning for this controller, but VMSVGA (with or without 3D acceleration) causes errors on VM boot and prevents the display from working, so it may not be compatible with Ubuntu 24.04. The fix is to use VBoxSVGA and ignore the warning.
  - You can try VMSVGA, but if you see `vmwgfx` errors during the VM boot, power off the VM, change to VBoxSVGA.

### Network

- **Adapter 1** should already be set to **NAT** — this gives the VM internet access. Leave it as-is.

### USB

- Enable **USB Controller**
- Select **USB 3.0 (xHCI) Controller** (requires the Extension Pack from Step 1)

Click **OK** to save.

---

## 5. Install Ubuntu

1. Select the VM and click **Start**.
2. The VM boots from the Ubuntu `.iso`. Select **Try or Install Ubuntu**.
3. Choose **Interactive installation** when prompted (not Automated).
4. Follow the installer:
   - Choose your language and keyboard layout.
   - Select **wired connection** for internet (the VM uses NAT networking and shares the host's internet connection).
   - Skip the insaller update (you can update the system faster after installation).
   - Select **Install Ubuntu**.
   - Choose the default **Interactive installation**.
   - You can skip installing proprietary software.
   - Select **Erase disk and install Ubuntu** (this only affects the virtual disk, not your Windows drive).
   - Create your username and password.
   - Pick your timezone.
5. Select **Install** and let the installation complete, then click **Restart Now**.
6. When prompted to remove the installation medium, press **Enter** — VirtualBox handles this automatically.

---

## 6. Post-Install System Updates

After Ubuntu boots and you're logged into the GUI, open a terminal (bottom left icon -> terminal) and update the system:

```bash
sudo apt update && sudo apt upgrade -y
```

Install the core build tools that will be needed for Guest Additions and development:

```bash
sudo apt install -y build-essential gcc make perl bzip2 linux-headers-$(uname -r)
```

---

## 7. Install Guest Additions

Guest Additions enable display resizing, shared clipboard, and shared folders between host and VM. Getting the version right matters — the Guest Additions version must match your VirtualBox host version. Check your VirtualBox version on Windows via **Help → About VirtualBox**.

### Option A: Install from the VirtualBox CD (recommended)

This approach ensures the versions match.

1. In the VirtualBox menu bar, click **Devices → Insert Guest Additions CD image**.
2. Open a terminal in the VM:

```bash
sudo /media/$USER/VBox_GAs_*/VBoxLinuxAdditions.run
```

3. If the installer reports errors about missing dependencies, install them and retry:

```bash
sudo apt install -y build-essential gcc make perl linux-headers-$(uname -r)
sudo /media/$USER/VBox_GAs_*/VBoxLinuxAdditions.run
```

4. Reboot:

```bash
sudo reboot
```

### Option B: Install from Ubuntu packages (fallback)

If Option A fails due to kernel compatibility issues (the installer may fail to build kernel modules on very new kernels), use the Ubuntu-packaged version instead:

```bash
sudo apt install -y virtualbox-guest-utils virtualbox-guest-x11
sudo reboot
```

**Important:** If you use this method, the package versions may not match your VirtualBox host version. This can cause issues with clipboard sharing and shared folders. If you encounter problems, update VirtualBox on your Windows host to match the guest package version, or retry Option A.

### Verify Guest Additions

After rebooting, check that the version matches your VirtualBox host:

```bash
VBoxClient --version
```

---

### 8. Enable shared clipboard

1. From the VirtualBox menu bar, go to **Devices → Shared Clipboard → Bidirectional**.

2. Test it: Type something in the VM and try copying it to the host (if you're in the terminal, copy/paste requires mouse right click; ctrl+v and ctrl+c shortcuts can be added later).

3. Make it persistent: Open **Startup Applications** from the Ubuntu app menu (bottom left icon -> search for "Startup Applications"), click **Add**, and enter `VBoxClient --clipboard` as the command.

(Optional) Clipboard Troubleshooting:

If the clipboard doesn't work, start the clipboard client manually:

```bash
VBoxClient --clipboard
```

Then make it persistent (as described above) so it starts automatically on boot.

---

## 9. (Optional) Disable Screen Lock and Suspend

The VM may lock or suspend while idle, which can interrupt long-running processes like downloads and installations. You can disable both:

```bash
gsettings set org.gnome.desktop.session idle-delay 0
gsettings set org.gnome.desktop.screensaver lock-enabled false
```

---

## 10. USB Device Passthrough

This is how you give the VM direct access to physical USB devices for capture.

1. Plug the USB device into your host machine.
2. In the VirtualBox menu bar, click **Devices → USB**.
3. You'll see a list of USB devices connected to the host. Click the device you want to pass through — a checkmark appears and the device disconnects from the host and attaches to the VM.
4. Verify inside the VM:

```bash
lsusb
```

Your device should appear in the list.

To release the device back to Windows, uncheck it in the same menu.

**Tip:** To automatically attach a device every time the VM starts, go to **Settings → USB** and add a USB device filter for it.

---

## 11. Install Wireshark and tshark

```bash
sudo apt install -y wireshark tshark
```

During installation, select **Yes** when asked whether non-superusers should be able to capture packets. Then add your user to the `wireshark` group:

```bash
sudo usermod -aG wireshark $USER
```

**Log out and back in** for the group change to take effect.

**Note:** When launching Wireshark from the terminal, you may see GPU-related warnings (`libEGL warning`, `MESA error`). These are harmless — Wireshark falls back to software rendering inside a VM. You can suppress them by launching with `wireshark 2>/dev/null &`.

---

## 12. Verify usbmon Works

Load the usbmon kernel module:

```bash
sudo modprobe usbmon
```

Make it persistent across reboots:

```bash
echo "usbmon" | sudo tee /etc/modules-load.d/usbmon.conf
```

Set device permissions so you can capture without `sudo`:

```bash
sudo chmod 644 /dev/usbmon*
```

To make this persistent across reboots, create a udev rule:

```bash
echo 'SUBSYSTEM=="usbmon", MODE="0644"' | sudo tee /etc/udev/rules.d/99-usbmon.rules
sudo udevadm control --reload-rules
```

Test a capture (replace `usbmon1` with the correct bus number from `lsusb`):

```bash
tshark -i usbmon1 -c 10
```

Interact with the usb device. You should see captured packets appear.

---

## 13. Shared Folders (Recommended)

If you want to share files between your host machine and the VM without using git:

**Important:** The VM must be fully powered off to configure shared folders — not just saved or paused.

1. Shut down the VM: `sudo shutdown now` or use the VirtualBox menu (top right power icon → Power Off).
2. In VirtualBox Manager, select your VM and click **Settings → Shared Folders**.
3. Click the **+** icon to add a folder.
4. Set **Folder Path** to a directory on your host machine (e.g., `C:\Users\you\bsu-shared`). Create the folder on the host first if it doesn't exist.
5. Set **Folder Name** to something short (e.g., `shared`).
6. You can leave **Mount Point** blank — it will default to `/media/sf_[foldername]` in the VM (or you can specify a custom mount point).
7. Check **Auto-mount**.
8. Select **Ok**.
9. Make sure you are adding the folder under **Machine Folders** — this makes the shared folder permanent across reboots.
10. Click **OK** to save settings.

Start the VM, then add your user to the `vboxsf` group:

```bash
sudo usermod -aG vboxsf $USER
```

Log out and back in (top right icon -> power icon -> Log Out -> then log back in). The folder should appear at `/media/sf_[foldername]` or your specified mount point:

```bash
ls /media
```

or

```bash
ls /[your mount point]
```

**Note:** Shared folders require the `vboxsf` kernel module, which is included with Guest Additions. If the folder doesn't appear, verify the module is loaded:

```bash
lsmod | grep vboxsf
```

If it's not loaded, ensure Guest Additions installed correctly (see Section 7).

---

## 14. Proceed with Development Setup

The VM is now a standard Ubuntu 24.04 machine. You can install git, clone the bsu-tool repo, set up your development environment, and start working on the tool, or use the shared folder to edit files on the host and run them in the VM (just remember to save changes in the host for them to appear in the VM).

**NOTE on Claude Code:** 4 GB RAM allocation may be insufficient for using Claude Code on the VM.

- It's ideal to run Claude Code on the host machine and use the shared folder for captured packets & analysis. If you want to run Claude in the VM, allocate more RAM if possible and use the npm installation (the binary one is resource intensive & RAM hungry; it will probably fail on a 4 GB RAM VM).
- Claude, in general, is very resource intensive. For best performance, run it on the host machine if possible.

---

## Terminal-Only Mode (Optional, Lightweight) - NOT TESTED YET! 
(Sourced from Claude, will update this section once tested & confirmed)
 
Ubuntu's desktop environment uses 1–2 GB of RAM on its own. If memory is tight, you can boot the VM into terminal-only mode and reclaim that overhead. This is useful for running long installations, capture sessions, or development work where you don't need a GUI.
 
To switch to terminal-only mode from a running desktop session:
 
```bash
sudo systemctl isolate multi-user.target
```
 
The screen will go black. Press **Right Ctrl** (the VirtualBox host key) to release keyboard capture, then use the VirtualBox menu: **Input → Keyboard → Insert Ctrl+Alt+F3** to reach a text login prompt. Log in with your Ubuntu username and password.
 
To return to the desktop:
 
```bash
sudo systemctl isolate graphical.target
```
 
To make terminal-only mode the default at every boot:
 
```bash
sudo systemctl set-default multi-user.target
```
 
To revert back to booting into the desktop:
 
```bash
sudo systemctl set-default graphical.target
```
 
When running in terminal-only mode, you can still use all command-line tools (`tshark`, `claude`, `git`, `python3`, etc.). You only lose Wireshark's GUI — use `tshark` for captures instead.
 
---

## Troubleshooting

**VM display shows `vmwgfx` errors on boot:** The Graphics Controller is set to VMSVGA. Power off the VM, go to **Settings → Display**, change Graphics Controller to **VBoxSVGA**, and restart.

**Guest Additions fail to build kernel modules:** Your VirtualBox version may be too old for the VM's kernel. Update VirtualBox on your Windows host to the latest version, then re-insert the Guest Additions CD and run the installer again.

**Clipboard not working between host and VM:** Check that Guest Additions versions match between host and guest (`VBoxClient --version` in the VM vs **Help → About VirtualBox** on Windows). A version mismatch is the most common cause.

**`tshark` permission denied on usbmon:** Run `sudo chmod 644 /dev/usbmon*` and create the udev rule described in Section 11. The `wireshark` group alone does not grant access to usbmon devices.

**Shared folder not visible in VM:** Ensure the VM was fully powered off when configuring the folder, Guest Additions are installed with `vboxsf` module loaded (`lsmod | grep vboxsf`), and your user is in the `vboxsf` group. Log out and back in after adding the group.

---

## Quick Checklist

- [ ] VirtualBox installed with Extension Pack
- [ ] Ubuntu 24.04 VM created (4 GB RAM, VBoxSVGA graphics or VMSVGA if compatible, USB 3.0 enabled)
- [ ] Ubuntu installed via interactive installation
- [ ] System updated and build tools installed
- [ ] Guest Additions installed and version matches VirtualBox host
- [ ] Screen lock and suspend disabled (optional)
- [ ] Shared clipboard enabled and working
- [ ] USB 3.0 controller enabled in VM settings
- [ ] Wireshark and tshark installed; user added to `wireshark` group
- [ ] `usbmon` loaded with device permissions configured
- [ ] A USB device successfully passed through and visible via `lsusb`
- [ ] `tshark` captures packets from the device
- [ ] Shared folder configured (optional, but highly recommended)
