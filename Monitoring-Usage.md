The monitoring system tracks disk, cpu, and memory (RAM) utilization. Disk space is tracked on a per-user and group basis, while CPU & RAM are tracked on a per job, user, and account basis.

# Disk Space

# CPU & RAM Utilization

## Usage by Job

The "jobstats" group of tools, show usage both during and after a job has run. The system regularly records the jobs usage as it runs, allowing you view the usage over time.

### Via CLI (SSH)

The "jobstats" command line tool will show you a text based overview of your job's CPU and RAM usage. It'll also perform basic analysis, comparing the usage with your requested resources. For example, lets look up the usage for job ID 208:

```bash
/opt/jobstats/bin/jobstats 208
```

```
================================================================================
                              Slurm Job Statistics
================================================================================
         Job ID: 208
  NetID/Account: jtyocum/sph
       Job Name: sys/dashboard/sys/rstudio
          State: RUNNING
          Nodes: 1
      CPU Cores: 4
     CPU Memory: 4GB (1GB per CPU-core)
  QOS/Partition: normal/12c128g
        Cluster: sph-demo
     Start Time: Mon Oct 7, 2024 at 10:09 AM
       Run Time: 04:50:29 (in progress)
     Time Limit: 08:00:00

                              Overall Utilization
================================================================================
  CPU utilization  [                                                0%]
  CPU memory usage [                                                0%]

                              Detailed Utilization
================================================================================
  CPU utilization per node (CPU time used/run time)
      sph-n01: 00:00:56/19:21:59 (efficiency=0.1%)

  CPU memory usage per node - used/allocated
      sph-n01: 8.1MB/4.0GB (2.0MB/1.0GB per core of 4)

                                     Notes
================================================================================
  * The overall CPU utilization of this job is less than 1%. This value is low
    compared to the target range of 90% and above. Please investigate the
    reason for the low efficiency.

  * For additional job metrics including metrics plotted against time:
      https://ondemand.hpc.sph.washington.edu/pun/sys/jobstats  (VPN required)

  * Have a nice day!
```