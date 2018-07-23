# System Overview
The ArmBoy project is one of developing a hand held game system, yes, but also one of developing
a robust and adaptable operating system for Cortex-M3/4 devices. With the possibility of porting
to any ARMv7 architecture with very minor changes. The System is heavily abstracted and separated
to maintain maximum flexibility in purpose and in platform. The system is composed of 5 major parts:

1. [Kernel Core](https://github.com/CanadianCommander/armboy-kernel). The kernel core is the main part of the operating system. Its job is to
manage system resources, CPU, SRAM and FLASH; handle dynamic modules, both user and kernel; and
expose core peripheral functionality to user land applications. Perhaps more interesting is not what it dose but,
what it does not do. The kernel core does not directly manage hardware (platform agnostic) and it does not include
any application specific functionality. Ex: though the ArmBoy is a hand held gaming system the
kernel core has no notion of this. Thus, the kernel core can easily be re-purposed to any other application
without a firmware update.

2. [Hardware Abstraction layer](https://github.com/CanadianCommander/sam3x8eHardwareAPI). The hardware abstraction layer
is a library used by the kernel core so that it does not need to know how the hardware on which it runs works.
This allows the kernel core to be easily recompiled for different hardware targets.

3. Kernel modules, such as the [LCD Driver](https://github.com/CanadianCommander/armboy_SSD1289lcdDriver), [File System Driver](https://github.com/CanadianCommander/armboy-fs)
and [User Input Driver](https://github.com/CanadianCommander/ArmboyInputDriver). These modules and more,
handle peripheral devices and give the system purpose (like being a hand held gaming system).
For example the LCD driver works much like a modern graphics driver. It handles the screen hardware and exposes a rendering interface via
system calls, that user land applications can then call indirectly through an API. This is very similar
to, graphics driver + OpenGL / DX / Vulkan. Furthermore, all kernel modules are dynamic. That is
they can be modified, loaded and unloaded at run time. For example, if an application wishes to
read data from an IDE hard drive (default driver only supports SD cards), it need only request
the kernel core to load an IDE hard drive kernel module (assuming one is installed ofc). Then
seamlessly the user land application can start reading data off the drive and when done it can
unload the module to save SRAM.

4. [System API](https://github.com/CanadianCommander/armboy-api). The system api exposes kernel core,
kernel module and utility functionality to user-land applications. Think Windows API or Unix API. This API
is simply a convenience layer so that application programmers need not make ugly system calls all over there code.
This API hides system calls for convenience and provides some bonus utility functions along the way, such as text rendering.

5. User-land  applications. The final piece of the puzzle, user-land applications give the system direction. User-land applications utilize all
the aforementioned infrastructure to produce games or anything you can imagine. As with kernel modules, user-land applications
are dynamic and can be loaded both from the SD card and through the serial interface for debugging.

All these parts come together to form the ArmBoy Gaming System!

## System Architecture
The below image shows the basic orginization of the ArmBoy system. User applications are un-privileged thus,
unable to directly communicate with hardware rather all such operations must move through system calls. Kernel
modules, kernel core and hardware abstraction layer execute in the privileged context. Finally the memory map
of the system is depicted.
![Memory Map](https://github.com/CanadianCommander/armboy-kernel/blob/master/doc/highLevelArchitecture.pdf)

### Execution modes on Cortex-M systems
On Cortex-M based systems there are two execution modes and two privilege levels. The modes of execution are
Thread and Handler, while the privilege modes are privileged and unprivileged. The processor enters Thread execution mode on reset (power up) or on exception return, assuming
no other pending exception. The other mode, Handler mode is active when entering an interrupt handler. Thread mode can be either
privileged or unprivileged while Handler mode must be privileged. Finally the processor has two stack pointers,
the master stack pointer (MSP) and the process stack pointer (PSP). either the MSP or PSP can be used in
Thread mode while Handler mode uses the MSP.

**Possible states**

- Privileged Thread mode using MSP or PSP
- Unprivileged Thread mode using PSP
- Handler mode using MSP

They ArmBoy system jumps between these three modes when context switching. The primary way in
which one switches states is by returning to a special address on exception return.

| instruction    | result |
| -------------- | ------ |
| `bx 0xFFFFFFFD`| return from interrupt in to unprivileged thread mode using PSP |
| `bx 0xFFFFFFF9`| return from interrupt in to privileged thread mode using MSP |

### Context Switching


## Kernel Monitor

# Dynamic Loader

## Kernel Modules

## User Applications

# Standard Kernel Modules / Peripherals

## Input Driver

## Display Driver

## Boot Module

## SD / File System Driver
