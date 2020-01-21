The bookkeeper is the class that monitors the execution of a campaign. It gets a campaign, a set of resources, and an objective. It requests from the planner to calculate a plan for the execution of the campaign, and verifies whether the plan satisfies the objective or not. 

The bookkeeper knows when a workflow should be executed and informs the enactor to enact upon it. In addition, on given moments in time the bookkeeper checks the execution of the campaign. Based on the state, it either pushes new workflows to the enactor for execution or requests the planner to update the plan.

Based on the above the bookkeeper needs to implement two major methods:
1. work: This method is responsible to push workflows to the enactor for execution, and updates the state of the workflows accordingly.
2. monitor: This methods checks on specific moments in time what is happening with the workflows that are executing. If the workflows have finished as expected it waits, otherwise it updates the plan with an updated set of resources.



## Internal data structures

*_execution_status*: A dictionary that holds the following information about its workflow that either executing or executed:
```
{
 'state': The state of the workflow as received by the WMF,
 'start_time': Actual start time of the workflow,
 'end_time': actual end time of the workflow
}
```
This dictionary is updated from the enactor as a callback. That allows the bookkeeper to have the latest state without interrupting the execution.

*_avail_resources*: This is a subset of the resources set. At any given point in time, it holds only the available resources. This DS can be changed either from the user via resource updates, the work method of the bookkeeper which removes resources, and the monitor method, which adds resources as they become available.

