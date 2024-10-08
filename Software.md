The cluster has a selection of preinstalled software, ranging from data analysis tools to compilers. Software is installed in both the base system, as well as in some basic container images.

# Base Software

The base system includes commonly needed tools like text editors, file transfer utilities, compilers, and some data analysis tools. The base system is primarily aimed at helping users either create their own containers, environment modules, or run provided environment modules.

# Modules

# Containers (Apptainer)

[Apptainer](https://apptainer.org/) was previously known as Singularity. It's a container platform designed for high performance computing environments. With Apptainer, you can either build containers using its native format (SIF) or convert the more common Docker (OCI) containers. With a container, you can package an entire suite of tools with their dependencies. Then, take that container from the cluster to another computing environment, and run it, without modification. Through containers, you can preserve the environment used to run your work, making it easier to reproduce your work in the future. Or, to ensure everyone in your group is using the same tools and version.