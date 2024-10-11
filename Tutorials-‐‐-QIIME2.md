This quick tutorial aims provide an overview of the complete process from connecting to the cluster, and converting a Docker container into an Apptainer image. For this tutorial, we'll be using [QIIME 2](https://qiime2.org).

## Requirements

For this tutorial you'll need the following:

* An account on the SPH HPC environment
* Husky OnNet VPN (Big IP Edge Client)
* An SSH client
* Basic familiarity with a Linux command line

## Connecting

1. If not already installed. You'll need the Husky OnNet VPN client. For SPH provided computers, this should already be installed. For non-SPH systems, you'll need to download the [installer from UW-IT](https://itconnect.uw.edu/tools-services-support/networks-connectivity/husky-onnet/installing-configuring-and-using-husky-onnet/)
2. TODO add VPN setup....

Once connected to the VPN, using your SSH client, connect to `login.hpc.sph.washington.edu` with your UW NetID and password.

## Converting the Container

1. Request an interactive session on a compute node. You'll want change the account (sph), and partition (12c128g) to reflect those that you have access to.
```bash
salloc -A sph -p 12c128g -N 1 -c 1 --mem 4G -t 2:00:00
```
2. Use Apptainer to pull [QIIME 2 Amplicon](https://docs.qiime2.org/2024.5/install/#qiime-2-2024-5-amplicon-distribution) distribution, release 2024.5
```bash
apptainer pull docker://quay.io/qiime2/amplicon:2024.5
```