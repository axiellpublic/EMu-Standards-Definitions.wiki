# Welcome to the EMu Standards Module wiki!
We'll be keeping track of all things to do with the estandards module here.


## Module Status
- August 2024: Maintanace

## What is the estandards module?
### Background
The Darwin Core tabs and fields were included in the ecatalogue module in the early 2000s as a response to the need for the biodiversity community to format data and output it for sharing in a standard format. They were added as a means of simplifying data exports and reports by mapping data from associated modules into atomic readonly fields in the catalogue. This choice was made to circumvent reporting limitations with regards to pulling data from complex data structures, such as nested and doubly nested tables, and reformatting it. An additional set of Darwin Core fields was added at a later stage (some OBIS and MaNIS fields), but these have not been revised since. Over time a large proportion of these original fields have been deprecated or formatting has changed. 

To use the Darwin core fields, each Natural History institution must map its own schema to the Darwin Core fields. The mappings are added to EMu by Axiell and not by the institutions themselves. Over time this results in a disparity between what is in the EMu Darwin Core fields and what is required by the data standards because these mappings are not updated. 

NYBG took an alternative approach and developed a standalone Darwin Core module. The fields in Darwin Core module function in exactly the same fashion as those in the ecatalogue module. Likewise, they suffer from the same limitations as the catalogue fields, in that the mappings are not updated to reflect the most up-to-date versions of the standard. The static nature of the existing solutions has made many original reports obsolete and new reports are very complex due to the need to reformat data to map to the new standard. In some cases the original readonly fields can no longer be used because they do not reflect the updated standard at all. These reports are usually run through crystal so that a properly formatted CSV file can be exported. Crystal Report’s has an extremely slow record conversion process and so large data sets can require significant processing time, sometimes in the order of days. In 2020 FMNH added standard tabs and fields to the multimedia module to accommodate the Audubon Core standard. The process used to generate the data for these fields is the same as used in the catalogue and so is subject to the same limitations.

It is anticipated that over time further modifications will be made to existing standards and new standards will appear. As institutions increasingly focus on the ideals of FAIR data a method to produce new, up to date datasets is required. The method must allow for the definition of individual data elements which may be grouped in various ways to generate exports in standard