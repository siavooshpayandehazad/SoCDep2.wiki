### Architecture Explorations

The method described in "A Fault Prediction Module for a Fault Tolerant NoC Operation" is described in the following block diagram:

<img src="https://cloud.githubusercontent.com/assets/9991252/12756862/4c0a7810-c9de-11e5-9a96-ddc609c1ed9d.png" width="400">

Please note that if 
NE(No Errors) equates to health_threshold value
CE(Corrected Errors) equates to intermittent_threshold values.
DE(Detected Errors) equates to fault_threshold values, All counters would be reset.

In our design exploration experiments, we investigate 3 cases:
#### 1st Case: Doing Everything Centrally
 introduce the following general architecture, which now includes the SHMU block.

<img src="https://cloud.githubusercontent.com/assets/9991252/12756879/5f498056-c9de-11e5-8e3f-5026a6d8561c.png" width="400">

As represented above, instead of having redundant hardware within the Router element we redirect all wires to an on chip SHMU unit. The most straight forward implementation of such an architecture involves such redirection as mentioned earlier, ie. all wires from all links, which are NE, CE and DE are redirected to the SHMU. A more specific visualization is given below.

<img src="https://cloud.githubusercontent.com/assets/9991252/12756884/61beaa6e-c9de-11e5-8060-d8e72fdb1d91.png" width="400">

Although this is a straight forward implementation, it does not necessarily mean it is the best possible solution. As evident, there are many such lines drawn to the SHMU.
 
#### 2nd Case: Minimizing data transfer to SHMU
Minimization of the NE line or not keeping track of the health_threshold value is the next option. However it can be inferred that such a design decision requires more sophistication in the SHMU module. The SHMU module would now need to keep track or deduce NE or rather health_threshold values. This invokes additional overhead such as memory into the SHMU module. The design  of such an architecture is as below.

<img src="https://cloud.githubusercontent.com/assets/9991252/12756888/65d4235e-c9de-11e5-91f8-98945c76a4cd.png" width="400">

#### 3rd Case: Do it locally, but share:
Now, the parameters for efficiency is such SHMU designs are co-related to the lines drawn into the SHMU. A tricky yet, very plausible design would be to use a shared local unit among routers, where previously routed information is now routed to a local shared unit residing say commonly between 4 routers. The abstract design of such an implementation is as given:

<img src="https://cloud.githubusercontent.com/assets/9991252/12756891/6bde6e44-c9de-11e5-8fd8-257fb7c7fcc3.png" width="400">
