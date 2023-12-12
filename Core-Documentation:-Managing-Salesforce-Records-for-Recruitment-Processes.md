**Introduction**

This document serves as a high-level guide for managing records within Salesforce, specifically focusing on the recruitment process. The objects of interest are Plans, Terms, Accounts (particularly Educational Institutions and Academic Programs), and Specializations. These records are integral to the effective functioning of our Salesforce org in recruitment.

# General Guidelines for Managing Records

* Understanding Object Relationships:
    * Each object (Plans, Terms, Accounts, and Specializations) plays a distinct role in our data model.
    * Understanding how these objects interconnect is crucial for maintaining data integrity.
* Creating Records:
    * Ensure that all required fields are accurately filled.
    * Pay special attention to lookup fields. These fields link records to other objects and must reference the correct records.
    * For Accounts representing Educational Institutions and Academic Programs, ensure the correct record type is selected.
* Editing Records:
    * Verify the current data before making changes.
    * Understand the implications of changing lookup fields, as this can affect related records.
    * Changes to key fields may impact reporting and ongoing recruitment processes.
* Deleting Records:
    * Exercise caution when deleting records.
    * Understand the cascading effects of deletion, especially if the record is linked to others via lookup fields.
* Maintaining Data Quality:
    * Regularly review records for accuracy and completeness.
    * Ensure that data entry follows standardized formats, especially for critical fields. Refer to the object specific articles for further information.
* Referencing Correct Values:
    * Each field, especially picklists and checkboxes, should accurately reflect the record's current state or category.
    * For Academic Programs and Educational Institutions, ensure the data aligns with the actual offerings and status of the institution.

# Specific Considerations for Key Objects

* Plans
    * Plans should reflect current academic offerings and be linked correctly to the relevant Academic Program.
* Specializations:
    * Specializations should be correctly associated with the relevant Plan and updated to reflect current offerings.
* Terms:
    * Term records must accurately reflect the academic calendar, including start and end dates.
* Accounts (Educational Institutions and Academic Programs):
    * Academic Programs and Educational Institutions are both represented on Salesforce as Account records. Their record type is what differentiates them.
    * Ensure that the hierarchical structure of the Accounts is accurately maintained.
    * For Academic Programs (Account), pay special attention to Parent Account and make sure it references the Education Institution (Account) serving the program.

**Conclusion**

This core documentation provides a foundational understanding for managing records in our Salesforce org, focusing on the recruitment process. Adhering to these guidelines will ensure data integrity and effective recruitment operations. Further detailed documentation for each specific object (Plans, Terms, Accounts, and Specializations) is provided separately for in-depth understanding and reference.