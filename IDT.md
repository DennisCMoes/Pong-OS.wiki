## What is the IDT?

The **interrupt Descriptor Table (IDT)** is a data structure specific to x86 systems which are running in **32-bit Protected Mode**. It works as a lookup table that maps interrupts vectors to their corresponding **Interrupt Service Routines (ISRs)**. These ISRs are responsible for handling hardware and software interrupts.

## IDT Gate Types

The IDT contains three main types of entries, known as **gates**:

1. **Interrupt Gates**: For external events like hardware IRQs
1. **Trap Gates**: For exceptions and errors in program execution

## Interrupt Gate

An ** Interrupt Gate** specifies the ISR for a given interrupt vector. So when an interrupt occurs, we can use the gate selector to get the offset to the ISR. During the ISR execution, further interrupts are masked until the `IRET` instruction is executed.

## Trap Gate

A **Trap Gate** is similar to an Interrupt Gate but it does not disable interrupts when it is invoked. It is typically used for exceptions where nested interrupts might occur.