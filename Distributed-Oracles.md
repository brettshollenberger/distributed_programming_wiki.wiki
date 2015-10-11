# Distributed Oracles

An oracle is a process which helps parties decide whether or not certain events took place. 

In [[cryptographic hashing | Cryptographic Hashing]], we mention an oracle to decide whether or not a particular input string `s` is in `L`, the set of previously hashed strings, in order to memoize the hashing function between nodes. 

In [[MACs | MACs]], we talk about oracles to verify that a message `m` was sent between two parties `p` and `q`. When `q` decrypts the sent message `m` using the authenticator `a`, it uses the tuple `(p, q, m, a)` to verify with the oracle that `p` in fact previously encrypted `m` and received `a`. In other words, the oracle attempts to ensure that `p` originally created the message, and not some other party with the shared symmetric key.

Since oracles themselves can be hacked or bribed to provide faulty results, the Orsisi white paper listed below describes a paxos technique for using multiple oracle servers to agree on the results, and identify adversarial oracles in the group. 

https://github.com/orisi/wiki/wiki/Orisi-White-Paper
https://en.wikipedia.org/wiki/Oracle_machine