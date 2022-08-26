This content is from [README of poc-cb-net](https://github.com/cloud-barista/cb-larva/tree/main/poc-cb-net)

# Cloud-Barista Network

Cloud-Barista Network (cb-network) is under-study as a feature of Multi-Cloud technology. 
It is <ins>**the global scale network that copes with the differences and variability of cloud networks (e.g., VPC, vNet) 
to link cloud infrastructures around the world.**</ins>

As the top-level concept, it would gradually expand by adding network-related technologies (e.g., Subnet, DNS, and Load balancer). 
It could be a virtual network for Cloud-Barista independent of the CSPs' network.

Under the big concept of the cb-network, we are researching and developing Cloud Adaptive Network (CLADNet / cb-cladnet).

<p align="center">
  <img src="https://user-images.githubusercontent.com/7975459/122491196-8130fe00-d01e-11eb-881e-1d3d3a2aa0c4.png">
</p>


## Cloud Adaptive Network

Cloud Adaptive Network is an overlay network that <ins>**can be adaptable to various networks in multi-cloud.**</ins>

CLADNet could provide a logical group of nodes with a common network (e.g., Subnet) and related core functions. 
Simply, **CLADNet (cb-cladnet)** provides a common network for multiple VMs and supports communication between VMs.

### CLADNet's directions
- Adaptive: an adaptable network that is adaptive to different cloud networks from multiple cloud service providers (CSPs)
- Fault-tolerant: a global fault-tolerant network that can operate even in issues of CSPs and regions 
- Lightweight: A lightweight network that minimizes host (VM) resource usage
- Handy: An easy-to-use network for users or programs running on the CLADNet

### CLADNet's structures
- Event-driven architecture: We have chosen an event-driven architecture based on the distributed key-value store. 
                                It performs efficient workflows by meaningful change events in services. 
                                The events occur during data change, creation, and deletion (CUD).
  - Moving towards a Microservice Architecture (MSA)
- Mesh topology: We have chosen the mesh topology for the overlay network. 
                    It's needed to minimize the performance difference depending on the location of the intermediary node.
  - Plan to improve structure with Pluggable Interface to apply other protocols such as IPSec
