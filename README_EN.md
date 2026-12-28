# FemtoRV Physical Implementation: ASIC Flow

> 🌐 **Language:** [Español](README.md) | English

This repository documents the complete design, synthesis and physical implementation process (RTL-to-GDS) of the **FemtoRV** core, a processor based on the RISC-V architecture. The goal of this project is to take a hardware description (HDL) all the way to a layout ready for fabrication. In addition, **Tiny Tapeout** is used to fabricate the chip.

---

## 1. Processor Architecture (FemtoRV)

FemtoRV is a RISC-V core designed to be extremely lightweight and easy to understand. Before starting the physical flow, it is crucial to understand the microarchitecture being implemented and how it connects to the memories and peripherals.

| Port           | Direction     | Description                                      |
| :---           | :---          | :---                                             |
| clk          | Input         | System clock.                                    |
| resetn       | Input         | Active-low reset.                                |
| spi_mosi     | Output        | SPI Flash: Master Out Slave In.                  |
| spi_miso     | Input         | SPI Flash: Master In Slave Out.                  |
| spi_cs_n     | Output        | SPI Flash: Chip Select (active low).             |
| spi_clk      | Output        | SPI Flash: Clock.                                |
| spi_clk_ram  | Output        | SPI RAM: Clock.                                  |
| spi_cs_n_ram | Output        | SPI RAM: Chip Select (active low).               |
| spi_miso_ram | Input         | SPI RAM: Master In Slave Out.                    |
| spi_mosi_ram | Output        | SPI RAM: Master Out Slave In.                    |
| LEDS         | Output        | System status LED output.                        |
| RXD          | Input         | UART: Data reception (Serial In).                |
| TXD          | Output        | UART: Data transmission (Serial Out).            |


Mapping of the internal signals to the standard pins of the Tiny Tapeout 08 project.

| Tiny Tapeout Pin | Direction | Internal Signal (femto.v) | Description / Function        |
| :---            | :---      | :---                      | :---                          |
| ui_in[0]      | Input     | spi_miso                | SPI Flash MISO                |
| ui_in[1]      | Input     | spi_miso_ram            | SPI RAM MISO                  |
| ui_in[2]      | Input     | RXD                     | UART RX (Receive)             |
| ui_in[7:3]    | Input     | N/A                       | Not connected / Reserved     |
| uo_out[0]     | Output    | spi_mosi                | SPI Flash MOSI                |
| uo_out[1]     | Output    | spi_mosi_ram            | SPI RAM MOSI                  |
| uo_out[2]     | Output    | spi_cs_n                | SPI Flash Chip Select         |
| uo_out[3]     | Output    | spi_cs_n_ram            | SPI RAM Chip Select           |
| uo_out[4]     | Output    | spi_clk_ram             | SPI RAM Clock                 |
| uo_out[5]     | Output    | spi_clk                 | SPI Flash Clock               |
| uo_out[6]     | Output    | LEDS                    | User LEDs                     |
| uo_out[7]     | Output    | TXD                     | UART TX (Transmit)            |
| uio_out[7:0]  | Bidir     | N/A                       | Not connected / Reserved     |
| clk           | Input     | clk                     | Global clock                  |
| rst_n         | Input     | resetn                  | Global reset (active low)     |
| ena           | Input     | N/A                       | Enable (always 1)            |

---

## 2. VLSI Design Flow (ASIC Flow)

To turn FemtoRV into silicon, a rigorous design flow was followed, divided into two main stages: **Frontend** (logic design) and **Backend** (physical design).

### 2.1. Logic & Functional Design (Frontend)
This stage focuses on describing the processor's behavior and translating it into digital logic gates.

![Logical Design Flow](Documents/ASIC_Flow/VLSI_design_flow1.png)
*(Reference Diagram 1: Frontend Flow)*

Based on the diagram above, the steps carried out were:

1.  **System Specification & Architectural Design:** Definition of the FemtoRV requirements, that is, the inputs and outputs to the peripherals and the ways of communicating with the processor.
2.  **RTL Description / HDL:** Writing the code in Verilog.
3.  **Functional Verification:** Simulating the RTL to make sure the processor executes instructions correctly.
4.  **Logic Synthesis:** Transforming the RTL code into a *Gate Level Netlist*.
5.  **Logic Verification:** Validating the netlist.

### 2.2. Physical Design (Backend)
Once the logic gates are obtained, the next challenge is to physically place them in the chip area.

![Physical Design Flow](Documents/ASIC_Flow/VLSI_design_flow2.png)
*(Reference Diagram 2: Backend Flow)*

Following the flow shown in the image, the process consists of:

