### Products Data

#### <u>Upload Products</u>

##### Prerequisite for products Upload
* Product Form
* Dosage Unit

##### File format with sample data

* File should be comma (,) separated CSV file.
* Column headers should be maintained as provided in template.
* If any data value contains comma(,) use double quotes to define that value. Example: Description = “Aspirin,300mg”
* Mandatory columns listed below are must in the file
* Following Fields cant be Negative or Zero: Doses Per dispensing Unit and Pack Size (Yet to be Implemented)
* Download template (This will be link to download the template)


##### Mandatory fields for a product file:

* ProductCode
* ProductPrimaryName
* PackSize
* ProductIsActive
* ProductIsFullSupply
* IsATracerProduct
* PackRoundingThreshold
* CanRoundToZero


##### Download csv file from given link
_[https://raw.github.com/OpenLMIS/open-lmis/master/test-data/csv/products.csv](https://raw.github.com/OpenLMIS/open-lmis/master/test-data/csv/products.csv)_


#### <u>Upload Product Cost</u>

##### Prerequisite for products to program mapping Upload

* Products
* Programs

##### File format with sample data

* File should be comma (,) separated CSV file.
* Column headers should be maintained as provided in template.
* If any data value contains comma(,) use double quotes to define that value. Example: Description = “Aspirin,300mg”
* Mandatory columns listed below are must in the file
* File has a duplicate record entry (product and program combination) , Update the existing record
* Following Fields cant be Negative : Price per pack , Price per dosage unit
* Download template (This will be link to download the template)


##### Mandatory fields for a Product Cost file:

* Product Code
* Program Code
* Price per pack

##### Please download the csv from the link below

_[https://github.com/OpenLMIS/open-lmis/blob/master/test-data/csv/Product_Cost.csv](https://github.com/OpenLMIS/open-lmis/blob/master/test-data/csv/Product_Cost.csv)_



#### <u>Upload Product to Product Mapping</u>

##### Prerequisite for products to program mapping Upload

* Products
* Programs


##### File format with sample data

* File should be comma (,) separated CSV file.
* Column headers should be maintained as provided in template.
* If any data value contains comma(,) use double quotes to define that value. Example: Description = “Aspirin,300mg”
* Mandatory columns listed below are must in the file
* Following Fields cant be Negative or Zero: Doses per month (Yet to be Implemented)
* Download template (This will be link to download the template)


##### Mandatory fields for a product file:

* Product Code
* Program Code
* IsActive
* Doses per month


##### Please download the csv from the link below

_[https://raw.github.com/OpenLMIS/open-lmis/master/test-data/csv/Program%20Product.csv](https://raw.github.com/OpenLMIS/open-lmis/master/test-data/csv/Program%20Product.csv)_



#### <u>Upload Product to Facility Type Mapping</u>

##### Prerequisite for products to Facility type mapping Upload

* Facility type
* Products
* Programs
* Products to program mapping


##### File format with sample data

* File should be comma (,) separated CSV file.
* Column headers should be maintained as provided in template.
* If any data value contains comma(,) use double quotes to define that value. Example: Description = “Aspirin,300mg”
* Mandatory columns listed below are must in the file
* Following Fields cant be Negative or Zero: Max Months of stock (Yet to be Implemented)
* Download template (This will be link to download the template)


##### Mandatory fields for a product file:

* Product Code
* Program Code
* Facility Type code
* Max Months of Stock


##### Please download the csv from the link below

_[https://github.com/OpenLMIS/open-lmis/blob/master/test-data/csv/Facility%20Type%20To%20Product%20Mapping.csv](https://github.com/OpenLMIS/open-lmis/blob/master/test-data/csv/Facility%20Type%20To%20Product%20Mapping.csv)_
