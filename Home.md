Correspondence: izel.erdogan@radboudumc.nl

Welcome to the readmerules wiki!

# README rules

## Data folder readme
Include metadata first:
* Administrative metadata are data about a project or resource that are relevant for managing it; for example, project/ resource owner, principal investigator, project collaborators, funder, project period, etc. They are usually assigned to the data, before you collect or create them. 
* Descriptive or citation metadata are data about a dataset or resource that allow people to discover and identify it; for example, authors, title, abstract, keywords, persistent identifier, related publications, etc. 
* Structural metadata can be collection method, sampling procedure, sample size, categories, variables, etc. Structural metadata have to be gathered by the researchers according to best practice in their research community and will be published together with the data. Descriptive and structural metadata should be added continuously throughout the project.

In the case of data collection the elaborated documentation may be stored elsewhere, or in a workflow management software. In this case, attaching links and resources in the readme to the elaborate documentation should be considered. 

README content and metadata can be in this order:
* Signature: Name, date created
* Downloaded on [date] by [name surname & email] from [paste the download link]
* Restrictions: if there are any restrictions mention it at the top with capital letters and include correspondence email to the data owner. e.g. ---RESTRICTIONS OF USE---
* Resource: article identifier, website link, abstract of the article, correspondance
* Sample size, covariates/features of the dataset
* In the case of data collection by the person who created this readme: include structural metadata, or refer to a link where you have all the project documentation.
* Always note the samples that were taken out of the dataset with date, initials of whoever has performed it.
* 

## Data analysis readme rules
* Overview of the steps taken in chronological order, possibly with script names. Creating scripts with numerically ordered prefixes (0_,1_,2_ etc.) already helps understanding this.
* Create symbolic links to the original data and softwares needed for the analysis. 
* Log every change/creation of new files: filenames of the files that were created in the folder. If the code with which you created files are not in a script or a pipeline(for example if executed interactively) document the command in the readme.
* If it is a common data analysis folder, comment with your initials
* Possible passwords for zipped/encrypted folders 
* If you ever delete data, mention with the reason(may not be necessary for troubleshooting intermediate data)
* Do not change the date, copy or move data with -p argument the keep the original date.
* In the case of data collection, describe all the variables, ancestry, Qquality control steps,  filtration with rationale.
* When there is a newer version of the same dataset is released, create old folder containing all the data and related content to it.
* When formatting data for different softwares, create a folder for each software and keep the data separate. Describe the format changes with the code in the readme.
* In the case of using a web interfaced software for intermediate data include all the parameters that were chosen in software. 
* When reformatting include the command used. (e.g. awk, sed, gsub or regex combinations). Often re-formatting is re-used, hence this saves a lot of time.



