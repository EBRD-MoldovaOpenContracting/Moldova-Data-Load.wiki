Several steps were performed in order to redevelop the existing old version of the **Moldova OCDS Contract Data Visualisation tool**. The list below summarises all the steps mentioned above. 

**1. Development of the Import-Module to grep  data from the [DB-1](https://public.api.mepps.openprocurement.net/api/0/tenders) and [DB-2](https://public.mtender.gov.md/tenders) APIs**

Because of the lack of documentation, we had to pull all the data from the [DB-1](https://public.api.mepps.openprocurement.net/api/0/tenders) API and match it with the data displayed by the web tool. Matching the data for each visualisation of the web application had to be done very carefully because when the data in the collections is not the same as required each Key Performance Indicators (KPI) calculation will be incorrect. Therefore, we had to go one by one through each measure to compare the data from the old source with the data from the new source to make sure that the values are the same. This part of the Import-Module development process took the most time.

Another case that was discovered by the team during the development process was that the [DB-1](https://public.api.mepps.openprocurement.net/api/0/tenders) API doesn&#39;t have a contracting module, so all the data for contracts have to be grabbed from the awarding module. In terms of different timelines, the data on the awarding process should be extracted from different building blocks.

After that, the team developed a script to import data from the [DB-2](https://public.mtender.gov.md/tenders) API based on the conclusions made during the development of scripts for importing data from the [DB-1](https://public.api.mepps.openprocurement.net/api/0/tenders) API.

As a result, import tools which allow data to be downloaded for all tenders from both APIs and put them in the appropriate collections in the database to be displayed on the website have been developed.

**2. Development of the fetched data grouping module to remove duplicate data**

The application cleared duplicate names, however, there were a lot of different names for the same contractor. Therefore, we have developed an additional check that clears SIARSAP identifier (ID) and stores it in the same format for all data sources. Then they can be grouped by code, that will also reduce duplicates. We tried to match the SIARSAP ID as follows:

- Remove all prefixes from SIARSAP IDs from any data source and leave only numerical values;
- Make numerical values of the same length;
- According to the returned data,the names of the purchasing agencies are compared to the exact match.

**3. Creation of the adjusted DB (MongoDB), with collections from different sources**

Collections have been created to handle data from all data sources for easy export and integration into the web portal. Thus, the data sources are independent of each other.

[The MongoDB structure](https://docs.google.com/document/d/17PQQ0dry0fZzhpLsDIL6aZrPcO0Fzi9WN_6V00MlUi0/edit?usp=sharing) assumes several collections: announcements\_collection, ocds\_release, tenders\_collection, tender\_items. Each visualisation on the website uses its own collection to get the data, so each collection should be adjusted to obtain new data from new sources. Integration is implemented in the import scripts that grep data from the API and store them according to the fields in the collection.

**4. Adding dynamic variables to take the last year in the database**

This allows the system to take the date of the last tender ID, set the year of the procedure as the last one we have in the system and dynamically update it on the [website](https://opencontracting.eprocurement.systems).

**5. Redevelopment of the visual part of the [website](https://opencontracting.eprocurement.systems).**

We explored the feasibility of depicting all of the available information on the [website](https://opencontracting.eprocurement.systems). As a result, we added a new visual layout to display the distribution of data from different data sources (Figure 2), updated filters on the pages and the last date in the date filter was made dynamic based on the data in the database. Also, a new layout was added on the main page to display the amount of downloaded data from each data source.

As a result, a [prototype](https://github.com/EBRD-MoldovaOpenContracting/Moldova-Data-Load/wiki/Redeveloped-prototype-of-the-Moldova-OCDS-Contract-Data-Visualisation-tool) of a multi-platform system web portal of the Moldova OCDS Contract Data Visualisation tool has been created and deployed to the new server, all the data required is stored in the [version of the OCDS format of the website](https://github.com/EBRD-MoldovaOpenContracting/Moldova-Data-Load/tree/master/OCDS%20structures/OCDS%20data%20structure%20of%20the%20Moldova%20OCDS%20Contract%20Data%20Visualisation%20tool). The structure of the new version of the tool is described in Figure 3, and the code of the tool prototype is available in the repository on the [GitHub platform](https://github.com/DataPathAnalytics/Moldova-Portal).

_Figure 2 New visual layout with data distribution by different data sources_

![](https://github.com/EBRD-MoldovaOpenContracting/Moldova-Data-Load/blob/master/Figures/Figure%202%20New%20visual%20layout%20with%20data%20distribution%20by%20different%20data%20sources.png)

This visualisation presents on the timeline the number of tenders published (green) and contracts issued (blue) which are distributed over the data sources (dark green and blue – [DB-1](https://public.api.mepps.openprocurement.net/api/0/tenders), green and blue - [DB-2](https://public.mtender.gov.md/tenders), light green and blue – SIA RSAP).

_Figure 3 New structure of the Moldova OCDS Contract Data Visualisation tool_

![](https://github.com/EBRD-MoldovaOpenContracting/Moldova-Data-Load/blob/master/Figures/Figure%203%20New%20structure%20of%20the%20Moldova%20OCDS%20Contract%20Data%20Visualisation%20tool.png)

