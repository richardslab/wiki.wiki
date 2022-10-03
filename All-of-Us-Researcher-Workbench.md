# This document is a brief summary of things I learned about how to use the AoU researcher Workbench and pitfalls to avoid

# Workspaces


## VMs

- There are two kinds of machines: "Normal" and "Dataproc". For high-performance Hail use dataproc. for everything else, use normal.
- There's a 2 week hard stop on all cloud environments. Notebooks are sync'ed with the bucket, but unless you have a persistent drive, everything you put on the drive will be deleted. 
- dataproc instances cannot have persistent drives...
- on a VM, the workspace stuff is in `/workspaces/<workspace_name>`. This is also the working directory for Jupyter Notebooks

### CloudProc environments
Recommendations: 
- Use many preemtible workers (~100) with 8 cpus each and 30 gb ram and 200 gb drive
- Give the main node lots of memory (8/16 cpus with maximal memory option)
- Make sure the main node has a large enough HD (1000gb?)
- when initializing hail, be sure to use the right reference, provide a temp drive that is in the google bucket, and fix a configuration bug that doesn't provide the main worker with enough memory:

```
bucket=os.getenv('WORKSPACE_BUCKET')
hl.init(default_reference = "GRCh38", tmp_dir=bucket+'/tmp', spark_conf={'spark.driver.memory': '80g'})
```

## Moving data
- You cannot copy into a bucket or a VM in AoU.
- You can only "pull" data into it.
- You can use wget, etc. to bring in files.
- You can use git to bring in a repository
- You can use scp (with ssh-keygen if you like) from within a terminal in the AoU interface



## Notebooks
- Jupytext is already installed, so you can convert a .Rmd file to a .ipynb file easily `jupytext --to notebook script.Rmd to create script.ipynb` in a terminal. Make sure to put the thusly-created 