1.  **Partitioning & Chip Planning:** Definition of the floorplan and pins.
2.  **Placement:** Optimal placement of the standard cells.
3.  **Clock Tree Synthesis (CTS):** Synchronized clock distribution.
4.  **Signal Routing:** Physical connection of all the cells.
5.  **Timing Closure:** *Setup* and *Hold* verification.
6.  **Physical Verification:** DRC, LVS and GDSII generation for fabrication.

---

## 3. Fabrication Platform & Template

This project was designed specifically to be fabricated through **Tiny Tapeout**.

### Tiny Tapeout: Quicker, easier and cheaper to make your own chip!

**What is Tiny Tapeout?**
> Tiny Tapeout is an educational project that aims to make it easier and cheaper than ever to get your digital and analog designs manufactured on a real chip.

To learn more and get started, visit: [tinytapeout.com](https://tinytapeout.com).

### Project Template Usage

To guarantee correct integration into the shared chip, it was **necessary to use the official base template**. This ensures the design meets the pin, area and GitHub Actions environment configuration constraints.

* **Base Template:** Tiny Tapeout Verilog Project Template: https://github.com/TinyTapeout/ttsky-verilog-template
* **Project Repository:** `EstebanUnal-Hub/VLSI-UNAL`: https://github.com/EstebanUnal-Hub/FemtoRV_UN
* **Significance:** This template preconfigures the **OpenLane** environment and the pin definitions required for the fabrication shuttle.

---

## 4. Tools & Environment

To replicate this design, a Linux-based environment is required (Ubuntu recommended). The tools used and their specific role within the ASIC flow described in **Section 2** are described below.

### Tool Description

* **OpenLane (The Orchestrator):** The main tool that automates the entire **RTL-to-GDSII** flow. OpenLane connects and coordinates all the other tools (Yosys, OpenROAD, Magic, etc.) to go from Section 2.1 to Section 2.2 automatically.
* **Icarus Verilog & GTKWave:** Belong to the **Functional Verification** stage (Section 2.1). Icarus compiles and simulates the FemtoRV Verilog code, and GTKWave lets you view the waveforms to debug errors.
* **Yosys:** Performs **Logic Synthesis** (Section 2.1). It translates human-readable Verilog code into an optimized list of gates (netlist).
* **OpenSTA:** Critical for **Timing Closure** (Section 2.2). It performs static timing analysis to make sure the processor meets the required frequencies without *Setup* or *Hold* violations.
* **Magic VLSI:** Used in **Physical Verification** (Section 2.2). It lets you view the final layout (.gds) and run design rule checks (DRC).
* **Ngspice:** Transistor-level circuit simulator, useful for analog validation and characterization.
* **Xyce:** High-performance parallel circuit simulator developed by Sandia National Laboratories, used for post-layout SPICE simulations with parallel processing through MPI.

---

### Installation Guide

The commands to set up the tools on Ubuntu are detailed below.

#### 1. Yosys
Framework for Verilog-RTL synthesis.

```bash
git clone https://github.com/YosysHQ/yosys.git
cd yosys
sudo apt install make
sudo apt-get install build-essential clang bison flex libreadline-dev gawk tcl-dev libffi-dev git graphviz xdot pkg-config python3 libboost-system-dev libboost-python-dev libboost-filesystem-dev zlib1g-dev
make config-gcc
make
sudo make install
```

#### 2. Icarus Verilog
Verilog compiler that generates netlists and supports multiple standards.

```bash
sudo apt-get install iverilog
```

#### 3. GTKWave
VCD-compatible waveform viewer.

```bash
sudo apt install gtkwave
```

#### 4. ngspice
Open-source SPICE simulator. A simulator for electrical and electronic circuits that supports JFETs, bipolar and MOS transistors, as well as passive elements such as resistors, inductors, capacitors, diodes and transmission lines, among others. Everything is interconnected in a netlist. Digital circuits are simulated from gates up to complete circuits. The output is one or more plots of current, voltage or other electrical signals, which can be saved to a data file.

```bash
sudo apt-get install build-essential
sudo apt-get install libxaw7-dev

tar -zxvf ngspice-40.tar.gz
cd ngspice-40
mkdir release
cd release
../configure --with-x --with-readline=yes --disable-debug
make
sudo make install
```

#### 5. OpenSTA
Static timing verifier. It can be used to verify a design's timing using standard file formats such as Verilog netlist, Liberty library, SDC timing constraints, SDF delay annotation and SPEF parasitics.

```bash
sudo apt-get install cmake clang gcc tcl swig bison flex

git clone https://github.com/The-OpenROAD-Project/OpenSTA.git
cd OpenSTA
mkdir build
cd build
cmake ..
make
sudo make install
```

#### 6. Magic
Layout tool. Magic is an EDA tool for VLSI physical design, originally developed at UC Berkeley.

```bash
sudo apt-get install m4 tcsh csh libx11-dev tcl-dev tk-dev libcairo2-dev mesa-common-dev libglu1-mesa-dev libncurses-dev

git clone https://github.com/RTimothyEdwards/magic
cd magic
./configure
make
sudo make install
```

#### 7. OpenLane & Docker
RTL-to-GDSII flow.

```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt install -y build-essential python3 python3-venv python3-pip make git

sudo apt install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io

sudo groupadd docker
sudo usermod -aG docker $USER
```

OpenLane installation:

```bash
cd $HOME
git clone https://github.com/The-OpenROAD-Project/OpenLane
cd OpenLane
make
make test
```

#### 8. PDKs & Xyce

**8.1. Open PDK (SKY130) Installation**

The SkyWater 130nm PDK (Process Design Kit) is required for the physical implementation of the design.

```bash
git clone git://opencircuitdesign.com/open_pdks
cd open_pdks

# Configure the build. A --prefix option can be given to install
# in a different place. By default after installation a 
# /usr/local/share/pdk directory is created if no --prefix is provided.
# Example for custom installation directory:
# ./configure --enable-sky130-pdk --prefix=/home/username/share/pdk

# Do the following steps one at a time and ensure no errors are
# reported after each step.
./configure --enable-sky130-pdk 
make
sudo make install
```

**8.2. Xyce Installation**

Xyce is a high-performance parallel circuit simulator, useful for advanced analog simulations.

```bash
git clone https://github.com/ChipFlow/Xyce-build.git
cd Xyce-build/
./build.sh 
sudo make install prefix=/usr/local
```

**Using Xyce:**
```bash
mpirun -np <# procs> Xyce [options] <netlist filename>
```

**Additional resources:**
- RISC-V Python Model: https://pypi.org/project/riscv-model/#files

#### 9. PySpice and analysis tools

**Installing Python dependencies for SPICE results analysis:**

```bash
pip3 install ltspice matplotlib numpy scipy
```

---

## 5. Implementation & Practical Flow

This section describes the practical implementation flow of FemtoRV following the **ASIC Flow** described in Section 2. The process starts with the functional verification of the RTL design through simulation.

### 5.1. Project Structure

The repository contains the main folder `femtoRV_ASIC_Flow/`, organized as follows:

```
femtoRV_ASIC_Flow/
├── sim/                      # Simulation directory
│   ├── cores/                # Simulation models
│   │   ├── sim_spi_flash/    # SPI flash memory model
│   │   └── sim_spi_ram/      # SPI RAM memory model
│   ├── src/                  # RTL source code
│   │   ├── femto.v           # Design top level
│   │   ├── femtorv32_quark.v # RISC-V core
│   │   ├── perip_uart.v      # UART peripheral
│   │   ├── uart.v            # UART module
│   │   ├── MappedSPIFlash.v  # SPI Flash interface
│   │   ├── MappedSPIRAM.v    # SPI RAM interface
│   │   └── proyect.v         # SPI RAM interface
│   ├── tt_um_femto_TB.v      # Main testbench
│   ├── firmware.hex          # Compiled firmware
│   └── tt_um_femto_sim_verilog_2.gtkw  # GTKWave configuration
├── firmware/                 # Firmware directory
│   └── asm/                  # Assembly and C code
└── spice/                    # SPICE simulation directory
    ├── tim_to_pwl.py         # TIM → PWL conversion script
    ├── plot_femto.py         # Results plotting script
    ├── Makefile              # Xyce simulation automation
    └── femto.cir             # Generated SPICE testbench
```

### 5.2. Functional Verification (Frontend Step 3)

This stage corresponds to **step 3** of the Frontend flow described in Section 2.1: **Functional Verification**. The goal is to simulate the RTL to make sure the processor executes instructions correctly.

#### 5.2.1. Firmware Generation

Before simulating the processor, the **firmware** that FemtoRV will run must be generated. This firmware is compiled into `.hex` format so it can be loaded into the processor's memory.

**Location:** `femtoRV_ASIC_Flow/firmware/asm/`

**Firmware Components:**
- `calculator.c` - Main program (calculator)
- `bin_to_bcd.c`, `mult.c`, `div.c` - Math operations
- `putchar.c`, `getchar.c` - UART I/O functions
- `wait.c` - Timing functions
- `bram.ld` - Linker script for the memory map

**Required Toolchain:**
```bash
# 32-bit RISC-V toolchain
export PATH="/opt/riscv32/bin:$PATH"

# Verify installation
command -v riscv32-unknown-elf-ld
riscv32-unknown-elf-ld --version
```

**Build Process:**

The Makefile automates cross-compiling the firmware:

```makefile
# Toolchain variables
CROSS   = riscv32-unknown-elf
CC      = $(CROSS)-gcc
AS      = $(CROSS)-as
LD      = $(CROSS)-ld
OBJCOPY = $(CROSS)-objcopy
AFLAGS  = -march=rv32i -mabi=ilp32
```

**Build commands:**

```bash
cd femtoRV_ASIC_Flow/firmware/asm/

# Compile all .c and .S files
make

# This generates:
# - firmware.elf      (linked executable)
# - firmware.bin      (binary)
# - firmware.hex      (hexadecimal format for simulation)
# - firmware_flash.hex (format for flash)
# - firmware.lst      (assembly listing)
# - firmware.map      (memory map)
```

The `firmware.hex` file is automatically copied to the `sim/` directory to be used in the simulation.

**Important notes:**
- The `bram.ld` linker script defines the processor's memory map
- The `firmware_words` tool is used to convert the ELF into a compatible hex format
- The build uses `-march=rv32i` (32-bit RISC-V architecture, base instruction set)
- Configured RAM: 16384 bytes (16 KB)

#### 5.2.2. Simulation with Icarus Verilog

Once the firmware is generated, the RTL simulation is run using **Icarus Verilog** (iverilog) and **GTKWave**.

**Location:** `femtoRV_ASIC_Flow/sim/`

**Simulation Files:**

| File | Description |
|---------|-------------|
| `tt_um_femto_TB.v` | Main testbench that instantiates the complete design |
| `firmware.hex` | Compiled firmware to execute |
| `tt_um_femto_sim_verilog_2.gtkw` | Waveform view configuration |


**Simulation Process:**

The Makefile automates the whole process:

```bash
cd femtoRV_ASIC_Flow/sim/

# Run the full simulation
make sim
```

**Process details:**

```makefile
# 1. Clean previous files
rm -f a.out *.vcd

# 2. Compile with iverilog
iverilog -DBENCH -DSIM -DPASSTHROUGH_PLL \
         -DBOARD_FREQ=27 -DCPU_FREQ=27 \
         tt_um_femto_TB.v ${OBJS} ${SIM_OBJS}

# 3. Run the simulation with vvp
vvp a.out

# 4. View the results with GTKWave
gtkwave tt_um_femto_TB.vcd
```

**Compilation Macros:**
- `-DBENCH`: Enables testbench mode
- `-DSIM`: Enables simulation-specific features
- `-DPASSTHROUGH_PLL`: PLL in bypass mode
- `-DBOARD_FREQ=27`: 27 MHz board frequency
- `-DCPU_FREQ=27`: 27 MHz CPU frequency

**Included RTL Files:**
```makefile
OBJS = src/femto.v              # Top level
OBJS+= src/femtorv32_quark.v    # RISC-V core
OBJS+= src/perip_uart.v         # UART peripheral
OBJS+= src/uart.v               # UART controller
OBJS+= src/MappedSPIFlash.v     # Flash interface
OBJS+= src/MappedSPIRAM.v       # RAM interface

SIM_OBJS = cores/sim_spi_flash/spiflash.v  # Flash model
SIM_OBJS+= cores/sim_spi_ram/spiram.v      # RAM model
```

#### 5.2.3. Visualization and Analysis with GTKWave

GTKWave lets you view the simulation signals and verify the processor's behavior.

**Load saved configuration:**
```bash
gtkwave tt_um_femto_TB.vcd tt_um_femto_sim_verilog_2.gtkw
```

The `.gtkw` file contains a saved configuration with the most relevant signals organized:
- Clock and reset signals
- Instruction and data bus
- UART signals (TX/RX)
- SPI interfaces (Flash and RAM)
- Internal processor state

**Checks during simulation:**

During the simulation, verify that:
1. ✅ The processor starts correctly after reset
2. ✅ Instructions are fetched from memory correctly
3. ✅ The ALU executes math operations
4. ✅ The UART transmits and receives data
5. ✅ SPI memory accesses work correctly
6. ✅ The firmware runs without hanging

**GTKWave simulation capture:**

![FemtoRV GTKWave simulation](Documents/SIM/GTKWAVE.png)
*Functional simulation of the FemtoRV processor running the calculator firmware. The clock, program counter and UART communication signals can be seen.*

#### 5.2.4. Exporting Signals for Post-Layout Simulation

Once the functional behavior of the design has been verified, the signals of interest must be exported from GTKWave for later use in post-layout SPICE simulations.

**Export signals to TIM format:**

In GTKWave, select the relevant signals (clk, reset, input/output signals) and export them:

```
File → Export → Write TIM File As 
```

This generates a text file with the signal values over time, suitable for conversion to the PWL (Piecewise Linear) format used in SPICE.

---

### 5.3. Logic Synthesis with OpenLane (Frontend Step 4)

Once functional verification is complete, the next step is to synthesize the RTL design into a gate netlist using **OpenLane**.

#### 5.3.1. Preparing the OpenLane Environment

**Grant permissions on the PDK folder:**

```bash
sudo chown -R $USER:$USER /home/linux/.volare
```

**Start OpenLane:**

```bash
cd ~/OpenLane
make pdk
make mount
```

#### 5.3.2. FemtoRV Design Configuration

**Create the design structure:**

```bash
# Inside the OpenLane container
./flow.tcl -design femto -init_design_config -add_to_designs
```

This creates the structure:
```
OpenLane/designs/femto/
├── src/              # Copy the design's .v files here
└── config.json       # Configuration file
```

**Copy source files:**

```bash
cp femtoRV_ASIC_Flow/sim/src/*.v ~/OpenLane/designs/femto/src/
```

#### 5.3.3. Synthesis Parameter Configuration

Edit the `config.json` file inside `~/OpenLane/designs/femto/`:

```json
{
    "DESIGN_NAME": "femto",
    "VERILOG_FILES": "dir::src/*.v",
    "CLOCK_PORT": "clk",
    "CLOCK_PERIOD": 30.0,
    "DESIGN_IS_CORE": true,
    "PL_RESIZER_HOLD_FIX": 1,
    "PL_RESIZER_TIMING_OPTIMIZATIONS": 1,
    "CTS_HOLD_FIX": 1,
    "FP_PDN_VOFFSET": 20,
    "FP_PDN_HOFFSET": 20,
    "FP_TAPCELL_DIST": 13
}
```

**Key parameters:**
- `CLOCK_PERIOD: 30.0` → 30 ns clock period (33.3 MHz). **Adjust if there are timing errors.**
- `DESIGN_IS_CORE: true` → Indicates that this is a complete core design
- `PL_RESIZER_*` → Timing optimizations during placement
- `FP_PDN_*` → Offsets for the power distribution network

#### 5.3.4. Running the RTL-to-GDSII Flow

**Run the full flow:**

```bash
./flow.tcl -design femto -tag full_guide -overwrite
```

This command automatically runs:
1. ✅ **Synthesis** (Yosys) - RTL to netlist conversion
2. ✅ **Floorplanning** - Chip area definition
3. ✅ **Placement** - Standard cell placement
4. ✅ **CTS** - Clock tree synthesis
5. ✅ **Routing** - Signal routing
6. ✅ **Verification** - DRC, LVS, antenna checks
7. ✅ **GDSII Generation** - Final layout

**Generated results:**

```
~/OpenLane/designs/femto/runs/full_guide/results/
├── final/
│   ├── gds/
│   │   └── femto.gds          # GDSII layout
│   ├── mag/
│   │   └── femto.mag          # Layout in Magic format
│   ├── def/
│   │   └── femto.def          # Design Exchange Format
│   └── lef/
│       └── femto.lef          # Library Exchange Format
└── ...
```

---

### 5.4. Post-Layout Extraction with Magic (Backend Step 6)

Once the physical layout (.mag) is generated, the SPICE netlist with parasitics (capacitances, resistances) must be extracted to run realistic post-layout simulations.

#### 5.4.1. Preparing the Magic Files

**Go to the results directory:**

```bash
cd ~/OpenLane/designs/femto/runs/full_guide/results/final/mag
```

**Fix the PDK paths in the .mag files:**

The `.mag` files generated by OpenLane contain `$PDKPATH` variables that must be replaced with the real path:

```bash
sed -i 's|\$PDKPATH|/home/linux/.volare/sky130A|g' *.mag
```

#### 5.4.2. Viewing the Layout in Magic

**Open the layout:**

```bash
magic -T /home/linux/.volare/sky130A/libs.tech/magic/sky130A.tech femto.mag
```

**FemtoRV chip view:**

![FemtoRV chip layout in Magic](Documents/SPICE/spice.png)
*Physical layout of the FemtoRV processor generated with OpenLane. The standard cells, interconnections and chip structure can be seen.*

#### 5.4.3. Parasitic Extraction

Inside the Magic console:

```tcl
# Extract the circuit from the layout
extract all

# Convert the extraction into a SPICE model
ext2spice cthresh 0 rthresh 0
ext2spice
```

**Generated files:**
- `femto.ext` - Intermediate extraction file
- `femto.spice` - SPICE netlist with RLC parasitics

The image below shows the generated intermediate files:
![Program counter as an integer](Documents/SPICE/mag.png)
*The program counter is shown as an integer, and its changes over time can be seen.*

The `femto.spice` file contains:
- Subcircuits for all the standard cells
- Parasitic capacitances between nodes
- Interconnect resistances
- PDK transistor models

---

### 5.5. Alternative Flow: Tiny Tapeout GitHub Actions

For projects that use the Tiny Tapeout platform, the synthesis and verification flow can be run automatically through GitHub Actions.

#### 5.5.1. Repository Setup

When pushing to the Tiny Tapeout template repository, GitHub Actions automatically runs:
- Syntax checking
- Synthesis with OpenLane
- GDSII generation
- DRC/LVS verification

#### 5.5.2. Downloading the Artifacts

Once the workflow finishes:

1. Go to the **Actions** tab on GitHub
2. Select the successful run
3. Download the `tt_submission` artifact

**Contents of `tt_submission`:**
```
tt_submission/
├── tt_um_femto.gds          # Final layout
├── femttt_um_femto.lef          # Abstract view
```

![GitHub Actions artifacts](Documents/SPICE/Artifacs.png)
*Artifacts generated by GitHub Actions after running the OpenLane flow on Tiny Tapeout.*

#### 5.5.3. SPICE Extraction from GDS

The downloaded `.gds` file can also be processed with Magic for SPICE extraction:

```bash
# Load the GDS in Magic
magic -T /home/linux/.volare/sky130A/libs.tech/magic/sky130A.tech femto.gds

# Inside Magic:
extract all
# Once the .ext file exists
ext2spice lvs
ext2spice cthresh infinite
ext2spice rthresh infinite
ext2spice subcircuits off
ext2spice hierarchy off
ext2spice scale off
ext2spice

```

This generates a SPICE netlist equivalent to the one from the local flow, but based directly on the fabrication GDSII.

We can also view the complete tt_um_femto chip:

![FemtoRV chip layout in Magic with Tiny Tapeout](Documents/SPICE/tt_um_femto.png)
*Physical layout of the FemtoRV processor generated with Tiny Tapeout. The standard cells, interconnections and chip structure can be seen.*

Additionally, the GDS viewer tool at the following link can be used:
https://gds-viewer.tinytapeout.com/

This gives the following view of the chip:

![FemtoRV chip layout in the Tiny Tapeout GDS Viewer](Documents/SPICE/Viewer.png)
*Physical layout of the FemtoRV processor generated with Tiny Tapeout, seen in the GDS Viewer. The standard cells, interconnections and chip structure can be seen.*

---

### 5.6. SPICE Simulation & Analysis for the 4-Bit Multiplier

For this section, the simulation exercise was carried out with a less complex chip because of the size and complexity of FemtoRV. Therefore, the same process as above was applied, but using a **4-bit multiplier**. The results, the use of the Makefile and the file conversion programs are presented below.

**From here on, we work in the `mult_4_ASIC_Flow/` folder**, which contains the `sim/` and `spice/` subfolders.

---

#### 5.6.1. Layout Generation and SPICE Extraction

As with FemtoRV, the `.gds` file of the 4-bit multiplier was obtained using the **Tiny Tapeout** template and the automated GitHub Actions flow.

**Project repository:**  
🔗 [https://github.com/EstebanUnal-Hub/TT_Mult_4](https://github.com/EstebanUnal-Hub/TT_Mult_4)

After downloading the generated artifacts, the layout was loaded into **Magic VLSI** to extract the SPICE netlist with parasitics.

**Physical layout of the 4-bit multiplier:**

![4-bit multiplier layout](Documents/Mult_4/Magis.png)  
*Layout of the 4-bit multiplier in Magic VLSI. Extraction commands were used to generate the `.spice` file.*

**Extraction process in Magic:**

```bash
magic -T /home/linux/.volare/sky130A/libs.tech/magic/sky130A.tech tt_um_mult_4.gds
```

Inside the Magic console:

```tcl
extract all
ext2spice lvs
ext2spice cthresh infinite
ext2spice rthresh infinite
ext2spice subcircuits off
ext2spice hierarchy off
ext2spice scale off
ext2spice
```

This generates the `tt_um_mult_4.spice` file, which contains the netlist with the parasitic capacitances and inductances extracted from the physical layout.

---

#### 5.6.2. Viewing the Layout in the Tiny Tapeout Viewer

Additionally, the multiplier layout can be viewed online using the Tiny Tapeout **GDS Viewer**:

🔗 [https://gds-viewer.tinytapeout.com/](https://gds-viewer.tinytapeout.com/)

**Chip view in the Viewer:**

![Multiplier in the Viewer](Documents/Mult_4/Viewer.png)  
*Physical layout of the 4-bit multiplier chip seen in the Tiny Tapeout GDS Viewer. The standard cells, interconnections and complete chip structure can be seen.*

---

#### 5.6.3. Functional Simulation with GTKWave

Before running the post-layout simulation with Xyce, the functional behavior of the multiplier was verified through RTL simulation with **Icarus Verilog** and visualization in **GTKWave**.

**Functional simulation signals:**

![Multiplier GTKWave simulation](Documents/Mult_4/GTKwave.png)  
*Functional simulation of the 4-bit multiplier. The input signals (operands A and B), clock, reset and the partial product (PP) output signals can be seen.*

During the functional simulation it was verified that:
- ✅ The multiplier correctly receives the input operands
- ✅ The control signals (clk, reset) work properly
- ✅ The multiplication result is correct
- ✅ The output signals are generated without errors

At the end of the simulation, the signals of interest were exported from GTKWave in `.tim` format for later use in the SPICE simulation:

```
File → Export → Write TIM File As → tt_um_mult_4.tim
```

---

#### 5.6.4. Stimulus Conversion and Simulation with Xyce

**Location:** `mult_4_ASIC_Flow/spice/`

Once the post-layout SPICE netlist was extracted and the `.tim` stimulus file generated, the conversion and simulation were carried out using **Xyce**.

**Python conversion files:**

| File | Description |
|---------|-------------|
| `tim_to_cir.py` | Converts the `.tim` file into `.cir` format with PWL stimuli |
| `plot_mult.py` | Generates the results analysis plots |

**Automation with the Makefile:**

```makefile
########################################################################################################
##########     !!!!  IMPORTANT     !!!!!                                                           #####
#             XYCE DOES NOT SUPPORT LEVEL 3                                                        #####
# The following file must be modified:                                                                #
# /usr/local/share/pdk/sky130A/libs.ref/sky130_fd_pr/spice/sky130_fd_pr__diode_pw2nd_05v5.model.spice #
# by commenting out the line:                                                                         #
# *+ level = 3.0                                                                                      #
########################################################################################################

TARGET=mult_4
TOP=mult_4
NPROC=4

all: tim_to_pwl xyce_tim plot

xyce_tim:
	mpirun -np ${NPROC} Xyce tt_um_${TARGET}.cir

extract:
	magic -T /home/linux/.volare/sky130A/libs.tech/magic/sky130A.tech tt_um_${TARGET}.gds

tim_to_pwl:
	python tim_to_cir.py tt_um_${TARGET}.tim

plot:
	python plot_mult.py 

clean:
	rm -rf *.out *.vcd *.svg *.json *.raw *.cir
```

**Running the full flow:**

```bash
cd mult_4_ASIC_Flow/spice/

# 1. Convert the TIM stimuli to CIR format with PWL
make tim_to_pwl

# 2. Run the parallel simulation with Xyce (4 processors)
make xyce_tim

# 3. Generate the analysis plots
make plot
```

**Conversion details:**

The `tim_to_cir.py` script reads the `tt_um_mult_4.tim` file exported from GTKWave and generates a `tt_um_mult_4.cir` file that includes:
- The SPICE netlist extracted from the layout
- PWL (Piecewise Linear) stimuli for the input signals
- Transient analysis configuration
- Output directives for later analysis

---

#### 5.6.5. Results Visualization and Analysis

Once the Xyce simulation finishes, the Python script is run to generate the analysis plots:

```bash
python plot_mult.py
```

This script generates **three main plots** that verify the correct post-layout operation of the multiplier:

---

**1. Operands Plot (Operands):**

![Input operands](Documents/Mult_4/Operands.png)  
*Multiplier input signals. The multiplication operands are shown:*
- **Operand A = 5** (binary: `0101`), represented on the signals `A[0]`, `A[1]`, `A[2]`, `A[3]` (`A[0]` being the least significant bit)
- **Operand B = 13** (binary: `1101`), represented on the signals `B[0]`, `B[1]`, `B[2]`, `B[3]`
- **Expected result: 5 × 13 = 65**

---

**2. Control and Output Signals Plot (Signals):**

![Control and output signals](Documents/Mult_4/Signals.png)  
*Multiplier control and result signals:*
- **CLK:** System clock signal
- **Reset:** Reset signal
- **Out_out (PP):** Output signal corresponding to the 8-bit Partial Product
- **Observed result:** `01000001` (binary) = **65** (decimal) ✅

This plot confirms that:
- ✅ The clock operates correctly
- ✅ The reset works properly
- ✅ The multiplication result (PP) is correct: 5 × 13 = 65

---

**3. Partial Product as an Integer Plot (MultResultPP):**

![Partial product as an integer](Documents/Mult_4/MultResultPP.png)  
*Behavior of the Partial Product (PP) in integer format over time.*

This plot shows:
- The evolution over time of the PP output signal
- At the end of the execution time (and when `Done` is asserted), the value of PP is **65** (decimal)
- The stability of the output signal after the computation

---

#### 5.6.6. Post-Layout Simulation Conclusions

The post-layout SPICE simulation results show that:

✅ **The multiplier chip responds properly to the input signals** (operands A = 5, B = 13)  
✅ **The output signals work correctly**, producing the expected result (PP = 65)  
✅ **The parasitics extracted from the layout do not affect the functionality** of the design  
✅ **The circuit timing is adequate** for the configured operating frequency  
✅ **Signal integrity is maintained** across the chip's physical interconnections

These results validate that the 4-bit multiplier design is ready for fabrication, having successfully passed through every stage of the ASIC flow, from RTL functional simulation to post-layout simulation with real parasitics extracted from the GDSII.

---

## 6. Fabrication Results

After completing the ASIC flow described in this repository, our **FemtoRV UNAL** design (`tt_um_femto`, a RISC-V processor) was submitted to the Tiny Tapeout **TTSKY25B** shuttle. The chip was fabricated in **SkyWater 130 nm** technology and delivered together with the Tiny Tapeout development kit, which was used to test the fabricated processor.

### 6.1. Manufactured FemtoRV UNAL Chip

<table>
  <tr>
    <td align="center" width="50%">
      <img src="Documents/Artifact/WhatsApp%20Image%202026-08-14%20at%2010.44.37%20AM.jpeg" alt="Tiny Tapeout TTSKY25B Development Kit" width="320"><br>
      <em>Tiny Tapeout TTSKY25B development kit (DK-ETR-SKY25B) with the FemtoRV UNAL chip</em>
    </td>
    <td align="center" width="50%">
      <img src="Documents/Artifact/WhatsApp%20Image%202026-08-14%20at%2010.44.38%20AM%20(1).jpeg" alt="Tiny Tapeout Demoboard ETR with the QFN breakout for Sky130" width="420"><br>
      <em>ETR v3.2 demoboard with the QFN breakout board that holds the FemtoRV UNAL</em>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <img src="Documents/Artifact/WhatsApp%20Image%202026-08-14%20at%2010.44.38%20AM.jpeg" alt="Close-up of the fabricated ASIC in its QFN package" width="420"><br>
      <em>Close-up of the fabricated ASIC (QFN package) that contains the FemtoRV UNAL</em>
    </td>
  </tr>
</table>

### 6.2. Demonstration Videos

The following videos show the fabricated **FemtoRV UNAL** processor running on the Tiny Tapeout demoboard:

* 🎥 [Video 1: FemtoRV UNAL in operation](Documents/Artifact/Video1.mp4)
* 🎥 [Video 2: FemtoRV UNAL in operation](Documents/Artifact/Video2.mp4)

---


## 7. References
- [Github VLSI-UNAL Esteban](https://github.com/EstebanUnal-Hub/VLSI-UNAL)
- [Github VLSI Camargo](https://github.com/cicamargoba/VLSI)
- [Introduction to ASIC Flow](https://github.com/KanishR1/Introduction-to-ASIC-Flow)
- [Tiny Tapeout Template](https://github.com/TinyTapeout/ttsky-verilog-template)
- [FemtoRV GitHub Repository](https://github.com/BrunoLevy/learn-fpga/tree/master/FemtoRV)
- [IIC-OSIC-TOOLS](https://github.com/iic-jku/IIC-OSIC-TOOLS)
- [Tiny Tapeout Documentation](https://tinytapeout.com/)
- [OpenLane Documentation](https://openlane.readthedocs.io)
- [SkyWater PDK Documentation](https://skywater-pdk.readthedocs.io)
- [Magic VLSI Layout Tool](http://opencircuitdesign.com/magic/)
- [Xyce Parallel Electronic Simulator](https://xyce.sandia.gov/)
- [PySpice Documentation](https://pypi.org/project/ltspice/)
- [Original repository: Introduction to ASIC Flow](https://github.com/KanishR1/Introduction-to-ASIC-Flow)
- [YOSYS website](https://yosyshq.net/yosys/)
- [Github Icarus verilog](https://steveicarus.github.io/iverilog/)
- [Github OPENSTA](https://github.com/The-OpenROAD-Project/OpenSTA)
- [GTKWAVE website](https://gtkwave.sourceforge.net/)
- [Github OpenLane](https://github.com/The-OpenROAD-Project/OpenLane)
- [Ngspice website](https://ngspice.sourceforge.io/)
- [Github OpenPDK](https://github.com/RTimothyEdwards/open_pdks)


---

**Maintainers:** [Manuel Esteban Peña Choachi]  
