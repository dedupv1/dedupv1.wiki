h2. Howto

The "howto" contains tips to run and administer the dedupv1d system that have not a place in the other documentation files.

h2. A utility reports "dedupv1d crashed". What to do?

This message is displayed when the dedupv1d has shutdown normally. That means that the dedupv1d lockfile, which prevents that two daemon instances run at the same time, exists, but the process id denoted in the lockfile doesn't exists. The daemon seems to be crashed.

You can remove the lockfile via <code>dedupv1_support remove-lock</code> and restart the daemon with <code>dedupv1_adm start</code>. The crash recovery mechanism of dedupv1 is responsible for restoring the data written before the crash. Depending on the amount of not processed log data the startup might take a long time.

h2. The system gone into a bad state during *internal testing*?

If this happens during *internal testing*, please report what happened by describing what has lead to the bad state and sending the log and configuration data collected via <code>dedupv1_report FILENAME</code>. If the state is really not coverable, you should reset the complete system via <code>dedupv1_support clean -f</code>

h2. How to get a core dump for dedupv1d

Make sure that the core limit at the start is set high enough (e.g. unlimited). You can use the command
ulimit -c unlimited. 
Also make sure that the core file is directed to a location where the daemon is allowed to write, e.g.
with 

    @echo "/var/crash/%e-%t-%p.core" > /proc/sys/kernel/core_pattern@

The core pattern can also be set in the /etc/sysctl.conf file with the line

    @kernel.core_pattern=/var/crash/%e-%t-%p.core@

Other useful sysctl options are
```text
    kernel.core_setuid_ok = 1
    kernel.core_uses_pid = 1
```
The first option specifies that programs started via a setuid program as sudo or dedupv1_starter also generate core dumps.
The second option specified that the pid of the program should be used as owner of the core dump file.

To avoid setting "ulimit -c unlimited" each time, it is useful to change the file /etc/security/limit.conf:
```text
    * soft core unlimited
    * hard core unlimited
    root soft core unlimited
    root hard core unlimited
```
Note that it is necessary to specify the root user explicitly as root is not a member of "*".

It may be necessary to include the call
```
   ulimit -c unlimited
```
to the /etc/profile file at the end. It seems that the limit.conf doesn't catch every time on every system. To be sure that ulimit is working, activate it for every shell.


h2. How to use an iSCSI device with open-iscsi
```text
     iscsiadm -m discovery -t sendtargets -p SERVER
     iscsiadm -m node -p SERVER -T TARGET -l
     iscsiadm -m node -p SERVER -T TARGET -u
```