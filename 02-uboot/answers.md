# Assignment 02 - U-Boot

## 🛠️ Part 1 — Build the Binaries
**Task 1.1 — Clone the source.**

- *Question:* what is the trade-off between a full clone and a shallow,
  single-branch clone? When would each matter?
- *Answer:* A full clone downloads the entire history of the repository, which allows you to access all past commits and branches. This is useful if you need to explore the project's history or contribute changes. A shallow, single-branch clone only downloads the latest snapshot of the specified branch, which is faster and uses less disk space. This is suitable when you only need to build the current version and do not need the full history.

    git clone --depth=1 --branch v2026.10 https://github.com/u-boot/u-boot.git

        shay@Ubuntu24:~/course/hw1$ git clone --depth=1 --branch v2026.10 https://github.com/u-boot/u-boot.git
        Cloning into 'u-boot'...
        remote: Enumerating objects: 40710, done.
        remote: Counting objects: 100% (40710/40710), done.
        remote: Compressing objects: 100% (32777/32777), done.
        remote: Total 40710 (delta 8941), reused 24480 (delta 7359), pack-reused 0 (from 0)
        Receiving objects: 100% (40710/40710), 53.26 MiB | 14.06 MiB/s, done.
        Resolving deltas: 100% (8941/8941), done.
        Note: switching to '5508406582f6f7120dce0c4b3059819a41788db2'.

        You are in 'detached HEAD' state. You can look around, make experimental
        changes and commit them, and you can discard any commits you make in this
        state without impacting any branches by switching back to a branch.

        If you want to create a new branch to retain commits you create, you may
        do so (now or later) by using -c with the switch command. Example:

        git switch -c <new-branch-name>

        Or undo this operation with:

        git switch -

        Turn off this advice by setting config variable advice.detachedHead to false

        Updating files: 100% (38480/38480), done.

**Task 1.2 — Identify your board.**

Read `doc/board/broadcom/raspberrypi.rst` in the source tree.

- Write down your board's **architecture** (32-bit vs 64-bit).
- Write down the **`defconfig` name** for your model.

- *Answer:* 
  - Architecture: 64-bit
  - `defconfig` name: `rpi_arm64_defconfig`

**Task 1.3 — Install the toolchain.**

Read `doc/build/gcc.rst` and follow the instructions for *your* Linux
distribution and the cross-compiler for *your* architecture.
- *Decision:* a 32-bit Rpi needs the ARM32 cross toolchain; a 64-bit Rpi needs
  the ARM64 one. Which does your board need (from Task 1.2)?
- *Answer:* The board needs the ARM64 cross toolchain because it is a 64-bit Raspberry Pi.

**Task 1.4 — Configure the build.**
Apply the `defconfig` you found. Build into a separate `build/` output dir so the
source tree stays clean.
- *Hint:* U-Boot's build uses `make O=<dir> <defconfig>`.
- *Answer:*  
        make O=build rpi_arm64_defconfig  

        shay@Ubuntu24:~/course/hw1/u-boot$ make O=build rpi_arm64_defconfig
        make[1]: Entering directory '/home/shay/course/hw1/u-boot/build'  
          HOSTCC  scripts/basic/fixdep  
          GEN     Makefile  
          HOSTCC  scripts/kconfig/conf.o  
          YACC    scripts/kconfig/zconf.tab.[ch]  
          LEX     scripts/kconfig/zconf.lex.c  
          HOSTCC  scripts/kconfig/zconf.tab.o  
          HOSTLD  scripts/kconfig/conf  
        #  
        # configuration written to .config  
        #  
        make[1]: Leaving directory '/home/shay/course/hw1/u-boot/build'  

**Task 1.5 — Point the build at your cross-compiler.**
Before building, tell the build system which toolchain and architecture to use.
- *Hint:* two environment variables — one names the toolchain prefix, one names
  the architecture.
- *Answer:*  

        export PATH=/home/shay/course/l1/aarch64--glibc--stable-2024.05-1/bin:$PATH  
        export CROSS_COMPILE=aarch64-linux-  
        export ARCH=arm64  

