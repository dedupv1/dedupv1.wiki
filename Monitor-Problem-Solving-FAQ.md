# Monitor Usage FAQ #

The monitor system is besided the simply POSIX signal facility the way to communicate out-of-band with the dedupv1 daemon.
It is used for runtime configuration and tracing/debugging. Here I will focus on the second usage type. The monitors are especially important for
customer problem solving as the firmware version lacks any ability to debugging or custom log file settings.

The major tracing monitors are the following:

 * stats: The stats monitor is also used by normal users, e.g. to show the current throughput. We ensure that the data keeps nearly up-to-date even in crash situations (a stats monitor value can be outdated by at most a minute when the default configuration is used).
 * trace: The trace monitor shows tons of information usually not needed by normal users. We avoid the overhead of persistent the values, so all trace values may be lost when the system restarts or crashes. 
 * profile: The profile monitor contians timing information. Usually this is the wall clock time (in milliseconds) that a thread has been busy with a specific task since the start of the daemon. As with the trace monitor, this information is not persisted.
 * lock: Seldomly used nowaday (as dedupv1d is pretty good optimized for SMP systems) monitor that helps estimating if specific locks are contented. Usually for each major type of lock, the lock monitor gives the number of aquire operations where the lock has been acquired directly (free) or the number of aquire operations where a wait was necessary (busy).
 
## stats Monitor ##

The most importent values of the stats monitor are:
 
 * volumes/: Information about the throughput of current volumes
 * core/log/fill ratio: Fill ratio of the log. If the log gets too filled, the system might throttle down the request processing
 * core/chunk index/fill ratio: Fill ratio of the persistent chunk index
 * core/block index/fill ratio: Fill ratio of the persistent block index
 
## FAQ ##

### Low write throughput ###

_We observe a low write throughput. Where should be look at in the monitors?_

A first look would go to the stats monitor and **volumes/X/commands/average write throughput**. The value is given in bytes per second and is the average over the last 5 seconds. Here we can check if the reported throughput problem can also be seen from the dedupv1 side. Directy above is the value **volumes/X/commands/average response time**. The value is the average over the last 256 requests. A large average response time (anything above 250ms) is usually a good sign for problems. While dedupv1 was never optimized for low response time (throughput was favored), at some point all throughput problems that have their origin in dedupv1 manifest themselves with a high response time. If the response time is low, look at the trace monitor under **volumes/X/command/thread states**. If only a small number of threads is active and if the response ratio if low, the performance problem most likely lies at the inititor side. Is the initiator able to send more data faster? Usually the answer is no.

Another possible cause for a low write throughput is the bytecompare filter. Have a look at the volume monitor to see if it may be active for a given volume.

Back to the case there the response time is high? One reason is throttling: Is one of these components over limits? (stats monitor)

 * **core/log/fill ratio**
 * **core/chunk index/auxiliary index fill ratio**
 * **core/block index/auxiliary index fill ratio**
 
If these values are high (0.5 to 1.0), the system is likely to be throttled down (more or less). This can be checked with **core/log/throttle count**, **core/block index/throttle count**, **core/chunk index/throttle count** (all trace monitor). The profile monitor the following values give the wall clock thread time (in ms) that requests have been delayed due to throttling: **core/log/throttle time**, **core/chunk index/throttle time**, **core/block index/throttle time**.

If throttling is an issue, the question is why? dedupv1 (as other storage systems, too) has to do some background activities. Without any idle time, the system is no alternative to take time (or more important IOs) away from requests. In a first step, the bg activities (currently: importing block index, importing chunk index, gc) compete with requests normally: Via the thread schedular, lock contention, IO scheduling. If this is not enough to do the minimal set of background activities necessary, the system throttles the requests. It frees CPU time, IOPS of the bg activity in an aggressive way. If the chunk index and the block index throttle times, fill ratios are high, the reason lies in the respective component. A full log can have multiple reasons:

 * The log is not replayed fast enough. Three components make up most of the replay time
   * Chunk index replay: Importing chunk in the auxiliary index into the persistent index. 
   * Block index replay: Importing fully-committed block mappings in the auxliary index tinto the persistent index.
   * Garbage Collection
   
   The runtime ratio between these components differ a bit by traffic pattern. Here four profile monitor values are of interest:
  
   * **core/log/replay time**
   * **core/gc/log replay time**
   * **core/chunk index/replay time**
   * **core/block index/replay time**
   
 * The log entry creation rate is simply to high. At some point is will be "solved" by throttling.
