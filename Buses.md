# Main Buses
Clearly with a system of this size we have many buses between the various modules, but the buses which are most important are our 3D inter-layer buses. These 3D buses are constructed from through-silicon-vias (TSVs) and are the main communication interfaces between the Manager and DRAM and between the Manager and PE.

These 3D buses are used to transport configuration and data between the Manager and PE and data between DRAM and Manager and are instrumental in providing the high performance of our system.

Remember, we are trying to research whether a meaningful NN accelerator system can exist within the 3D footprint of a 3D DRAM. If such a system can exist within a 3D footprint, we can take advantage of the low energy and very wide, and thus high bandwidth of these TSV based buses. 

Just to remind us, in our case a "meaningful" system is one that provides the necessary performance, flexibility and scale to support a system employing multiple meaningful sized neural networks. 

Lets take another look at our 3D system

<p align="center">
<a href="url"><img src="https://github.com/lbbaker5900/ece-cortical-MainResearch/blob/master/DOC/wikiImages/DetailedBlockDiagram.jpg" width="1000" ></a>
<a href="url"><img src="https://github.com/lbbaker5900/ece-cortical-MainResearch/blob/master/DOC/wikiImages/StackDiagram.jpg" width="400" ></a>
</p>

## Manager/PE Buses

In our system, we employ a very wide bus that is split between communication from manager to PE and communication between PE and Manager. The idea is that this bus can be partitioned based on the needs of the algorithm. In our baseline system, one of the primary computations is the AN state calculation, so we partition the bus mainly to accommodate the transport of the AN pre-synaptic states and connection weights to the PE layer.

### Manager to PE

We refer to this interface as the downstream bus. It is actually separated into a downstream configuration bus and the downstream data bus. 

The configuration, or as we refer to it the downstream out-of-band bus (OOB) carries all option tuples from the instruction to configure both the stOp module and the SIMD module.

Typically, the downstream data bus carries the operand streams that contain the pre-synaptic states and connection weights for a AN state calculation.

However, this downstream data bus can also be used to carry data to the local memory or the SIMD memory. These transfers can include SIMD functions or data used when the streaming operation is configured to use local PE memory for one of its arguments.

#
#### Downstream OOB Bus
The downstream OOB bus is primarily designed to carry control information. These control packets are variable length and carry option tuple data from the originating instruction. The variable length is again delineated using side-band signals.

The downstream OOB bus also contains a tag to allow possible out-of-order execution although this is not currently employed. 

It should be mentioned that all internal interfaces include flow control signals that operate in conjunction with input FIFOs. This allows the system to pipeline operations and data to maximize DRAM and system bandwidth.

<p align="center">
<a href="url"><img src="https://github.com/lbbaker5900/ece-cortical-MainResearch/blob/master/DOC/wikiImages/stack_down_oob_wave_fig.jpg" width="500" ></a>
</p>

#### Downstream Data Bus
The downstream data bus is used to transfer bulk data. This data is most often operand data for the AN activation operation but can also be used to transfer data to the SIMD memory for SIMD function operations or to the local memory for later operations involving the stOp modules or the SIMD.

<p align="center">
<a href="url"><img src="https://github.com/lbbaker5900/ece-cortical-MainResearch/blob/master/DOC/wikiImages/stack_down_wave_fig.jpg" width="500" ></a>
</p>

Our system provides a per lane flow control and a per lane valid. This allows the two lanes to become out of sync where at any clock the two pieces of data on the two lanes may not be the two arguments that take part in the same operation in the stOp. This flexibility allows us to smoothly accommodate the out-of-alignment memory access and not wait for the data from the memory to synchronize. It should be noted that the two arguments get realigned in the stOp receive FIFO.

#### Upstream  Bus
The upstream bus is primarily designed to carry result data from the SIMD or stOp back to the manager. The upstream packet also contains the tag so the result can be matched with the associated operation.

The tag is matched with the operation and storage descriptors. If the storage descriptors are associated with other managers, the result data is replicated and to the local manager memory and sent over the NoC.

<p align="center">
<a href="url"><img src="https://github.com/lbbaker5900/ece-cortical-MainResearch/blob/master/DOC/wikiImages/stack_up_wave_fig.jpg" width="600" ></a>
</p>

#
## Manager/Memory Interface

The memory bus is essentially a customized version of a typical DRAM interface.

We assume you have a rudimentary knowledge of DRAMs but as a reminder, accessing these "typical" DRAMs involves opening a page in a bank, reading or writing a portion of the contents of the page then closing the page. 

Typically a bank may contain of the order of a few thousand pages and a page may contain of the order of a few thousand bits. 

