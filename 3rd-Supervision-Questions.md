**Short questions**
1. What is the purpose and effect of the timing quantum in the loosely-timed model? Why might a transactional system exhibit different behaviour as the quantum is adjusted? Is this useful or just bad?

2. What minimal parts of a system need to be modelled to get very accurate cache-hit metrics?

3. What is binding step duing HLS? What suffers if it is done poorly?

4. General C code is known to suffer from alias problems. What does this mean and why might it degrade HLS?

5. Why does an HLS solution typically consume at least an order of magnitude less power than a software implementation?

6. Will a classical datapath and sequencer approach generate fully-pipelined solutions?

7. What, if any, do the following RTL concepts play in ESL modelling ? a) 4-valued logic, b) cycle-accurate model, c) structural netlist.

**Long questions**
1. Why adapt a general-purpose language like C++ for hardware use when special hardware languages exist?

2. To what level of detail can a gate-level design be modelled using SystemC, would one ever want to do this and what simulation performance might be achieved?

3. Sketch SystemC code for a shim function that converts a transactional port from blocking to non-blocking, or vice versa. (n.b. One direction is harder than the other).

5. Sketch a TLM model of a bus bridge and say what arbitration, queuing and address translation policies it implements. Hint: a high-level model will likely lead to the shortest answer. It can be about six lines of code per direction. Syntax details are unimportant and, as always, pseudocode is acceptable.

6. (Optional) Define each type of modelling: cycle-accurate, approximately-timed, loosely-timed, untimed.

7. (Optional) What is the main advantage of loose timing?
