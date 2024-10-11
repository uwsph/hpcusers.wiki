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
As the command runs, you should see a status output appear. It'll look something like:
```
INFO:    Converting OCI blobs to SIF format
INFO:    Starting build...
Copying blob 534fa1df7054 done   | 
Copying blob 7e8b39fc3597 done   | 
Copying blob a34e9b8a4f34 done   | 
Copying blob 64441255033a done   | 
Copying config c54069c148 done   | 
Writing manifest to image destination
2024/10/11 09:01:42  info unpack layer: sha256:7e8b39fc359757df5d27446bf6acae9b69fa5549e0cc293522a40c6aafad802f
2024/10/11 09:01:44  info unpack layer: sha256:534fa1df7054c6daf1ca1048e5192867c94f9d0752dae314fc2b70d17ea5aee2
2024/10/11 09:01:49  info unpack layer: sha256:64441255033a114d47e741ba12cdc8d0bd92d4b764f087256ff9328a47fd946b
2024/10/11 09:01:58  info unpack layer: sha256:a34e9b8a4f34bada507afaeda33966922f2f60367304effe161eca37d946bc55
INFO:    Creating SIF file...
```
When the process finishes, you should have an Apptainer image `amplicon_2024.5.sif` of the Docker container.
3. You can verify that the process worked, with:
```
apptainer run -B $(pwd):/data amplicon_2024.5.sif qiime
```