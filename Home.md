# Building and installing Fedora on Microchip PolarFire SoC Icicle Kit
## Building payload for booting Fedora
### Prerequisites
- [RISC-V toolchain](https://github.com/riscv/riscv-gnu-toolchain)
- [hss-payload-generator](https://github.com/polarfire-soc/hart-software-services/tree/master/tools/hss-payload-generator)

### Building U-Boot

1. Prepare U-Boot source
    
    ~~~
    $ git clone https://github.com/takayuki-nagata/u-boot.git
    $ cd u-boot/
    $ git checkout mpfs-icicle-kit-es.fedora
    ~~~
2. Set `CROSS_COMPILE` environment variable.
    
    ~~~
    $ export CROSS_COMPILE=riscv64-unknown-linux-gnu-
    ~~~
3. Build U-Boot.
    
    ~~~
    $ make microchip_mpfs_icicle_defconfig
    $ make
    ~~~

### Creating the HSS payload

1. Create `uboot.yaml`.
    
    ~~~ uboot.yaml
    set-name: 'PolarFire-SoC-HSS::U-Boot'
    hart-entry-points: {u54_1: '0x80200000', u54_2: '0x80200000', u54_3: '0x80200000', u54_4: '0x80200000'}
    payloads:
      u-boot-dtb.bin: {exec-addr: '0x80200000', owner-hart: u54_1, secondary-hart: u54_2, secondary-hart: u54_3, secondary-hart: u54_4, priv-mode: prv_s}
    ~~~
2. Generate the payload.
    
    ~~~
    $ hss-payload-generator -c uboot.yaml payload.bin
    ~~~

## Deploying Fedora image

1. Download a fedora image and firmware.
    
    ~~~
    $ wget https://dl.fedoraproject.org/pub/alt/risc-v/repo/virt-builder-images/images/Fedora-Minimal-Rawhide-20200108.n.0-sda.raw.xz
    $ wget https://dl.fedoraproject.org/pub/alt/risc-v/repo/virt-builder-images/images/Fedora-Minimal-Rawhide-20200108.n.0-fw_payload-uboot-qemu-virt-smode.elf
    ~~~
2. Decompress the image file.
    
    ~~~
    $ unxz Fedora-Minimal-Rawhide-20200108.n.0-sda.raw.xz
    ~~~

3. Boot the image with `qemu-system-riscv64`.
    
    ~~~
    $ qemu-system-riscv64 -bios none -nographic -machine virt -smp 1 -m 1G \
    -kernel Fedora-Minimal-Rawhide-20200108.n.0-fw_payload-uboot-qemu-virt-smode.elf \
    -device virtio-blk-device,drive=hd0 \
    -drive file=Fedora-Minimal-Rawhide-20200108.n.0-sda.raw,format=raw,id=hd0 \
    -device virtio-net-device,netdev=usernet \
    -netdev user,id=usernet,hostfwd=tcp::10000-:22
    ~~~
4. Log into the booted guest system as root.
5. Install `kmod-clk-mpfs`.
    
    ~~~
    # wget https://github.com/takayuki-nagata/kmod-clk-mpfs/releases/download/5.5.0-0.rc5.git0.1.1.riscv64.fc32/kmod-clk-mpfs-5.5.0-0.rc5.git0.1.1.riscv64.fc32.riscv64.rpm
    # dnf install kmod-clk-mpfs-5.5.0-0.rc5.git0.1.1.riscv64.fc32.riscv64.rpm
    ~~~
6. Rebuild initramfs image file to add drivers.
    
    ~~~
    # dracut --add-drivers "clk-mpfs sdhci-cadence" -f
    ~~~
7. Stop the guest system.
    
    ~~~
    # shutdown -h now
    ~~~

## Installing the Fedora image on SD card
1. Power on the kit and boot the HSS as `usbdmsc` mode.
2. Write the image to SD card.
    
    ~~~
    $ sudo dd if=Fedora-Minimal-Rawhide-20200108.n.0-sda.raw of=/dev/sdX bs=16k iflag=fullblock oflag=direct conv=fsync status=progress
    ~~~

3. Reload partition table changes.
    
    ~~~
    $ sudo partprobe /dev/sdX
    ~~~

4. Change the part type for the HSS.
    
    ~~~
    $ sudo sfdisk --part-type /dev/sdX 3 21686148-6449-6E6F-744E-656564454649
    ~~~

5. Write the payload.
    
    ~~~
    $ sudo dd if=payload.bin of=/dev/sdX3 bs=512 iflag=fullblock oflag=direct conv=fsync status=progress
    ~~~
6. Exit the `usbdmsc` mode.

# Booting Fedora on Microchip PolarFire SoC Icicle Kit

~~~
[90.287468] HSS_TinyCLI_Parser(): >> boot

[92.783672] IPI_QueuesInit(): Initializing IPI Queues (9000 bytes @ 8000e40)...
[92.792352] HSS_PMP_Init(): Initializing PMPs
[92.798080] HSS_BootInit(): Initializing Boot Image..
[92.804504] getBootImageFromMMC_(): Preparing to copy from MMC to DDR ...
[92.812663] getBootImageFromMMC_(): Attempting to read image header (1552 bytes) ...
[92.821985] GPT_ValidateHeader(): Validated GPT Header ...
[92.873362] GPT_ValidatePartitionEntries(): Validated GPT Partition Entries ...
[92.884360] copyBootImageToDDR_(): Copying 476336 bytes to 0xB0000000
[96.690470] copyBootImageToDDR_(): Calculated CRC32 of image in DDR is a42d899a
[96.787764] HSS_BootInit():  boot image passed CRC
[96.793927] HSS_BootInit(): Boot image set name: "PolarFire-SoC-HSS::U-Boot"
[96.802347] HSS_BootInit(): Boot Image registered...
[96.808683] HSS_Boot_RestartCore(): called for all harts
[96.815367] RunStateMachine(): boot_service(u54_1)::Init -> boot_service(u54_1)::SetupPMP
[96.825175] RunStateMachine(): boot_service(u54_2)::Init -> boot_service(u54_2)::SetupPMP
[96.834983] RunStateMachine(): boot_service(u54_3)::Init -> boot_service(u54_3)::SetupPMP
[96.844792] RunStateMachine(): boot_service(u54_4)::Init -> boot_service(u54_4)::SetupPMP
[96.854600] RunStateMachine(): usbdmsc_service::init -> usbdmsc_service::idle
[96.863368] RunStateMachine(): boot_service(u54_1)::SetupPMP -> boot_service(u54_1)::SetupPMPComplete
[96.874217] RunStateMachine(): boot_service(u54_2)::SetupPMP -> boot_service(u54_2)::SetupPMPComplete
[96.885067] RunStateMachine(): boot_service(u54_3)::SetupPMP -> boot_service(u54_3)::SetupPMPComplete
[96.895917] RunStateMachine(): boot_service(u54_4)::SetupPMP -> boot_service(u54_4)::SetupPMPComplete
[96.906767] RunStateMachine(): boot_service(u54_1)::SetupPMPComplete -> boot_service(u54_1)::ZeroInit
[96.917617] RunStateMachine(): boot_service(u54_2)::SetupPMPComplete -> boot_service(u54_2)::ZeroInit
[96.928467] RunStateMachine(): boot_service(u54_3)::SetupPMPComplete -> boot_service(u54_3)::ZeroInit
[96.939317] RunStateMachine(): boot_service(u54_4)::SetupPMPComplete -> boot_service(u54_4)::ZeroInit
[96.950167] RunStateMachine(): boot_service(u54_1)::ZeroInit -> boot_service(u54_1)::Download
[96.960323] RunStateMachine(): boot_service(u54_2)::ZeroInit -> boot_service(u54_2)::Download
[96.970478] RunStateMachine(): boot_service(u54_3)::ZeroInit -> boot_service(u54_3)::Download
[96.980634] RunStateMachine(): boot_service(u54_4)::ZeroInit -> boot_service(u54_4)::Download
[96.990789] RunStateMachine(): boot_service(u54_2)::Download -> boot_service(u54_2)::Idle
[97.00598] RunStateMachine(): boot_service(u54_3)::Download -> boot_service(u54_3)::Idle
[97.10319] RunStateMachine(): boot_service(u54_4)::Download -> boot_service(u54_4)::Idle
[97.46246] RunStateMachine(): boot_service(u54_1)::Download -> boot_service(u54_1)::Wait
[97.55968] boot_download_chunks_onExit(): boot_service(u54_1)::u54_2:sbi_init 80200000
[97.65257] boot_download_chunks_onExit(): boot_service(u54_1)::u54_3:sbi_init 80200000
[97.74545] boot_download_chunks_onExit(): boot_service(u54_1)::u54_4:sbi_init 80200000
[97.83833] boot_download_chunks_onExit(): boot_service(u54_1)::u54_1:sbi_init 80200000
[97.93121] boot_wait_onEntry(): boot_service(u54_1)::Checking for IPI ACKs: - -
[97.101799] boot_wait_handler(): boot_service(u54_1)::Checking for IPI ACKs: ACK/IDLE ACK
[97.111346] RunStateMachine(): boot_service(u54_1)::Wait -> boot_service(u54_1)::Idle


U-Boot 2021.04-rc1-00203-g9c6411c7ed (Feb 22 2021 - 15:18:47 +0900)

CPU:   rv64imafdc
Model: Microchip MPFS Icicle Kit
DRAM:  1 GiB
MMC:   sd@20008000: 0
In:    serial@20000000
Out:   serial@20000000
Err:   serial@20000000
Net:   eth0: ethernet@20112000
Hit any key to stop autoboot:  0 
switch to partitions #0, OK
mmc0 is current device
Scanning mmc 0:1...
Found /extlinux/extlinux.conf
Retrieving file: /extlinux/extlinux.conf
580 bytes read in 15 ms (37.1 KiB/s)
Ignoring unknown command: ui
Ignoring malformed menu command:  autoboot
Ignoring malformed menu command:  hidden
Ignoring unknown command: totaltimeout
1:	Fedora-Minimal-Rawhide-20200108.n.0 (5.5.0-0.rc5.git0.1.1.riscv64.fc32.riscv64)
Retrieving file: /initramfs-5.5.0-0.rc5.git0.1.1.riscv64.fc32.riscv64.img
15970516 bytes read in 1313 ms (11.6 MiB/s)
Retrieving file: /vmlinuz-5.5.0-0.rc5.git0.1.1.riscv64.fc32.riscv64
9248220 bytes read in 769 ms (11.5 MiB/s)
append: console=ttyS0,115200n8 earlycon ro root=UUID=730a322e-879c-40f7-9ca0-629e088be0b7 rhgb quiet LANG=en_US.UTF-8
   Uncompressing Kernel Image
Moving Image from 0x84000000 to 0x80200000, end=815a5dd0
## Flattened Device Tree blob at bf782950
   Booting using the fdt blob at 0xbf782950
   Loading Ramdisk to 8f0c4000, end 8ffff0d4 ... OK
   Loading Device Tree to 000000008f0bd000, end 000000008f0c3087 ... OK

Starting kernel ...

[    0.000000] OF: fdt: Ignoring memory range 0x80000000 - 0x80200000
[    0.000000] Linux version 5.5.0-0.rc5.git0.1.1.riscv64.fc32.riscv64 (mockbuild@hifive.delorie.com) (gcc version 9.2.1 20191120 (Red Hat 9.2.1-2) (GCC)) #1 SMP Mon Jan 6 17:31:22 UTC 2020
[    0.000000] earlycon: ns16550a0 at MMIO32 0x0000000020000000 (options '')
[    0.000000] printk: bootconsole [ns16550a0] enabled
[  OK  ] Started Show Plymouth Boot Screen.
[  OK  ] Started Forward Password R…s to Plymouth Directory Watch.
[  OK  ] Reached target Paths.
[  OK  ] Reached target Basic System.
[  OK  ] Found device /dev/disk/by-…e-879c-40f7-9ca0-629e088be0b7.
[  OK  ] Reached target Initrd Root Device.
         Starting File System Check…879c-40f7-9ca0-629e088be0b7...
[  OK  ] Started File System Check …e-879c-40f7-9ca0-629e088be0b7.
         Mounting /sysroot...
[  OK  ] Mounted /sysroot.
[  OK  ] Reached target Initrd Root File System.
         Starting Reload Configuration from the Real Root...
[  OK  ] Started Reload Configuration from the Real Root.
[  OK  ] Reached target Initrd File Systems.
[  OK  ] Reached target Initrd Default Target.
         Starting Cleaning Up and Shutting Down Daemons...
[  OK  ] Stopped target Initrd Default Target.
[  OK  ] Stopped target Basic System.
[  OK  ] Stopped target Initrd Root Device.
[  OK  ] Stopped target Paths.
[  OK  ] Stopped target Remote File Systems.
[  OK  ] Stopped target Remote File Systems (Pre).
[  OK  ] Stopped target Slices.
[  OK  ] Stopped target Sockets.
[  OK  ] Stopped target System Initialization.
[  OK  ] Stopped target Swap.
[  OK  ] Stopped target Timers.
         Starting Plymouth switch root service...
[  OK  ] Stopped Apply Kernel Variables.
[  OK  ] Stopped Create Volatile Files and Directories.
[  OK  ] Stopped target Local File Systems.
[  OK  ] Stopped udev Coldplug all Devices.
         Stopping udev Kernel Device Manager...
         Starting Setup Virtual Console...
[  OK  ] Stopped udev Kernel Device Manager.
[  OK  ] Started Cleaning Up and Shutting Down Daemons.
[  OK  ] Closed udev Control Socket.
[  OK  ] Closed udev Kernel Socket.
         Starting Cleanup udevd DB...
[  OK  ] Stopped Create Static Device Nodes in /dev.
[  OK  ] Stopped Create list of sta… nodes for the current kernel.
[  OK  ] Started Plymouth switch root service.
[  OK  ] Started Cleanup udevd DB.
[  OK  ] Started Setup Virtual Console.
[  OK  ] Reached target Switch Root.
         Starting Switch Root...
[  OK  ] Stopped Switch Root.
[  OK  ] Created slice system-getty.slice.
[  OK  ] Created slice system-serial\x2dgetty.slice.
[  OK  ] Created slice system-sshd\x2dkeygen.slice.
[  OK  ] Created slice User and Session Slice.
[  OK  ] Started Forward Password R…uests to Wall Directory Watch.
[  OK  ] Set up automount Arbitrary…s File System Automount Point.
[  OK  ] Reached target Local Encrypted Volumes.
[  OK  ] Stopped target Switch Root.
[  OK  ] Stopped target Initrd File Systems.
[  OK  ] Stopped target Initrd Root File System.
[  OK  ] Reached target Paths.
[  OK  ] Reached target Remote File Systems.
[  OK  ] Reached target Slices.
[  OK  ] Reached target Swap.
[  OK  ] Listening on Process Core Dump Socket.
[  OK  ] Listening on initctl Compatibility Named Pipe.
[  OK  ] Listening on udev Control Socket.
[  OK  ] Listening on udev Kernel Socket.
         Mounting Huge Pages File System...
         Mounting POSIX Message Queue File System...
         Mounting Kernel Debug File System...
         Mounting Temporary Directory (/tmp)...
         Starting Create list of st…odes for the current kernel...
[  OK  ] Stopped File System Check on Root Device.
[  OK  ] Stopped Journal Service.
[  OK  ] Started Entropy Daemon based on the HAVEGE algorithm.
         Starting Journal Service...
         Starting Remount Root and Kernel File Systems...
         Starting Apply Kernel Variables...
         Starting udev Coldplug all Devices...
         Starting Setup Virtual Console...
[  OK  ] Mounted Huge Pages File System.
[  OK  ] Mounted POSIX Message Queue File System.
[  OK  ] Mounted Kernel Debug File System.
[  OK  ] Mounted Temporary Directory (/tmp).
[  OK  ] Started Create list of sta… nodes for the current kernel.
[  OK  ] Started Remount Root and Kernel File Systems.
         Starting Load/Save Random Seed...
         Starting Create Static Device Nodes in /dev...
[  OK  ] Started Journal Service.
[  OK  ] Started Apply Kernel Variables.
         Starting Flush Journal to Persistent Storage...
[  OK  ] Started udev Coldplug all Devices.
[  OK  ] Started Setup Virtual Console.
[  OK  ] Started Create Static Device Nodes in /dev.
[  OK  ] Reached target Local File Systems (Pre).
         Mounting /boot...
         Starting udev Kernel Device Manager...
[  OK  ] Started Flush Journal to Persistent Storage.
[  OK  ] Mounted /boot.
[  OK  ] Reached target Local File Systems.
         Starting Restore /run/initramfs on shutdown...
         Starting Tell Plymouth To Write Out Runtime Data...
         Starting Create Volatile Files and Directories...
[  OK  ] Started Restore /run/initramfs on shutdown.
[  OK  ] Started Tell Plymouth To Write Out Runtime Data.
[  OK  ] Started udev Kernel Device Manager.
[  OK  ] Started Create Volatile Files and Directories.
         Starting Security Auditing Service...
[  OK  ] Started Security Auditing Service.
         Starting Update UTMP about System Boot/Shutdown...
[  OK  ] Started Update UTMP about System Boot/Shutdown.
[  OK  ] Reached target System Initialization.
[  OK  ] Started dnf makecache --timer.
[  OK  ] Started Daily Cleanup of Temporary Directories.
[  OK  ] Started daily update of the root trust anchor for DNSSEC.
[  OK  ] Reached target Timers.
[  OK  ] Listening on D-Bus System Message Bus Socket.
[  OK  ] Listening on SSSD Kerberos…ache Manager responder socket.
[  OK  ] Reached target Sockets.
[  OK  ] Reached target Basic System.
         Starting firewalld - dynamic firewall daemon...
         Starting LSB: Init script for live image....
[  OK  ] Reached target sshd-keygen.target.
         Starting System Security Services Daemon...
[  OK  ] Started Load/Save Random Seed.
[  OK  ] Started LSB: Init script for live image..
         Starting NTP client/server...
         Starting D-Bus System Message Bus...
[  OK  ] Started D-Bus System Message Bus.
[  OK  ] Started NTP client/server.
[  OK  ] Started System Security Services Daemon.
[  OK  ] Reached target User and Group Name Lookups.
         Starting Login Service...
[  OK  ] Started Login Service.
[  OK  ] Started firewalld - dynamic firewall daemon.
[  OK  ] Reached target Network (Pre).
         Starting Network Manager...
[  OK  ] Started Network Manager.
[  OK  ] Reached target Network.
         Starting Network Manager Wait Online...
         Starting OpenSSH server daemon...
         Starting Permit User Sessions...
         Starting Hostname Service...
[  OK  ] Started Permit User Sessions.
         Starting Hold until boot process finishes up...
         Starting Terminate Plymouth Boot Screen...

Welcome to the Fedora/RISC-V disk image
https://fedoraproject.org/wiki/Architectures/RISC-V

Build date: Wed Jan  8 15:13:59 UTC 2020

Kernel 5.5.0-0.rc5.git0.1.1.riscv64.fc32.riscv64 on an riscv64 (ttyS0)

The root password is 'fedora_rocks!'.
root password logins are disabled in SSH starting Fedora 31.
User 'riscv' with password 'fedora_rocks!' in 'wheel' group is provided.

To install new packages use 'dnf install ...'

To upgrade disk image use 'dnf upgrade --best'

If DNS isn’t working, try editing ‘/etc/yum.repos.d/fedora-riscv.repo’.

For updates and latest information read:
https://fedoraproject.org/wiki/Architectures/RISC-V

Fedora/RISC-V
-------------
Koji:               http://fedora.riscv.rocks/koji/
SCM:                http://fedora.riscv.rocks:3000/
Distribution rep.:  http://fedora.riscv.rocks/repos-dist/
Koji internal rep.: http://fedora.riscv.rocks/repos/
fedora-riscv login: 
~~~

# Known Issue

- Ethernet port is detected as eth0, but link is not detected.

# Reference 
- <https://u-boot.readthedocs.io/en/latest/board/microchip/mpfs_icicle.html>
- <https://fedoraproject.org/wiki/Architectures/RISC-V/Installing>