# Xen Hypervisor on Raspberry Pi 4

This project automates the build process for the **Xen Hypervisor** on the Raspberry Pi 4, including a 64-bit Linux kernel sourced from the Raspberry Pi tree and a minimal 64-bit Ubuntu 22.04 root filesystem. It enables virtualization capabilities on this popular single-board computer, allowing multiple isolated workloads to run securely.

The Xen Hypervisor has been adapted for the Raspberry Pi 4, overcoming initial challenges such as non-standard interrupt controllers in earlier models. The Raspberry Pi 4's inclusion of a standard GIC-400 interrupt controller made native Xen support feasible. Community efforts addressed issues like low-memory allocation below 1GB for Dom0, virtual-to-physical address translations, and distinctions between physical and DMA addresses. These fixes are integrated into Xen 4.14+ and Linux 5.9+.

This script is maintained by **Shivansh** and draws inspiration from community contributions, including [DornerWorks](https://dornerworks.com/), [mirage/xen-arm-builder](https://github.com/mirage/xen-arm-builder), [RPi-Distro/pi-gen](https://github.com/RPi-Distro/pi-gen), the Xen Project, Yocto Project (presentation by Christopher Clark), Stefano Stabellini (Xilinx), Julien Grall (Amazon), Roman Shaposhnik (Project EVE/Zededa), Corey Minyard (MontaVista), Stewart Hildebrand (DornerWorks), Bruce Ashfield (Xilinx), Bertrand Marquis (ARM), Tim Orling (Yocto Project/Intel), David Reyna (Wind River), and the broader Xen, Yocto, OpenEmbedded, OpenXT, and Raspberry Pi communities.

## Requirements

- Ubuntu 22.04 or newer (host system)
- Stable internet connection for downloading dependencies
- Minimum **8 GB RAM** (16 GB recommended for smoother builds)
- At least **15 GB free disk space**

## Usage

Execute the build script to compile Xen, the kernel, and package the root filesystem:

```bash
./rpixen.sh
```

Upon successful completion, the script will display:

```
=== BUILD SUCCEEDED ===
```

This process leverages layers similar to Yocto for Xen support (meta-virtualization) and Raspberry Pi 4 compatibility (meta-raspberrypi), but tailored for Ubuntu. For Yocto-based builds, see the Alternative Builds section.

## Flashing the Image to SD Card

Identify your SD card device (e.g., `/dev/sdX`) and flash the generated image:

```bash
umount /dev/sdX1
umount /dev/sdX2
sudo dd if=rpixen.img of=/dev/sdX bs=8M status=progress
sync
```

The SD card image includes:
- **Boot partition**: Xen hypervisor binary (`xen`), Linux kernel (`Image`), device tree (`bcm2711-rpi-4-b.dtb`), overlays, Xen-specific U-Boot script (`boot.scr`), and Raspberry Pi config (`config.txt`).
- **Root filesystem**: Minimal Ubuntu for Dom0, including Xen tools (does not contain the hypervisor or Dom0 kernel binary).

## First Boot

Insert the SD card into your Raspberry Pi 4, power it on, and connect via:
- UART (115200 8N1 baud rate) for console output, or HDMI for display.
- Recommended: Use a PL2303HX USB serial adapter for early boot logs. Connect ground (black wire) to Pi's ground pin, RX/TX to corresponding pins (trial and error for orientation, avoiding red wire).

Login credentials:
```
Username: Shivansh
Password: Shivansh
```

Xen outputs messages via UART. On a host machine, use `minicom /dev/ttyUSB0` (adjust device as needed) to monitor serial output.

Verify Xen functionality with commands like:
- `xl list`: List running VMs.
- `xl info`: Display hypervisor details.
- `ls -l /dev/xen`: Check Xen device nodes.
- `xenstore-ls`: View XenStore tree.
- `dmesg | grep Xen`: Kernel messages related to Xen.
- `xl dmesg`: Xen boot messages.

## Optional: Install a Desktop Environment

Ensure internet connectivity, then:

```bash
sudo apt update
sudo apt install ubuntu-desktop
```

Reboot to load the desktop.

## Building and Running Guest VMs

To create a guest VM (e.g., another Ubuntu instance):
1. Build a guest filesystem (adapt for your setup or use Yocto: `bitbake xen-guest-image-minimal`).
2. Copy guest kernel (`Image`) and filesystem (e.g., `.ext3` image) to Dom0.
3. Create `guest.cfg`:
   ```
   kernel = "/home/root/Image"
   cmdline = "console=hvc0 earlyprintk=xen sync_console root=/dev/xvda"
   memory = "256"
   name = "rpi4-xen-guest"
   vcpus = 1
   serial="pty"
   disk = [ 'phy:/dev/loop0,xvda,w' ]
   vif=[ 'mac=00:11:22:66:88:22,bridge=xenbr0,type=netfront', ]
   ```
4. Set up networking: Create bridge `xenbr0`, move `eth0` to it, restart DHCP.
5. Loopback mount guest filesystem: `losetup /dev/loop0 /path/to/guest.ext3`.
6. Launch: `xl create -c guest.cfg`.

## Notes

- Designed for **Xen + Ubuntu** on Raspberry Pi 4, using **Ubuntu Base** minimal filesystem. See [https://wiki.ubuntu.com/Base](https://wiki.ubuntu.com/Base) for details.
- Raspberry Pi 4 devices require memory below 1GB for some operations; patches ensure sufficient Dom0 allocation.
- For serial debugging: RPi4 has two UARTs; default is `serial1` (bcm2835-aux-uart at 0x7e215040). Specify `console=dtuart dtuart=serial1 sync_console` in Xen bootargs.
- Community patches include DMA fixes, interrupt controller enablement, and Xen defconfig for RPi4 hardware.

## History and Development

Xen on Raspberry Pi became viable with the Pi 4's GIC-400, resolving prior incompatibilities. Challenges included memory allocator tweaks and Linux Xen subsystem updates for address translations. Over 35 million RPis sold, with 44% in industry, highlight its potential for hobbyists and edge computing.

## Alternative Builds

- **Yocto Project**: Use meta-virtualization and meta-raspberrypi layers. Configure `local.conf` with `MACHINE = "raspberrypi4-64"`, append `virtualization xen` to `DISTRO_FEATURES`, and bitbake `xen-image-minimal`. Supports other platforms like Intel x86-64, PCEngines APU2, or runqemu.
- **Project EVE (LF Edge)**: For an easy, secure-by-design OS with Xen Dom0. Download via Docker:
  ```
  docker pull lfedge/eve:latest-rpi-xen-arm64
  docker run lfedge/eve:latest-rpi-xen-arm64 live > live.raw
  ```
  Flash `live.raw` to SD card. Based on Alpine Linux/Linuxkit, inspired by Qubes OS, ChromeOS. Explore VMs/containers via Project Eden: [https://github.com/lf-edge/eden](https://github.com/lf-edge/eden). Join LF Edge Slack (#eve) for support.
- **Hacking with U-Boot/TFTP**: Format SD with Raspberry Pi OS, edit `config.txt` for U-Boot, use scripts for network loading. Requires Xen 4.14+, Linux 5.9+ kernel.

For more, attend Xen events or check xen-devel mailing list.