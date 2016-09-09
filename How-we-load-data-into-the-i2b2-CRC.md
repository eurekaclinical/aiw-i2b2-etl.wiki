# Overview
We load data directly into the i2b2 data schema, primarily because our main use case is loading data from another relational database rather than as files. The alternative provided by i2b2 is the file upload cell.

# Import/update/download dates
The i2b2 dimension and fact tables have a set of timestamp fields that provide information about when a data record was loaded and can be used to determine whether a record being loaded represents an update to an existing record.

On initial load of a fact or dimension record, the download date is set to the approximate time the record was queried from the source system. The Update date is left empty. The Import date is set to the time the data is actually inserted into the i2b2 dimension or fact table. A future release of aiw-i2b2-etl may start setting the update date if one is provided by the source system.

On update of a fact or dimension record, the download date is updated with the approximate time the updated data was queried from the source system. The update date is populated with the update timestamp provided by the source system. The import date is left untouched. In situations where the source system does not provide an update timestamp, or the update timestamps in the source system do not accurately reflect all changes in a record, the data source backend may generate an update timestamp.

# The upload id
The upload id, which is intended to represent a data loading job, is always set to 0. We may begin using it in a future aiw-i2b2-etl release.