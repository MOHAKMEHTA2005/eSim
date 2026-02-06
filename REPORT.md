# eSim Semester Long Internship Spring 2026

**Title** : eSim Upgradation
(CSE and Related fields (Task – 4))
**Author** : Mohak Mehta
**College Name** : Dronacharya Group of Institutions, Greater
Noida, Uttar Pradesh.

**Description/Theory:** The task involves to figure out the
dependency issues while installing eSim 2.5 on Ubuntu 25.
and fix at least one of the issues.

# eSim 2.5 Installation Issues on Ubuntu 25.

## System Details

- OS: Ubuntu 25.04 (Plucky Puffin)
- Architecture: 64-bit
- eSim Version: 2.
- Installation Method: install-eSim.sh


## ---

## Issue 1: Unsupported Ubuntu Version (25.04)

### Error Observed
While running the installer, the following error was
encountered:
Unsupported Ubuntu version: 25.04 ()


### Root Cause
The installer script performs strict Ubuntu version
checking and does not
recognize Ubuntu 25.04. Since Ubuntu 25.04 is a newer
release, it is not
included in the allowed versions list.

### Fix Applied
The installer script (`install-eSim.sh`) was modified to
map Ubuntu 25.
to the Ubuntu 24.04 installer script, as Ubuntu 25.04 is
backward compatible.


### Result
After applying the fix, the installer progressed beyond
the OS version
validation stage and continued installing dependencies.



## ---

## Issue 2: KiCad PPA Not Available for Ubuntu 25.

### Error Observed
During KiCad installation, the installer failed with the
following error:
404 Not Found
https://ppa.launchpadcontent.net/kicad/kicad-6.0-
releases/ubuntu
plucky Release


### Root Cause
The KiCad 6.0 PPA does not provide packages for
Ubuntu 25.04 (plucky).
The installer assumes that the PPA is available for all
Ubuntu versions.

### Impact
Due to the missing PPA, the installer aborted during
the KiCad installation step.

### Status
The issue was identified and documented. No fix was
applied since the PPA is not maintained for Ubuntu
25.04.

## ---



## Git Workflow Observation
The forked repository initially contained only the
master branch.
The installer branch was fetched from the upstream
repository and
checked out locally for modifications.





