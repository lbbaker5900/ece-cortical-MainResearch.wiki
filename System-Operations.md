# System Operations
Lets first describe the operations typically performed in our system when processing a neural network

Remember we previously showed an artificial neuron being fed by a bunch of feeder or "pre-synaptic" neurons.
The basic processing was to perform a multiply accumulate followed by an activation function.
Now many variations of ANNs employ this flow but may choose to perform their processing using integer math or perhaps even boolean math where neuron state is represented as on or off, but for our baseline system, we will focus on algorithms employing single precision floating point.

In the context of our system and AN state calculation, the basic operations to determine the state of a neuron is to:

1. Inform the Manager and PE which operation is to be performed
1. Tell the manager to access the states of the feeder neurons
1. Tell the manager to access the weights of the connections from the feeder ANs
1. Provide the feeder neuron weights and states to the processing engine
1. Tell the manager (or PE) where to store the resulting AN state back to memory

Now although the manager is the main controller in the system, it has to be provided with instructions from a host device describing the various operations performed by the system to implement a particular ANN.

We have researched an instruction architecture to describe these operations so they can be interpreted by the manager.
We are loathe to describe this as an ISA, but we do want to emphasize the instruction format implementation allows for future expansion.

In our baseline system, the manager is not responsible for performing specific algorithm operations but is responsible for coordinating the various data flow, configuration and coordination of the modules that make up our system. 

The managers primary responsibility is:
* Instruction decode
* Internal Configuration messages
* Operand read
* Result write

In our baseline system, the PE is responsible for the main algorithm operations. 

The PE has three major blocks:
* streaming operation function
* SIMD
* DMA/local memory controller

Lets look at what we need to do to describe each of the operations above.

# Manager
## Accessing of feeder AN states and connection weights
As we discussed previously, the ANN input and configuration is stored in main DRAM memory.
A part of our research is determining how to store the ANN input and parameters in such a way to effectively make use of main DRAM bandwidth.
To provide parameters for the up to 32 execution lanes within the PE, we store the AN parameters in consecutive address locations. With one read to the DRAM, we access 128 words. This provides four weights for each of the 32 ANs being processed. These weights are sent to each lane of the PE over four cycles. We will discuss memory efficiency later, but by taking advantage of the multiple DRAM banks along with pre-fetching and buffering, we are able to achieve relatively high efficiency of the available maximum bandwidth.

Although we are able to store the AN parameters (weights) in contiguous memory locations, providing the input state to a particular AN presents us with an interesting problem.

Now earlier we explained that DNNs are represented by layers of ANs whose pre-synaptic neurons are from the previous layer.
These previous layers represent the input to a given layer. The first layers input is the actual input to the NN.

Now the input can be represented in the form of a 2-D array of AN states. For the sake of generality, We will even consider the input array elements as AN states.

Now any given AN operates on a region of interest (ROI) within the input array.

In the figure below, we see an input to a ANN layer in the form of a 2-D array along with the ROI of two ANs.

<p align = "center">
<a href="url"><img src="https://github.com/lbbaker5900/ece-cortical-MainResearch/blob/master/DOC/wikiImages/roiStorage.jpg" align="middle" width="1000" ></a>
</p>

Now we mentioned the various connection weights are stored in multiple contiguous sections. However, its not possible to arrange the input in such a way that each ANs ROI can be stored in contiguous memory locations.
The figure above shows a typical ROI arrangement. If we consider the input array stored in row-major order, we can see an ROI is drawn from disjoint sections of memory.
These disjoint sections contain a number of AN states and the sections are separated by a gap of a number of memory addresses.
When the parameters are accessed when performing a particular operation, the memory controller within the manager must be informed of the start address and the lengths of the sections and gaps.
Now this looks problematic, and it is, but in practice groups of ANs share a common ROI. So once we solve the problem of efficiently reading an ROI from the DRAM, that ROI can be shared across a group of ANs

We solve this read efficiency problem by again taking advantage of the DRAMs banks and pages.

But how do you describe these ROI storage locations?

Now although disparate groups of ANs may have a different start addresses for their ROI, we see commonality in the ROI section lengths and gaps.
So for each AN group, we store that groups ROI starting address, but we point to a common set of section length/gaps. We term this structure storage descriptors. 

