NTP-Server:  
    `192.168.12.76` (james)

To set up ntpd on client machine:  

1. Install ntpd  
    `apt-get install ntp`
2. Edit configuration (`/etc/ntp.conf`) replace server-list by  
    `# You do need to talk to an NTP server or two (or three).`  
    `server 192.168.12.76 iburst`  
    `server 192.168.10.1`  
    `server pool.ntp.org`  
    `server 127.127.1.0`  
    `fudge 127.127.1.0 stratum 10`  
3. Restart ntpd  
    `/etc/init.d/ntp restart`
4. Check if client sychronizes with server after a few seconds  
    `tail -f /var/log/syslog`



