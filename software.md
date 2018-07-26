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
![Memory Map](https://github.com/CanadianCommander/armboy-kernel/blob/master/doc/highLevelArchitecture.png)

### Software Stack
The ArmBoy software stack is built on principles of reusable design, with layers by in large constrained to "talking" to the layer immediately bellow it. I do not state this as an absolute because the kernel modules are
"part" of the kernel (linked against the kernel). That is to say they can call kernel functions and user kernel
variables as easy as if they where part of the kernel. As such they may make direct access to the hardware abstraction layer. Another key division between layers is that between User Applications and Kernel modules. This relationship requires a different approach as User Applications are unprivileged while kernel modules are privileged, as such user land applications cannot directly call functions in kernel modules (if this where so
  then user applications would have to be privileged). Thus to allow user-land applications to invoke kernel
  module functionality the hardware system call functionality of the Cortex-M ARM chips is used. This gives
User Applications an almost complete independence from operating system. As mentioned before a key tenant of
this systems design is adaptability, this software stack reinforces that idea.


### Memory Map.
As stated earlier the memory map is dependent on system architecture. Thus the detailed information following
will be hardware specific.

**Sam3x8e Cortex-M3 Memory Layout.** The sam3x8e chip as with many micro controllers sports both SRAM and FLASH
memory. It has 96KB of SRAM and 512KB of Flash. The SRAM is divided in to three chunks. At the lowest address
we find 6912 Bytes of kernel reserved memory. Following that we find 86319 Bytes of free dynamic memory
for use by applications or kernel modules. Finally at the top of SRAM we have 5072 Bytes for the kernel stack, which remember is shared by kernel modules. Now for the Flash. On the sam3x8e flash memory is divided in to two
"planes" of 256 KB each. For the most use cases the existence of two planes has no effect, after all they appear as one continuous block of memory. There is however one key restriction to be aware of, if you are writing to a flash plane you cannot read from it at the same time. This presents a problem, where by the kernel code that is writing to the flash is its self running on the flash. Thus when writing the flash the CPU cannot fetch the next instruction of the program because reading the flash is not allowed while writing it. To get around this problem the first data plane (low 256KB) is reserved entirely for the kernel core (even though it uses only 25-30% of it), while the second plane (high 256KB) is used exclusively for kernel module storage.

## Context Switching
The ArmBoy uses a context switching mechanism detailed in countless pieces of computer science literature. That being involuntary interrupt based CPU time sharing. Due to the well documented nature I will not focus on the
idea of context switching rather, how it is done on a Cortex-M ARM system (my only other experience being AVR based systems). When context switching on a Cortex-M system one must keep a few things in mind, modes of execution, nested interrupts and stack layout.

### Execution modes on Cortex-M systems
On Cortex-M based systems there are two execution modes and two privilege levels. The modes of execution are
Thread and Handler, while the privilege modes are privileged and unprivileged. The processor enters Thread execution mode on reset (power up) or on exception return, assuming
no other pending exception. The other mode, Handler mode is active when entering an interrupt handler. Thread mode can be either
privileged or unprivileged while Handler mode must be privileged. Finally the processor has two stack pointers,
the master stack pointer (MSP) and the process stack pointer (PSP). These stack pointers are closely tied to execution mode and privilege level. Where either the MSP or PSP can be used in
Thread mode. MSP if privileged code and PSP if unprivileged code. On the other hand, Handler mode must use the MSP.

**Possible states**

- Privileged Thread mode using MSP
- Unprivileged Thread mode using PSP
- Handler mode using MSP

They ArmBoy system jumps between these three modes when context switching. The primary way in
which one switches states is by returning to a special address on exception return.

| instruction    | result |
| -------------- | ------ |
| `bx 0xFFFFFFFD`| return from interrupt in to unprivileged thread mode using PSP |
| `bx 0xFFFFFFF9`| return from interrupt in to privileged thread mode using MSP |
| `bx 0xFFFFFFF1` | return from interrupt int to privileged handler mode using MSP |

*the last of these instructions must only be issued if there is another pending interrupt*

### Nested Vector Interrupt Controller (NVIC)
The NVIC is a peripheral device common to all Cortex-M devices that allows the programmer to configure and handle system interrupts. Operations include, disabling and enabling specific interrupts; setting interrupt priority and checking current interrupt state. Not all interrupts however are created equal. While most interrupts can have there priority changed some "system" interrupts cannot. Unfortunately one such interrupt is the, `SysTick_IRQ` an interrupt of grate importance to context switching.

Another key feature of the NVIC which may be strange to AVR programmers is the notion of, nested interrupts and priority. In AVR interrupt handling the one key rule I remember is disable interrupts during handling of an interrupt. This is not the case on the ARM system. On an Cortex-M system, interrupts can be preempted by interrupts of a higher priority (lower number) and interrupts can queue them self's for execution if the current interrupt is of higher priority then themselves. Furthermore, it seems that if an interrupt pends for to great a time it will be lost. This interrupt system introduces considerable uncertainty in to the path of execution. This uncertainty must be managed when context switching.

### Interrupt Stack Frame
ARM Cortex-M devices (with FPU disabled where applicable) push this frame to the stack on interrupt.
```
/****** Stack *********//*
xPSR
PC
LR
R12
R3
R2
R1
R0
*//********************/
```
Following the above stack items I add these just to be safe.
```
/** Extra Stack Values ***//*
R11
R10
R9
R8
R7
R6
R5
R4
*//********************/
```
### Context Switching mechanism
![Memory Map](https://github.com/CanadianCommander/armboy-kernel/blob/master/doc/ContextSwitching.png)
The above diagram depicts the contexts switching process. In it there are three different colors of arrows,
each of which depicts a different execution path. One path for entering application code and two for returning to kernel code. The return to kernel code requires to different paths depending on the state of execution the processor is in when the involuntary context switch is triggered. This is needed because when switching back to the kernel the applications stack must be preserved and the kernel stack must be restored but, if the processor was executing an interrupt handler when a context switch is triggered the kernels stack will be filled with stack frames form the interrupt handler (because interrupts use the kernel stack). Thus the context switching code will save a some what corrupted set of application registers and leave the kernel in some sort of state where by its stack is completely corrupted with interrupt handler stack frames. To solve this problem the PendSV IRQ is used. The PendSV interrupt is set to minimum priority (255) so that when control is inside said interrupt one can be sure that. (1) control has directly entered this interrupt from application code, insuring register integrity. (2) the kerels stack is completely free of interrupt handler stack frames.

**Context Switching implementation (MACRO definitions available in cSwitch.h)**
```
  void SYS_TICK_IRQ(void){
    toUser = false;
    triggerPendSV();
  }

  __attribute__ ((naked)) void PENDSV_IRQ(void) {
    if(toUser){ // <-- danger! if compiler decides to use registers other than r0-r3 hear we are fucked.
      SAVE_STATE();
      RESTORE_STATE_PSP();
      IRQ_RET_PSP();
    }
    else{
      SAVE_STATE_PSP();
      READ_PSP((uint32_t)currentPd->stackPtr);
      RESTORE_STATE();
      IRQ_RET_MSP();
    }
  }

  __attribute__ ((naked)) void __launchProcess(uint32_t * sp){
    asm("push {lr}\n");
    MSP_TO_PSP((uint32_t)sp); // "MSP_TO_PSP(sp)" is misleading. should really read SET_PSP(sp).
    triggerPendSV();
    asm("pop {pc}\n");
  }

  void launchProcess(uint32_t * sp){
  toUser = true;
  startSysTick();
  __launchProcess(sp);
  //return here in CONTEXT_SWITCH_INTERVAL ms
  stopSysTick();
}
}
```

- **Green:** these arrows depict the path taken when context switching from the kernel to a user mode application.
To perform this switch, the kernel first initializes the application stack to appear as if the application was interrupted (this setup it only required for first switch, subsequent switches do not require this step). Then the kernel triggers a PenSV interrupt. The handler of this interrupt performs a returns to unprivileged thread code through the uses of the `bx 0xFFFFFFFD` instruction discussed in, **Execution modes on Cortex-M systems**. At this point the switch to application code is complete.

- **Blue:** These arrows show the path taken on return to kernel code. This path of execution is triggered by a hardware timer that the kernel configured before switching in to user code. In the current kernel such a timer is set to trigger every 150ms (long quanta I know). When the timer triggers a SysTick IRQ interrupt is raised. At this point the execution path diverges. If SysTick IRQ is triggered while the processor is executing application code then all is well and the switching mechanism can continue as normal. However, if the processor is currently handling another interrupt such as a SysCall IRQ execution moves to the realm of the **red arrows (see below)**. Now let us assume that when SysTick IRQ is triggerd the processor is in application code. In such a case the user code is interrupted and the handler code for SysTick IRQ triggers a PendSV IRQ and returns. Technically SysTick IRQ returns to application code but because a PendSV interrupt is pending, user code is again immediately interrupted and control is shifted to the PendSV handler. In the PendSV a `bx 0xFFFFFFF9` instruction is executed to return to kernel code.

- **Red:** These arrows show the special case path invoked when the SysTick IRQ is triggered during the handling of another exception (most likely a system call). First SysTick IRQ is triggered and executes as normal. however instead of continuing the switch to the kernel after SysTick IRQ finishes, execution returns to the IRQ that was being serviced before SysTick IRQ was raised. Said interrupt is given as much time as necessary to finish. When it and all other pending interrupts finish control is shifted to the PensSV handler and execution continues as normal.

## Kernel Monitor

# Dynamic Loader

## Kernel Modules

## User Applications

# Standard Kernel Modules / Peripherals

## Input Driver

## Display Driver

## Boot Module

## SD / File System Driver
