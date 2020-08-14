At the very beginning of the redevelopment process, the technical team pulled the source code from the original repository. As soon as the database (DB) was not initialised when the application starts, the technical team had to find a backup copy of the DB in the source code. Then, a number of issues were also faced that, certainly, could cause a delay in completing the assignment. The project team discovered these issues, identified ways to resolve them and fixed defined issues where possible. The list of issues, as mentioned earlier, is the following:

1. **Issue** : the source code of the portal didn&#39;t allow viewing data after the 2017 year.\
**Possible reasons** : all variables were hard coded for the period until the 2017 year and didn&#39;t display new data.\
**Actions performed to fix** : all &quot;2017&quot; values in the code were removed and updated to a dynamically calculated variable based on data for the last year in the database.

1. **Issue** : Etender import scripts failure while scraping data from the [website](https://opencontracting.eprocurement.systems/).\
**Possible reasons** : errors in the import scripts.\
**Actions performed to fix** :added exception handlers for errors when the source formatting differs from what the scraping tool expects.

1. **Issue** : no documentation on what data is stored in the collections and used for each query on the [website](https://opencontracting.eprocurement.systems/).\
**Possible reasons** : the documentation wasn&#39;t prepared during the development of the old version of the [website](https://opencontracting.eprocurement.systems/).\
**Actions performed to fix** : all the necessary data from the website were manually mapped to the data from the APIs.

The technical team successfully found the scripts, fixed the issues, and initialised the DB. So, the data from the Etender was pulled to the DB.