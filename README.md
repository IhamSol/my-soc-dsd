# My SoC — RISC-V System-on-Chip Simulation

A compact, reproducible **RISC-V System-on-Chip (SoC)** built and simulated in **Verilator**. The design combines an **Ibex RV32 processor**, a generated **TileLink interconnect**, memory-mapped RAM, and a UART peripheral. The complete flow runs inside Ubuntu on **WSL 2** and is built through **FuseSoC**.

![Architecture](docs/architecture.png)

## Project status

| Area | Status |
|---|---|
| Ibex RISC-V core | Integrated |
| TileLink crossbar | Generated with `tlgen` |
| Memory-mapped RAM | Integrated at `0x0010_0000` |
| UART peripheral | Integrated at `0x8000_0000` |
| Verilator simulation | Builds successfully |
| RISC-V software image | Compiled successfully |
| UART demonstration | Prints `DSD CLASS` |

## Overview

The project demonstrates a complete hardware/software path: a RISC-V C program is compiled into an ELF image, loaded into simulated memory, executed by the Ibex core, and observed through the UART output. The generated crossbar routes TileLink transactions between the processor, RAM, and UART.

> **Demonstration result:** the simulated SoC prints `DSD CLASS` through the UART.

## Architecture

The system contains five main elements:

- **Ibex:** the RV32 RISC-V CPU core.
- **TileLink crossbar:** generated from `util/xbar_main.hjson` and emitted under `rtl/autogen`.
- **RAM:** memory-mapped at `0x0010_0000` for program code and data.
- **UART:** memory-mapped at `0x8000_0000` for serial output.
- **Verilator wrapper:** the SystemVerilog and C++ simulation top level under `dv/`.

The diagram is available as both [`docs/architecture.png`](docs/architecture.png) and [`docs/architecture.mmd`](docs/architecture.mmd).

## Repository structure

```text
.
├── dv/                         # Verilator SystemVerilog/C++ simulation wrapper
├── rtl/                        # SoC integration RTL and generated crossbar
│   └── autogen/                # Generated TileLink crossbar RTL
├── sw/                         # RISC-V startup code, C program, linker script
├── util/                       # Vendored OpenTitan vendor utility and configs
├── vendor/                     # Ibex, OpenTitan IP, and project patches
├── python-requirements.txt     # Python dependencies for FuseSoC tooling
├── soc.core                    # FuseSoC core description
└── README.md
```

## Environment

The workflow is designed for Ubuntu running under **WSL 2** on Windows. The project uses a user-local toolchain installation so that the main tools do not require root privileges.

| Tool | Required version or role |
|---|---|
| Ubuntu on WSL 2 | Linux development environment |
| Python 3 | Python tooling and virtual environment |
| Verilator | `5.032` |
| RISC-V GCC | `riscv32-unknown-elf-gcc` |
| FuseSoC | HDL core management and build orchestration |
| Edalize | FuseSoC backend support |
| Git, Make, GCC, Flex, Bison | Source control and build dependencies |

## Installation

Install the base packages in Ubuntu:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y git wget python3 python3-venv make autoconf g++ flex bison build-essential libelf-dev zlib1g-dev
```

The project expects Verilator and the RISC-V toolchain under `$HOME/tools`:

```bash
export PATH="$HOME/tools/verilator/bin:$HOME/tools/riscv/active/bin:$PATH"
echo 'export PATH="$HOME/tools/verilator/bin:$HOME/tools/riscv/active/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

Verify the environment:

```bash
verilator --version
riscv32-unknown-elf-gcc --version
```

Create and activate the Python environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r python-requirements.txt
pip install "setuptools<81"
```

The `setuptools<81` constraint is required by the OpenTitan generator because the project imports `pkg_resources`.

## Build the simulation

From the repository root, run:

```bash
fusesoc --cores-root=. run \
  --target=sim \
  --tool=verilator \
  --setup \
  --build \
  marno:soc:main
```

A successful build produces the Verilator executable at:

```text
build/marno_soc_main_0/sim-verilator/Vtop_verilator
```

## Compile and run the software demonstration

The current software demonstration sends `DSD CLASS` through the UART:

```bash
sw/build.sh
build/marno_soc_main_0/sim-verilator/Vtop_verilator \
  -t -E hello_world.elf
```

Allow the simulation to run for a few seconds, then stop it with `Ctrl+C` and inspect the UART log:

```bash
cat uart0.log
```

Expected output:

```text
DSD CLASS
```

## Reproducibility notes

The project vendors external IP and records the exact revisions in lock files. This keeps the Ibex and OpenTitan-derived sources reproducible. The generated crossbar is intentionally not vendored because it depends on the local SoC memory map.

The project uses these memory locations:

| Address | Device | Purpose |
|---:|---|---|
| `0x0010_0000` | RAM | Program code and data |
| `0x8000_0000` | UART | Serial output |

## Troubleshooting

### `pkg_resources` is missing

Activate `.venv` and constrain setuptools:

```bash
source .venv/bin/activate
pip install "setuptools<81"
```

### `libelf.h` or `zlib.h` is missing

Install the development headers and rebuild:

```bash
sudo apt install -y libelf-dev zlib1g-dev
```

### Verilator cannot find `verilated_std.sv` or `verilated.mk`

If Verilator was installed from source under `~/src/verilator`, copy its complete include directory into the user-local installation:

```bash
cp -a ~/src/verilator/include/. \
  "$HOME/tools/verilator/share/verilator/include/"
```

### GitHub authentication

GitHub does not accept account passwords for Git operations over HTTPS. Use GitHub CLI or a personal access token. With GitHub CLI:

```bash
gh auth login
git push -u origin main
```

## Git workflow

After making changes:

```bash
git status
git add --all
git commit -m "Describe the change"
git push
```

## Acknowledgements

This educational SoC build uses the open-source [Ibex RISC-V core](https://github.com/lowRISC/ibex), OpenTitan-derived IP and tooling, [Verilator](https://www.veripool.org/verilator/), and [FuseSoC](https://fusesoc.readthedocs.io/).

## License

This repository contains vendored third-party components with their own licenses. Consult the relevant license files inside `vendor/` before redistributing the complete source tree.
