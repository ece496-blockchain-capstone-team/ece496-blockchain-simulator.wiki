## Before the simulation
### 1. Nodes and connections are defined
* Each node has a geographical location as a coordinate
* Each node is connected to one or more other nodes.
### 2. Stake is determined for each node
#### Options
* Uniform stake
* Random stake per node
* Tiered staking (node group 1 has high stake, node group 2 has medium stake, node group 3 has low stake)
### 3. Each node is assigned a voting power 
#### Options
* Total stakes divided by its stake
* Equal voting power for all nodes
### 4. The leader election method is determined
#### Options
* Round robin, ordered by voting power
* Round robin, random order
* Completely random each time
### 5. Block size in KiB is set
* Each transaction is 1 KiB in size
### 6. A list of unapproved transactions is generated
* Randomly generated sender, recipient and amount
## Steps in one round of the simulation
### 1. Leader is elected
### 2. Leader posts the block
The following actions happen with each step of the simulation until the leader receives votes from two-thirds of the nodes in the network.
#### 2.1 Block propagates to adjacent nodes
#### 2.2 Node votes for the block
#### 2.3 The vote propagates to adjacent nodes
### 3. The leader add the block to the chain
### 4. The new blockchain propagates to adjacent nodes
Repeat in every step until every node has a copy of the new blockchain