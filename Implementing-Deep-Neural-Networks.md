# Implementing Deep Neural Networks
Useful DNNs often require hundreds of thousands of ANs. 

Within the network, each AN can have hundreds of feeder (pre-synaptic) ANs.


With popular DNNs, there are often tens of layers.

<p align = "center">
<a href="url"><img src="https://github.ncsu.edu/ece-cortical/ece-cortical-3D-DRAM-ANN-system/blob/master/DOC/wikiImages/fullDNN.jpg" align="middle" width="750" ></a>
</p>

So in these ANNs, the memory requirements are significant. The storage is required for the input, the AN state and most significantly the weights for each of the ANs. This storage requirement often results in gigabytes of memory.

When these ANNs are required to be solved in fractions of a second, the processing and memory bandwidth becomes prohibitive.

In most cases, Graphics processing Units (GPU) are used to implement large ANNs. In many ANN architectures, such as Convolutional NNs (CNN), they are quite effective.
However, we should not forget they are not optimized purely for ANN processing and are restricted by available SRAM and they are power hungry. These limitations will limit the effectiveness of GPUs regardless of what we might hear from the GPU community ("declare an interest").

Much of the ANN application specific (ASIC/ASIP) research has focused on taking advantage of the performance and ease of use of Static Random Access Memory or SRAM. 
These implementations can be shown to be effective with specific ANN architectures (CNN), server applications or the "toy examples" but when a system requires multiple disparate ANNs in an edge application, these implementations do not provide the required flexibility, storage capacity and deterministic performance.

If we recognize that DRAM is required to store the NN parameters, why use SRAM as an intermediate store?
Well, in practice there are benefits if you can operate solely out of SRAM.  
Certainly good performance and potentially low power.  
But use of SRAM makes assumptions on the NNs that can be supported.  
The primary requirement of the NN to allow effective use of SRAM is "reuse". Once parameters are stored in SRAM, can they be reused such that the SRAM isn't simply an intermediate memory but something akin to a cache.

In most cases there are reuse opportunities. With CNNs, the weights are reused. A convolutional filter is passed across an input to form the next layer. These filter "kernels" can be held in memory and the input is read from DRAM thus reducing the DRAM bandwidth.  
Even with DNNs where weights may not be reused, when implementing multiple DNNs, there is opportunity to hold the input in memory.  
If the system is being employed in cloud applications or in training, again there is opportunity to reuse inputs whilst performing batch processing.

But SRAM comes at a price, its big.  Often when we see physical layouts of NN processors, they are dominated by the silicon area of the SRAM. The area required for SRAM has been understood for quite some time and companies attempt to create custom SRAMs to minimize the area impact.

So, can we employ DRAM with minimal SRAM and still provide a high performance system within acceptable area constraints?

We believe a system can be designed with DRAM as the primary processing store.
This will require careful use of data structures to describe storage within DRAM to ensure we make good use of the potential bandwidth. But there are other benefits we will take advantage of, but more about that later.

[So lets review our research mission](https://github.ncsu.edu/ece-cortical/ece-cortical-3D-DRAM-ANN-system/wiki/Our-Mission)





