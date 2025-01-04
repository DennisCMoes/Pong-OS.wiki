## What is an ISR

What are the ISRs? The **Interrupt Service Routines (ISRs)** are functions that handle interrupts. When an interrupt occurs, the CPU will halt the current execution and invoke the appropriate ISR based on the interrupt vector that is stored in the IDT.

## ISR Workflow

1. The Interrupt vector is retrieved from the IDT
1. The coupled ISR is executed
1. The `IRET` instruction is called to return control to the interrupted program

## Example: Keyboard Interrupt (IRQ#1)

When a key is pressed:

1. The keyboard controller triggers **IRQ#1**
1. The PIC translates **IRQ#1** into an interrupt vector and signals the CPU
1. The CPU calls the ISR associated with **IRQ#1** to process the key press event