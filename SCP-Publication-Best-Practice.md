## Study setup considerations prior to publication:

* Choose a Billing Project 
  * SCP provides a default billing project that all users of the portal can utilize at no cost, but **analysis is disabled for the default billing project**. Providing [your own billing project](https://github.com/broadinstitute/single_cell_portal/wiki/Billing-Projects) will allow you to run analysis workflows from within the portal.
  * Public studies using the default billing project are restricted to 0.5T daily download quota. For large data sets, consider providing [your own billing project](https://github.com/broadinstitute/single_cell_portal/wiki/Billing-Projects) to facilitate dissemination of your data set.


* Use SCP Accession URL in your publication
  * The SCP Accession URL is a permanent URL of the format:
    
    <https://portals.broadinstitute.org/single_cell/study/SCPXXX>

    * The study name included at the end of the study URL is omitted from the accession URL.


* Granting Reviewer Access
  * Pre-publication studies often start as private studies. To grant reviewers access to your private study, SCP recommends:
    * set up an email account that you can give to your reviewer
    * share your private study with the above email account (similar to [sharing a private study with specific individuals](https://github.com/broadinstitute/single_cell_portal/wiki/Sharing-Private-Studies), but grant "Reviewer" access instead of "View" permissions).
  * Reviewers do not have access to download your study files. 



## Study summary content 

Researchers exploring studies in SCP often seek the following information in studies:
* Primary point of contact and email contact
  * To handle privacy concerns, consider creating an email account for your SCP study.

* Publication information
  * SCP provides a way to add a button in the study summary to link to your publication.
  * From your user name on the top right of the homepage, navigate "My Studies" > "Edit Study" > near bottom of the edit page, click "+ Add an External Resource" to create the button linking to your publication.

* Analysis details
  * Units - indicate the units for your expression matrices in the description field of each file (count, TPM, log(TPM), RPKM etc.).

  * Method - include the method used for dimensionality reduction in the description of your cluster file.