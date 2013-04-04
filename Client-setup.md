# Client Setup
## Ubuntu Server 10.10 and 10.04
* activate root user and log in as root
* adjust hostname in <code>/etc/hostname</code>, <code>/etc/hosts</code> and with command <code>hostname</code>
* set static ip
* ssh to labrador12 (192.168.12.1) and login as user system with password system. To add use ip,
<pre><code>sudo /system/bin/replace_host.sh [ip] [hostname] [description]</code></pre>
* set language:  
<pre><code>echo "LANG=\"en_US.utf8\"" >> /etc/environment && \
echo "LANG=\"en_US.utf8\"" > /etc/default/locale
</code></pre>
* create other users:  
<pre><code>useradd -m jenkins && \
usermod -aG admin jenkins && \
usermod -s /bin/bash jenkins && \
cp /etc/sudoers /etc/sudoers.bak && \
sed -e "s/admin ALL=(ALL) ALL$/admin ALL=(ALL) NOPASSWD: ALL/i" /etc/sudoers > /etc/sudoers.new && \
mv /etc/sudoers.new /etc/sudoers && \
chmod 440 /etc/sudoers && \
cd /home/jenkins && \
scp -r dedup-naked:/root/.ssh . && \
cp -r /root/.ssh /home/jenkins/ && \
chown -R jenkins:jenkins /home/jenkins/.ssh && \
cd ~
</code></pre>
* install packages:  
<pre><code>apt-get update && \
apt-get -y --force-yes install \
            python-dev screen open-iscsi open-iscsi-utils \
            ntp git htop vim sysstat smartmontools sysbench xfsprogs
</code></pre>
use package git-core instead of git on ubuntu 10.04
* provide ssh public key to all other machines in network
* add machine to known_hosts in all other machines in network
* install and configure distcc (only if physical machine):
<pre><code>apt-get update && \
apt-get -y --force-yes install distcc && \
scp -r dedup-naked:/etc/default/distcc /etc/default/distcc
</code></pre>
update <code>/etc/distcc/hosts</code> on all machines in network (including this one) with space seperated list of localhost and the hostnames of all foreign distcc machines
* install dedup-pr:
<pre><code>cp /etc/apt/sources.list /etc/apt/sources.list.bak && \
sh -c 'echo "deb http://192.168.12.76/repo ./" >> /etc/apt/sources.list' && \
apt-get update && \
apt-get -y --force-yes install dedup-tr
</code></pre>
* install and configure RPyC:
<pre><code>scp root@xenserver-fue:/root/libs/RPyC-3.1.0.tar.gz RPyC-3.1.0.tar.gz
tar xfvz RPyC-3.1.0.tar.gz && \
cd RPyC-3.1.0 && \
python setup.py install && \
cd .. && \
rm -rf RPyC-3.1.0/ && \
rm -f RPyC-3.1.0.tar.gz && \
cp /etc/rc.local /etc/rc.local.bak && \
sed -e "s/exit 0$/screen -dmS rpyc python \/usr\/local\/bin\/rpyc_classic.py\n\nexit 0/i" /etc/rc.local > /etc/rc.local.new && \
mv /etc/rc.local.new /etc/rc.local && \
chmod 755 /etc/rc.local && \
screen -dmS rpyc python /usr/local/bin/rpyc_classic.py
</code></pre>
* configure open-iscsi:
<pre><code>/etc/init.d/open-iscsi stop && \
cp /etc/iscsi/initiatorname.iscsi /etc/iscsi/initiatorname.iscsi.bak && \
echo "InitiatorName=iqn.2005-03.org.example:\`hostname\`:\`ifconfig eth0 | grep HWaddr | awk '{ print $NF}' | sed 's/://g'\`" > /etc/iscsi/initiatorname.iscsi && \
/etc/init.d/open-iscsi start
</code></pre>
create dir <code>mkdir -p /lib/init/rw/sendsigs.omit.d</code> on ubuntu 10.04 before run
* configure ntp client:
<pre><code>/etc/init.d/ntp stop && \
cp /etc/ntp.conf /etc/ntp.conf.bak && \
sed -e "s/server ntp.ubuntu.com/server 192.168.12.76 iburst\nserver 192.168.10.1\nserver pool.ntp.org\nserver 127.127.1.0\nfudge 127.127.1.0 stratum 10/i" /etc/ntp.conf > /etc/ntp.conf.new && \
mv /etc/ntp.conf.new /etc/ntp.conf && \
/etc/init.d/ntp start
</code></pre>
* configure git:
<pre><code>git config --global user.name "dedup" && \
git config --global user.email "dedup@example.org" && \
git config --global github.user "dedup" && \
git config --global github.token "1e0db6af7d7df8a317cdfb83a85bf1b4" && \
cp .gitconfig /home/jenkins/ && \
chown jenkins:jenkins /home/jenkins/.gitconfig
</code></pre>
* configure mount points:  
<pre><code>mkdir /mnt/dedup/ && \
chmod 775 /mnt/dedup/ && \
mkdir /mnt/testdata/ && \
chmod 775 /mnt/testdata/
</code></pre>
use partition /dev/xvdb1 on ubuntu 10.04
* add new client config file to dedup_systest/conf/client/


> This can now be automatically executed with install-client.py in the dedup-systest, last tests are done for release of the script...
