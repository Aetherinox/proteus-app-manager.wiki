## Tweaks & Actions
The following tweaks / actions are included with the ZorinOS App Manager:

<br />

- [Path in File Explorer](#path-in-file-explorer)
- [Virtualbox Guest Additions Patch](#virtualbox-guest-additions-patch)

<br />
<br />

---

<br />
<br />

## Path in File Explorer
This option will modify your `File Browser` to display the full path to your current folder, instead of selectable segments.

Original Version

<p align="center"><img style="width: 75%;text-align: center;" src="images/patches/Path-in-File-Explorer/1.gif"></p>

Patched Version

<p align="center"><img style="width: 75%;text-align: center;" src="images/patches/Path-in-File-Explorer/2.gif"></p>


<br />
<br />

---

<br />
<br />

## Virtualbox Guest Additions Patch

This patch primarily targets ZorinOS Core (non-Pro) releases and users who are running ZorinOS Core on [Oracle VM VirtualBox](https://www.virtualbox.org/).

<br />

### The Problem

Users who install the `Oracle VirtualBox Guest Additions` CD image will notice that clipboard sharing will not work. Coupled with a boot issue which results in your machine taking approximately 5 minutes to start up with a message that says:

<br />

<p align="center"><img style="width: 75%;text-align: center;" src="images/patches/Virtualbox-Guest-Additions/1.png"></p>

<br />
<br />

### The Cause

ZorinOS Core appears to come preinstalled with two packages:
- `open-vm-tools-desktop`
- `open-vm-tools`

To confirm your system has these two packages installed, open `Terminal` and execute:
```shell
dpkg -l | grep virtual
```

<br />

Which will display the following:

<p align="center"><img style="width: 75%;text-align: center;" src="images/patches/Virtualbox-Guest-Additions/2.png"></p>

<br />

There appears to be a conflict between the two preinstalled packages, and the software installed from the `Oracle VirtualBox Guest Additions` CD image.

When you first mount the `Oracle VirtualBox Guest Additions` image, you are given the prompt to install the software onto your machine:

<br />

<p align="center"><img style="width: 75%;text-align: center;" src="images/patches/Virtualbox-Guest-Additions/3.png"></p>

<br />

Once your terminal opens and executes a few tasks, you will see a message similar to the following:

<br />

<p align="center"><img style="width: 75%;text-align: center;" src="images/patches/Virtualbox-Guest-Additions/4.png"></p>

<br />

It should be noted that ZorinOS Pro does not have this issue. The VirtualBox Guest Additions installs and immediately works, and the two `open-vm-tools` packages are NOT installed on ZorinOS Pro.

<br />
<br />

### The Fix
In order to fix the boot time and get clipboard sharing to work, we need to remove the two packages included with ZorinOS Core.

Launch the ZorinOS App Manager from this repo.

From the list of options available, select `Patch: VBox Additions`

<br />

<p align="center"><img style="width: 75%;text-align: center;" src="images/patches/Virtualbox-Guest-Additions/4.gif"></p>

<br />

Once the patch has been applied, reboot the system and you should no longer have the delayed boot issue.

<p align="center"><img style="width: 75%;text-align: center;" src="images/patches/Virtualbox-Guest-Additions/5.gif"></p>