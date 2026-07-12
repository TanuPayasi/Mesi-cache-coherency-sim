# mesi-cache-coherency-sim

Software simulator of the MESI cache coherency protocol across multiple cores.
No FPGA/hardware required — pure C++.

## Status
Scaffolding in progress. Core simulation logic and docs to follow.

## Planned structure
- src/      cache, bus, and core models; MESI state machine; driver/main
- include/  headers
- tests/    workload traces and expected results (hit/miss stats, state transitions)

## Tools
- g++ (C++17), no external dependencies
