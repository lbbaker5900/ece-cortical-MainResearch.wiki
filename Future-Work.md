# Future Work

## Host Communication

Investigate full support for a Host system, such as compiler control, system synchronization etc.

## TSV Transceivers

In current study, there have been no provisions for TSV transceivers. The assumption is that CMOS logic drivers are adequate over such a short distance.

## FIFO Depth
The current design a relatively conservative with FIFO memory depth so there is an opportunity to reduce the silicon size by evaluating lowering FIFO depths.

## NoC
### Full Feature Support
Complete the design of NoC packet types for configuration and status messages including:
* System Synchronization messaging
* Instruction Download
* Input Download

## PE
### Precision
Investigate support of lower precision PEs such as 16-bit floating point and the impact to the current design.
### Architecture
Consider feeding different architectures such as systolic array, reduction operation etc
### Compute Bound Algorithms
Investigate employing local SRAM and how our system can support the DRAM to SRAM needs of those systems.






