The enactor is the class that enacts on a given plan. It receives a plan, and enacts upon it. The plan data structure is a list of tuples with a workflow and a resource. The workflow and resource is as described in [[Data Structures]]

## Internal data structures

*to_monitor*: A list that hold the workflow IDs that are being executed.

*_execution_status*: A dictionary that holds the following information about its workflow that either executing or executed:
```
{
 'state': The state of the workflow as received by the WMF,
 'endpoint': An endpoint to the WMF that executes the workflow,
 'start_time': Actual start time of the workflow,
 'end_time': actual end time of the workflow
}
```
