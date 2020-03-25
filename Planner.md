The planner is the class that implements the desired scheduling algorithm that will be used by the campaign manager. It requires to receive the campaign and the available resources.

## Internal data structures

*est_tx*: This is matrix that contains the time needed for each workflow to be executed on each available resource. Each row corresponds to a workflow and each column to a resource.

*campaign*: A list of workflow IDs.

*num_oper*: A list with the number of operations per workflow. Index i of this list corresponds to the workflow with ID `campaign[i]`.

*resources*: A list of resources. Each resource has the following information:
```
{ id': A unique identifier for the specific resource
  'performance': The number of operations the resource can execute in a unit of time.
  'capabilities': A set of capabilities the resource may offer.
}
```

*plan*: A list of planning dictionaries. Each planning dictionary has the following information:
```
{
    'workflow': The workflows ID
    'resource': The selected resource ID
    'start_time': The estimated start time of the workflow
    'end_time': The estimated end time of the workflow
}
```

## Supported Algorithms

- HEFT: [Paper ref](https://ieeexplore.ieee.org/document/993206), [Implementation](https://github.com/radical-project/campaign_manager/blob/devel/src/radical/cm/planner/heft_planner.py#L48)
- Genetic Algorithm: [Paper ref](https://ieeexplore.ieee.org/abstract/document/1420076), [Implementation]()
- Random: For each workflow in a campaign, select randomly a resource from the list of resources, [Implementation](https://github.com/radical-project/campaign_manager/blob/devel/src/radical/cm/planner/random_planner.py#L40). Supported distributions:
    - Uniform
