# What value does our system add

The Defense Advanced Research Projects Agency (DARPA) has a set of questions, known as [ the Heilmeier Catechism](https://www.darpa.mil/work-with-us/heilmeier-catechism) it asks when evaluating a proposal.

* What are you trying to do? Articulate your objectives using absolutely no jargon.
* How is it done today, and what are the limits of current practice?
* What is new in your approach and why do you think it will be successful?
* Who cares? If you are successful, what difference will it make?
* What are the risks?
* How much will it cost?
* How long will it take?
* What are the mid-term and final “exams” to check for success?

These questions were formulated by the late Dr. George H. Heilmeier, who was director of DARPA from 1975 to 1977.

So how would we answer these questions?

## What are we trying to do?
Our system will provide deterministic at or near real-time performance within what we consider tolerable power and space constraints for systems employing inference on multiple disparate "useful" sized neural networks.

Now although CNNs have gotten good press recently, they are not the only DNN.

We paraphrase a quote from a Google paper [Jou17] on their Tensor Processing Unit ASIC:

> the architecture research community is paying attention to NNs, but of all the papers at ISCA 2016 on hardware accelerators for NNs, alas, all nine papers looked at CNNs, and only two mentioned other NNs. Unfortunately CNNs represent only about 5% of our datacenter NN workload

Implementations that focus on CNNs can suffer from severe degradation in performance when targeting generic types of ANN, such as locally and fully connected DNNs.

***

Our work focuses on edge applications employing disparate ANNs and assumes both weight reuse and batch processing do not apply, thus _**DRAM bandwidth is**_ the bottleneck.

***

Our system will provide very high DRAM bandwidth and demonstrate the required levels of bandwidth efficiency to meet the deterministic performance requirements of edge applications.


## How is it done today?
Implementations employ either Graphics Processing Units (GPU), Application-specific instruction set processors (ASIP) or Application-specific integrated circuit (ASICs).

These implementations can be shown to be effective with specific NN architectures (CNN) or the "toy examples" and to obtain high performance these implementations dependent on:
1. batch processing of requests and/or 
1. ANN weight reuse

In our edge application implementing disparate ANNs, we believe these opportunities for acceleration may not exist, therefore these implementations do not provide the required DRAM bandwidth, flexibility and deterministic performance required to implement useful sized ANNs at the edge.

### ASIP/ASICs
ASIP and ASICs do provide reasonable solutions in the form of performance and power when compared to GPUs. 

Most, if not all focus on implementations that employ SRAM as the main processing memory. 

A reliance on SRAM means that for these solutions to support all forms of useful sized ANNs, they will require a huge area for the SRAM alone such that the solution is unrealistic and this voids any area benefits.

As mentioned, there is a subset of ANNs known as CNNs which do benefit from memory reuse and thus are good candidates for SRAM-based solutions. But these solutions are memory bound when applied to other types of ANNs.

#### Example : Google Tensor Processor Unit [Jou17]
A good ASIC/ASIP example is the Google Tensor Processor Unit (TPU) [Jou17]. Google developed the TPU to handle their datacenter ANN processing requirements. They state that their application specific solution comfortably outperforms GPUs/CPUs by the order of 30X.
The TPU's performance is based largely on a large local SRAM (~224Mb) and to obtain high performance is dependent on:
1. large batch processing of requests and 
1. ANN weight reuse

They do acknowledge that when processing MultiLayer perceptron (MLP) and Long short-term memory (LSTM) type ANNs their system is memory bandwidth bound and not processor bound. Unfortunately MLPs and LSTMs represent 95% of their datacenter processing requirements[Jou17].
It should be stated that TPU does still get high performance even for MLP and LSTM networks, but this is (likely) because of the significant amount of batch processing of requests.

So although the TPU performs particularly well for CNNs, these ANNs only represent 5% of the requests where MLP and LSTM represent the bulk of the requests. 

So the paper acknowledges:
1. the TPU is DRAM bandwidth bound for the bulk of these ANNs
1. unfortunately most academic work is focused on CNN

To reiterate:


***


Our work focuses on edge applications of disparate ANNs and assumes both weight reuse and batch processing do not apply, thus __**DRAM bandwidth is the bottleneck**__. 

In the case of TPU, its DRAM bandwidth is 30GBps (240Gbps) where our work expects >40TBps providing a __**160X speedup**__.

***

### GPUs

GPUs are somewhat general devices and although its hard to quantify, this comes with a additional power and area burden compared to more application specific devices.
GPUs consume what we consider to be a lot of power, >100W per instance.

In general, it has been shown that a significant performance boost can be had when comparing GPUs to ASIC/ASICs [Fra16][far11][Jou17].
In the TPU paper [Jou17], GPUs were shown to not perform well in the bulk of applications that perform inference with ANNs.

The GPU community will always imply that GPU performance can always be improved with better memory usage, but in general we operate under the axiom.
> Axiom: ASIC/ASIPs will always outperform GPUs


## What is new in our approach

Most researchers acknowledge that realistically, DRAM is required to meet the main storage requirements of useful sized ANNs.

This acceptance is fundamental to our mission statement.

We further believe that to support all types of disparate ANNs, we need to be able to operate directly from the DRAM memory.

This is because SRAM-based solutions assume memory locality when processing a neural network. However, when ANNs do not provide sufficient locality these solutions become DRAM bandwidth bound. If we then ensure the DRAM can feed the SRAM at the necessary bandwidth, why use an SRAM and waste the significant silicon area they require.

Our system operates directly from DRAM, but not just DRAM, 3D-DRAM. 

In addition, we have designed a system that can stay within the physical footprint of the 3D-DRAM. 

By ensuring we stay physically within the 3D stack, we take advantage of high density connectivity provided by TSVs. Therefore, we are able to propose a custom 3D-DRAM that exposes more of the DRAMs internal page and thus generates interface bandwidth that is of the order of 64 times that of the standard 3D-DRAM. 

So the novelty of our solution includes:
* An extensible architecture that can simultaneously process multiple disparate ANNs at or near real-time with low power and real-estate demands
* A custom 3D-DRAM providing a ~10-50X bandwidth benefit compared to standard 3D-DRAM
* A system that benefits from the power and performance benefits of 3DIC technology by remaining within a 3DIC stack
* Custom data structures that allow use to operate directly out of DRAM whilst ensuring effective use of DRAM bandwidth
* Custom instructions and architecture that facilitates operating directly out of 3D-DRAM and provides high performance by allowing system functions to operate concurrently 

We believe our system will provide at or near real-time performance required for systems employing multiple ANNs whilst staying within acceptable area and power limits.

We believe our system will provide greater than an order of magnitude benefit over comparable solutions.

## Who cares?

Our system will target customers who have systems that are processing multiple disparate ANNs with space, power and perhaps weight limitations.

This might include aerial systems such as drones that perhaps use disparate ANNs for various system functions and cannot tolerate the 100's of watts of power that a comparable GPU-based solution would require, .

Our system will provide potentially considerable payload or time over-target improvements, whether that be a drone is delivering your family pets latest toy from amazon or analyzing threats around a embassy in a foreign hot-spot.

We will provide a ANN inference system that will not force the ANN designer to compromise on the types of ANN they employ, such as fully or locally connected DNNs.

## What are the risks
### **3DIC**

It must be said that there has not been a widespread adoption of 3DIC technology.

Our system does rely on the benefits of 3DIC and but there are currently reliability concerns with this technology.

### Through-Silicon-Vias (TSV)
We utilize high density TSVs to get a significant bandwidth boost in our system. TSVs provide high levels of connectivity with relatively low power. 

We believe this is relatively low risk as we could use lower density TSVs. This would affect our bandwidth although we would still provide a significant performance improvement over alternative solutions.

### Resources
We currently have one researcher working on our system.

A system of this size typically take many man-years to complete. We typically run the synthesis and P&R using a typical timing library.
So performing full timing closure may expose the need for significant area increases but in our opinion the system has been designed from the start to meet system requirements.

## How long will it take?
Our baseline system is currently being simulated.

It is restricted to single-precision floating point processing but the baseline system does demonstrate effective use of 3D-DRAM bandwidth and that a complex system can operate within the 3D footprint of a 3D-DRAM.

The baseline system has taken approximately 18 man-months to design and test.

The system testing is ongoing but the current status is sufficient to believe our system is truly representative.

## What are our mid-term and final “exams” to check for success
We are testing our system within a system verilog environment to ensure we are exercising the various corner cases that could cause performance degradation or expose significant limitations.

We are also synthesizing our design and taking the design through place and route (P&R) to minimize the risk when the design goes through full timing closure.

So our current milestones are:
* Simulate using System verilog focusing on critical operation of DNNs whilst monitoring bandwidth utilization
* Taking the system through synthesis to provide enough confidence that the system is realizable
* Preliminary place-and-route to provide confidence in the 3DIC implementation and provide some power dissipation estimates

> The focus of this research is to take novel changes to a 3D-DRAM and create a realizable expansive system.
> A design of this magnitude would take a team 12 months or more to complete all the tasks required to produce an actual product but we'll leave that for a future design team.

Both feature addition and verification are a WIP.

[So lets discuss some detailed research and implementation.](https://github.ncsu.edu/ece-cortical/ece-cortical-3D-DRAM-ANN-system/wiki/System-Operations)
