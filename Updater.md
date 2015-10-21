## Description
Updater is a piece of software that connects to a device management and provisioning server
and downloads new FW version (and optionally upgrade instructions) from a predefined or given URL.

Then it applys `sysupgrade` with preserving the needed system state (user installed packages, modified files, etc) - as explained here: http://wiki.openwrt.org/doc/howto/generic.sysupgrade


## Method of Functioning

1. Main user program receives a RPC (either over MQTT or WS) to initiate FW update

2. In a handler for this RPC, main user program calls Updater from a provided client library

> from a provided client library

**Note by ks156** : What do you mean ? I'm not sure to understand correctly

3. Updater can be called with different parameters:
   - "Use custom update recipe?":
      - if NOT - use default one (sysupgrade image download, MD5 check, execute sysupgrade)
	  - if YES - prompt user to provide recipe URL, then download new recipe and execute it
   - "Use latest official release?":
      - if YES - go to the predefined URL to fetch the sysupgrade image
	  - if NO - prompt user to provide sysupgrade image URL, then apply selected recipe (custom or default)

Updater parameters demand special attention and will be described in more details


### Updater function parameters
A noted in the chapter before, Updater function can be called with 2 parameters:
1. Use custom update recipe?
2. Use latest official release?

#### Parameter 1 - Custom updater recipe

In most cases system upgrade is done in the following steps:

1. Download new FW (sysupgrade image) from some URL to RAM (i.e. /tmp)

2. Check the integrity of downloaded image by applying MD5 SUM

3. Preserve system files as explained here: http://wiki.openwrt.org/doc/howto/generic.sysupgrade 
or here: http://wiki.openwrt.org/doc/techref/sysupgrade, which would often consider:
   - running backup scripts
   - editing `/etc/sysupgrade.conf`
   - editing `/lib/upgrade/keep.d` (https://forum.openwrt.org/viewtopic.php?id=31050)
   - compressing to tar.gz to be used with `sysupgrade -f`
   - using of SAVE_OVERLAY env variable

4. Execute sysupgrade

Because this is a usual procedure, we can make this procedure default.

However, it might turn out that at some point we have to change update procedure
even when having a number of boards already deployed in the filed.

This is where "custom update recipe" comes into play - i.e. we will trigger custom update
procedure instead of default one.

This "custom updater procedure (or recipe)" is basically an executable,
and can be any executable type - Bash script, Python script, C program, etc...

In order to execute this custom operation, Updater must download it first,
and we must provide it URL where to download it from.

So, since this is a piece of binary code, Updater treats it like any other binary image:
- Goes to URL and fetches custom_update_recipe binary
- Verifies integrity with MD5 SUM
- Executes custom_update_recipe binary (for example by forking it in a separate shel process)

TBD - do we give back control to Updater - i.e. is custom_update_recipe used only for pre-image-fetch and pre-sysupgrade routines,
of we just relinquish the control to custom_update_recipe which finishes a job and reboots.

**Note by ks156** : I think that custom_update_recipe must handle the complete process until reboot (reboot included). It would allow to make update even if a major bug or everything else that (could) break the default procedure is detected.

#### Parameter 2 - URL of the sysimage

We can say that there is one default location of sysupgrade image - URL on soe pre-defined server which will hold the LATEST version of sysimage.

However, since sysimage location can change - for example if:
- We change the server
- Version numbering format change - so LATEST or vX.Y does not mean what it meant before 
- We decide explicitly for this upgrade not to download LATEST, but some other version (for example - we want to downgrade)

By default Updater will look for image in a pre-defined URL.

If custom URL is demanded, Updater will fetch the sysimage from this URL, and continue standard procedure (MD5, system files preservation, sysupgrade).