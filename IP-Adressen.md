## Integration Ubuntu 

Um einen neuen Ubuntu-Rechner mit der IP 192.168.12.XXX ins Netz aufzunehmen muss zunächst die '/etc/network/interfaces` wie folgt angepasst werden:

```
# This file describes the network interfaces available on your system
# and how to activate them. For more information, see interfaces(5).

# The loopback network interface
auto lo
iface lo inet loopback

# The primary network interface
auto eth0
iface eth0 inet static
    address 192.168.12.XXX
    netmask 255.255.255.0
    network 192.168.12.0
    broadcast 192.168.12.255
    gateway 192.168.12.1
```

Weiterhin ist die '/etc/resolv.conf mit folgendem Inhalt zu ersetzen:

```
nameserver 192.168.12.1
domain lab
search lab
```

Dann muss noch in die Datei '/etc/hostname` der Name des Rechners eingetragen werden. Dieser muss zusätzlich noch für die aktuelle Konfiguration gesetzt werden:

```sh
hostname HOSTNAME
```

Danach das NEtzwerk neu starten:

```sh
/etc/init.d/networking restart
```
