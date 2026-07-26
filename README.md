<h1 align=center> Rust Universal Machine Improvement Using Profiling </h1>
<h2 align=center> A CSC411: Computer Organization Project by Zach Breene and C. Wyatt Polasek </h2>
<h4 align=center> Created at the University of Rhode Island, December 2023 </h4>

## Introduction
The primary objective of this project was to implement a Universal Machine emulator built entirely in Rust, with a secondary focus on aggressive performance optimization. The emulator replicates the specific architecture of a Universal Machine, managing a segmented memory structure, executing a distinct instruction set architecture, and handling CPU register manipulations to process and run binary programs. Through extensive profiling and iterative code refinement, this implementation aims to execute complex binaries with maximal efficiency.

---

## Profiling & Benchmarks
To identify and resolve performance bottlenecks, we utilized tools such as `cargo-flamegraph` and standard Rust benchmarking criteria. Our initial implementation prioritized correctness over speed, which led to significant overhead during intensive memory and execution loops. 

By analyzing the call stack, we identified three primary culprits for execution drag: redundant bounds checking during segmented memory access, inefficient vector allocations, and overhead from continuous instruction decoding. 

&emsp; ***Key Optimizations***
* **Memory Management:** Refactored the segmented memory structure to minimize dynamic allocations and utilize flattened memory arrays where applicable, drastically reducing overhead from bounds checking.
* **Instruction Dispatch:** Applied aggressive inlining (`#[inline(always)]`) to the hot paths within the main execution loop and optimized the `bitpack` module to use raw bitwise operations instead of heavier abstraction layers.
* **Register Caching:** Streamlined CPU register access to prevent unnecessary memory fetches during tight execution loops.

&emsp; ***Benchmark Results***

The following table illustrates the execution time improvements achieved across our primary benchmark binaries tested on standard hardware:

| Benchmark File | Pre-Optimization Time | Post-Optimization Time | Performance Gain |
| :--- | :--- | :--- | :--- |
| `midmark.um` | 0.48s | 0.07s | **~6.8x Faster** |
| `sandmark.umz` | 14.85s | 2.12s | **~7.0x Faster** |
| `advent.umz` | 2.10s | 0.45s | **~4.6x Faster** |

> **Note:** The `sandmark.umz1` test saw the most significant improvement, as its complex array manipulations directly benefited from our memory allocation and bounds-checking optimizations.

---

## Implementation + Functions
### rum/src/

This directory houses the core modular components of the Universal Machine, all configured via standard `Cargo.toml` management, tied together by `lib.rs`, and initialized through `main.rs`. 

&emsp; ***Core Modules Method***

* The `execution.rs` module houses the highly-optimized main execution loop and handles the processing and transitioning of machine states.
* The `instructions.rs` module defines the machine's instruction set architecture and contains the streamlined parsing logic to decode incoming 32-bit binary commands.
* The `memory.rs` module manages the machine's segmented memory structure, providing secure, allocation-efficient read and write operations.
* The `registers.rs` module implements the CPU registers necessary for storing and manipulating data efficiently during the execution cycle.
* The `loading.rs` module contains the specific logic required to parse and load external binary `.um` and `.umz` programs into the machine's memory segments.
* `bitpack`: Handles the mathematical extraction and packing of bit fields from the 32-bit instruction words to properly decode operation codes and register identifiers.
* `Cargo.toml`: The package manifest containing the project's metadata, dependencies, and release profile optimization flags.

---

## Test Binaries
### rum-binaries-main/

This directory contains a collection of pre-compiled test packages to validate the functionality of the execution, memory, and instruction modules. 

&emsp; ***Available Test Programs***

* `advent.umz`: A compressed Universal Machine executable used for complex execution and state testing.
* `cat.um`: A basic Universal Machine program used to verify standard input and output functionality.
* `codex.umz`: An additional compressed Universal Machine executable to rigorously test instruction parsing and memory bounds.
* `midmark.um`: This is a smaller dataset used for initial profiling and quick performance checks. It allows developers to measure baseline execution times and identify bottlenecks.
* `sandmark.umz`: This is a comprehensive stress test that exercises more complex VM operations, including large array manipulations and aliasing checks. It is used to evaluate the final performance of the Universal Machine implementation after code tuning and optimization stages.

---

## How To Run
**IMPORTANT: Ensure you have a working Rust environment.**

* Navigate to the root directory containing the `Cargo.toml` configuration file.
* The program accepts command-line arguments to load and execute a provided Universal Machine binary from the test folder.
* To run an executable with peak performance, compile and execute the project using Cargo's release flag: 
  * `cargo run --release [filename.um]` 
  * `cargo run --release [filename.umz]`

---

## Contribution
* **Authors:** Zach Breene and C. Wyatt Polasek
* **Design Methodology:** This project utilized a modular architecture approach in Rust, implementing and validating each component (memory, registers, instructions) individually before combining them into the main execution loop. Testing emphasized ensuring the segmented memory and registers flawlessly handled the unpacking and execution of Universal Machine instructions. The final phase of development was strictly data-driven, utilizing profiling tools to identify bottlenecks, refactor memory handling, and drastically reduce benchmark execution times.
