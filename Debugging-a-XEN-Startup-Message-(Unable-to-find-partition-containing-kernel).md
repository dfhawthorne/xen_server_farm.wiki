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
cd ~/Documents/Miscellaneous
git clone --branch stable-4.4 git@github.com:xen-project/xen.git
```
## Differences in pygrub
I compared the installed version of `pygrub` on `victoria` with the GIT version as follows:
```bash
scp victoria_root:/usr/lib64/xen/bin/pygrub /tmp
diff /tmp/pygrub $(find ~/Documents/Miscellaneous/xen -name pygrub -type f -executable)
```
The differences are:
```
1c1
< #! /usr/bin/env python
---
> #!/usr/bin/python
16a17
> import subprocess
798a800,807
> 
>     ceph_disk_path = None
>     if file.startswith('rbd:'):
>         ceph_disk_path = file.split(':')[1]
>         pool, disk = ceph_disk_path.split('/')
>         subprocess.call(["rbd", "map", ceph_disk_path])
>         file = '/dev/rbd/%s/%s' % (pool, disk)
> 
958a968,969
>     if ceph_disk_path:
>         subprocess.call(["rbd", "unmap", ceph_disk_path])
```
The installed version adds support for [rbd filesystems](https://docs.ceph.com/en/octopus/start/quick-rbd/). This would not be relevant to my analysis of the error text. I will continue to use the GIT version for my analysis so that others may follow along.
## pygrub
A snippet of code from the GIT version of [`pygrub`](https://github.com/xen-project/xen/blob/stable-4.4/tools/pygrub/src/pygrub) from the above trace-back shows:
```python
   920      # Did looping through partitions find us a kernel?
   921      if fs is None:
   922          raise RuntimeError, "Unable to find partition containing kernel"
   923  
   924      bootcfg["kernel"] = copy_from_image(fs, chosencfg["kernel"], "kernel",
   925                                          output_directory, not_really)
   926  
   927      if chosencfg["ramdisk"]:
   928          try:
   929              bootcfg["ramdisk"] = copy_from_image(fs, chosencfg["ramdisk"],
   930                                                   "ramdisk", output_directory,
   931                                                   not_really)
   932          except:
   933              if not not_really:
   934                  os.unlink(bootcfg["kernel"])
   935              raise
   936      else:
   937          initrd = None
```
The trace-back refers to line #931, but the source code shows that the exception is raised at line #922. Why is the variable, `fs`, null?:

Prior to the above snippet is the following (from [`pygrub`](https://github.com/xen-project/xen/blob/stable-4.4/tools/pygrub/src/pygrub)):
```python
   887      # get list of offsets into file which start partitions
   888      if part_offs is None:
   889          part_offs = get_partition_offsets(file)
   890  
   891      for offset in part_offs:
   892          try:
   893              fs = fsimage.open(file, offset, bootfsoptions)
   894  
   895              chosencfg = sniff_solaris(fs, incfg)
   896  
   897              if not chosencfg["kernel"]:
   898                  chosencfg = sniff_netware(fs, incfg)
   899  
   900              if not chosencfg["kernel"]:
   901                  chosencfg = run_grub(file, entry, fs, incfg["args"])
   902  
   903              # Break as soon as we've found the kernel so that we continue
   904              # to use this fsimage object
   905              if chosencfg["kernel"]:
   906                  break
   907              fs = None
   908  
   909          except:
   910              # IOErrors raised by fsimage.open
   911              # RuntimeErrors raised by run_grub if no menu.lst present
   912              if debug:
   913                  traceback.print_exc()
   914              fs = None
   915              continue
   916  
   917      if list_entries:
   918          sys.exit(0)
