# Upload Framework


### Tool Used
 [SuperCSV](http://supercsv.sourceforge.net) 


For uploading a CSV (Eg. Facilitis or Programs)
* Create the Bean (Facility/Program) with appropriate type of fields and corresponding setters.
* Create the Factory method in org.openlmis.utils.csv.CsvCellProcessor to create Cell processors for upload. This will do necessary validation and conversion of csv data while creating bean.
* Parse the file (CsvParserService.parse()) and provide your csv file path, processors and bean class. It will return the list of beans for the csv parsed.
