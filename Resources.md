# Resources

## Tutorials

*The Little Book About OS Development* and *OSDev Bare Bones* are good places to start.

[Bran's  Tutorial](http://www.osdever.net/bkerndev/Docs/title.htm)

[James Molloy's Tutorial](http://www.jamesmolloy.co.uk/tutorial_html/) (There are some [known bugs](http://wiki.osdev.org/James_Molloy's_Tutorial_Known_Bugs) with this tutorial.)

[intermezzOS](https://intermezzos.github.io) (using x86_64 and Rust)

[The Little Book About OS Development](https://littleosbook.github.io)

[MikeOS](http://mikeos.sourceforge.net)

[OSDev ARM Bare Bones](http://wiki.osdev.org/ARM_RaspberryPi_Tutorial_C) (using Raspberry Pi)

[OSDev x86 Bare Bones](http://wiki.osdev.org/Bare_Bones)

[Philip's Tutorial](http://os.phil-opp.com/multiboot-kernel.html) (using x86_64 and Rust)

[Raspberry Pi Bare Metal Programming](http://www.valvers.com/open-software/raspberry-pi/step01-bare-metal-programming-in-cpt1/)

[Raspberry Pi OS](https://github.com/s-matyukevich/raspberry-pi-os)

[Three Easy Pieces OS](http://pages.cs.wisc.edu/~remzi/OSTEP/)

[256-Color VGA Programming in C](http://www.brackeen.com/vga/index.html)

## Wikis

[OSDev](http://wiki.osdev.org/Main_Page)

## Awesome Links!

http://stackoverflow.com/questions/1471226/most-tricky-useful-commands-for-gdb-debugger

[Boot sector formats](http://bazaar.launchpad.net/~libburnia-team/libisofs/scdbackup/view/head:/doc/boot_sectors.txt). I was afraid I would lose this interesting yet obscure collection, so saving it here...

### Memory Allocation Algorithms

[dlmalloc](http://g.oswego.edu/dl/html/malloc.html)

[jemalloc](http://jemalloc.net/)

## Specifications and Manuals

[Free VGA](http://www.osdever.net/FreeVGA/home.htm)

[Multiboot Specification](https://www.gnu.org/software/grub/manual/multiboot/multiboot.html#Specification)

[Embedded BIOS User's Manual](ftp://ftp.embeddedarm.com/old/saved-downloads-manuals/EBIOS-UM.PDF)

PCI Firmware Specification v3.0 is where the magic is...but it's not freely available.
See SeaBIOS for an open source BIOS that implements the standard (and you can reverse engineer what you
need, I guess...:P)

[Get SeaBIOS](https://www.seabios.org/Download)

CLS TODO: after ACPI(CA) is working, look at `seabios/src/fw/acpi.c` for where they actually construct the MCFG ACPI table (which gives info for PCIe)

### Serial Ports

[OSDev](http://wiki.osdev.org/Serial_ports)

[Wikibooks](https://en.wikibooks.org/wiki/Serial_Programming/8250_UART_Programming)

[Beyond Logic](http://retired.beyondlogic.org/serial/serial.htm)

## Miscellaneous

[Understanding the Linux Virtual Memory Manager](https://pdos.csail.mit.edu/~sbw/links/gorman_book.pdf)

### Terminal Escape Codes

[Wikipedia](https://en.wikipedia.org/wiki/ANSI_escape_code)

[Interesting blog](http://shallowsky.com/blog/hardware/serial-24-line-terminals.html) on finding terminal size.

## Tools

### Compilers/Assemblers

[GCC](https://gcc.gnu.org)

[NASM Assembler](http://www.nasm.us)

[C2011 Standard (latest draft)](http://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)

Creating your own C library: [here](http://wiki.osdev.org/C_Library) and [here](http://wiki.osdev.org/Creating_a_C_Library)

### Emulators

[Bochs](http://bochs.sourceforge.net)

[QEMU](http://wiki.qemu.org/Main_Page)

### Make

[GNU make manual](https://www.gnu.org/software/make/manual/make.html)

[Auto-Dependency Generation](http://make.mad-scientist.net/papers/advanced-auto-dependency-generation/)

### Other

[Binutils](https://www.gnu.org/software/binutils/)

For more details on GRUB, there is surprisingly good documentation in the info pages. Run `info grub` and use `[` and `]` to navigate back and forward a page at a time.