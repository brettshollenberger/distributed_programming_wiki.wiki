# Liveness

Distributed algorithms may require certain guarantees be provided in order to ensure correctness. Breaking these guarantees means that the algorithms are no longer expected to behave as anticipated. These guarantees generally fall into two buckets ([[safety | Safety]] and liveness). 

These buckets are not cut-and-dried in real-world implementations, and discussion of safety as separate from liveness is only intended to promote understanding of the general types of algorithmic problems that arise in distributed environments.

Liveness guarantees indicate that the algorithm will eventually do what they are intended to do. 

* Broadcast algorithms will deliver the intended message
* Agreement algorithms will choose a value
* Asynchronous job handlers will eventually process a job successfully or indicate failure

