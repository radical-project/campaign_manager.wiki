### Experiment 1

The first experiment measures the makespan for campaigns with homogenous  heterogeneous workflows drawn from uniform and normal distribution on static homogenous resources. We want to measure whether the HEFT mapper provides a better mapping compared to a uniformly distributed mapping of workflow on resources.

#### Variables:
I am assuming campaign of workflows similar to the Seals use case. Each workflow will take about a 20 hours (around 75000 seconds) based on the data from my last paper.

- Campaign Size 

#### Fixed variables:
I am assuming resources similar to Bridges for this experiment.

- Number of resources - Bridges offers 16 GPU nodes and we can use 4 nodes concurrently. In addition the performance of the workflows is based on 4 node executions. As a result we have 4 resources.
- Type and performance of resources - Resource performance will be set to 1.

#### Measure
- The makespan of the campaign. The expected time the execution of the campaign will end. I am also assuming that there are no overheads from the campaign manager.

| Run ID  | Campaign Size |
|:-------:|:-------------:|
| 1  |    4  |
| 2  |    8  |
| 3  |   16  |
| 4  |   32  |
| 5  |   64  |
| 6  |  128  |
| 7  |  256  |
| 8  |  512  |
| 9  | 1024  |

### Discussion

#### Makespan Difference
I plotted the makespan different between HEFT([code ref](https://github.com/radical-project/campaign_manager/blob/devel/src/radical/cm/planner/heft_planner.py#L48)) and the random plan([code ref](https://github.com/radical-project/campaign_manager/blob/devel/src/radical/cm/planner/random_planner.py#L40)). Just in case, a random plan randomly places a workflow to a resource based on a uniform distribution. In the case of heterogeneous workflows, the execution time is drawn by a normal distribution base on the execution time of ICEBERG’s seals use case, as it is reported in my paper.
 
The notebook can be found [here](https://nbviewer.jupyter.org/github/radical-project/campaign_manager/blob/devel/experiments/StaticResourcesExperiments.ipynb)
 
Cell 8 shows the makespan difference for homogeneous workflows and homogeneous resources. It has a logarithmic increase as the number of workflows increases. My expectation is that at some point the number of workflows would be large enough that the central limit theorem would take effect (if this is correct) and the difference between HEFT and random would reduce and eventually become 0.
 
Cell 14 shows the makespan difference for heterogeneous workflows and homogeneous resources. It has a logarithmic increase as the number of workflows increases similar to cell 8. In this case, I would expect the difference to continue to increase. Even if the number of workflows each resource executed is equal, the central limit theorem holds on selecting resources, the random planner has no information of the time each resource is used. As a result, the makespan depends on that specific plan, that is what exactly workflows are placed on each resources.
 
Cell 19 shows the makespan difference for heterogeneous workflows and heterogeneous resources. There are 4 types of resources: 1) resource A with performance 1, 2) resource B with performance 2, 3) resource C with performance 3 and 4) resource D with performance 4. The percentage of heterogeneity is defined as follows:
-	25%: 3 resources A, 1 resource B
-	50%: 2 resources A, 2 resources B
-	75%: 2 resources A, 1 resource B and 1 resource C
-	100%: 1 resources A, 1 resources B, 1 resource C and 1 resource D
 
As you can see the makespan difference increase linearly. I am not sure what to expect here to be frank. A quick answer would be that it would continue increasing because it depends completely of what workflows are placed to what resource at that specific plan, even if each resource is executing the same number of workflows. In addition, as the heterogeneity between resources increase so does the difference.
