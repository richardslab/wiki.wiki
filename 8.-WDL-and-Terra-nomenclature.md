

Just so that we get the terminology right:

In WDL:
- a **Task** is a set of instructions for performing a unit of work. In includes input, output, command, and runtime sections.
- a **Workflow** is a DAG of invocations of tasks or subworkflows. The same task may be invoked multiple times via a loop (scatter) or just by being called in different places in the workflow. The order in which the tasks are "called" doesn't matter. Tasks for which the input is defined will be run. Inputs to one call can come from the output of another in a non-cyclical manner. Workflows have inputs and outputs.
- a **Subworkflow** is a workflow, defined in a different WDL and included via an `include` statement which is called like a task in a workflow. 
- an **Input** block is part of a Task or Workflow that defines the variables that can/must be provided and their types.
- an **Output** block is part of a Task or Workflow that defines the values that will be made available to the caller of the Task or Workflow upon successful completion. 
- a **Command** block defines the (bash) code that will be run as part of the task. This code will be run via /bin/bash after having the placeholders `~{variable or expression}` evaluated. 
- a **Runtime** block defines the memory, disk, and docker image (and some other things) that will be used for executing the command-block. values here can use input variables if desired.

In Terra:
- a **Data Table** a table of columns indexed by a single "entity" (think sample, individual, but also sample-set). Each Data Table can have multple columns.
- a **Workflow** is a top-level wdl-script that contains a WDL Workflow and a Configuration. The script can be either hosted by the "Broad Methods Repository" or "Dockstore".
- a **Configuration** defines the "entity" that the workflow run on, and which values (either fixed or the column from the Data Table) will be used for each of the inputs in a Workflow. Similarly, it describes the column in the data-table that will recieve each of the outputs of the workflow (upon successful completion)
- a **Submission** is a request to run a certain Workflow on one or more entities.
- a **Workflow ID** identifies the execution of a Workflow on a single entity.
- **Call Caching** is when Terra identifies that a certain task was already run with the exact same inputs before and so instead of running it again, it simply copied over the outputs from that run (assuming that you have access to them)