```
The variable, `fs`, is set to `None` at lines #907 and #914. Since there is no other traceback, then line #907 is the most likely place that `fs` is set to `None`. This line is reached if the dictionary, `chosencfg`, has a key called `kernel` that evaluates to `None` (line #905).

`chosencfg` is populated at one (1) of three (3) places:
1. `sniff_solaris` (line #895)
2. `sniff_netware` (line #898)
3. `run_grub` (line #901)

Since this key (`kernel`) is set to `None` at line #905, I can assume the key is set to `None` in the call to `run_grub` at line #901. This will be where I focus my investigation next.
### run_grub
The code for the `run_grub` function from the GIT version of [`pygrub`](https://github.com/xen-project/xen/blob/stable-4.4/tools/pygrub/src/pygrub) is:
```python	
   622  def run_grub(file, entry, fs, cfg_args):
   623      global g
   624      global sel
   625  
   626      def run_main(scr, *args):
   627          global sel
   628          global g
   629          sel = g.run()
   630  
   631      g = Grub(file, fs)
   632  
   633      if list_entries:
   634          for i in range(len(g.cf.images)):
   635              img = g.cf.images[i]
   636              print "title: %s" % img.title
   637              print "  root: %s" % img.root
   638              print "  kernel: %s" % img.kernel[1]
   639              print "  args: %s" % img.args
   640              print "  initrd: %s" % img.initrd[1]
   641  
   642      if interactive and not list_entries:
   643          curses.wrapper(run_main)
   644      else:
   645          sel = g.image_index()
   646  
   647      # set the entry to boot as requested
   648      if entry is not None:
   649          idx = get_entry_idx(g.cf, entry)
   650          if idx is not None and idx >= 0 and idx < len(g.cf.images):
   651             sel = idx
   652  
   653      if sel == -1:
   654          print "No kernel image selected!"
   655          sys.exit(1)
   656  
   657      try:
   658          img = g.cf.images[sel]
   659      except IndexError:
   660          img = g.cf.images[0]
   661  
   662      grubcfg = { "kernel": None, "ramdisk": None, "args": "" }
   663  
   664      grubcfg["kernel"] = img.kernel[1]
   665      if img.initrd:
   666          grubcfg["ramdisk"] = img.initrd[1]
   667      if img.args:
   668          grubcfg["args"] += img.args
   669      if cfg_args:
   670          grubcfg["args"] += " " + cfg_args
   671  
   672      return grubcfg
```
We can assume that the return statement at line #672 because we get the traceback from the error stack, not the message, "No kernel image selected!".

The dictionary, `grubcfg`, is initialised at line #662. The value of the key, `kernel` is set at line #664 from the second entry of `img.kernel`.

Lines #657 to #660 indicate that `img` is set from `g.cf.images`. The variable, `g`, appears to be an object of the class, `Grub`.
### class Grub
The `Grub` class initialisation code, from the GIT version of [`pygrub`](https://github.com/xen-project/xen/blob/stable-4.4/tools/pygrub/src/pygrub), is:
```python	
   232  class Grub:
   233      ENTRY_WIN_LINES = 8
   234      def __init__(self, file, fs = None):
   235          self.screen = None
   236          self.entry_win = None
   237          self.text_win = None
   238          if file:
   239              self.read_config(file, fs)
