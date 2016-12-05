NOTE: This is WIP. Unless this message is removed, this page can wildly change!

# Prelude

I think we need to rethink slighly SBXG. Not its overall design, but how components are implemented, so we can reuse portions of SBXG somewhere else. I have in mind the VM disks creation. I want very specific disk partitionning and root file systems for each of my VM,and SBXG can't do that. Since I'm planning to craft myself such tool, I think it could be integrated to SBXG so everyone can benefit of it.

I would like this page to be used to discuss how this should be implemented.

# Reminders

SBXG is currently a big makefile splitted into several files:
* Makefile
* makefile.vars
* make/linux.mk
* make/busybox.mk
* make/uboot.mk
* make/common.mk

and a whole bunch of heterogeneous scripts (POSIX shell and python3):

* make_debootstrap.sh
  * creates a foreign debootstrap
  * configure debian packages
  * install debian packages
  * configure the rootfs (create users, copy files)
  * install the kernel (image and modules)
* make_debian_packages.sh
  * create kernel packages
* prepare_sdcard.sh
  * create a SD image with a fixed number of partitions and non-overridable behaviour.

There are more scripts, but these above are the main ones.

# Keeping the existant

## Makefile

I think the Makefile is good enough. It can decently handle dependencies, and is a convenient tool to call targets in the subcomponents.

## Menuconfig

The menuconfig is nice to have. There are things that need fixing (such as the random numbers in manifests parameters), but I think it is mostly fine. The exported variables in makefile.vars  may need discussion.
Generated configurations are POSIX shell friendly, so using them might be challenging for other languages. However, that's not necessarily the case: python knows how do to this, with [https://docs.python.org/3/library/shlex.html](shlex).

# Overhaul

My proposition would be to provide SBXG a python module, which will just provide basic building blocs. Then, the makefile call this or that.

I've started to implement something linke this (outside of SBXG):

```
sbxg-toolkit/
   sbxg/
       rootfs.py
```

Where `rootfs.py` declares a Rootfs interface, from which specializers will inherit. For instance the Debootstrap
class, which will implement the action of doing a debootstrap. Separating stages is optional.