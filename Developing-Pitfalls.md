# Developing Pitfalls

 * Don't use the system time: The system time can change and lead to incorrect results and problems. When the system time is used for calculate timeouts of locks and other synchronization primitives, a change in the clock might lead to deadlock-like situations. We had it in production. The only snychronization primitive that can be used with timeouts is the Condition because there we can set a different clock implementation. Use another clock implementation as CLOCK_MONOTONIC or tbb::tickcount to measure time.

 * Do not copy tbb container objects. 