```
In the initialisation of the `Grub` class, the `read_config` method is called at line #239 assuming the passed parameter, `file`, is not set to `None`.

What we are looking for is where `self.cf.images` is set. I used the following command to see where `self.cf.images` is referenced:
```bash
grep -n self.cf.images ~/Documents/Miscellaneous/xen/tools/pygrub/src/pygrub
```
The results are:
```
273:        for y in range(self.start_image, len(self.cf.images)):
274:            i = self.cf.images[y]
410:                self.selected_image = len(self.cf.images) - 1
485:            for i in range(len(self.cf.images)):
486:                if self.cf.images[i].title == title:
491:        if sel > len(self.cf.images):
562:                img = self.cf.images[self.selected_image]
572:                img = self.cf.images[self.selected_image]
604:            elif self.selected_image >= len(self.cf.images):
605:                self.selected_image = len(self.cf.images) - 1
```
The variable, `self.cf.images`, is not explicity set. Let's expand the search for where `self.cf` is set using the following command:
```bash
grep -nE "self.cf\s*=" ~/Documents/Miscellaneous/xen/tools/pygrub/src/pygrub
```
The results are:
```
449:                self.cf = parser()
457:                self.cf = parser()
```
Both of these lines are in the `read_config` method of the `Grub` class.
### read_config method of Grub Class
The `Grub` class method, `read_config`, from the GIT version of [`pygrub`](https://github.com/xen-project/xen/blob/stable-4.4/tools/pygrub/src/pygrub), is:
```python
   417      def read_config(self, fn, fs = None):
   418          """Read the given file to parse the config.  If fs = None, then
   419          we're being given a raw config file rather than a disk image."""
   420          
   421          if not os.access(fn, os.R_OK):
   422              raise RuntimeError, "Unable to access %s" %(fn,)
   423  
   424          if platform.machine() == 'ia64':
   425              cfg_list = map(lambda x: (x,grub.LiloConf.LiloConfigFile), 
   426                             # common distributions
   427                             ["/efi/debian/elilo.conf", "/efi/gentoo/elilo.conf", 
   428                              "/efi/redflag/elilo.conf", "/efi/redhat/elilo.conf", 
   429                              "/efi/SuSE/elilo.conf",] + 
   430                             # fallbacks
   431                             ["/efi/boot/elilo.conf", "/elilo.conf",])
   432          else:
   433              cfg_list = map(lambda x: (x,grub.GrubConf.Grub2ConfigFile),
   434                             ["/boot/grub/grub.cfg", "/grub/grub.cfg",
   435                              "/boot/grub2/grub.cfg", "/grub2/grub.cfg"]) + \
   436                         map(lambda x: (x,grub.ExtLinuxConf.ExtLinuxConfigFile),
   437                             ["/boot/isolinux/isolinux.cfg",
   438                              "/boot/extlinux/extlinux.conf",
   439                              "/boot/extlinux.conf",
   440                              "/extlinux/extlinux.conf",
   441                              "/extlinux.conf"]) + \
   442                         map(lambda x: (x,grub.GrubConf.GrubConfigFile),
   443                             ["/boot/grub/menu.lst", "/boot/grub/grub.conf",
   444                              "/grub/menu.lst", "/grub/grub.conf"])
   445  
   446          if not fs:
   447              # set the config file and parse it
   448              for f,parser in cfg_list:
   449                  self.cf = parser()
   450                  self.cf.filename = fn
   451                  self.cf.parse()
   452                  return
   453  
   454          for f,parser in cfg_list:
   455              if fs.file_exists(f):
   456                  print >>sys.stderr, "Using %s to parse %s" % (parser,f)
   457                  self.cf = parser()
   458                  self.cf.filename = f
   459                  break
   460          if self.__dict__.get('cf', None) is None:
   461              raise RuntimeError, "couldn't find bootloader config file in the image provided."
   462          f = fs.open_file(self.cf.filename)
   463          # limit read size to avoid pathological cases
   464          buf = f.read(FS_READ_MAX)
   465          del f
   466          self.cf.parse(buf)
```
Since the following run time errors were not encountered:
1. Line #422 "Unable to access..."
2. Line #461 "couldn't find bootloader..."

I can assume that line #466 is reached, but there were no messages of the form, "Using %s to parse %s" on standard error output. Unless these are suppressed, I can safely assume that the parameter,`fs`, is set to `None`. This means that the code in the block between line #448 and #452 is executed.

The parameter,`fs`, is passed to the `Grub` object initialisation at line #631 in the `run_grub` function. This parameter is passed unmodified from the call to `run_grub` at line #901 from the variable, `fs`.

The variable, `fs`, is set by the call to `fsimage.open` at line #893.

#### Determining Current Platform

As an aside, the current platform is determined as follows (for use at line #424):
```bash
[root@victoria ~]# python
Python 2.6.6 (r266:84292, Aug 18 2016, 08:36:59) 
[GCC 4.4.7 20120313 (Red Hat 4.4.7-17)] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> import platform
>>> platform.machine()
'x86_64'
```

## Tracking fs Variable

The variable, `fs`, appears to be central to understanding the flow of program, `pygrub`. I used the following command to find all references to where this variable is set:

```bash
cd xen/tools/pygrub/src
grep -En '\Wfs\W\s*=' pygrub
```

The results are:
```
234:    def __init__(self, file, fs = None):
417:    def read_config(self, fn, fs = None):
418:        """Read the given file to parse the config.  If fs = None, then
799:    fs = None
893:            fs = fsimage.open(file, offset, bootfsoptions)
907:            fs = None
914:            fs = None
```

The variable, `fs`, is only really set at line #893 from the call to `fsimage.open`.











