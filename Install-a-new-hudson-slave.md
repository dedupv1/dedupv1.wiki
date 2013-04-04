At the moment we are using Hudson slaves for local tests only. The automated remote testing is under development.

# General Requirements

At the moment all testing machines are based on a Ubuntu 10.10 Server installation with a running sshd. You need to setup a user jenkins, copy the .ssh directory of an other slave and to create a directory workspace in the home of the user jenkins:

    useradd -m jenkins
    cd ~/jenkins
    scp -r dedup-xxs1:/home/jenkins/.ssh .
    mkdir workspace
    chown -R jenkins:jenkins *

All our testscripts do only speak english (and have problems when using none-ascii charakters). So please set `LANG` as followed in `/etc/environment` and `/etc/default/locale`:

    LANG="en_US.utf8"

Next you need to add the node to james. First go to [[http://james:8080/computer]] to get an overview over all slaves. It is a good idea to open the configuration of one of the other slaves in a second tab to see how they are configured. To add a new slave you need to click _New Node_. Then set the name of the node and choose _Dumb Slave_ as template. Next click _OK_. In the next mask you can add a description. As _# of executors_ you have to set _1_. _Remote FS root_ is _/home/jenkins_. At the moment we have not installed anything on the client, so the only label is the name of the host. The Host shall be used as much as possible and the slave agents are launched using ssh. Do not forget the hostname, this should be identical to the name of the node.

At the moment we now the following labes:

* **NODENAME**: Each Node has a label with its name. This way it is possible to place a test on that node and none other
* **linux**: The machine is linux based. This can be added for each node which is installed as described above.
* **dedup**: The machine has a dedup installation (with users, groups and rights)
* **compile**: The host can compile a dedup
* **unittest**: The host can run unittests
* **systemtest**: The host can run systemtest

Next I will explain what is necessary to to give a host the abilities for the different labels.

# compile

The machine needs to be able to download and compile the dedup. Therefore you have to install the packages described in [[Installation]]. You also have to install the thirdparty libs. Later compile runs will only start scons.

# dedup

**This description is not tested!**

**Requires**: linux, a build in SSD (or RAM Disk of at least 2 GB) mounted at /dev/ssd1.

This means the dedup is installed completly and can be run by jenkins. At first you to create the group dedupv1 and the users dedupv1d and dedupv1admin. Both created users and the user jenkins have to belong to dedupv1:

    useradd -m dedupv1d
    useradd -m dedupv1admin
    groupadd dedupv1
    adduser jenkins dedupv1
    adduser dedupv1d dedupv1
    adduser dedupv1admin dedupv1

Next you have to prepare anything to compile a dedup as explained in [[Installation]]. You have to be able to install and access the system as user jenkins. Therefore you have to create the directory /opt/dedupv1 with the needed rights:

    mkdir /opt/dedupv1
    chown dedupv1d:dedupv1 /opt/dedupv1
    chmod 775 /opt/dedupv1

Now follow the steps descriped in [[Installation]] to install the dedup. You have to run install_libs.py as root. Please use `--module=test` as param. `scons` and `scons install` should be run as user jenkins. After installation call `sudo scripts/fix_dedupv1_perm.sh` from the root directory of the checked out copy.

Next we need to ensure, that the system can be administrated by user of the group dedupv1. Therfore you need to create a configuration `/odt/dedupv1/etc/dedupv1/dedupv1.conf` which can be used to bootstrap the system for the right user. The easiest way is copy from a machine which is similar to the nes installed machine and to change it then. As an example you can have a look at the following:

    block-size=256K
    block-index.persistent=sqlite-disk-btree
    block-index.persistent.filename=/mnt/ssd1/block-index/block-index1
    block-index.persistent.filename=/mnt/ssd1/block-index/block-index2
    block-index.persistent.filename=/mnt/ssd1/block-index/block-index3
    block-index.persistent.filename=/mnt/ssd1/block-index/block-index4
    block-index.persistent.filename=/mnt/ssd1/block-index/block-index5
    block-index.persistent.filename=/mnt/ssd1/block-index/block-index6
    block-index.persistent.filename=/mnt/ssd1/block-index/block-index7
    block-index.persistent.filename=/mnt/ssd1/block-index/block-index8
    block-index.persistent.max-item-count=128M
    block-index.persistent.cache-size=1M
    block-index.auxiliary=tc-mem-hash
    block-index.auxiliary.bucket-count=10M
    block-index.max-auxiliary-size=20M
    block-index.default-import-delay=0
    block-index.log-replay-import-delay=0
    block-index.import-thread-count=4
    chunk-index.persistent=static-disk-hash
    chunk-index.persistent.filename=/mnt/ssd1/chunk-index/chunk-index1
    chunk-index.persistent.filename=/mnt/ssd1/chunk-index/chunk-index2
    chunk-index.persistent.filename=/mnt/ssd1/chunk-index/chunk-index3
    chunk-index.persistent.filename=/mnt/ssd1/chunk-index/chunk-index4
    chunk-index.persistent.filename=/mnt/ssd1/chunk-index/chunk-index5
    chunk-index.persistent.filename=/mnt/ssd1/chunk-index/chunk-index6
    chunk-index.persistent.filename=/mnt/ssd1/chunk-index/chunk-index7
    chunk-index.persistent.filename=/mnt/ssd1/chunk-index/chunk-index8
    chunk-index.persistent.page-lock-count=64K
    chunk-index.persistent.sync=true
    chunk-index.persistent.size=4G
    chunk-index.persistent.transactions.area-size=1K
    chunk-index.persistent.transactions.filename=/mnt/ssd1/chunk-index/chunk-index-trans-1
    chunk-index.persistent.transactions.filename=/mnt/ssd1/chunk-index/chunk-index-trans-2
    chunk-index.persistent.transactions.filename=/mnt/ssd1/chunk-index/chunk-index-trans-3
    chunk-index.persistent.transactions.filename=/mnt/ssd1/chunk-index/chunk-index-trans-4
    chunk-index.persistent.transactions.filename=/mnt/ssd1/chunk-index/chunk-index-trans-5
    chunk-index.persistent.transactions.filename=/mnt/ssd1/chunk-index/chunk-index-trans-6
    chunk-index.persistent.transactions.filename=/mnt/ssd1/chunk-index/chunk-index-trans-7
    chunk-index.persistent.transactions.filename=/mnt/ssd1/chunk-index/chunk-index-trans-8
    chunk-index.auxiliary=tc-mem-hash
    chunk-index.auxiliary.bucket-count=2M
    chunk-index.max-auxiliary-size=2M
    chunk-index.import-delay=0
    chunk-index.bg-thread-count=4
    storage=container-storage
    storage.filename=/mnt/storage1/container/container-01
    storage.filename=/mnt/storage1/container/container-02
    storage.filename=/mnt/storage1/container/container-03
    storage.filename=/mnt/storage1/container/container-04
    storage.filename=/mnt/storage1/container/container-05
    storage.filename=/mnt/storage1/container/container-06
    storage.filename=/mnt/storage1/container/container-07
    storage.filename=/mnt/storage1/container/container-08
    storage.size=8T
    storage.background-commit.thread-count=16
    storage.meta-data=sqlite-disk-btree
    storage.meta-data.filename=/mnt/ssd1/container-metadata-1
    storage.meta-data.filename=/mnt/ssd1/container-metadata-2
    storage.meta-data.filename=/mnt/ssd1/container-metadata-3
    storage.meta-data.filename=/mnt/ssd1/container-metadata-4
    storage.meta-data.filename=/mnt/ssd1/container-metadata-5
    storage.meta-data.filename=/mnt/ssd1/container-metadata-6
    storage.meta-data.filename=/mnt/ssd1/container-metadata-7
    storage.meta-data.filename=/mnt/ssd1/container-metadata-8
    storage.meta-data.max-item-count=128M
    storage.write-container-count=16
    storage.write-cache.strategy=earliest-free
    storage.read-cache-size=32
    storage.gc=greedy
    storage.gc.type=sqlite-disk-btree
    storage.gc.filename=/mnt/storage1/container/container-gc-01
    storage.gc.filename=/mnt/storage1/container/container-gc-02
    storage.gc.filename=/mnt/storage1/container/container-gc-03
    storage.gc.filename=/mnt/storage1/container/container-gc-04
    storage.gc.max-item-count=128M
    storage.alloc=memory-bitmap
    storage.alloc.type=sqlite-disk-btree
    storage.alloc.filename=/mnt/ssd1/container/container-bitmap-1
    storage.alloc.filename=/mnt/ssd1/container/container-bitmap-2
    storage.alloc.filename=/mnt/ssd1/container/container-bitmap-3
    storage.alloc.filename=/mnt/ssd1/container/container-bitmap-4
    storage.alloc.filename=/mnt/ssd1/container/container-bitmap-5
    storage.alloc.filename=/mnt/ssd1/container/container-bitmap-6
    storage.alloc.filename=/mnt/ssd1/container/container-bitmap-7
    storage.alloc.filename=/mnt/ssd1/container/container-bitmap-8
    storage.alloc.max-item-count=128M
    fingerprinting=sha1
    volume-info.type=sqlite-disk-btree
    volume-info.filename=/mnt/storage1/volume-info
    volume-info.max-item-count=128M
    target-info.type=sqlite-disk-btree
    target-info.filename=/mnt/storage1/target-info
    target-info.max-item-count=128M
    group-info.type=sqlite-disk-btree
    group-info.filename=/mnt/storage1/group-info
    group-info.max-item-count=128M
    user-info.type=sqlite-disk-btree
    user-info.filename=/mnt/storage1/user-info
    user-info.max-item-count=128M
    stats.type=sqlite-disk-btree
    stats.filename=/mnt/storage1/stats.log
    stats.max-item-count=128M
    info.type=sqlite-disk-btree
    info.filename=/mnt/storage1/info.log
    info.max-item-count=128M
    log.type=disk-fixed
    log.filename=/mnt/ssd1/operations/operations-log-1
    log.filename=/mnt/ssd1/operations/operations-log-2
    log.filename=/mnt/ssd1/operations/operations-log-3
    log.filename=/mnt/ssd1/operations/operations-log-4
    log.filename=/mnt/ssd1/operations/operations-log-5
    log.filename=/mnt/ssd1/operations/operations-log-6
    log.filename=/mnt/ssd1/operations/operations-log-7
    log.filename=/mnt/ssd1/operations/operations-log-8
    log.max-log-size=2G
    log-replay.throttle.default=false
    threadpool.size=96
    gc.type=sqlite-disk-btree
    gc.filename=/mnt/storage1/gc-candidates1
    gc.filename=/mnt/storage1/gc-candidates2
    gc.filename=/mnt/storage1/gc-candidates3
    gc.filename=/mnt/storage1/gc-candidates4
    gc.max-item-count=128M
    daemon.core-dump=true
    filter=block-index-filter
    filter=chunk-index-filter
    filter=bytecompare-filter
    filter.enabled=false
    chunking=rabin
    chunking.min-chunk-size=2048
    chunking.avg-chunk-size=8192
    chunking.max-chunk-size=32768
    daemon.dirtyfile=/mnt/storage1/dirty-state.journal
    daemon.lockfile=/var/run/dedupv1d.pid
    daemon.user=dedupv1d
    daemon.group=dedupv1

Very important are the last four lines. Here is described as which user and group the deamon shall be started. Users of the given group can administrate the dedupv1. The lockfile and dirtyfile should not exist. with this configuration bootstrap will make SCST administrateable by user. So start it:

    sudo /opt/dev1/bin/dedupv1_adm bootstrap

To do this after every boot please open `/etc/rc.local` and add the following line (before exit!):

    /opt/dedupv1/bin/dedupv1_adm bootstrap

To make everything runable you need to make the SSD- and HDD-Storage usable by group dedupv1:

    sudo chown dedupv1d:dedupv1 /mnt/ssd1
    sudo chown dedupv1d:dedupv1 /mnt/storage1
    sudo chmod 775 /mnt/ssd1
    sudo chmod 775 /mnt/storage1
    mkdir /mnt/ssd1/work # should not be needed any more, as it is created by unit-tests

For the coverage-test you have to install lcov:

    apt-get install lcov

Now the host can get the label **unittest** on james.

# systemtest

**This description is not tested!**

**Requires**: unittest, and /mnt/storage1 (can be a SSD)

If a machine is set up for unittests it needs a useable storage of at least one hundred GB. Further at /mnt/san the data and kernel-images are needed as test data. You should copy it from an other host. In the git repository you can add a configuration for the host in system_test/conf/.

The system tests need root rights. So you need to add the following lines in `/etc/sudoers`:

    jenkins ALL= NOPASSWD: /home/jenkins/workspace/dedupv1-test-system/system_test/systemtest.py
    jenkins ALL= NOPASSWD: /home/jenkins/workspace/dedupv1-test-system-branch/system_test/systemtest.py
    jenkins ALL= NOPASSWD: /home/jenkins/dedupv1/system_test/systemtest.py
    jenkins ALL= NOPASSWD: /opt/dedupv1/bin/dedupv1_support

After you did this you can add the label **systemtest** on james.

# codedoc

**Requires**: General Requirements

The machine to run the code documentation and coverage tests needs the following:

* doxygen
* latex
* sloccount
* pylint
* cppcheck

You can install it by:

    sudo apt-get install doxygen sloccount pylint cppcheck texlive graphviz

pylint has the problem, that it does not exit with return code 0. This is also described in [on stackoverflow](http://stackoverflow.com/questions/7347233/jenkins-with-pylint-gives-build-failure). So you have to edit `/usr/lib/pymodules/python2.6/pylint/lint.py` and to change the following line:

    sys.exit(self.linter.msg_status)

to

    sys.exit(0)

After you did this you can add the label **codedoc** on james.
