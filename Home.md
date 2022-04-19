# Data Library

Data Library is a tool essential to the operation of Data Engineering team (also abbreviates as EDM below) at the Department of City Planning. It is used to the manage and archive the very diverse body of datasets that data engineering then transform and produce data products in its portfolios. 

## Functionalities Overview

The purpose of the Data Library can be succinctly summarizes as an ETL tool to move a foreign or extraneous dataset into the EDM's data environment which is a [Digital Ocean s3 bucket](https://www.digitalocean.com/products/spaces). The main accessor function to the primary use is `library archive`. The action not only creates the etlc process to the s3 bucket, it also is acting as a version control mechanism for the . For more details of the inner working of the archive itself, go to [Arhive](https://github.com/NYCPlanning/db-data-library/wiki/Archive) to learn more about the inner details. 

Before a dataset is ready to be archive, it is first ingested into the pipeline. How this is handled is through the [ingestion section](https://github.com/NYCPlanning/db-data-library/wiki/Ingest) of the repo. It also worth to mention that ingestion mainly handles three classes of source data. The first class of sources is flat file lives on a remote and usually given in the format of url. The second class of sources is dataset curated by the NYC Open Data portal and we access them through  

### Sources
.The most common use case for data library is retrieving a dataset live on a remote environment. This could either be. Many datasets come from NYC Open Data which uses a [Socrata API](https://dev.socrata.com/) and it is also a feature of the data library to use a template to retreive the dataset through the socrata API. 

A typical action might be 




## Usage & Other Applications
The repo is useful for anyone who wants to gain a understanding of the best practices of data enigneering team's data management best practices. This might also help shed some lights on the data genesis process for the myriad of data products published by data engineering. For users outside the organization and context of data engineering team at DCP, one might also use the repo to establish their own archival process for the datasets . Researchers who often use 

![image](https://user-images.githubusercontent.com/13207770/123819884-1dcd8880-d8c8-11eb-887f-10d3ac465e2e.png)
