# Safety Guarantees

Distributed algorithms can require certain types of guarantees in order to ensure their own correctness. These can be bucketed into two groups: *safety* i.e. the algorithm should not "do anything wrong" (e.g. a broadcast algorithm should not deliver messages that were never sent), and [[*liveness* | Liveness]] i.e. the algorithm must eventually do what it's supposed to (e.g. deliver the message). 

Safety properties are myriad, and there is no distinct value taken in considering them separately from liveness guarantees other than the observation that safety guarantees alone--that is, that the algorithm doesn't do anything bad, is not enough to guarantee that the algorithm achieves its intended goals. Some guarantees do not properly fall into either bucket alone. 

To that end, I find the primary value in discussing safety guarantees to be in understanding what types of properties fall into the bucket:

* An algorithm which fails at step 1 guarantees that it will not proceed to step 2
* A paxos algorithm promises not to mark a value as chosen unless it really is chosen
* Duplicated messages will not be delivered, since idempotency is not always guaranteed
* Messages with duplicate content can always be told apart using some unique identifier
* An algorithm return an acknowledgement for a job that it does not process or intend to process

