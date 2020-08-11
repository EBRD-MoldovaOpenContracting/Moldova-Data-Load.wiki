# Data sources used

For this assignment, there were two data sources of data which were used:

- MTender (CDB-1);
- Meapps (CDB-2).

MTender and Meapps databases are built with a different approach to the presentation of procurement data, but both cover the entire cycle of contracting processes. Access to the data from the CDBs mentioned above was established by the technical team who used specific queries to each database.

A systems evolution timeline is presented in Figure 4. Each bar depicts the appearance of different public procurement procedures data in each of the systems in the Moldova Republic over time.

_Figure 4 The systems evolution timeline_

![](https://github.com/EBRD-MoldovaOpenContracting/Moldova-Data-Load/blob/master/Figures/Figure%204%20The%20systems%20evolution%20timeline.png)

# Actions performed

In order to carry out the data quality evaluation, the following actions were undertaken:

- **Data preparation**

The scope of procurement data to analyse was determined by the analysts (a decision to analyse data about Contracting Authorities (CA) and tenderers in the procedures with an active award was made) and the technical team wrote specific queries to collect data from CDB-1 and CDB-2. A total of 33,565 tenders (2,290 from [MTender](https://public.mtender.gov.md/tenders) and 31,275 from [Meapps](https://public.api.mepps.openprocurement.net/api/0/tenders)), 59,848 lots and 104,082 bids were collected.

- **Data processing and cleansing**

Only unique tenderers were selected from all of the bids collected. Unfortunately, the number of unique tenderers counted by the tenderer identifier field was less than the number of unique tenderers counted by both tenderer identifier and name fields because some tenderers&#39; names could be written with mistakes. That is why it was decided to perform data cleansing. As a result, after the data cleansing process the most adequate and suitable results were fetched for analysis.

- **Data quality analysis**

The data quality issues were reviewed and the reasons for their occurrence, as well as their impact on the correct calculation of procurement KPIs was carefully examined. To simplify the analysis of data quality and provide a better visual interpretation of its results, a dedicated BI application was created (Annex 1).

# Data quality issues

To discover which information about tenderers and CAs is reliable, the analytical team compared this data with the information contained in official registers and catalogues. The impacts of data quality and evaluation of poor data quality which may negatively affect the procurement KPIs calculation and the behaviour of the analytical system were identified. A list of the data quality issues identified, and the reasons for their occurrence, as well as their impact on the correct calculation of the procurement KPIs, are presented in the table below.

| Data quality issue | Possible reasons | Impact on the KPIs calculation and audit |
| :---                             |:---                | :---                   |
|Invalid or missing identifier for a tenderer |<ul><li>Wrong input (partially or completely)</li><li>Use of abbreviations and/or transliteration</li><li>Foreign tenderer declared as a local one</li></ul>|
