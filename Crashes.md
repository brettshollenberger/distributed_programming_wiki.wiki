# Crashes

When a process ceases executing steps at some time `t`, it is said to have crashed. 

System can respond to crashes in a number of ways, such as [[crash-stop | Crash-Stop]], [[crash-recovery | Crash-Recovery]], and [[crash-silent | Crash-Silent]].

It's useful to consider the number `f` of processes that must fail in order for the algorithm to cease functioning correctly. At `f-1`, the algorithm does not fail; it fails at `f`. 

The ratio of `f` to `N` (the number of processes in the system) describes the system's [[resilience | Resilience]].