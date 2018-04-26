**Short questions:**
1. What is meant by the address space and the address map of a computer?
2. Why is it common practice for the interrupt signal to be deasserted by an IO device when the status is read?
3. A single LED is connected to a single GPIO pin of microcontroller. Sketch C or assembler code to make the LED flash at 1 Hertz.
4. Why do devices have multiple clock domains? What precaution is needed when crossing clock domains? How does this influence the protocol or framing for messages crossing between domains?
5. A 64-bit bus is clocked at 200 MHz. A target always takes 4 clock cycles to respond to acknowledge a write. What is the write throughput for a transaction size of one word? How could write posting or larger transactions improve performance?
6. What, in theoretical terms, might be the minimum content for a FPGA configurable logic block?
7. Why is DRAM so much slower than SRAM in terms of latency and throughput? Why then do we use it?
8. What is the main difference between a standard cell design and a gate array? Which can be mask programmed and which can be field programmed?

**Long questions:**

`Question 1`

Swapping bit order in a word requires an expensive sequence of instructions on many processors. However, it can be done instantly in wiring. It is proposed to provide an I/O device with three registers respectively of width 8, 16, 32 bits. Any word written to such a register can then be immediately read back with its bits swapped.

a) Give the programming model for such an I/O device and sketch RTL or the circuit diagram for the actual device.

b) How should such a device be connected to the processor such that it actually saves time or energy compared with the sequence of instructions approach? Discuss various wiring possibilities and their pros and cons.

For your reference, here is some C code (from the ARM ISS), one quarter of this meets one of third of our specification:
```c
switch(size_code)
{
    case 0: //Reverse byte order in a word.
        d = ((d>>24) & 0xFF) | ((d>>8) & 0xFF00) | ((d<<8) & 0xFF0000) | ((d<<24) & 0xFF000000);
        break;
    case 1: //Reverse byte order in each halfword independently.
        d = ((d>>8) & 0x00FF00FF) | ((d<<8) & 0xFF00FF00);
        break;
    case 2: //RBIT - (a full butterfly) reverse the bit order in a 32-bit word.
        d = ((d>>16) & 0x0000FFFF) | ((d<<16) & 0xFFFF0000);
        d = ((d>>8) & 0x00FF00FF)  | ((d<<8)  & 0xFF00FF00);
        d = ((d>>4) & 0x0F0F0F0F0) | ((d<<4)  & 0xF0F0F0F0);
        d = ((d>>2) & 0x333333333) | ((d<<2)  & 0xCCCCCCCC);
        d = ((d>>1) & 0x555555555) | ((d<<1)  & 0xAAAAAAAA);
        break;
    case 3: //REVSH      Reverse byte order in the bottom halfword, and sign extend to 32 bits.
        d = ((d >> 8) & 0xFF) | ((d<<8) & 0xFF00);
        if (d & 0x8000) d |= 0xFFFF0000;
        break;
}
```

`Question 2`

Sketch a set of typical macro definitions in C suitable for making low-level hardware access to the device of the previous question. Also give the ‘device driver’ which is three methods that user code can call. (This is not a typical device driver since the whole unit should appear stateless and does not do any I/O.)
What must be done about thread saftey?

`Question 3`

a) Sketch the block diagram for a SoC with one processor, one SRAM, one ROM, one Counter/Timer block
and one PIO section, all connected to a single bus without any bus bridges.

b) List the (main) net-level interface signals needed for a bus port that enables multiple bus operations to be in flight at once (such as the BVCI port lectured, or an IP block interface of similar functionality) and explain the protocol.

c) Is it appropriate for DMA to be supported or used in the SoC of part a)?

d) How are interrupt signals routed in the SoC of part a)?

e) What modifications are needed if a second processor core were to be added ?

`Question 4`

For this question, use the following figures and assume values for or look up values of any other information that you feel you need. Credit is awarded for the method and not for the numerical results.
 
<img src="https://github.com/tombrunning/SoC_sup/blob/master/energy1.png" width="300">

A processor core in the above technology uses 200k gates, excluding cache memories. It has two operating conditions: 100 MHz at 0.9 volts or 400 MHz at 1.4 volts. The average net activity ratio during halt is negligible and 0.3 when running.

_Give all working and intermediate results. State any additional assumptions you need or use._

a) Estimate the area of the processor.

b) Compute the power consumed per gate at each operating condition when driving a tracks of 0 mm and 1 mm.

c) Estimate the power consumption of the processor core when halted and running for each operating condition.

d) Compared with having the processor running at full performance all the time, how much power is saved just by halting the processor when it is idle?

e) How much power is saved by dynamic frequency scaling?

f) How does dynamic frequency scaling compare with halting?

g) How much power is saved by combined dynamic voltage and frequency scaling?

h) How much power might be saved by power gating (i.e. power isolation)?

i) Estimate the relative costs of performing a 32 bit addition and sending the 32 bit result 1 mm over the chip.