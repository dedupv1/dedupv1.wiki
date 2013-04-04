* List all physical drives connected to controller 0:  
    `megacli64 -pdlist -a0`
* List all logical drives configured at controller 0:  
    `megacli64 -ldinfo -lall -a0`
* Clear Configuration at controller 0:
    `megacli64 -cfgclr -a0`
* Clear logical drive 0 at controller 0:
    `megacli64 -cfglddel -l0 -a0`
* Give Information about drive in Slot 0, enclosure 245 at controller 0:
    `megacli64 -pdinfo -physdrv [245:0] -a0`
* Make the drive in Slot 0, enclosure 245 at controller 0 unconfigured good:
    `megacli64 -pdmakegood -physdrv [245:0] -a0`
* Create a JBOD at controller 0 from drive (Enclosure 245, Slot 0) at controller 0:  
    `megacli64 -cfgldadd -r0[245:0] -a0`
* Create a RAID6 at controller 0 from drives (Enclosure 245, Slots 0-2) at controller 0:  
    `megacli64 -cfgldadd -r6[245:0,245:1,245:2] -a0`
* Add a global hot spare to controller 0 from drive (Enclosure 245, Slot 6):  
    `megacli64 -pdhsp -set -physdrv[245:6] -a0`
* Add a hot spare dedicated to array 0 and 1 at controller 0 from drive (Enclosure 245, Slot 6):  
    `megacli64 -pdhsp -set -dedicated -array0,1 -physdrv[245:6] -a0`
* Remove drive (Enclosure 245, Slot 6) as a hot spare from controller 0:  
    `megacli64 -pdhsp -rmv -physdrv[245:6] -a0`

* Create a partition with fdisk on (virtual) drive (/dev/sdz):  
    `fdisk -c -u -H 224 -S 56 /dev/sdz (o, n, p, 1, ENTER, ENTER, w)`
* Create a gpt partition table with parted on (virtual) drive (/dev/sdz):  
    `parted -a optimal /dev/sdz mklabel gpt`
* Create a partition with parted on (virtual) drive (/dev/sdz):  
    `parted -a optimal /dev/sdz mkpart primary 1 100%`

* Create an ext3 filesystem on partition (/dev/sdb1):  
    `mkfs.ext3 -b 2048 /dev/sdz1`  
    `mkfs.ext3 /dev/sdz1`

* Mount an ext3 filesystem on partition (/dev/sdb1):  
    `mount -o noatime /dev/sdz1 /mnt/ssd1`