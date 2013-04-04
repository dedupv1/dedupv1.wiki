# Dedupe Setup
* activate root user and log in as root
* adjust hostname in <code>/etc/hostname</code>, <code>/etc/hosts</code> and with command <code>hostname</code>
* set static ip
* as root: add entry in labrador12:/etc/hosts_dns and execute <code>/etc/init.d/dnsmasq restart</code>
* set language:  
<pre><code>echo "LANG=\"en_US.utf8\"" >> /etc/environment && \
echo "LANG=\"en_US.utf8\"" > /etc/default/locale
</code></pre>
* create other users:  
<pre><code>groupadd dedupv1 && \
useradd -m jenkins && \
usermod -aG admin jenkins && \
usermod -aG dedupv1 jenkins && \
usermod -s /bin/bash jenkins && \
cp /etc/sudoers /etc/sudoers.bak && \
sed -e "s/admin ALL=(ALL) ALL$/admin ALL=(ALL) NOPASSWD: ALL/i" /etc/sudoers > /etc/sudoers.new && \
mv /etc/sudoers.new /etc/sudoers && \
chmod 440 /etc/sudoers && \
cd /home/jenkins && \
scp -r dedup-naked:/root/.ssh . && \
cp -r /root/.ssh /home/jenkins/ && \
chown -R jenkins:jenkins /home/jenkins/.ssh && \
cd ~ && \
useradd -m dedupv1d && \
usermod -aG dedupv1 dedupv1d && \
usermod -s /bin/bash dedupv1d && \
useradd -m dedupv1admin && \
usermod -aG dedupv1 dedupv1admin && \
usermod -s /bin/bash dedupv1admin
</code></pre>
* install packages:  
<pre><code>apt-get update && \
apt-get -y --force-yes install \
            scons gcc g++ zlib1g zlib1g-dev libbz2-1.0 libbz2-dev libcurl3 libcurl3-openssl-dev \
            valgrind python-setuptools python-dev libesmtp5 libesmtp-dev unzip tcl patch git \
            lcov open-iscsi open-iscsi-utils ntp htop vim sysstat smartmontools sysbench screen
</code></pre>
* provide ssh public key to all other machines in network
* add machine to known_hosts in all other machines in network
* install and configure distcc (only if physical machine):
<pre><code>apt-get update && \
apt-get -y --force-yes install distcc && \
scp -r dedup-naked:/etc/default/distcc /etc/default/distcc
</code></pre>
update <code>/etc/distcc/hosts</code> on all machines in network (including this one) with space seperated list of localhost and the hostnames of all foreign distcc machines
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
* get dedupv1:  
<pre><code>cd /home/jenkins/ && \
su jenkins -c "git clone git@github.com:dedupv1/dedupv1.git" && \
su jenkins -c "git checkout next" && \
cd ~
</code></pre>
* create dedup folder:  
<pre><code>mkdir /opt/dedupv1 && \
chown dedupv1d:dedupv1 /opt/dedupv1 && \
chmod 775 /opt/dedupv1
</code></pre>
* install libaries:  
<pre><code>cd /home/jenkins/dedupv1/thirdparty && \
python ./install-libs.py --module=test && \
/home/jenkins/dedupv1/scripts/fix_dedupv1_perm.sh && \
cd ~
</code></pre>
* install dedup:  
<pre><code>cd /home/jenkins/dedupv1 && \
su jenkins -c "scons --release all" && \
su jenkins -c "scons --release install" && \
/home/jenkins/dedupv1/scripts/fix_dedupv1_perm.sh && \
cd ~
</code></pre>
* bootstrap dedup:  
<pre><code>scp -r dedup-naked:/opt/dedupv1/etc/dedupv1/dedupv1.conf /opt/dedupv1/etc/dedupv1/dedupv1.conf && \
cp /etc/rc.local /etc/rc.local.bak && \
sed -e "s/exit 0$/\/opt\/dedupv1\/bin\/dedupv1_adm bootstrap --config=\"\/opt\/dedupv1\/etc\/dedupv1\/dedupv1.conf\"\n\nexit 0/i" /etc/rc.local > /etc/rc.local.new && \
mv /etc/rc.local.new /etc/rc.local && \
chmod 755 /etc/rc.local && \
/opt/dedupv1/bin/dedupv1_adm bootstrap --config="/opt/dedupv1/etc/dedupv1/dedupv1.conf"
</code></pre>
* configure mount points:  
<pre><code>mkdir /mnt/ssd1 && \
chown dedupv1d:dedupv1 /mnt/ssd1 && \
chmod 775 /mnt/ssd1 && \
mkdir /mnt/storage1 && \
chown dedupv1d:dedupv1 /mnt/storage1 && \
chmod 775 /mnt/storage1 && \
mkdir /mnt/dedup && \
chown dedupv1d:dedupv1 /mnt/dedup && \
chmod 775 /mnt/dedup && \
mkdir /mnt/dedup2 && \
chown dedupv1d:dedupv1 /mnt/dedup2 && \
chmod 775 /mnt/dedup2 && \
mkdir /mnt/testdata && \
chown dedupv1d:dedupv1 /mnt/testdata && \
chmod 775 /mnt/testdata
</code></pre>
* provide test data (for systest label only):  
<pre><code>mkdir /home/dedupv1d/san/ && \
chown dedupv1d:dedupv1 /home/dedupv1d/san/ && \
chmod 775 /home/dedupv1d/san/ && \
cd /mnt && \
ln -s /home/dedupv1d/san/ san && \
cd /mnt/san && \
scp -r dedup-naked:/mnt/san/data .
</code></pre>
