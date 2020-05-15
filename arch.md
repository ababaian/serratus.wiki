## Architecture + Bioinformatics


### Architecture
![serratus-overview](../../raw/master/img/serratus_overview.png)


The workhorse for `serratus` is currently the `C5.large` EC2 instance on AWS. Each node has 2 vCPU and 4 GB of memory. Every instance is a blank EC2 running `amazon linux 2` with `docker`. Workflow is encapsulated in a `container`. This allows for rapid and cheap scaling of the cluster.


The `serratus-scheduler` coordinates the job load across the cluster and `serratus-monitor` provides real-time tracking of performance.

## Bioinformatics pipeline

![serratus-pipeline](../../raw/master/img/serratus_pipeline.png)

