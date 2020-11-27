# Instruction Format

To support ANN processing, our instructions have to include information to control the following operations:

> * To the Manager
>     * ROI Storage descriptor
>     * Parameter/Weight Storage Descriptor
>         * Broadcast or Vectored
>     * Result write storage descriptor
>         * include descriptors for all destination managers
> *  To the PE
>     * stOp operation
>     * SIMD operation
>     * Number of active lanes
>     * Operand Vector length

Although the focus of this work is effective use of a 3DIC system to process an ANN, an expansive system needs to also provide "support" features for tasks such as downloading ANN parameters from a host system and downloading inputs and uploading outputs.

Our system has included the infrastructure to include these support tasks and although not all have been included in the design and verification effort the infrastructure provided in our expansive architecture means adding these features should not impose a significant burden on available silicon.

So we'll focus here on processing an ANN and discuss the "support" features later.
Later we will review what has been done and leave additional features for future work.

## Instruction Types

We have defined two instruction types, the  **compute** instruction which is used for controlling processing of an ANN and a **configuration** instruction which controls the support features such as instruction download, parameter download, result upload etc.

An instruction is coarse grained in as much as it provides the information to perform all the tasks associated with a high level task. For example, to process a group of ANs, the system needs to know where the pre-synaptic AN states are stored, where the connection weights are stored, what activation function should be used and where should the AN state be stored.
To provide this finer grained information, an instruction is partitioned into sub-instructions we call descriptors.
An instruction can contain one or more descriptors, and as mentioned previously in the case of a compute instruction, each of these descriptors contain the information to control a specific operation associated with the processing of a group of ANs.
To provide an expansive architecture, we do not limit the number of descriptors that can be included in an instruction.
For want of a better word, we might consider this a variable length instruction word or VLIW.
In addition, there is scalability or growth built into the various fields in the descriptors to allow additional features to be added in the future.

Remember, we want to process a group of ANs in parallel and the group size is related to the number of execution lanes which for our baseline system is 32. 
So a group can be anywhere from 1-32. It should be said that unless we consistently have group sizes approaching 32 the system performance will be poor.
So lets take a closer look at the format of an instruction to compete this task.

For the compute instruction, we typically have four descriptors:
1. Operation
1. Memory read for pre-synaptic states we call operand stream 0
1. Memory read for connection weights we call operand stream 1
1. Memory write for AN state storage

Note: We will refer to an operand stream as an argument.

Now the instruction is actually an n-tuple where the tuple elements are descriptors and the number of elements can vary based on the task being performed.
Below we see the format of a 4-tuple instruction which we use to perform an activation calculation for a group of neurons.

<p align = "center">
<a href="url"><img src="https://github.ncsu.edu/ece-cortical/ece-cortical-3D-DRAM-ANN-system/blob/master/DOC/wikiImages/instruction4Tuple.jpg" align="middle" width="600"  ></a>
</p>

Now within a descriptor, we need to describe the various options such as storage descriptor pointer, number of operands etc..

Again, we employ a n-tuple format where the first tuple element describes the descriptors operation followed by an m-tuple whose elements contain the options required for the operation. 

These option elements are a two-tuple with option and associated value.

<p align = "center">
<a href="url"><img src="https://github.ncsu.edu/ece-cortical/ece-cortical-3D-DRAM-ANN-system/blob/master/DOC/wikiImages/descriptorTuple.jpg" align="middle" width="600"></a>
</p>
#
The options currently supported with their associated codes are:

  |               Option Type                 |  Code  |                         Comment                          |
  |:-----------------------------------------:|:------:|:--------------------------------------------------------:|
  |                                           |        |                                                          |
  | NOP                                       |   0    | Used to pad physical implementations                     |
  | Source                                    |   1    |                                                          |
  | Target                                    |   2    | Which stream for memory read operations                  |
  | Broadcast/Vector                          |   3    | How read data is sent to target                          |
  | Number of Lanes                           |   4    |                                                          |
  | Streaming Operation                       |   5    |                                                          |
  | SIMD Operation                            |   6    |                                                          |
  | Memory Access (storage descriptor pointer)|   7    | Storage descriptor associated with read/write operation  |
  | Argument 0 number of operands             |   8    |                                                          |
  | Argument 1 number of operands             |   9    |                                                          | 
  | Configuration Sync                        |  10    | Used to synchronize Host to system                       |
  | Configuration Data                        |  11    | Used to carry programming or I/O data                    |
  | Status                                    |  12    | General status messages                                  |

We have the concept of a "normal" option and an "extended" option. The extended option is used for large option values. For example, the extended option is used for storage descriptors and number of operand option types.

Below is a snapshot of an instruction transaction being transferred between the instruction memory (WUM) and the instruction decoder (WUD) modules. In our implementation, the physical interface between the WUM and WUD carries three option tuples per cycle. A descriptor may not have a modulo-3 number of option tuples, in this case we employ the NOP option tuple to pad the bus.

You can see examples of normal and extended tuples.

<p align = "center">
<a href="url"><img src="https://github.ncsu.edu/ece-cortical/ece-cortical-3D-DRAM-ANN-system/blob/master/DOC/wikiImages/instructionWaveform.jpg" align="middle" height="200" width="1000" ></a>
</p>

In the waveform you can see how our implementation accommodates our variable length instruction and descriptor tuples. To delineate both the instruction and individual descriptors, we chose to implement side-band signals. These delineation signals are referred to as icntl and dcntl for the instruction and descriptor tuples respectively. 

Note: The NOP option type can be used to delineate tuples

The delineation signals are two bits wide and are coded as follows:

|   CNTL    |   Code   |
|:---------:|:--------:|
|           |          |
|  Start    |     1    |
|  Middle   |     0    |
|   End     |     2    |

OK, so we have been discussing , PEs, operand steams, operations, instruction formats, but how does this various information [move around our system.](https://github.ncsu.edu/ece-cortical/ece-cortical-3D-DRAM-ANN-system/wiki/System-Overview)

