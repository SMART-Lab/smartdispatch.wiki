# What are clusters anyway?
Simply put, a [Computer Cluster](https://en.wikipedia.org/wiki/Computer_cluster) is an agglomeration of computing resources that are easily accessible and shared fairly among its users.

[[https://github.com/SMART-Lab/smartdispatch/blob/master/wiki/images/cluster_overview.png|alt=Cluster Overview]]

A cluster is composed of 4 main parts:
- The Login Nodes allow you to connect to the cluster, setup the software you'll need and launch experiments(jobs) on the Compute Nodes.
- The Compute Nodes does the heavy lifting as they contain the actual computing resources. They replicate your environment from the login node and run the jobs.
- The Scheduler is an intermediate between you and the Compute Nodes and is in charge of enforcing the fair share of the resources. It does so by first determining which compute node has the resources you requested, then compute your priority using various factor and then put you at the right spot in the waiting queue.
- The distributed file system accessible by all the nodes.

# What is Compute Canada?
[Compute Canada](https://www.computecanada.ca/about/) is a government funded organisation that build, manage and maintain clusters for all Canadian Scientist in academia.
It is composed of 4 [child organisations](https://www.computecanada.ca/about/partners/) that manage the clusters locally in each population basin.
- [ACENET](http://www.acceleratediscovery.ca/) : (New Brunswick, Nova Scotia, PEI, Newfoundland)
- [Calcul Québec](http://calculquebec.ca/) : Québec
- [Compute Ontario](http://computeontario.ca/) : Ontario
- [WestGrid](https://www.westgrid.ca/) : (British Columbia, Alberta, Saskatchewan,
Manitoba)

# Creating a Compute Canada account
## Choose your clusters
# Accessing the clusters
# Setting up your environment
## Using Module
## Local installs
### Using pip
# Launching jobs
## PBS files + msub/qsub
## Using a dispatcher
# Managing jobs