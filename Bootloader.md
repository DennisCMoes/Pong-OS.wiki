## What is a Bootloader?

A **bootloader** is a very small set of code. It is responsible for loading a more complex operating system kernel. The i386 architecture let's the bootloader run in Real Mode. This is a 16-bit environment which is available on all the x86 processors. And its set to 16-bit by default for backwards compatibility.

## Bootloader Responsibilities

Our bootloader has the following responsibilities:

1. **Load disk storage into memory**
1. **Switch to 32-bit Protected Mode**
1. **Load the kernel** into memory at address `0x10000`
1. **Transfer control** to the kernel by executing a jump to its entry point

## Layout

The bootloader is a very compact program which is limited to **512 bytes**. To tell the system that this part is bootable, the final two bytes of the bootloader contains the signature `0xAA55`, which the BIOS interprets as a boot sector.

## Global Descriptor Table (GDT)

The **Global Descriptor Table (GDT)** is defined during the bootloader stage 0. The GDT is a data structure which is most commonly found in x86 systems that describes about memory segments and their properties. Each entry in this table is **8-bytes** that specifies the base address, size, and access permissions for a memory segment.