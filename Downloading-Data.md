# Download overview

Study data can be downloaded directly from the portal. This data can include analysis documents and primary sequence data. Sequence data derived from human samples is not housed in the portal but can be linked when stored in biological sequence archives. Public studies housed in the portal tend to allow all data to be downloaded but, on occasion, some documents may be under "embargo" for a limited amount of time. This is to allow reviewers to see a study in a portal but to restrict the download from the study until a paper is accepted.

**NOTE: You must be logged into the portal in order to download data.**

## Daily Download Quotas

Currently, the portal employs a daily cap on the amount of data that you are allowed to download.  This is set to 512 GB of data (0.5 terabyte).  If you download enough data to use up your daily quota, you will be prevented from downloading any additional files until your quota resets the following day.

# To download 
## Select a study
At the portal home page, select your study of interest.

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/downloading_data/00_select_study.png)

## Click download tab
On the study overview page, click the 'Download' tab to show the list of data files available to download.

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/downloading_data/01_select_download_tab.png)

## Download data

Right-click the buttons on the right to download respective data. (On MacOS, choose "Save Link As..."; for Windows, look for "Save Target As"). You can download all the data by clicking the bulk download button.

![](https://user-images.githubusercontent.com/37722472/111353427-adbe2e00-865b-11eb-9422-922aab071270.png)

## Bulk download data

After clicking "Bulk Download", click “Get download command for all study data” to download all study files. Or, you can download files in specific folders by clicking “Get download command” for a given folder. 

![](https://user-images.githubusercontent.com/37722472/111353433-aeef5b00-865b-11eb-8118-0733c6ff9f01.png)

Copy and paste the curl command in your terminal. The files will download to the directory the curl command is ran. Curl command is valid for 30 minuets. 

![](https://user-images.githubusercontent.com/37722472/111353398-a5fe8980-865b-11eb-9a7f-7ecdcc95c324.png)