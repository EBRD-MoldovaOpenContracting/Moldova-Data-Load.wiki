# Moldova: Policy and Business Advice and Support in Legislative Drafting for eProcurement Reforms

## Introduction
------
### Document objectives

The European Bank for Reconstruction and Development (the EBRD or the Bank) has appointed EVERIS SPAIN, S.L.U (the Consultant) for the provision of services within the technical cooperation project: &quot;Moldova: Policy and Business Advice and Support in Legislative Drafting for eProcurement Reforms&quot;. The Consultant appointed Trelisanio Holding Ltd (the Supplier) as its sub-contractor and this document has been produced under the Subcontracting Agreement number 43791, dated 22 November 2019, signed between the Consultant and the Supplier.

The document aims to:

- Provide information on the redevelopment process of the Moldova [Open Contracting Data Standard](https://www.open-contracting.org/data-standard/) (OCDS) Contract Data Visualisation tool and its result;
- Report about all actions performed by the Supplier in order to investigate the quality of the data from the data sources provided, which includes: a description of the data quality issues found as a result of actions performed, detecting the reasons that may cause those data quality issues and defining the impact of the data quality issues on analytics;
- Provide recommendations on how to reduce or eliminate the data quality issues discovered and make the initial data comply with the required data quality and some suggestions on how to operate with data from multi-platform systems, ensuring data consistency and integrity, including the development of the Moldova OCDS Contract Data Visualisation tool.
- Present the results obtained for the review and approval by the Consultant&#39;s representatives and the EBRD Operational Leader (OL).

Annexes of the document contain OCDS data structures in the JavaScript Object Notation (JSON) view for the Moldova OCDS Contract Data Visualisation tool (Annex 1), MTender system (Annex 2) and Meapps system (Annex 3). In Annexes 4 and 5 respectively can be found examples of the front-end visualisations for the Redeveloped prototype of the Moldova OCDS Contract Data Visualisation tool and Dedicated Business Intelligence (BI) tool for data quality assessment.

### Background
------
The [Moldova Contract Data Visualisation website](http://opencontracting.date.gov.md/) was developed by the Government of Moldova&#39;s Public Procurement Agency under the Ministry of Finance in partnership with the eGovernment Center and with support from the Open Contracting team of the World Bank launched in September 2017.

[MTender](https://mtender.gov.md/en/), an electronic public procurement system supported by the Bank and the European Union was launched in late 2018 to increase transparency, accessibility of procurement opportunities, effectiveness as well as the efficiency of public procurement and levels of competition in public tenders of the Republic of Moldova.

Meapps is another public procurement system prototype, which was developed and had to be more flexible and easily adjustable for public procurement processes in the Republic of Moldova. This prototype of the public procurement system was also intended to be a natural supplement to the MTender system so that they could function in parallel complementing each other.

The updating and redevelopment of the Moldova OCDS Contract Data Visualisation website should be undertaken as a result of the development of new sources of data in order. The upgraded website has to collect public contracting data from the new electronic public procurement system MTender which brings together procurement data from two dedicated central databases, MTender (CDB-1) and Meapps (CDB-2), as well as the historical data from the old Sistemului informational automatizat &quot;Registrul de Stat al Achizitiilor Publice&quot; (SIA RSAP) and has to be based on the consolidated procurement data.

During the redevelopment process, the data quality analysis has to be conducted to ensure the quality and consistency, reliability and compatibility of data obtained from the different data sources (which means that the multi-platform phenomena is confronted). Data quality evaluation will be helpful in the decision-making on how to improve Extract, Transform and Load (ETL) processes and present public procurement information on the Moldova Contract Data Visualisation website. Moreover, it may help to understand the most efficient ways to create and then operate with public procurement data in a multi-platform environment.

### Additional information
------
- [GitHub repository](https://github.com/EBRD-MoldovaOpenContracting/Moldova-Data-Load)
- [Summary case study](https://github.com/EBRD-MoldovaOpenContracting/Moldova-Data-Load/blob/master/SUMMARY_CASE_STUDY_Moldova_Redeveloped%20OCDS-based%20visualisation%20tool%20and%20OCDS%20data%20feed.pptx)