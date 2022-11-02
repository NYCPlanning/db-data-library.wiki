# Data Library

Data Library is a tool essential to the operation of Data Engineering team (also abbreviates as EDM below) at the Department of City Planning. It is used to manage and archive the very diverse body of datasets that data engineering then transform and produce data products in its portfolios. 

## Functionalities Overview

The purpose of the Data Library can be succinctly summarizes as an ETL tool to move a foreign or extraneous dataset into the EDM's data environment which is a [Digital Ocean s3 bucket](https://www.digitalocean.com/products/spaces). The main accessor function to the primary use is `library archive`. The action not only creates triggers the etl process to the s3 bucket, it also is acting as a version control mechanism for the dataset being archived. For more details of the inner working of the archive itself, go to [Arhive wiki page](https://github.com/NYCPlanning/db-data-library/wiki/Archive). 

Before a dataset is ready to be archive, it is first [ingested into the pipeline](https://github.com/NYCPlanning/db-data-library/wiki/Ingest). The ingestion functionality mainly handles three classes of source data. The first class of sources is flat file lives on a remote and usually given in the format of url. The second class of sources is dataset curated by the NYC Open Data portal and we access them through [Socrata API](https://dev.socrata.com/). The third class is a local, non-public available file that usually provided to EDM through FTP or other data transfer protocol. 

### yaml template 
A yaml file provides a template or recipe to inform the program of how individual dataset should be handled. The for each unique dataset being imported in data library. The processing of these templates are done by [Config](https://github.com/NYCPlanning/db-data-library/wiki/Config). Config also handles the additional processing a dataset might need before being ingested into data environment.  

### wrappers
The uses of the [wrapper functions](https://github.com/NYCPlanning/db-data-library/wiki/Ingest) in the ingestion process allows the functions to be very succinct and efficient. It also creates a way that output format can inform what ingestion process should return to the `archive` object. 

## Usage & Other Applications
The repo is useful for anyone who wants to gain an understanding of the data engineering's catalogue of sources which are also the ingredients fed into production pipelines to produce the wide range of data products created by EDM. For users outside the organization and context of data engineering team at DCP, one might also use the repo to establish their own archival process for the datasets. Researchers who often use NYC public dataset and want to establish a version control process can certainly benefit from using or building on top of the data library. 

![image](https://user-images.githubusercontent.com/13207770/123819884-1dcd8880-d8c8-11eb-887f-10d3ac465e2e.png)

## Uploading Instructions for Datasets to DigitalOcean
