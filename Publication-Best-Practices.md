Include your SCP study URL in your paper to publicize your science! Researchers who read your paper can follow the link to your study, perform interactive visualization and explore your findings. In addition, SCP has special permissions for paper reviewers, so you can easily and securely share the study with your reviewers before making the study public to the world.

## Study setup considerations prior to publication:

* **Choose a Billing Project** 
  * SCP provides a default billing project that all users of the portal can utilize at no cost, but **analysis is disabled for the default billing project**. Providing [your own billing project](https://github.com/broadinstitute/single_cell_portal/wiki/Billing-Projects) will allow you to run analysis workflows from within the portal.
  * Public studies using the default billing project are restricted to 0.5T daily download quota. For large data sets, consider providing your own billing project to facilitate dissemination of your data set.


* **Use the SCP Accession URL in your publication**
  * Your study has a permanent URL of the format:
    
    `https://singlecell.broadinstitute.org/single_cell/study/SCPXXX`

    * Your browser displays a full URL with the study name included at the end of the study URL. The shorter SCP Accession URL will not change even if you modify your study name at a later time.


* **Granting Reviewer Access**
  * Pre-publication studies often start as private studies. To grant reviewers access to a private study, SCP recommends:
    * set up an email account that can be given to your reviewer
    * share the private study with the above email account (similar to [sharing a private study with specific individuals](https://github.com/broadinstitute/single_cell_portal/wiki/Sharing-Private-Studies), but grant "Reviewer" access instead of "View" permissions).
  * you may grant your reviewer any of the following permissions:
    * Reviewer: User will only have read access to this study (cannot download data or view FireCloud workspace)
    * View: User will have read access to this study and its FireCloud workspace (cannot edit)
    * Edit: User will have read/write access to this study and its FireCloud workspace


## Study summary content 

Researchers exploring studies in SCP often seek the following information in studies:
* **Primary point of contact and email contact**
  * To handle privacy concerns, consider creating an email account for your SCP study.

* **Publication information**
  * SCP provides a way to add a button in the study summary to link to your publication. (Link circled in screenshot below)
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/publication_best_practices/publication_link.png)
  * During new study creation or from your user name on the top right of the homepage, navigate "My Studies" > "Edit Study" > near bottom of the edit page, click "+ Add an External Resource" to create the button linking to your publication.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/publication_best_practices/create_publication_link.png)

* **Analysis details**
  * **Units** - indicate the units for your expression matrices in the description field of each file (count, TPM, log(TPM), RPKM etc.).

  * **Method** - include the method used for dimensionality reduction in the description of your cluster file.
