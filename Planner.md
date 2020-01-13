The planner is the class that implements the desired scheduling algorithm that will be used by the campaign manager. It requires to receive the campaign and the available resources.

## Internal data structures

*est_tx*: This is matrix that contains the time needed for each workflow to be executed on each available resource. Each row corresponds to a workflow and each column to a resource.

*campaign*: A list of workflow IDs.

*num_oper*: A list with the number of operations per workflow. Index i of this list corresponds to the workflow with ID `campaign[i]`.

*resources*: A list of 

*plan*: A list of planning dictionaries. Each planning dictionary has the following information:
```
{
    'workflow': The workflows ID
}
```