**Task 1.6 — Build, then collect the outputs.**
Build the binaries, then copy these two files into a **separate working folder**
(you'll need them when flashing):
- the U-Boot binary itself;
- the device tree blob (`.dtb`) for your board.
- *Question:* the DTB filename encodes your model. For Rpi 4 it's
  `bcm2711-rpi-4-b.dtb`. What is the pattern, and what would the file be called
  for a Raspberry Pi 2 Model B?
- *Answer:* The pattern is `bcm<chip>-rpi-<model>-<revision>.dtb`. For a Raspberry Pi 2 Model B, the file would be called `bcm2836-rpi-2-b.dtb`.

        cd build/
        make -j$(nproc)
        
        mkdir ../../boot
        cp u-boot.bin ../../boot/
        cp arch/arm/dts/bcm2711-rpi-4-b.dtb ../../boot/  

## 💾 Part 2 — Prepare Binaries and Flash the SD Card
**Task 2.1 — Fetch the firmware blobs.**  
- Clone the Raspberry Pi firmware repo - a shallow single-branch clone
is enough.  
    git clone --depth=1 --single-branch --branch master https://github.com/raspberrypi/firmware.git

        shay@Ubuntu24:~/course/hw1$ git clone --depth=1 --single-branch --branch master https://github.com/raspberrypi/firmware.git
        Cloning into 'firmware'...
        remote: Enumerating objects: 12019, done.
        remote: Counting objects: 100% (12019/12019), done.
        remote: Compressing objects: 100% (10703/10703), done.
        remote: Total 12019 (delta 437), reused 11833 (delta 397), pack-reused 0 (from 0)
        Receiving objects: 100% (12019/12019), 160.19 MiB | 13.28 MiB/s, done.
        Resolving deltas: 100% (437/437), done.
        Updating files: 100% (10025/10025), done.

**Task 2.2 — Copy the right blobs.**  
Into the same folder as U-Boot binaries, copy the firmware files model
needs:
- the GPU bootloader stage - `bootcode.bin`
- the GPU firmware and its fixup file  - `start4.elf` , `fixup4.dat`
- the `disable-bt` overlay — need it later so U-Boot and the kernel share one UART console.  

- *Question:* which of these does the Rpi 4 need, and which does it skip? Why is
  the `start*.elf` filename different across models?
- *Answer:* The Rpi 4 needs `bootcode.bin`, `start4.elf`, `fixup4.dat`, and the `disable-bt` overlay. The `start*.elf` filename differs across models because it corresponds to the specific GPU firmware for each Raspberry Pi model.

        cp firmware/boot/bootcode.bin boot/
        cp firmware/boot/start4.elf boot/
        cp firmware/boot/fixup4.dat boot/
        cp firmware/boot/overlays/disable-bt.dtbo boot/

**Task 2.3 — Write a minimal `config.txt`.**  
The Raspberry Pi firmware reads `config.txt` first and it's what tells the board
to load U-Boot as the "kernel". Create one in the same folder that:
- enables the UART;
- loads `u-boot.bin` as the kernel;
- selects 64-bit mode;
- applies the `disable-bt` overlay.


        shay@Ubuntu24:~/course/hw1/boot$ cat > config.txt << 'EOF'
        enable_uart=1 
        kernel=u-boot.bin
        arm_64bit=1
        dtoverlay=disable-bt
        EOF
        shay@Ubuntu24:~/course/hw1/boot$ ls
        bcm2711-rpi-4-b.dtb  bootcode.bin  config.txt  disable-bt.dtbo  fixup4.dat  start4.elf  u-boot.bin  

**Task 2.4 — Find and format the SD card.**  
- Plug in the SD card and identify its device node (`/dev/sdX`).  

        shay@Ubuntu24:~/course/hw1/boot$ sudo dmesg
        [86542.124806] sd 3:0:0:0: [sdb] 499744768 512-byte logical blocks: (256 GB/238 GiB)
        [86542.148984] sdb: detected capacity change from 0 to 499744768
        [86542.700452]  sdb: sdb1  

        sudo parted /dev/sdb --script mklabel msdos mkpart primary fat32 1MiB 100%
        sudo mkfs.vfat -F 32 /dev/sdb1


**Task 2.5 — Copy the boot files and flash.**  
 - Mount the FAT32 partition and copy everything from boot folder: the GPU
firmware, the DTB, `u-boot.bin`, `config.txt`, and the overlay (into an
`overlays/` subdir). `sync` and unmount cleanly.

        sudo mkdir -p /mnt/boot
        sudo mount /dev/sdb1 /mnt/boot
        sudo cp start4.elf fixup4.dat bcm2711-rpi-4-b.dtb u-boot.bin config.txt /mnt/boot/
        sudo mkdir /mnt/boot/overlays
        sudo cp disable-bt.dtbo /mnt/boot/overlays
        sync
        sudo umount /mnt/boot

**Task 2.6 — Boot the board.**  
Insert the SD card into the Rpi, connect the serial converter, and power on.
Capture the serial output. Success looks roughly like the log in the Answer Key —
you should land at a `U-Boot>` prompt.

![alt text](image-1.png)