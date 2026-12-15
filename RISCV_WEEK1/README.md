# RISC-V – Week 1

This repository documents the practical work completed for **RISC-V  – Week 1 **. It includes the C and RISC-V assembly source views, compilation and execution evidence, terminal outputs, and disassembly screenshots captured in the Ubuntu virtual machine.

## Environment and tools

- **Operating system:** Ubuntu running in Oracle VM VirtualBox
- **Target architecture:** RISC-V 64-bit (`rv64i`)
- **Compiler:** `riscv64-unknown-elf-gcc`
- **Simulator:** Spike
- **Proxy kernel:** `pk`
- **Editor:** Leafpad
- **Inspection tool:** `riscv64-unknown-elf-objdump`

### Compiler setup verification

The cross-compiler version was checked in the terminal.

![RISC-V GCC toolchain verification](riscv_toolchain.webp)

## Experiment 1 – Sum of numbers from 1 to 100

### Aim
To write and execute a C program that calculates the sum of integers from 1 to 100 using the RISC-V cross-compilation and simulation flow.

### Source code view

![C program to calculate the sum from 1 to 100](sum_1_to_100_source.webp)

### Execution evidence

The terminal screenshot shows the program compilation/execution work and the displayed result.

![Sum program terminal output](sum_1_to_100_execution.webp)

**Observed result:** `Sum of numbers from 1 to 100 is 5050`.

## Experiment 2 – Custom RISC-V assembly function

### Aim
To call a custom assembly function from a C program and calculate the sum of numbers from 1 to 9.

### C source

The C program declares the external function `load()` and calls it with the required arguments.

![C source for custom assembly function](custom_sum_c_source.webp)

### Assembly source

The `load` function performs the addition using RISC-V registers and returns the result to the C program.

![RISC-V assembly source](custom_sum_assembly.webp)

### Execution result

![Custom assembly program execution](custom_sum_execution.webp)

**Observed result:** `Sum of number from 1 to 9 is 45`.

### Disassembly

The generated object file was inspected with `riscv64-unknown-elf-objdump -d`.

![Disassembly of the custom RISC-V program](custom_sum_disassembly.webp)

Additional terminal evidence:

![Spike and terminal commands](spike_execution_terminal.webp)

## Experiment 3 – Signed and unsigned integer limits

### Aim
To write C programs that display the highest and lowest values represented in signed and unsigned integer types, and observe their output when executed through the RISC-V toolchain.

### Data type reference

The following reference was used while working with the integer types, their memory sizes, and format specifiers.

![Integer data type reference table](data_type_reference.webp)

### Signed integer source

![Signed long long integer source code](signed_range_source.webp)

### Unsigned integer source

![Unsigned long long integer source code](unsigned_range_source.webp)

### Execution output

The screenshot below records the values printed by the signed and unsigned programs in the VM.

![Signed and unsigned program output](signed_unsigned_execution.webp)

**Values observed in the captured run:**

- Unsigned output: `1023`
- Signed highest output: `2147483647`
- Signed lowest output: `-2147483648`

These are the values shown by this run and source implementation; they should not be interpreted as the full theoretical limits of 64-bit integer types. In particular, the source screenshots should be checked for casts and the chosen exponent when discussing the result.

## Build and run workflow

The general workflow used in the lab was:

1. Create or edit the C and assembly source files.
2. Compile the source using `riscv64-unknown-elf-gcc` for the RISC-V target.
3. Run the generated RISC-V ELF/object program with Spike and the proxy kernel (`pk`).
4. Inspect generated machine instructions using `riscv64-unknown-elf-objdump -d`.

Example command pattern used for a C + assembly program:

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i \
  -o 1to9custom.o 1to9custom.c load.s

spike /usr/local/bin/pk 1to9custom.o
```

The exact file names and paths may differ depending on the working directory and local toolchain installation.

## Repository contents

```text
.
├── README.md
└── images/
    ├── riscv_toolchain.webp
    ├── sum_1_to_100_source.webp
    ├── sum_1_to_100_execution.webp
    ├── custom_sum_c_source.webp
    ├── custom_sum_assembly.webp
    ├── custom_sum_execution.webp
    ├── custom_sum_disassembly.webp
    ├── signed_range_source.webp
    ├── unsigned_range_source.webp
    ├── signed_unsigned_execution.webp
    ├── data_type_reference.webp
    └── terminal and additional disassembly screenshots
```

## Conclusion

The assessment work demonstrates the RISC-V development flow: writing C and assembly source files, cross-compiling for the RV64 target, executing programs using Spike with `pk`, checking program output, and inspecting generated instructions through disassembly.

---
**Note:** The `images/` folder must be uploaded to GitHub along with this `README.md`. The screenshots are embedded using relative paths, so they will display correctly when the folder structure is preserved.

