# Dedupe Base-Kernel Replacement Install

The dedup shipped kernel is a vanilla 2.6.35 with scst patches provided in the dedupv1 git tree.
All steps are automated via shmerge and can of course be done manually without creating an image.

If you have a ready-compiled image, all the work is still at the directory /shmerge/work. That's the same with the kernel directory which should be found at /shmerge/work/dedup-kernel/linux-2.6.35

You can do the debian package stuff manually installing with fakeroot or just use the command

    export UPDATE_BASE_KERNEL=1 
    shmerge dedup-kernel -install

The variable UPDATE_BASE_KERNEL tells the shbuild to create a dpkg and install it on the current compiling machine as default kernel.
If it is not working, check /shmerge/conf/make.conf if the variable is set there to 0 (comment it or set it to 1 there).

If you have done the -install call, you should find a kernel dpkg at /shmerge/work/dedup-kernel/*.dpkg
Take that packages and you can install on another machine.
One important note. Due to unknown reasons, the kernel looks for it's modules at /lib/modules/2.6.35+ but installs them into /lib/modules/2.6.35.
That means you have to install the kernel

    sudo dpkg -i --force-all linux-image-2.6.35_2.6.35-10.00.Custom_amd64.deb
    sudo dpkg -i --force-all linux-headers-2.6.35_2.6.35-10.00.Custom_amd64.deb

 and create a symlink:

    cd /lib/modules
    ln -s 2.6.35 2.6.35+

That's it. You can reboot now.

