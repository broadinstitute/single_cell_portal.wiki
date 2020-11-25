Our wizard is useful if you want to upload a couple, small files into the portal. Often primary data (eg. Fastq files) are many files or big files. To upload fastq files, it is easier to use more appropriate tools like the gsutil tool (a part of the Google Cloud SDK). This tool allows you to upload files directly into your study in the cloud. This tool does require some use of command line, but we are happy to help you get acclimated to the process. Let's get started!

## Getting Ready

1. Download Google Cloud SDK (which contains the Gsutil Tool). The following are the [official install instructions](https://cloud.google.com/storage/docs/gsutil_install) for several operating systems. If you do not have administrative rights to your system, we found the following document's instructions for [installing from a tar archive](https://cloud.google.com/sdk/downloads) very useful. If you use these instructions, step 3 and 4 are optional.

2. Have your data (eg.fastq.gz files) in a directory you can access with a command line console (terminal program on a Mac).

3a. Get your bucket id from the portal (if you have already created a study):
* Log in, and select 'My Studies' from the profile dropdown menu.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/gsutil/00_profile_menu.png) 

* Click 'Show Details' next to the study you want to upload data to:
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/gsutil/01_studies_list.png) 

* At the top of the page, your bucket id is listed in the 'General Info & Defaults' panel:
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/gsutil/02_study_details.png) 

3b. Or, you can email us at scp-support@broadinstitute.zendesk.com and we will set up a bucket for you! When you get your first bucket, you will also get an email about registering for Terra (Firecloud). Please register with Terra (Firecloud) (this is the framework we are using to access our underlying cloud services). You are also welcome to access your studies and data through Terra (Firecloud); many advanced services can be found here for expert users. [Read more here.](https://terra.bio/)

## Let's Upload!

### The following steps only need to be executed once. Afterward, as long as you are logged in to the same server with the same username, you will already be configured.

1. Authenticate to get access to the portal project.  ```gcloud auth login```

1. Type 'Y' to login.

1. If you are on your machine a page will be opened in your browser. If you are in a terminal on a server a URL will be given to open in a browser (paste this URL in a browser).

1. Log in with the google account you use with the portal.

1. **NOTE: You will most likely be asked to pick a project to use with your session.**  Since you will not be able to see the Single Cell Portal GCP project, please select any existing project you have, or create a new one.  This will not impact your ability to upload files to your bucket.

1. Copy the code and paste it in your terminal.

### The following commands will always be executed to load data.

1. Move to your directory.  ```cd /the/path/to/your/directory/holding/your/data```

1. Copy a file to the bucket  ```gsutil cp file.fastq.gz gs://bucket_id```

1. Or copy all compressed fastq files to the bucket.  ```gsutil cp *.fastq.gz gs://bucket_id```

1. Once this is complete, log back into the portal, click 'My Studies' in your profile menu, and then click ['Sync'](https://github.com/broadinstitute/single_cell_portal/wiki/Synchronizing-Study-Data#log-in-and-view-list-of-studies) next to the study from above.  This will let you 'synchronize' the data in the bucket to the study.


## Notes on gsutil and compression
* If your local file is uncompressed and you wish to compress the file while stored in your google bucket:
```gsutil cp -Z file.fastq gs://bucket_id```
Note that the file will be automatically be decompressed upon download therefore the file name should not include ".gzip" or ".gz"

## Troubleshooting:

1. If you get a syntax error for a *.py file on the gcloud init command, set up your system to point to a version of python 2.7.X. Use the following command with the path to your python install and try again.

```export CLOUDSDK_PYTHON=/path/to/your/python_2.7.1-sqlite3-rtrees/bin/python```
