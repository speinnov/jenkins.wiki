Steps to automate project source building on Jenkins jobs

  Create new Jenkins job and name it : Talend_BuildSources

in the Source Code Management  tab add the link to Git repository (or Talend workspace used by the TAC server)


We can add filter to select a job to be built

from commandline we get help on buildProjectSources

buildProjectSources -f [--item-filiter] filterExpre

in Jenkins:
-DitemFilter=(filière express)

example:
-DitemFilter=(label=myTalendJob) -> build a specific job named myTalendJob
-DitemFilter=(path=invoiceIntegration) -> build jobs in folder  named invoiceIntegration

Example from Talend Help Center:
filter on Job types:

-DitemFilter=(type=process) to filter on all Standard Jobs of the project

-DitemFilter=(type=process_mr) to filter on all Big Data Map/Reduce and Spark Batch Jobs of the project

-DitemFilter=(type=process_storm) to filter on all Big Data Storm and Spark Streaming Jobs of the project

-DitemFilter=(type=route) to filter on all Routes of the project

filter on Job labels:

-DitemFilter=(type=process_mr)and(label=job_ProcessWeatherData) to filter on one specific Big Data Map/Reduce Job named job_ProcessWeatherData

-DitemFilter=(type=process)and(label%job_dev*) to filter on Jobs which names start with job_dev

filter on Job paths:

-DitemFilter=(type=process)and(path=Integration) to filter on Jobs located in subfolder called Integration

-DitemFilter=(type=process)and(path%Integration*) to filter on Jobs located in subfolders with a name starting with Integration

filter on the person who created the Job:

-DitemFilter=(type=process_storm)and(author=rbunch@talend.com) to filter on Big Data Storm Streaming Jobs whose author ID is rbunch@talend.com

exclusion filter:

-DitemFilter=(!path=sandbox)and(type=process)and(label%job_Export*)or(label%job_Monitor*) to filter on Jobs with a name starting with job_Export or job_Monitor, but that are not in the sandbox folder.

-DitemFilter=(!path%MainProcess/Import*)and(type=process)and(label%job_Export*) to filter on Jobs with a name starting with job_Export, but that are not in the subfolders with a name starting with Import under the MainProcess folder.

-DitemFilter=(type=process_mr)and(!label=job_batch_feature22)and(path%MainProcess/Export*)


