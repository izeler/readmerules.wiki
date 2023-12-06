Correspondence: izel.erdogan@radboudumc.nl
Welcome to the readmerules wiki!

# README rules

## Data folder readme
Include metadata first:
* Administrative metadata: resource, PI, collaborators, funder, period
* Descriptive or citation metadata: authors, title, abstract, keywords, persistent identifier, related publications,
* Structural metadata:analysis, collection method, sampling procedure, sample size, categories, variable

In the case of data collection the elaborated documentation may be stored elsewhere, or in a workflow management software. In this case, attaching links and resources in the readme to the elaborate documentation should be considered. 

* Signature: Name, date created
* Downloaded on [date] by [name surname & email] from [paste the download link]
* Restrictions: if there are any restrictions mention it at the top with capital letters and include correspondence email to the data owner. e.g. ---RESTRICTIONS OF USE---
* Resource: article identifier, website link, abstract of the article, correspondance
* Filenames in the folder - explanation
* Sample size
* In the case of data collection by the person who created this readme: everything about data collection, or refer to a link where you have all the documentation, link has to be readable by everybody.(future users to come after you as well)

## Data analysis readme rules
* Log every change/creation of new files
* Possible passwords for zipped folders 
* If you ever delete data, mention with the reason
* Do not change the date, copy or move data with -p argument the keep the original date.
* In the case of data collection, describe all the variables, ancestry, QC steps,  filtration with rationale.
* When there is a newer version of the same dataset is released, create old folder containing all the data and related content to it.
* When formatting data for different softwares, create a folder for each software and keep the data separate. Describe the format changes with the code in the readme.
* In the case of using a web interfaced software for intermediate data include all the parameters of the software. 
* When reformatting include the command used. (e.g. awk, sed, gsub or combinations with regex). Often re-formatting is re-used, hence this saves a lot of time.



