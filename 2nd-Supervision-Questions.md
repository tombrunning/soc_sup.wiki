**Short questions**
1. Why is it important for the designer (aka architect) to be able to quickly perform ‘what-if’ design partition experiments and how much accuracy do they need to deliver?

2. Why does an FPGA have more than one order of magnitude less logic density than an ASIC made from the same geometry silicon?

3. What functional blocks were ‘hardened’ in second generation FPGA’s compared with the very early ones that only had flip-flops, LUTs and I/O blocks? (By hardended we mean implemented as a connectable, mask-programmed resource rather having to be implemented out of programmable logic).

4. Why have FPGAs increasingly hardened more and more IP blocks? Give three mainstream example block types.

5. Explain Verilog’s blocking and non-blocking assignment statements. Show how to exchange the contents of two registers using non-blocking assignment. Show the same using blocking assignment.

6. Convert the following behavioural RTL into an unordered list of (pure) RTL non-blocking assignments:
```Verilog
always @(posedge clk) begin
    foo = bar + 22;
    if (foo > 17) foo = 17;
    foo_final = foo;
    foo = 0;
end
```

7. Give an RTL design for a component that accepts a five-bit input, a clock and a reset and gives a single-bit output that holds when the running sum of the five-bit input exceeds 511.

8. Consider a FIFO component that accepts 16-bit writes and provides 8-bit reads. Internally it is implemented with a 128-byte SRAM with organisation 128x8. A revised implementation uses an SRAM with organisation 64x16. Which implementation offers better throughput and which (if any) suffers from structural a hazard?


**Long questions**

`Question 1`

Identify the structural hazards in the following fragment of Verilog. What holding registers are simplistically needed if the main array (called daza) is a single-ported RAM? What if it is dual ported ? Can all the hazards be removed be recoding the algorithm?

```verilog
module FIBON(clk, reset);
    input clk, reset;
    reg [15:0] daza [32767:0];
    integer pos;
    reg [3:0] state;

    always @(posedge clk) begin
        if (reset) begin
             state <= 0;
             pos <= 2;
        end else begin
          case (state)
              0:begin
              daza[0] <= 1;
              daza[1] = daza[0];
              state <= 1;
            end
            1: begin
                daza[pos] <= daza[pos-1]+daza[pos-2];
                if (pos == 32767) state <= 2; else pos <= pos + 1;
            end
         endcase // case (state)
       end //else
    end // always
endmodule
```
`Question 2`

Modify (fold in space) the following RTL code so that it uses half-as-many ALUs and twice-as-many clock
cycles to achieve the same functionality as the following component:

```Verilog
module TOFOLD(clk, reset, start, pp, qq, gg, yy, ready);
    input clk, reset, start;
    input [7:0] pp, qq, gg;
    output reg [7:0] yy;
    output reg ready;
    integer state;

    always @(posedge clk) begin
        if (reset) begin
            state <= 0;
            ready <= 0;
        end else case (state)
            0: if (start) state <= 1;
            1:begin
                yy <= (pp*gg + qq*(255-gg)) / 256;
                ready <= 1;
                state <= 2;		
            end
            2: if (!start) begin
                ready <= 0;
                state <= 0;
            end
        endcase // case (state)
    end
endmodule
```

`Question 3 (Optional)` Design Partition:

 a) What are the major costs and risks in SoC development?

 b) What factors commonly influence the choice between using standard parts and an ASIC or SoC?

 c) What factors tend to make a hardware implementation perferable to a software implementation? Give an example of each approach.

 d) When is a standard processor preferable to a custom processor?