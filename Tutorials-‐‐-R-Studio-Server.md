This quick tutorial aims provide an overview of the complete process from connecting to the cluster, to having an application running on it. For this tutorial, we'll be using R Studio Server, as it's popular software application amongst our users.

## Requirements

For this tutorial you'll need the following:

* An account on the SPH HPC environment
* An up to date version of Chrome, Edge, or Firefox
* Husky OnNet VPN (Big IP Edge Client)

## Connecting

## Transferring Data

For this tutorial, we won't go in depth on transferring data to / from the cluster. With the cluster you have several options for moving your data, largely dependent on where it currently exists. In most cases, you'll want to use SFTP or if you only have a couple files, you could use the file manager within OnDemand.

## Starting an Interactive Application

When working on a computing cluster, it's important to consider the size of your dataset, the operations you'll be performing on it, and the number of computing cores needed. Unlike other systems, you have to ask the scheduler (Slurm) for an allocation of resources. The scheduler uses that allocation request to find a computing node with the available capacity to meet your need. For this demonstration, we'll assume the dataset is about 4GB in size, we'll be generating multiple subsets of the data (increases memory required) and our needs are limited to a single core of computing power.
