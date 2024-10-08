Our HPC environment supports two types of computing jobs: batch and interactive. What type of job to use, and when to use it will depend on your needs. For example, if you are performing exploratory data analysis, you will want an interactive job. On the other hand, if you have a long running task that once started, will run without user input and eventually output a result, you should use a batch job.

Ideally, you should aim to work towards converting as many of your tasks to batch jobs. With batch jobs, you help maximize the cluster resource utilization, by allowing the job scheduler to start your task as soon resources are available. In other words, you don't have to be around to start / stop the job, the scheduler will do this automatically, with the goal of getting every job done as soon as it can.

# Terms

**Slurm:** This is the job scheduler or workload manager our cluster uses.

**Account:** An account represents a group or user, and the cluster capacity they have purchased.

**Partition:** A logical group of cluster nodes. These are either a class of node, or specific hardware configuration.

# Scheduling a Job

> [!IMPORTANT]
> When scheduling a compute job, you must specify the amount CPU, Memory (RAM), and runtime your job will require. If your job exceeds those limits, the scheduler will terminate your job without warning.

In addition to knowing the resource requirements of your job, you'll also need to decide on the partition and account to run it under. When selecting a partition, it should best reflect the needs of the job. For example, if the job doesn't require a GPU, you should select a partition that doesn't include GPU nodes.

## Common Arguments

Slurm's interactive and batch tools share common arguments for specifying job parameters.

| Argument | Definition |
|----------|------------|
| -A       | Account. This is the lab, person, or research group that is paying for the computing resources. |
| -p       | Partition (sometimes called a queue). What type of computing hardware do you need? Lots of memory, GPU, etc? |
| -N       | Nodes. This is the number of nodes you want the job spread across. For most interactive work, that would be 1 |
| -c       | Cores. The number of CPU cores your job needs to run on. For a serial task, this is typically a single core. For parallel tasks, this could be as many as your job can efficiently use. |
| --mem    | Memory or RAM. Specify the amount you need in (M)egabytes or (G)igabytes. |
| -t       | Time. The maximum runtime for the job. Time can be selected using hours:minutes:seconds, days-hours, or minutes. |

## Interactive

As the name implies, interactive jobs, are jobs where you will be sitting at the computer working with the application. Typical cases are, interactive data analysis or data exploration, running software that has a graphical interface, and software / code development. When selecting resources for an interactive job, pay careful attention to the selected runtime. Try to avoid setting the value too high, if you forget to fully exit your interactive session, your job may tie up resources that other users could use.

Interactive jobs are started using the "salloc" command. For example, lets run a job under the "sph" account, on the "12c128g" partition, with 1 node, 1 CPU core, 1GB of RAM, and a max runtime of 1 hour.

```bash
salloc -A sph -p 12c128g -N 1 -c 1 --mem 1G -t 1:00:00
```

After running the command, you should see something like:

```
salloc: Granted job allocation 212
salloc: Waiting for resource configuration
salloc: Nodes sph-n01 are ready for job
jtyocum@sph-n01:~$
```

## Batch

> [!NOTE]
> For long running (several days or weeks) batch jobs, your job should be designed to save checkpoints that it can resume from. That way, in the event the job is terminated due resource usage, node crash, etc. you don't lose all of your work.

# Managing Jobs
