# Best practices to test Monit Flow
## Make the changes in a new branch
  - Will help to identify related commits
  - Will help to deploy and rollback the changes quickly
  - The pull requests are a good source of information
## Checkout in a test environment
  - It can be just a copy of the project with a different version of the scripts (e.g. in order to not send the data to MONIT) and separated logs. 
  - It can help not only to test the changes but also test the merge process and identify possible problems. 
## Implement mechanisms to test data collection and data format
  - In cms-htcondor-es we have two mechanisms:
    - We have a script to query documents and save it to file after applying the transformation.
    - We can create new indexes in es-cms to test the data format without send data to Monit. 
      ```python spider_cms.py --log_dir $LOGDIR --log_level INFO --feed_es --es_index_template cms-test-mar1 --schedd_filter vocms047.cern.ch```
  - In the SI script there is an option to run printing the messages instead of sending them to MONIT
      ```python my_monitor.py global print```
## Test the full Monit flow
  - Sending messages to a test broker
  - Sending a few messages to the production broker
    - In this case we need to be sure we can find them easily
    - We need to understand the way indexes work in each source (as some documents can we overwritten) 
## Deploy in production and monitor it
  - Even testing the whole process, sometimes there are problems that arise in production so we need to monitor that the data is arriving to the expected target. 
# Nice to have
## Full test flow
  - We now have a full test flow for the condor data, using the condor-test producer and the cms-test-mb broker as the endpoint. It will produce data in the monit_prod_condor-test_raw_metric ES index. We currently have a small [dashboard ](https://monit-grafana.cern.ch/d/ygx4K-DWk/user-carizapo-condor-prod-vs-test?orgId=11) to look at the differences in the number of documents. 

In order to use the test flow we need to set up the environment variables in the spider scripts: 
```
export CMS_HTCONDOR_PRODUCER="condor-test"
export CMS_HTCONDOR_TOPIC="/topic/cms.jobmon.condor"
export CMS_HTCONDOR_BROKER="cms-test-mb.cern.ch"
```
_To avoid confusions, we have a clone of the repository where the scripts have already the variables set, so we only need to ensure to be at the correct directory before launching a test._

## Access to ES (or flume sink) logs
We need to be able to identify ES index problems (rejected documents). 
We are working on the validation in the source, but as the schema is variable, we can't prevent indexing problems.

![Monit Test Flow](https://dl.dropbox.com/s/krq1dr7yk92v0cm/Best%20practices%20to%20test%20Monit%20Flow.png?dl=0)