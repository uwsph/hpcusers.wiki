The cluster's storage system is independent of other storage systems within SPH. It's kept isolated to provide increased security, performance, and in general optimized for a cluster computing environment. As a result, data must be transferred to and from the system. The most common ways to move data are via SFTP and OnDemand's file manager.

# Storage Locations

# Transferring Data

## Transferring from the Cluster

### SFTP (Command Line)

When establishing an SFTP session from the cluster, it's best to do so from the login node. For SFTP connections, you can use the builtin "sftp" command line client. Here's how:

**(Start Here)** Connecting to a remote host:

`sftp USERNAME@HOST`

| Command             | What it does |
|---------------------|--------------|
| `cd /go/to/dir`     | Change remote directory (change which directory you are in on the remote host) |
| `lcd /go/to/dir`    | Change local directory (change which directory you are in on the cluster) |
| `get file.txt`      | Download the file |
| `get -r dir_i_want` | Download a directory (recursive download) |
| `put file.txt`      | Upload a file |
| `put -r dir_i_want` | Upload a directory (recursive upload) |
| `quit`              | Exit the SFTP session |



## Transferring to the Cluster