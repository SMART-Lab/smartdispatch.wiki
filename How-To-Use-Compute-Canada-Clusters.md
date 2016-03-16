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
It is composed of 4 child organisations ([regional partners](https://www.computecanada.ca/about/partners/)) that manage the clusters locally in each population basin.
- [ACENET](http://www.acceleratediscovery.ca/) : (New Brunswick, Nova Scotia, PEI, Newfoundland)
- [Calcul Québec](http://calculquebec.ca/) : Québec
- [Compute Ontario](http://computeontario.ca/) : Ontario (Previously, SHARKNET, ...)
- [WestGrid](https://www.westgrid.ca/) : (British Columbia, Alberta, Saskatchewan,
Manitoba)

# Creating a Compute Canada account
To access the clusters you have to first create an account at https://ccdb.computecanada.ca.
Use a password with at least 8 characters, mixed case letters, digits and special characters. Later you will be asked to create another password with those rules, and it’s really convenient that the two password are the same.

After creating your account, you have to apply for a “role” at https://ccdb.computecanada.ca/me/add_role. Which means telling Compute Canada to what professor/supervisor (called sponsor here) you are affiliated. This will allow them to know which cluster you can have access to, and track your usage.

You will need to wait for your sponsor to accept your request before going to the next step.

## Choose your clusters
After receiving confirmation that your sponsor accepted your request, you’ll need to apply for a consortium account at https://ccdb.computecanada.ca/me/facilities. This implies creating a second account with the regional partner (eg: Calcul Québec) that manage the cluster you want access to.

The GPU clusters for Calcul Québec are Guillimin, Hadès and Helios and if you need CPU computing power I recommend applying for Mammouth. Ask your sponsor if they have a special allocation on any of those. You can always edit those choices later [here](https://portail.calculquebec.ca/accounts/login/?next=/common/report/userprofile/).

The password you choose here and the given username will be the one used to log in those clusters.

# Accessing the clusters
# Setting up your environment
## Using Module
## Local installs
### Using pip
# Launching jobs
## PBS files + msub/qsub
## Using a dispatcher
# Managing jobs