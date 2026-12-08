# Copyright Transparency in Common Crawl 
This project aims to investigate the transparency of generative AI training datasets by examining how webpage content allow potentially copyrighted work to be traced 
to their original sources. The project will use the Common Crawl archive to understand how text indicators can support the identification of potentially copyrighted content.

# Project Overview 
Using Python, the study combines exploratory data analysis, data visualization, and logistic regression to evaluate the detectability of copyright-related information in large-scale web archives.

# Research Questions
How frequently do explicit copyright indicators appear within Common Crawl webpages?

How does copyright indicator prevalence vary across crawl releases and domain extensions?

To what extent can webpage characteristics predict the presence of copyright indicators?

# Data Source
This project uses data from Common Crawl, a publicly accessible archive of web crawl data. The analysis will focus on WET files, which contain extracted text from crawled webpages.
For each webpage, the source URL, crawl release identifier, crawl timestamp, extracted webpage text, and presence of copyright indicators will be collected.
To manage computational resources, a sample of WET files is selected from multiple Common Crawl releases and a maximum of 500 webpage records are extracted from each WET file. 

# Methodology
The Common Crawl WET files are accessed through HTTP requests and processed using the ArchiveIterator function from the Warcio library. 
The extraction process collects webpage text, including the URL, crawl identifier, and timestamp. The extracted records are then converted into a Pandas dataframe and saved in parquet form for further analysis.
Each extracted webpage text is examined for three explicit copyright indicators: Copyright symbol, the word copyright, and the phrase All Rights Reserved. Each indicator is represented as a Boolean variable indicating whether each was detected.
Additionally, the two variable indicator_count and has_copyright_indicator are created and used throughout the analysis and modeling process. 
indicator_count determines the number of different copyright indicators on a webpage, ranging from 0 to 3.
has_copyright_indicator is a binary variable determining whether as least one copyright indicator is present. 

Exploratory data analysis is conducted to identify patterns in copyright indicator prevalence. The analysis includes examining the number of indicators on each webpage, calculating the frequency and percentage of webpages containing each indicator, comparing indicator prevalence across domain extensions, and examining the relationship between webpage length and copyright indicator presence. 
Tables and visualizations are also created to better communicate these findings.

For the predictive modeling, the feature variables contain word count, character count, line count, domain extension, length of url, and the crawl id. The target variable is has_copyright_indicator. 
Categorical variables are converted into numerical using one-hot encoding. The numerical features are standardized for fitting the logistic regression model. 
The logistic regression model is used to investigate whether webpage characteristics can predict the presence of copyright indicators. The model is trained and evaluated using separate training and testing datasets.
Regression coefficients are examined to find associations between webpage characteristics and copyright indicator presence. 

# Limitations
This study has several important limitations. First, the presence of an explicit copyright indicator does not necessarily establish that a webpage is legally copyrighted. Similarly, the absence of these indicators does not mean that a webpage is free from copyright protection. Second, the analysis uses a sample of Common Crawl webpages rather than the complete archive. Sampling choices may influence the observed patterns. Third, the logistic regression model is limited to the selected webpage characteristics and cannot determine actual copyright ownership or licensing permissions. Finally, the presence of a webpage in Common Crawl does not establish that it was included in any particular generative AI training dataset. 
