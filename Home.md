# Building U-Boot for Fedora on Microchip PolarFire SoC Icicle Kit

1. Prepare [RISC-V toolchain](https://github.com/riscv/riscv-gnu-toolchain).
2. Prepare U-Boot source
    
    ~~~
    $ git pull https://github.com/takayuki-nagata/u-boot.git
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

# Creating the HSS payload

1. Prepare [hss-payload-generator](https://github.com/polarfire-soc/hart-software-services/tree/master/tools/hss-payload-generator).
2. Create `uboot.yaml`.
    
    ~~~ uboot.yaml
    set-name: 'PolarFire-SoC-HSS::U-Boot'
    hart-entry-points: {u54_1: '0x80200000', u54_2: '0x80200000', u54_3: '0x80200000', u54_4: '0x80200000'}
    payloads:
      u-boot-dtb.bin: {exec-addr: '0x80200000', owner-hart: u54_1, secondary-hart: u54_2, secondary-hart: u54_3, secondary-hart: u54_4, priv-mode: prv_s}
    ~~~
3. Generate the payload.
    
    ~~~
    $ ./hss-payload-generator -c uboot.yaml payload.bin
    ~~~

# Installing Fedora on SD card

1. Download a fedora image.
    
    ~~~
    $ wget https://dl.fedoraproject.org/pub/alt/risc-v/repo/virt-builder-images/images/Fedora-Minimal-Rawhide-20200108.n.0-sda.raw.xz
    ~~~
2. Write the image to an SD card
    
    ~~~
    $ xzcat Fedora-Minimal-Rawhide-20200108.n.0-sda.raw.xz | sudo dd of=/dev/mmcblkX bs=16k iflag=fullblock oflag=direct conv=fsync status=progress
    ~~~

3. Change the part type for the HSS.
    
    ~~~
    $ sfdisk --part-type /dev/mmcblkX 3 21686148-6449-6E6F-744E-656564454649
    ~~~

4. Write the payload.
    
    ~~~
    $ dd if=./payload.bin of=/dev/mmcblk0p3 bs=512 iflag=fullblock oflag=direct conv=fsync status=progress
    ~~~

# Known Issue

- Linux kernel can be booted, but boot sequence is stopped after the following message due to mmc0 detection on fedora.
    
    ~~~
    [  OK  ] Reached target Basic System.
    ~~~

# Reference 
- <https://u-boot.readthedocs.io/en/latest/board/microchip/mpfs_icicle.html>
- <https://fedoraproject.org/wiki/Architectures/RISC-V/Installing>