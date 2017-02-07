Our wizard is useful if you want to upload a couple, small files into the portal. Often primary data (eg. Fastq files) are many files or big files. To upload these files, it is easier to use more appropriate tools like the gsutil tool. This tool allows you to upload files directly into your study in the cloud. This tool does require some use of command line, but we are happy to help you get acclimated to the process. Let's get started!

## Getting Ready

1. Download Gsutil Tool. The following are the [official install instructions](https://cloud.google.com/storage/docs/gsutil_install) for several operating systems. If you do not have administrative rights to your system, we found the following document's instructions for [installing from a tar archive](http://ec2-54-66-129-240.ap-southeast-2.compute.amazonaws.com/httrack/docs/cloud.google.com/storage/docs/gsutil_install.html) very useful.

2. Have your data (eg.fastq.gz files) in a directory you can access with a command line console (terminal program on a Mac).

3. Get your bucket id from the portal team. Email us at single_cell_portal@broadinstitute.org and we will set up a bucket for you!

## Let's Upload!

1. Move to your directory.

    cd /the/path/to/your/directory/holding/your/data

2. Authenticate to get access to the bucket.

    gcloud auth activate-service-account

3. Copy a file to the bucket

4. Or copy all files to the bucket.

5. Done! Let us know you are complete and we will attach your data to the portal study.
