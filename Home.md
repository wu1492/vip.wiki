## Introduction

To implement the system team's database and other designs, having an operating system running on the CPU would be necessary. With the multi-thread function, our processor could also process multiple tasks at the same time, which will be helpful for expanding the functionality of this voting machine. 

After investigating several real-time operating systems that could work on embedded chips, I found RT-thread nano to be the most suitable one because it supports the RISC-V structure and it only requires 1.2K RAM and 4k ROM. RT-thread nano is also easy to port and use.

![](https://github.gatech.edu/ConfigurableComputing/vip/blob/master/Processor/Siyu_Code/note_pic/nano-arc.png)

## Implementation
### RT-Thread compilation
The first step is to compile the rt-thread with the toolchain of riscv32-unknown-elf-gcc. The rt-thread code can be found at [this](https://github.gatech.edu/ConfigurableComputing/picorv32/tree/swu390/rtos/rt-thread/rtthread-nano) folder.

```
$ cd rtthread-nano/rt-thread/bsp/picorv32_blink/
$ mkdir build & cd build
$ cmake ../
$ make
```
### Create memory initialization file
After compiling the firmware, now we have a binary file. But the Vivado only supports .coe file, so we need to convert its format.

In the picorv32/rt-thread/bin2mif folder, there's a bin2mif.py file created by rt-thread team that could convert the binary file to mif format, which is supported by the Altera FPGA.

```
$ python3 bin2mif.py rt-thread.bin rt-thread.mif
```

After generating the .mif file, we can manually convert it to .coe format using text editor:

1. Delete the address label using regular expression by replace "	[0-f][0-f][0-f][0-f]: " with "".

2. Replace all ';' with ',' except for the final ';'

3. Add coe header

```
memory_initialization_radix=16;

memory_initialization_vector=
```

The correct memory initialization file can be found at here: [rt-thread.coe](https://github.gatech.edu/ConfigurableComputing/picorv32/blob/swu390/rtos/rt-thread/SoC/rt-thread.coe)

### Create SoC
#### Add source file to project
All .v files in [this](https://github.gatech.edu/ConfigurableComputing/picorv32/tree/swu390/rtos/rt-thread/SoC) folder should be added to the source in vivado. The hx8kdemo module in hx8kdemo.v is the top module.


These files are modified based on the picosoc in [this](https://github.gatech.edu/ConfigurableComputing/picorv32/tree/master/picosoc) folder (original picoSoC developed by PICORV32 developers). There are several modifications to replace reg memory with block memories to enlarge the memory size and enhance efficiency. There are also modifications to the picoSoC to trigger UART interrupt.

For better understanding, I created this diagram which shows the basic architecture of the updated SoC (control signals are omitted for simplicity):

![](https://github.gatech.edu/ConfigurableComputing/vip/blob/master/Processor/Siyu_Code/note_pic/soc.png)

    pico_rom: instruction memory, initialized with rt-thread.coe file

    pico_ram: data memory, initialized with all 0s

    simpleuart: communication module to send and receive data in UART protocol with a baud rate of 115200.

    spimemio: communication module to send and receive data in SPI flash protocol (not tested)

    iomem: module for MMIO (currently used another ram module, feel free to change it to any io module or devices)

There's also a logic analyzer module that I created for debugging.

#### Create block memory
Here are several block memory modules for ROM and RAM
##### blk_mem_gen_1
This is used in soc_mem.v
![](https://github.gatech.edu/ConfigurableComputing/vip/blob/master/Processor/Siyu_Code/note_pic/ram_1.png)
![](https://github.gatech.edu/ConfigurableComputing/vip/blob/master/Processor/Siyu_Code/note_pic/ram_2.png)
##### blk_mem_gen_2
This is used in rom.v
![](https://github.gatech.edu/ConfigurableComputing/vip/blob/master/Processor/Siyu_Code/note_pic/rom_1.png)
![](https://github.gatech.edu/ConfigurableComputing/vip/blob/master/Processor/Siyu_Code/note_pic/rom_2.png)
![](https://github.gatech.edu/ConfigurableComputing/vip/blob/master/Processor/Siyu_Code/note_pic/rom_3.png)

#### Create PLL Module
A PLL, or clock wizard, module is required to generate a suitable clock frequency for the UART, SPI, and CPU core.
The input frequency from the ZYNQ-7000 is 125 MHz. The output frequency should be 75 MHz with a 0-degree shift. The frequency is very important for the UART baud rate.

#### Create Logic Analyzer (optional)
A logic analyzer with 3 1-bit inputs is created in the hx8kdemo.v for debugging. This is totally optional.

### Simulation
A testbench is created at here: [hx8kdemo_tb.v](https://github.gatech.edu/ConfigurableComputing/picorv32/blob/swu390/rtos/rt-thread/testbench/hx8kdemo_tb.v)

I modified this file from the original picoSoC [testbench](https://github.gatech.edu/ConfigurableComputing/picorv32/blob/swu390/rtos/picosoc/hx8kdemo_tb.v).

I didn't use the SPI flash for simplicity. The correct "\|/ -RT- Thread" output should be seen on iomem_wdata. A corresponding serial output should also be identified on the ser_tx.
Here's my simulation result:
![](https://github.gatech.edu/ConfigurableComputing/vip/blob/master/Processor/Siyu_Code/note_pic/soc_tb.png)

### Create BitStream and test with the logic analyzer
After synthesis, implementation, and bitstream generation with the [configuration file](https://github.gatech.edu/ConfigurableComputing/picorv32/blob/swu390/rtos/rt-thread/PYNQ-Z1_C.xdc), I uploaded this SoC to the PYNQ-Z1 board and tested with logic analyzer.
Here's the result:
![](https://github.gatech.edu/ConfigurableComputing/vip/blob/master/Processor/Siyu_Code/note_pic/ser_tx.png)
As multiple 1-to-0 changes are detected on the ser_tx wire, data is coming out from the SoC, meaning it's working.

### Setup Serial to USB Circuit
As RS232 is no longer supported by the latest computers, I created the circuit below using [USB to TTL converter board](https://www.amazon.com/FT232RL-Serial-Converter-Adapter-Arduino/dp/B07XF2SLQ1/ref=sr_1_3?%20crid=1QS0HAJLAUNCG&keywords=3.3V+5V+FT232RL+USB+to+TTL&qid=1650425021&s=electronics&sprefix=3.3v+5v+ft232rl+usb+to+ttl%2Celectronics%2C50&sr=1-3) to convert the UART signal into USB format. In this way, my computer could receive and decode the serial signal sent from the SoC.
![](https://github.gatech.edu/ConfigurableComputing/vip/blob/master/Processor/Siyu_Code/note_pic/uart.png)
![](https://github.gatech.edu/ConfigurableComputing/vip/blob/master/Processor/Siyu_Code/note_pic/circuit.jpg)

### Setup Terminal on Personal Computer
I used [PuTTY](https://www.putty.org/) to receive and decode the serial signal. It can also help us send data to the SoC through ser_rx.
It's very easy to use. I just need to set the correct serial line name (check device manager for Windows) and baud rate (115200).
![](https://github.gatech.edu/ConfigurableComputing/vip/blob/master/Processor/Siyu_Code/note_pic/putty_config.png)

### Result
After setting up the serial circuit and terminal, I successfully made the rt-thread and modified SoC work. Demo is a demo program that can be found at here: [main.c](https://github.gatech.edu/ConfigurableComputing/picorv32/blob/swu390/rtos/rt-thread/rtthread-nano/rt-thread/bsp/picorv32_blink/applications/main.c).

![](https://github.gatech.edu/ConfigurableComputing/vip/blob/master/Processor/Siyu_Code/note_pic/result.png)

## Benefit of RTOS
### Platform to combine the design of the system team and hardware team with our processor
>This operating system and the SoC made it possible to run programs that System teams created on the picorv32 CPU. It is capable of having some complicated designs and software (like OpenGL) running on the SoC. It is also capable of handling the MMIO modules created by the hardware team.
### Multi-function handling
>This operating system could run multiple threads at the same time, meaning it could handle multiple tasks at the same time (like multiple voters, or vote and print real-time results at the same time)
### Better security
> As the rt-thread is capable of handling memory management, it could prevent malicious memory reading or invalid read due to bugs.
### Possible to test different security designs
>With this operating system, the MPU security design that I created for the midterm presentation could be implemented and tested.
### 
