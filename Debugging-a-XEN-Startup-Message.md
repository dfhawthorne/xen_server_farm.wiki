# Overview

I am trying to use Xen 4.4 to boot directly off the kernel images stored on the ISO image. My config file (`/OVS/seed_pool/gold_ol8_1/hvm5.cfg`) is:
```
name="gold_ol8_1"
type="pv"
memory=8400
maxmem=8400
on_poweroff="destroy"
on_reboot="destroy"
kernel="/OVS/iso_pool/mounted/OL8.1/isolinux/vmlinuz"
ramdisk="/OVS/iso_pool/mounted/OL8.1/isolinux/initrd.img"
cmdline="inst.stage2=hd:LABEL=OL-8-1-0-BaseOS-x86_64 quiet"
firmware="pvgrub64"
bootloader="pygrub"
vif = ['mac=00:16:3E:00:00:15,bridge=xenbr0']
disk = ['/OVS/seed_pool/gold_ol8_1/root.dsk,raw,xvda,rw',
       '/OVS/iso_pool/V984216-01.iso,raw,xvdc,ro,cdrom']
device_model_version="qemu-xen"
bios="ovmf"
vnc        = 1
vnclisten  = "0.0.0.0"
vncdisplay = 28
```
# Error Message

When I run the following command:
```bash
xl create /OVS/seed_pool/gold_ol8_1/hvm5.cfg
```
I get the following messages:
```	
libxl: error: libxl_bootloader.c:628:bootloader_finished: bootloader failed - consult logfile /var/log/xen/bootloader.1.log
libxl: error: libxl_exec.c:118:libxl_report_child_exitstatus: bootloader [-1] exited with error status 1
libxl: error: libxl_create.c:1027:domcreate_rebuild_done: cannot (re-)build domain: -3
```
I need to find the reason for the message of why it cannot build the domain. The log file shows:
```
Traceback (most recent call last):
File "/usr/lib64/xen/bin/pygrub", line 931, in
raise RuntimeError, "Unable to find partition containing kernel"
RuntimeError: Unable to find partition containing kernel
```
# XEN Version

I used the following command to get the version of installed XEN:
```bash
yum list xen
```
The result is:
```
Installed Packages
xen.x86_64     4.4.4-222.el6     @anaconda-OracleVMServer-201811181839.x86_64/3.4.6
```
This means I should examine the code from stable release 4.4 at [https://github.com/xen-project/xen/tree/stable-4.4](https://github.com/xen-project/xen/tree/stable-4.4). It would appear that 4.4.4 is an Oracle extension to the stable release. I can expect some minor differences in the code.
# Reviewing Source Code

Since GITHUB does not really have good text search tools, I decided to clone the repository as follows (using the advice from [Git Clone Branch – How to clone a specific branch](https://www.freecodecamp.org/news/git-clone-branch-how-to-clone-a-specific-branch/)):
```bash
git clone --branch stable-4.4 git@github.com:xen-project/xen.git
```
A snippet of code from [pygrub](https://github.com/xen-project/xen/blob/stable-4.4/tools/pygrub/src/pygrub) from the above trace-back shows:
```python
# Did looping through partitions find us a kernel?
if fs is None:
    raise RuntimeError, "Unable to find partition containing kernel"
 
bootcfg["kernel"] = copy_from_image(fs, chosencfg["kernel"], "kernel",
                                    output_directory, not_really)
 
if chosencfg["ramdisk"]:
    try:
        bootcfg["ramdisk"] = copy_from_image(fs, chosencfg["ramdisk"],
                                             "ramdisk", output_directory,
                                             not_really)
    except:
        if not not_really:
            os.unlink(bootcfg["kernel"])
        raise
else:
    initrd = None
```
Why is the variable, `fs`, null?:

Prior to the above snippet is the following (from [pygrub](https://github.com/xen-project/xen/blob/stable-4.4/tools/pygrub/src/pygrub)):
```python
# get list of offsets into file which start partitions
if part_offs is None:
    part_offs = get_partition_offsets(file)
 
for offset in part_offs:
    try:
        fs = fsimage.open(file, offset, bootfsoptions)
 
        chosencfg = sniff_solaris(fs, incfg)
 
        if not chosencfg["kernel"]:
            chosencfg = sniff_netware(fs, incfg)
 
        if not chosencfg["kernel"]:
            chosencfg = run_grub(file, entry, fs, incfg["args"])
 
        # Break as soon as we've found the kernel so that we continue
        # to use this fsimage object
        if chosencfg["kernel"]:
            break
        fs = None
 
    except:
        # IOErrors raised by fsimage.open
        # RuntimeErrors raised by run_grub if no menu.lst present
        if debug:
            traceback.print_exc()
        fs = None
        continue
 
if list_entries:
    sys.exit(0)
```
The variable, `fs`, is set to `None` at two (2) lines above. Since there is no other traceback, then the first line is the most likely place that `fs` is set to `None`. Since I am not using Solaris nor Netware, I can assume that the problem arises in `run_grub`.
```python	
def run_grub(file, entry, fs, cfg_args):
    global g
    global sel
 
    def run_main(scr, *args):
        global sel
        global g
        sel = g.run()
 
    g = Grub(file, fs)
 
    if list_entries:
        for i in range(len(g.cf.images)):
            img = g.cf.images[i]
            print "title: %s" % img.title
            print "  root: %s" % img.root
            print "  kernel: %s" % img.kernel[1]
            print "  args: %s" % img.args
            print "  initrd: %s" % img.initrd[1]
 
    if interactive and not list_entries:
        curses.wrapper(run_main)
    else:
        sel = g.image_index()
 
    # set the entry to boot as requested
    if entry is not None:
        idx = get_entry_idx(g.cf, entry)
        if idx is not None and idx >= 0 and idx < len(g.cf.images):
           sel = idx
 
    if sel == -1:
        print "No kernel image selected!"
        sys.exit(1)
 
    try:
        img = g.cf.images[sel]
    except IndexError:
        img = g.cf.images[0]
 
    grubcfg = { "kernel": None, "ramdisk": None, "args": "" }
 
    grubcfg["kernel"] = img.kernel[1]
    if img.initrd:
        grubcfg["ramdisk"] = img.initrd[1]
    if img.args:
        grubcfg["args"] += img.args
    if cfg_args:
        grubcfg["args"] += " " + cfg_args
 
    return grubcfg
```
The Grub class `initialisator` is:
```python	
class Grub:
    ENTRY_WIN_LINES = 8
    def __init__(self, file, fs = None):
        self.screen = None
        self.entry_win = None
        self.text_win = None
        if file:
            self.read_config(file, fs)
```
read_config