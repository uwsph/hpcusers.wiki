[Open OnDemand](https://openondemand.org/) is a web interface for accessing high performance computing environments. From the comfort of your web browser, you can manage your files, check resource usage, access a shell, and even launch browser-based applications. In our deployment, we currently offer a Linux virtual desktop, Jupyter Notebook, and R Studio Server.

[Click Here](https://ondemand.hpc.sph.washington.edu) to access OnDemand (Husky OnNet required).

# Features

## File Manager (Files)

The integrated file manager allows you to transfer files, change permissions, edit text documents, and much more. In addition, the system supports working with remotely hosted files, through an integration with rclone.

## Interactive Apps

Directly from your browser, you can launch a virtual desktop, R Studio Server, and Jupyter Notebook. After launching an interactive app, you'll find the running session under "My Interactive Sessions". If needed, you can close your browser window and resume right where you left off (unless the session has reached the maximum runtime requested).

## Shell Access (Clusters > Shell Access)

Shell Access is a browser based SSH client. You can either access it from the Clusters menu, or from within Files. When accessed from Files, the session will place you in the directory you have navigated to.

## Job Status (Jobs > Active Jobs)

As the name implies, this shows your active jobs. However, the view isn't limited to jobs you started within OnDemand, it'll show any jobs you have running on the cluster. From the status screen, you can view the job's parameters, and current resource consumption.