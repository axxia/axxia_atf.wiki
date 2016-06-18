# Overview

This repository contains the port of ARM Trusted Firmware for Axxia.

## Branches

The 'master' branch is from
git@github.com:ARM-software/arm-trusted-firmware.git.

Changes for Axxia are on the axxia-dev branch.

## Versions and Tags

The tag on the axxia-dev branch indicates the version of the Axxia
changes and the version of ARM Trusted Firmware used.  The format is
as follows.

atf_&lt;short rev-parse of the commit on master>_axxia_X.Y

X indicates a branch.  It should normally be 1.

Y indicates the version of the Axxia changes based on this ARM Trusted
Firmware version. It increments to indicate changes.

## History

Occasionally, some of the branches get renamed or recreated to clean
up the commit history.  This makes it impossible to update clones.
When this happens, existing clones can no longer be used.  An attempt
is made to communicate this, but because there is no connection
between clones and the repository, it is not possible to be sure
everyone gets notified.  If 'git pull' fails, try a fresh clone.

The original branch is saved in case commit history etc. is needed.
Here are the changes and the names of the saved branches.

The original port for simulation is on the x9 branch.

For releases through axxia_atf_1.1.1.18, use axxia-dev_axxia_atf_1.1.1.18.

After that, use axxia-dev.
