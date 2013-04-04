# How to get S.M.A.R.T. values from disks behind a RAID controller

## Updating smartmontools

1. Get latest smartmontools (5.43 or later) from [Sourceforge](http://sourceforge.net/projects/smartmontools/files/smartmontools/)
1. Unpack: `tar zxvf smartmontools-5.VERSION.tar.gz`
1. Configure an install: `./configure && make && make install`

## Using smartctl:
### Areca RAID controller:
* `smartctl -a -d areca,N/E /dev/sgX`
  * Where N is the slotnumber in enclosure number E.
  * Be sure to get the generic device name of the RAID controller by e.g. `lsscsi -g | grep -i 'process.*areca'`.

### LSI MegaRAID controller:
* `smartctl -a -d sat+megaraid,N /dev/sdX`
  * Where N is the "Device Id" of the disk `megacli64 -pdlist -aall`.
    * Be sure to get the device name of the RAID volume, where the disk resides in.
      * Get the "Target Id" of the RAID volume `megacli64 -ldinfo -lall -aall`
      * Get the device name of the RAID volume `lsscsi ::T: | grep -i 'disk.*lsi'`
          * Where T is the "Target Id" of the RAID volume
          * (It filters lsscsi by the target id and greps the LSI disk.)
    * (SSD-)RAID identification:
      * Labeling it: `megacli64 -ldsetprop -name "SSD-RAID" -l0 -a0`
      * Getting logical an physical drive infos `megacli64 -ldpdinfo -a0`
          * The physical drives of each logical one have a "Media Type": either "Hard Disk Device" or "Solid State Device"