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
- read this thread: https://discuss.hail.is/t/questions-about-optimizing-hail-and-spark-configs-and-estimating-resources-and-runtimes/2957

## Moving data
- You cannot copy into a bucket or a VM in AoU.
- You can only "pull" data into it.
- You can use wget, etc. to bring in files.
- You can use git to bring in a repository
- You can use scp (with ssh-keygen if you like) from within a terminal in the AoU interface



## Notebooks
- Jupytext is already installed, so you can convert a .Rmd file to a .ipynb file easily `jupytext --to notebook script.Rmd to create script.ipynb` in a terminal. Make sure to put the thusly-created in the right place...

you can stop a compute environment from within it using the API. The complex API call (from a terminal inside that environment) is:

```
curl -X "POST" \
	-H 'accept: application/json' \
	-H "Authorization: Bearer $(gcloud auth application-default print-access-token)" \
	"https://notebooks.firecloud.org/api/google/v1/runtimes/$GOOGLE_PROJECT/$CLUSTER_NAME/stop"
```
available as a gist here: `https://gist.github.com/yfarjoun/a171b11549b45efb21d1e0345103b48f/raw/stop_notebook_env.sh`

so you can issue the command

$ curl -L https://gist.github.com/yfarjoun/a171b11549b45efb21d1e0345103b48f/raw/stop_notebook_env.sh | sh 

and the environment will come to a screeching halt. This can be useful at the end of a long (and expensive) calculation and you are unsure when it will complete and do not want to babysit it all night. Make sure that all the data you need is saved before issuing this command.....

### Downloading data
Make sure you understand the dissemination policy. You should censor AC and MAF (but it seems that beta, beta_se, p_value, and N_total are fine to publish as is, as long as AC>=20.)

Even if you adhere to the policy, the download rate is limited to about .15Gb/hour (or so...) you can try to overcome this by using `rsync  --progress --bwlimit=40 -z <SOURCE> <DESTINATION>` since 40KBPS is about 0.15Gb/hour.

If you go over this limit, your environment will be shutdown and locked for several minutes and you'll have to write an email explaining what you did. If this happens multiple times, your account might be suspended (across all environments) and it could take a couple of days before you regain access.....
