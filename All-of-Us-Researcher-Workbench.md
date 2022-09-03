# This document is a brief summary of things I learned about how to use the AoU researcher Workbench and pitfalls to avoid



## VMs

- There are two kinds of machines: "Normal" and "Dataproc". For high-performance Hail use dataproc. for everything else, use normal.
- There's a 2 week hard stop on all cloud environments. Notebooks are sync'ed with the bucket, but unless you have a persistent drive, everything you put on the drive will be deleted. 
-- dataproc instances cannot have persistent drives...

## Moving data
- You cannot copy into a bucket or a VM in AoU.
- You can only "pull" data into it.
-- You can use wget, etc. to bring in files.
-- You can use git to bring in a repository
-- You can use scp (with ssh-keygen if you like)

