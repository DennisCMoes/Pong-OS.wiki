## What is an IRQ?

An **Interrupt Request (IRQ)** is a signal from hardware to the CPU, indicating that attention is needed. Whan an IRQ is received, the CPU temporarily halts the current program and invokes the associated ISR to handle the event.

## IRQ Handling

1. A hardware device triggers an IRQ (for example, a key press)
1. The **Programmable Interrupt Controller (PIC)** translates the IRQ into an interrupt vector and signals the CPU
1. The CPU acknowledges the interrupt and retrieves the interrupt vector from the PIC
1. The CPU executes the corresponding ISR, which resolves the interrupt

## What is an PIC

The **Programmable Interrupt Controller (PIC)** is a crucial hardware component in many x86 systems for handling interrupts. Its primary role is to be the bridge between an interrupt request (IRQ) hardware devices and the CPU. Since the CPU cannot handle multiple interrupts at the same time, the PIC ensures that interrupt requests are prioritized, queued, and delivered to the CPU in an ordely manner.

## PIC Workflow

1. **Device Sends an IRQ**: A hardware device (such as a keyboard or timer) triggers an interrupt by asserting its IRQ line connected to the PIC
1. **PIC Prioritizes IRQs**: The PIC determines if this IRQ should be forwarded to the CPU based on priority and masking settings
1. **CPU acknowledges the Interrupt**: The CPU sends and **Interrupt Acknowledge (INTA)** signal to the PIC
1. **PIC Returns the Interrupt Vector**: The PIC responds to the INTA signal by sending the interrupt vector which is coupled to the IRQ. The CPU uses this vector to locate the ISR in the IDT