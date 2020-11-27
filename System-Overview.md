# System Overview

Lets take a high level look at our 3D system

<p align="left">
<a href="url"><img src="https://github.ncsu.edu/ece-cortical/ece-cortical-3D-DRAM-ANN-system/blob/master/DOC/wikiImages/FlowDiagram.jpg" width="600" ></a>
</p>

The diagram above shows:
* How control is passed from the manager to configure the PE operations
* PE input data in the form of AN states being read from main memory and passed to the PE
* Result data input in the form of AN state updates being passed from the PE to Manager
* Result data being replicated to other Managers (if required)
* Result data being written back to main memory

Lets take a closer look at one of our sub-system processing columns
<p align="center"><a href="url"><img align="float:right" src="https://github.ncsu.edu/ece-cortical/ece-cortical-3D-DRAM-ANN-system/blob/master/DOC/wikiImages/columnSection.jpg" alt width="250" ></a></p>

<a href="url"><img align="float:right" src="https://github.ncsu.edu/ece-cortical/ece-cortical-3D-DRAM-ANN-system/blob/master/DOC/wikiImages/DetailedFlowDiagram.jpg" width="600" ></a>

# Manager

## Operation Decode

In the diagram, instructions are read from instruction memory and passed to the instruction decoder.

The operation tuple is decoded and a streaming operation (stOp) pointer and a SIMD operation pointer are sent to the PE inside an OOB control packet.

The stOp pointer specifies what streaming operation is to take place on the data directly streamed to the PE.
In our baseline system, typically this would be a floating-point multiply accumulate on two arguments, the pre-synaptic neuron states and the pre-synaptic weights.

The SIMD pointer is essentially a program counter that will be invoked when the stOp result is passed to the SIMD.

Note that other types of stOp includes a NOP with a destination of local memory. This allows us to transfer block of instruction or data from the manager to the PE.

## Argument Decode

The instruction also includes argument descriptors. These descriptors include a storage descriptor pointers that point to a storage descriptor stored in local memory that encodes where data should be read from for the one or two arguments that will be streamed from DRAM to the stOp within the PE.
In the case of a AN activation calculation, there are two arguments, the pre-synaptic neuron states and the pre-synaptic weights. 
The read storage descriptor pointers are passed to the Memory Read Controllers (MRC). The MRCs read the actual storage descriptor from their local memory and immediately start sending read commands to the memory via a Main Memory Controller (MMC). The MMC is not shown in the diagram but essentially takes the memory read requests and converts them into the DRAM read protocol.

As soon as read data is sent back to the MRC via the MMC, that data is aligned with the downstream bus and sent to the 32 Streaming Operations inside the PE.

## Result Data processing

Typically, the instruction also includes a result data write descriptor pointer. In fact, if the result data is to be sent to the local Managers main memory and also replicated to other Managers main memory, there will be as many write storage descriptor pointers as there are destination managers.

These write storage descriptor pointers are sent to the return data processor (RDP). The RDP waits for a result packet to be return upstream from the PE. The information sent to the RDP also includes a "tag" to allow result data to be returned out-of-order. In practice, most data will be returned from the PE in the order the operations were sent to the PE.

There may also be status messages sent from the PE to the manager but these will not be discussed.

The return data is sent from the PE to the Manager in the form of a packet. The packet includes the tag along with the result data.
The packet is received by the Stack Upstream Controller (STU) and passed to the RDP. The STU is not shown in the above diagram.

The RDP matches the tag and examines the storage descriptor pointers previously provided by the decoder. If one of the storage descriptor pointers points to local main memory, the RDP passes the data along with the storage descriptor pointer to the memory Write Controller (MWC).  If one or more of the storage descriptor pointers points to other Managers main memory, the RDP forms an NoC packet and sends the data along with the storage descriptor pointer to the NoC controller. 

Simultaneously, the Manager may receive packets from other Managers who had a storage descriptor pointer pointing to this Managers main memory. These are received by the noC and passed to the Main Controller (MCNTL). The MCNTL passes the data along with the storage descriptor pointer to the Memory Write Controller (MWC).

## Memory Write Controller

The Memory Write Controller (MWC) receives data from to sources, the NoC via the MCNTL and the RDP. 

In both cases, the MWC read the actual storage descriptor from their local memory and immediately start forming data that will be written back to main memory.

When the data is formed, a write command is sent to the memory via the MMC. Again, the MMC is not shown in the diagram but  takes the memory write requests along with the data and converts them into the DRAM write protocol.

The MWC can only operate on one of the two sources at any one time. However, there are four 4096-bit holding registers where data is formed prior to the write request. 

The holding registers have the potential in future to allow aggregation of data from one or more operations to allow a coalesced write back to main memory.

# PE

## Configuration
A configuration controller within the PE (PE_CNTL) takes the OOB packet from the Manager and extracts the stOp and SIMD operation pointers.

The stOp pointer is used to point to a local stOp configuration memory. The memory contains the various configuration data required by the streaming operation controller (stOp_CNTL). The stOp_CNTL is not shown.

The stOp_CNTL configures the:
* Operation type
* Number of active execution lanes
* Source of the argument data, which can be downstream data from the manager or from the small local SRAM
* Destination of the result data, which can be the SIMD or the small local SRAM

The SIMD operation pointer is sent to the SIMD.

## Streaming Operations
The streaming Operations (stOp) are designed to operate on data passed from the Manager at or near line-rate. If line-rate cannot be maintained, a flow-control mechanism is employed to slow the data from the Manager.

Once the stOp has processed the data, it passes the result to the SIMD. Note in some cases the result can be placed in local SRAM or sent to both SIMD and SRAM.

It should also be stated that while the stOp is processing the current data, the SIMD may be operating on the result of the previous operation. It is expected the SIMD will have completed the previous operation before the stOp completes the current operation, but again, if necessary a flow control mechanism between SIMD and stOP will be engaged if the SIMD is not ready.

## SIMD Operation

The SIMD takes the result data and performs the operation starting at the program counter (PC) indicated by the SIMD operation pointer provided by the PE_CNTL.

The stOp provides the result to the SIMD via a local register. The result is also written, in most cases to the small local SRAM.

The SIMD performs the specified operation on the data provided by the stOp.

In most cases this will be the AN activation function and in our baseline system is the Rectified Linear function.

When the SIMD has completed its operation, it passes the result to the SIMD Upstream controller to be returned to the Manager.

## Return Data

The SIMD Upstream Controller (SUI) takes the data and encapsulates it in an Upstream packet. Included in the packet is the tag required by the Return Data processor within the Manager

# Sub-System Column Flow (SSC)

Lets put the above flow description in the context of the detailed sub-system column block diagram shown previously.

<p align = "center">
<a href="url"><img src="https://github.ncsu.edu/ece-cortical/ece-cortical-3D-DRAM-ANN-system/blob/master/DOC/wikiImages/DetailedBlockDiagramWithFlow.jpg" align="center" width="1000" ></a>
</p>

Its important to understand that the system control and data flows are asynchronous. The system is able to spawn control of all the sub-blocks and initiate operations without concern to any specific ordering.

All the interfaces between modules include a standard interface that includes a flow control mechanism that allows a source module to start sending before the destination module is ready. This flow control is initiated by the destination indicating to the source it is ready.

For this reason, almost all of the interfaces between modules employ this "standard" interface along with FIFOs. This allows for some finite latency between the destination sending the ready signal and the source receiving the ready signal.


[Lets take a look at those major control and data buses.](https://github.ncsu.edu/ece-cortical/ece-cortical-3D-DRAM-ANN-system/wiki/Buses)
