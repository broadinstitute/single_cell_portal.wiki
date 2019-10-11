# About Billing Accounts

Most costs for operating the Single Cell Portal are paid for by the portal project itself, free to our users. Some activities (like running workflows) do accrue costs to users. These require a google billing account before getting access to the functionality.

All costs charged to billing accounts are charged through Google, can be monitored through the Google Console, and are charged from Google and not the Portal.

When you add a study to a billing account, your billing account will be charged for storage of files and any computes you personally run directly from Google. Operations of the portal are not billed to user billing accounts.
 
# Obtain a Google Billing Account

This process will differ per institute. [Set up Google Billing Account for Terra](https://support.terra.bio/hc/en-us/articles/360026182251#How%20to%20create%20your%20own%20Google%20Billing%20Account) then add the billing object through Single Cell Portal (instructions below) and not FireCloud/Terra.

## Add a Google Billing Account to the Single Cell Portal

**Please note this process creates a Firecloud billing project which the Single Cell Portal will use. Both systems will be set-up with your billing.**

After logging in, select the "My Billing Projects" drop-down.

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/billing-projects/select-billing-projects.png)

Click "+ New Billing Project".

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/billing-projects/billing-projects-select-create.png)

A simple form will appear to fill out. Please note the following restrictions on project names:   
- Use only lowercase letters, numbers, and hyphens.   
- 6-30 characters.   
- Must start with a letter.

**Also note, you can only try a project name once. If not successful, that project name is no longer usable.**

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/billing-projects/create-billing-project.png)

## Use and Administration

Now that you have a billing project, you can use it when you create a study. It will be available to you to select to if you want to create a study that requires computes. You can add people to your billing object and enable their ability to run computes through "My Billing Projects". **Please note the Single Cell Portal is not responsible for costs accrued by the use of billing projects; please only add users to your project that will be responsible with the use of the billing project.**

Add users in the My Billing Projects page with "Add User".

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/billing-projects/billing-projects-add-users.png)