This storage descriptor contains, amongst other things the start address of the ROI and a pointer to a section/gap descriptor. Many storage descriptors point to a common section/gap descriptor. This avoids having to have a unique section/gap descriptors for each AN group.

The figure below shows the structure of our storage descriptor. The SOD, MOD and EOD are used to delineate each descriptor in memory and stand for start-of-descriptor, middle-of-descriptor and end-of-descriptor.

<p align = "center">
<a href="url"><img src="https://github.com/lbbaker5900/ece-cortical-MainResearch/blob/master/DOC/wikiImages/storageDesc.jpg" align="middle" width="500" ></a>
</p>

Now although weights for a group of ANs will mostly be stored in contiguous memory, we still employ this structure to describe the storage but in this case the length/gap descriptor will only have a length field.

The above figure shows "miscellaneous" fields. We wont go too much into these other than to say we use additional fields to describe:
* whether the read data is broadcast or sent on a per lane basis to the PE
    * e.g. ROI is broadcast and weights are vectored
* how the DRAM is accessed
    * we control the order in which we increment the channel, bank and page addresses

## Writing AN state results to memory
When the PE has processed the group of ANs, the new AN states are sent back to the manager.
The manager will store these back to DRAM most likely in the array format we described earlier.

A significant difference we take advantage of is that for any given operation, we are writing far less than we are reading.
For example, the ROI and parameters are usually vectors that will typically exceed 100 elements and in many cases much higher.
When we finish the operation, we are writing, in almost all cases one word per lane.
Now that sounds like writing back has a very small impact on performance but that's not entirely true.

When we write, we are writing a small portion of a DRAM page and the nature of the DRAM protocol means this is a very inefficient use of DRAM bandwidth.
So although the amount of data we write is small the performance impact cannot be ignored.

In addition, in many cases the results from a particular PE has to be provided not only to the PEs local manager but also to other managers. We handle this with a network-on-chip (NoC) which we will discuss later.

So how do we communicate result storage.
Well, we use the same storage descriptor mechanism mentioned previously to describe where result data needs to be stored.
However, the added complication is because the result may have to be written to other managers, we need to provide the storage descriptors for all destination managers.


> Lets review what needs to be communicated by the instruction to the Manager:
> * ROI Storage descriptor
> * Parameter/Weight Storage Descriptor
>     * Broadcast or Vectored
> * Result write storage descriptor
>     * include descriptors for all destination managers

# PE

## Streaming Operations
The operations performed by the stOp are primarily multiple-accumulate with a transfer to the SIMD or to local memory.

<p align = "center">
<a href="url"><img src="https://github.com/lbbaker5900/ece-cortical-MainResearch/blob/master/3DSystem/DOC/wikiImages/streamingOpBlockDiagram.jpg" align="middle" width="1000" ></a>
</p>


Even though we will focus on the AN multiply-accumulate followed by a ReLu activation function, we have built flexibility into the stOp function to allow other functions to be added

In most cases, the stOp module will operate on the AN state and weights provided by the manager and provide the result to the SIMD.

## SIMD
The SIMD is a 32-lane processor with some builtin special functions, such as the ReLu operation.

<p align = "center">
<a href="url"><img src="https://github.com/lbbaker5900/ece-cortical-MainResearch/blob/master/3DSystem/DOC/wikiImages/SIMDwrapperBlockDiagram.jpg" align="middle" width="700" ></a>
</p>

The SIMD will take the result provided by the stOp and perform a ReLu. The result will, in most cases, then transmitted back to the manager.

## Configuration
To configure these operations, we send two pointers to the PE. These pointers index into a small local memory which provides a program counter (PC) to the function to be performed by the SIMD and a configuration entry for the operation to be performed by the stOp.

Our PE is able to perform its operation concurrently on 32-lanes. However, there are cases when less than 32-lanes will be employed. This may occur if the number of ANs being processed is not modulo-32. In this case, we also need to provide the number of lanes being processed for any given operation.
In addition, we also send the length of the vector of operands being sent from the manager to the PE.


> Lets review what needs to be communicated by the instruction to the PE:
> * stOp operation
> * SIMD operation
> * Number of active lanes
> * Operand Vector length



[So lets look at our Instruction format.](https://github.com/lbbaker5900/ece-cortical-MainResearch/wiki/Instruction-Format)


