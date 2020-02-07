Welcome to the campaign_manager wiki!

It will hold discussion, and decisions about the architecture and classes of the campaign manager.

This will allow to maintain single data structures between components and implementations:

[[Data Structures]]

[[Planner]]

[[Enactor]]

[[Bookkeeper]]

[[CLI]]

## Experiments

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



### Experiment 2

The first experiment measures the makespan for campaigns with homogenous workflows and heterogeneous workflows drawn by a uniform and a normal distribution on static heterogeneous resources.

Resource heterogeneity is drawn by a uniform distribution with a predefined range.