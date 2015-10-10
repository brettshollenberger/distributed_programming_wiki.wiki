# Processes

Distributed programming is just a group of actors working together towards some goal. Actors can be computers, actual physical processes, or threads in those processes. At this very fundamental level, **processes** are the actors that can perform some component of the overall task.

Since processes must be capable of interacting with other processes in the distributed system to coordinate work, they must be able to communicate--the communications channel abstraction is called a [[link | Links]].

For the sake of universality, it makes sense to consider certain properties of distributed systems at this very abstract level, with classes of processes being broken down by the [[types of faults individual processes are prey to | Classes of Distributed Failure]]. 

More formally, a process in a distributed system has several key properties:

## Properties of Processes in a Distributed System

* The number of processes in the system is known by all processes in the system
* The identities of all processes is known by all processes in the system
* The set of processes has a rank function which can be used to provide unique identifiers for all processes in the system
* Every message passed between components of the system can be made uniquely identifiable using this unique identifier and a local clock, logical clock, or monotonically increasing value
* Messages are passed between processes using the [[links | Links]] abstraction, whether these links be some form of interprocess communication or networked communication. 