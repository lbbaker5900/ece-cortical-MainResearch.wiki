# What are we proposing

## 3D integrated circuit technology

If we keep the system constrained within a 3DIC footprint, we can leverage the benefits of 3DIC:
* reduced energy and area
* increased connectivity and bandwidth

### A 3DIC System Overview

The system is made up of three major blocks:

* 3D-DRAM
* Management
* Processing

3D-DRAM has recently become available in standards such as High Bandwidth Memory (HBM) and Hybrid Memory Cube (HMC) and proprietary devices such as the DiRAM4 available from Tezzaron. These technologies provide high capacity within a small footprint.

In the case of HBM and DiRAM4, the technology can be combined with additional custom layers to provide a system solution.

The question becomes, can a useful system coexist within the same 3D footprint?

Our research involves determining whether a realistic system can be implemented within a 3DIC footprint. 
 
From a system perspective, we have a main memory (3D-DRAM), a manager and processing engines.

From a 3DIC perspective, our work employs a management layer, processing layers and layers for the customized 3D-DRAM.

Below is a high level diagram of the system.

<p align = "center">
<a href="url"><img src="https://github.ncsu.edu/ece-cortical/ece-cortical-3D-DRAM-ANN-system/blob/master/DOC/wikiImages/SolutionBlockDiagram.jpg" width="800" align="center" > </a>
  
Our baseline system will:
* target single precision floating point for computations
* use the Tezzaron DiRAM4 DRAM for area estimates and memory controller design

The work includes customizing the interface to a 3D-DRAM, researching data structures to describe storage of ANN parameters, designing a memory manager with micro-coded instructions and a processing engine (PE) layer.  
The system is designed such that a sub-system, known as a sub-system column (SSC) operates on one of these disjoint memories within the 3D-DRAM. When the sub-system columns need to share data or neuron activations, the data is passed between SSCs using a network-on-chip (NoC).

The work will answer the question,
> "can a useful system be provided within the 3D-DRAM footprint"

Our system needs to provide a management layer and a processing layer sub-system within the physical footprint of each DiRAM sub-memory.

An overview of the three major blocks is described below but will also be described in more detail in later sections.

### 3D-DRAM

The Tezzaron DiRAM4 is a 3D-DRAM employs multiple memory array layers in conjunction with a control and IO layer.

<p align = "center">
<a href="url"><img src="https://github.ncsu.edu/ece-cortical/ece-cortical-3D-DRAM-ANN-system/blob/master/DOC/wikiImages/DiRAM4%20Stack%20Figure.png" align="center" width="500" ></a>
</p>

The memory is formed from 64 disjoint sub-memories each providing upwards of 1Gigabit with a total capacity of at least 64 gigabit.

<p align = "center">
<a href="url"><img src="https://github.ncsu.edu/ece-cortical/ece-cortical-3D-DRAM-ANN-system/blob/master/DOC/wikiImages/DiRAM4Layout.jpg" align="center" width="400" ></a>
</p>

### Manager Layer

The Manager block is the main controller in the system. The operations required to process an ANN are formed from individual instructions which are decoded by the Manager. These instructions include descriptors to describe memory read operations, processing engine operations and memory write operations.
The manager reads these system instructions from an instruction memory, decodes the instruction and configures the various blocks in the system.  
The configuration includes: 
* initiate operand reads from DRAM
* prepare the processing engine (PE) to operate on the operands
* prepare the result processing engine to take the resulting neuron activations from the PE and write those results back to the DRAM
* replicate the resulting neuron activation's to neighbor managers for processing of other ANN layers

### Processing Layer (PE)

The PE is able to operate on data streamed directly from the DRAM via the Manager layer. The PE is configured by the manager to perform operation on the operand data streamed from the manager. In our baseline system, the main operation is to perform multiply-accumulates on 32 execution lanes of two operands. These operands typically are the pre-synaptic neuron activation's and the connection weights. The PE also performs the activation function on the result of the MAC to generate the neuron activation value. These 32 activation values are sent back to the Manager layer.

### Layer Interconnect
The layers are connected using through-silicon-vias (TSVs) which provide high connection density, high bandwidth and low energy. 

By ensuring the system stays within the 3D footprint ensures we can take advantage of the huge benefits provided by TSVs.

### Inter-Manager Communication

During configuration and/or computations, data must be transported between managers. This inter-manager communication is provided by an NoC.

When computing an ANN across multiple processing sub-systems, often neuron activation data must be shared between these sub-systems. In our case, the sub-system includes the DRAM port, the manager and the PE. An NoC within each management block communicates with each adjacent manager using a mesh network. This NoC has a forwarding table that can be reconfigured to provide more efficient routing for a given processing step.

<p align = "center">
<a href="url"><img src="https://github.ncsu.edu/ece-cortical/ece-cortical-3D-DRAM-ANN-system/blob/master/DOC/wikiImages/Mesh.jpg" align="center" width="400" ></a>
</p>

## Summary

We will go into the details a little later, but here is an overview of the system.

The physical system includes the DRAM stack, a management layer, a PE layer and a TSV interconnect.

<p align = "center">
<a href="url"><img src="https://github.ncsu.edu/ece-cortical/ece-cortical-3D-DRAM-ANN-system/blob/master/DOC/wikiImages/StackDiagram.jpg" align="center" width="800" ></a>
</p>

In the above diagram, the sections highlighted in dark green constitute a sub-system column. The sub-system column block diagram can be seen below.

<p align = "center">
<a href="url"><img src="https://github.ncsu.edu/ece-cortical/ece-cortical-3D-DRAM-ANN-system/blob/master/DOC/wikiImages/DetailedBlockDiagram.jpg" align="center" width="1000" ></a>
</p>

Taking a closer look at the manager and processing engine layers.

<p align = "center">
<a href="url"><img src="https://github.ncsu.edu/ece-cortical/ece-cortical-3D-DRAM-ANN-system/blob/master/DOC/wikiImages/Manager.jpg" align="center" width="800" ></a>
</p>

<p align = "center">
<a href="url"><img src="https://github.ncsu.edu/ece-cortical/ece-cortical-3D-DRAM-ANN-system/blob/master/DOC/wikiImages/PE.jpg" align="center" width="800" ></a>
</p>

#
## Status

The baseline design effort has entered the final phase. The system is being verified using a system verilog environment.
The research effort has included C++ and python programming with tight integration to the verilog environment to provide data structure and verilog memory files.

Preliminary layouts have been performed to ensure we are meeting the goal of physically staying within the 3D column footprint. A manager and processing engine layout can be seen below.

<p align = "center">
<a href="url"><img src="https://github.ncsu.edu/ece-cortical/ece-cortical-3D-DRAM-ANN-system/blob/master/DOC/wikiImages/ManagerLayout.png" align="center" width="300" ></a>
<a href="url"><img src="https://github.ncsu.edu/ece-cortical/ece-cortical-3D-DRAM-ANN-system/blob/master/DOC/wikiImages/PElayout.png" align="center" width="300" ></a>
</p>

Once this baseline design is complete, the target NN algorithms will be ported to the system and analyzed.
We are targeting Deep Neural networks (DNN) and Brain-state-in-a-box (BsB).
We expect good performance for DNNs but BsB is TBD.

Either way, some design changes, albeit small-ish are expected for each targeted NN algorithm.

[So this is all well and good, but what value does our system provide?](https://github.ncsu.edu/ece-cortical/ece-cortical-3D-DRAM-ANN-system/wiki/Why)




  







