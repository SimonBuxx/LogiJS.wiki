### These are all sketches that are built-in right now in alphabetical order:
* **1-demux**
Demultiplexer with one control bit
* **1-mux**
Multiplexer with one control bit
* **2BitCounter**
Synchronous counter with two output bits (range 0-3)
* **2BitDec**
Decoder for two bits
* **2-demux**
Demultiplexer with two control bits
* **2-mux**
Multiplexer with two control bits
* **3-demux**
Demultiplexer with three control bits
* **3-mux**
Multiplexer with three control bits
* **4BitAlu**
Arithmetic Logic Unit with four bits in- and output.
The three bits inputs are as follows: 0 - no operation; 1 - logical or; 2 - logical and; 3 - add; 4 - sub (A-B, set C),
5 - logical xor; 6 - no operation; 7 - no operation
* **4BitCounter**
Synchronous counter with four output bits (range 0-15)
* **4BitDec**
Decoder for four bits
* **4BitFromScratch**
Four bit ripple carry adder made only with basic gates, no dependencies
* **4bitproreg**
Advanced four bit register with three input bits, functions as follows: 0 - no operation; 1 - load; 2 - reset; 3 - set all high; 4 - shift left; 5 - shift right; 6 - invert all; 7 - no operation
* **4BitReg**
Standard four bit register with load and clock, no shifting abilities
* **0213**
Mini control unit activating pin 0-2-1-3 one after another (no practical use, just for testing)
* **advcounter**
Advanced four bit counter with start/stop and load
* **aluslice**
One slice of the four bit ALU, can be concatinated to form an ALU for multiple bits
* **cpu**
A little example for a machine that can run basic algorithms but has no jump.
* **cpunew**
A bigger cpu that features 8x 4 Bits of RAM and an advanced instruction set. The control unit is exported into cpunew_ctrl.
* **cpunew_ctrl**
The control unit for cpunew
* **cpunew_old**
An older version of cpunew with the control unit integrated into the main sketch
* **d-clocked**
A D-Flipflop that accepts the D signal whenever the clock is active, not only on the edges, like d-flipflop does
* **d-flipflop**
D-flipflop with clock and load input, based on the RS-flipflop
* **halbadd**
Half adder made out of two gates
* **newcpu**
Machine that uses advcounter and can do jumps and conditional jumps
* **rs-clocked**
An RS-Flipflop that accepts the R/S signals only if the clock is active
* **rsNoWhobble**
RS-flipflop with some logic that prevents it from going in the unstable ("whobble") state
* **traffic**
Simulation of two traffic lights, one for cars and one for pedestrians. Uses a diode matrix
* **volladd**
Full adder, made out of two half adders and one gate
* **wiremania**
File with almost eightthousand wire segments, for benchmarking purposes. Ruins the performance
but runs fine in simulation mode due to internal compressing
### You can load a sketch by typing the name into the edit field in the top right corner of the LogiJS window and clicking "Load". You can import a sketch as a custom element by clicking "Import".
**At the moment, there is no option to save sketches to the cloud. Please use a local copy when loading or importing own sketches.**
These sketches are not made by professionals and may contain bugs.