Once the page is open, the user accesses a portion of the requested page over a bus. With PCB based DRAMs the bus might vary from four to 16 bits wide, but with 3D DRAMs, such as HBM the bus might be up to 128 bits wide.

Below is a block diagram of a typical DRAM.

<p align="center">
<a href="url"><img src="https://github.com/lbbaker5900/ece-cortical-MainResearch/blob/master/DOC/wikiImages/DRAMBlockDiagram.jpg" width="450" ></a>
</p>

Unlike SRAM, DRAM storage involves storing a charge on the gate of a MOSFET.

This method of storage imposes significant delays from when a page is opened to when it can be accessed. If we were accessing a single bank, this means if the user needs to access a different page, the bank cannot provide data during this period. This would result in a significant impact to usable bandwidth. This situation is avoided because the DRAM has multiple banks, and while one banks page is being changed the user accesses a different bank.

Additionally, the IO data interface to the DRAM is DDR and a read or write involves multiple cycles of data.

Now there are some other features of DRAM access protocol, such as refresh and mode configuration, which we wont go into but all in all, the DRAM interface protocol requirements means _**accessing a DRAM is non-trivial**_.

Now we mention earlier that often researchers employ either only SRAM or use SRAM as an intermediate store or cache. This often means the SRAM utilizes a significant portion of the designs silicon.

In addition, we believe this intermediate SRAM cache is only effective with certain forms of ANN. This means a more general system cannot rely on the effectiveness of the SRAM cache and needs to make optimal use of the raw DRAM interface.

We believe our system is able to maintain acceptable levels of DRAM bandwidth utilization.

### DRAM Customizations

Now we previously mentioned a "customized" DRAM. We believe if a system can remain within the 3D footprint of the DRAM, we can generate more raw bandwidth than traditional DRAM technology.

#### Expose More of the DRAM page

We achieve the increase in bandwidth by proposing that the DRAM expose more of its currently open page.

Without the limitations of having to transfer data beyond the chip stack, we believe we can expose a larger portion or perhaps all of the page and by staying within the 3D footprint we can transfer data over a very wide through-silicon-via interface.

<p align="center">
<a href="url"><img src="https://github.com/lbbaker5900/ece-cortical-MainResearch/blob/master/DOC/wikiImages/DRAMBusChange.jpg" width="450" ></a>
</p>

Now we still have to deal with the DRAM protocol, but this research demonstrates a design that can manage the DRAM and provide data to the PE such that the system makes effective use of the available raw DRAM bandwidth.

For our baseline system, we are using a modified version of the Tezzaron DiRAM4.

The original DiRAM4 is a 64-port 3D DRAM with 32 banks per port. 
Each bank has 4096 pages with 4096 bits per page. An individual read or write to the DiRAM4 is to a 64 bit portion of the page. This 64 bit cacheline is accessed over a 32-bit interface using a burst of two DDR transaction.

This research proposes exposing the entire 4096-bit page over a 2048-bit bus again using a burst of two DDR transaction.

#### Add Write Mask bits

When processing an ANN, to compute the activation of an individual AN involves reading the pre-synaptic AN activation's and the weights of the connections between the pre-synaptic ANs and the AN being processed. The activation of the processed AN is written back to memory.
The ratio of reads to writes is high, 100's or 1000's to one. Therefore, we often need to write a portion of the page back to memory. To avoid a read/modify/write, we propose adding a write data mask to the DRAM write path.

#### Summary
A preliminary discussion with the Tezzaron technical lead suggested exposing more of the page is feasible, therefore this work is based on the DRAM customizations outlined above.

But to be clear, this work does not research the impact of this change to the actual DRAM.  

This work answers the question:

> "if such a device is available, can we employ it within a useful ANN system"

#### DRAM Waveform

An example DRAM waveform is shown below.

<p align="center">
<a href="url"><img src="https://github.com/lbbaker5900/ece-cortical-MainResearch/blob/master/DOC/wikiImages/DRAMTiming.jpg" width="800" ></a>
</p>

The commands used when accessing the DRAM are as follows:

| Acronym |    Command      | Description                                         |
|:-------:|:---------------:|:---------------------------------------------------:|
|         |                 |                                                     |
|   PO    |  Page Open      | Open page 'addr' in bank                            |
|   PC    |  Page Close     | Close the currently open page                       |
|   PR    |  Page Refresh   | Refresh page in bank                                |
|   CR    | CacheLine Read  | Read section 'addr' of currently open page in bank  |
|   CW    | CacheLine Write | Write section 'addr' of currently open page in bank |



Back to the beginning [implementing](https://github.com/lbbaker5900/ece-cortical-MainResearch/wiki/Home) a Deep Neural Network?










