### Reference Data

Following is the list of reference data required in the system as part of openLMIS set up

#### <u>Programs</u>

_This list indicates all programs supported by the system. Each country can define their own set of programs supported._

###### SAMPLE DATA

<table>
<tr><th>Program</th><th>DisplayOrder</th></tr>
<tr><td>HIV</td><td>1</td></tr>
<tr><td>Essential Medicines</td><td>2</td></tr>
<tr><td>ARV</td><td>3</td></tr>
</table>

#### <u>Product Form</u>
_This list indicates all possible forms products are available in and each country can define their own list.Each product should be mapped to one of the forms defined in country list. Display order defines country preference in the order they should be displayed in the system._

###### SAMPLE DATA

<table>
<tr><th>ProductFormText</th><th>DisplayOrder</th></tr>
<tr><td>Tablet</td><td>1</td></tr>
<tr><td>Capsule</td><td>2</td></tr>
<tr><td>Bottle</td><td>3</td></tr>
<tr><td>Vial</td><td>4</td></tr>
<tr><td>Satchet</td><td>15</td></tr>
<tr><td>Device</td><td>16</td></tr>
</table>

#### <u>Dosage Units</u>
_Each product has smallest unit in which it cam be expressed. Each country can define their own list and then each product should be mapped to one of the forms defined in country list. Display order defines country preference in the order they should be displayed in the system._

###### SAMPLE DATA

<table>
<tr><th>DosageUnitsText</th><th>DisplayOrder</th></tr>
<tr><td>mg</td><td>1</td></tr>
<tr><td>ml</td><td>2</td></tr>
<tr><td>each</td><td>3</td></tr>
</table>

#### <u>Geographic Zone in countries</u>
_Each Country will have their own GeoPolitical levels and Geographic Zones. This Can be defined and each Facility can be mapped to a geographic zone defined in the system._

#### <u>Facility Types</u>
_Each country will have its own level of facilities operating in the country. This list provides all type of facilities operating in the country and each facility in the system will be mapped to a facility type._

##### SAMPLE DATA

<table>
<tr><th>FacilityTypeName</th><th>FacilityTypeDescription</th><th>DisplayOrder</th></tr>
<tr><td>Health Center</td><td>Multi-program clinic</td><td>1</td></tr>
<tr><td>District Office</td><td>Management Office, no programs</td><td>7</td></tr>
<tr><td>Community Health Worker</td><td>Mobile worker based out of health center</td><td>2</td></tr>
<tr><td>Satellite Facility</td><td>Temporary service delivery point</td><td>6</td></tr>
<tr><td>Provincial Office</td><td>Management Office, no programs</td><td>8</td></tr>
<tr><td>District Hospital</td><td>Community Hospital</td><td>3</td></tr>
</table>


#### <u>Facility Operated by</u>
_Each country can have set of organization operating facilities. This list is the name of those Organizations and each facility in the system will be mapped to it. Display order defines country preference in the order they should be displayed in the system_

##### SAMPLE DATA

<table>
<tr><th>FacilityOperator</th><th>DisplayOrder</th></tr>
<tr><td>MoH</td><td>1</td></tr>
<tr><td>NGO</td><td>2</td></tr>
<tr><td>Private</td><td>4</td></tr>
<tr><td>FBO</td><td>3</td></tr>
</table>

<hr>
#### <u>Products Data</u>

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

<hr>

### Facilities Data

#### <u>Upload Geographic Zones</u>



#### <u>Upload Facility</u>

##### Prerequisite for Facility Upload

* Facility Type
* Geographic Zone
* Facility Operated By


##### File format with sample data
* File should be comma (,) separated CSV file.
* Column headers should be maintained as provided in template.
* If any data value contains comma(,) use double quotes to define that value. Example: Description = “Aspirin,300mg”
* Mandatory columns listed below are must in the file
* Download template (This will be link to download the template)


##### Mandatory fields for a Facility file:

* FacilityCode
* FacilityName
* GeographicZoneID
* FacilityTypeID
* FacilityIsSDP
* IsActive
* FacilityGoLiveDate
* Data Reportable

##### Download sample csv file from link below
_[https://raw.github.com/OpenLMIS/open-lmis/master/test-data/csv/facilities.csv](https://raw.github.com/OpenLMIS/open-lmis/master/test-data/csv/facilities.csv)_


#### <u>Upload Faciltiy to Program Mapping</u>

##### Prerequisite for facility to program mapping Upload

* Facility
* Program


##### File format with sample data

* File should be comma (,) separated CSV file.
* Column headers should be maintained as provided in template.
* If any data value contains comma(,) use double quotes to define that value. Example: Description = “Aspirin,300mg”
* Mandatory columns listed below are must in the file
* Download template (This will be link to download the template)

##### Mandatory fields for a product file:

* Facility Code
* Program Code
* Program Is Active

##### Download sample csv file from link below
_[https://raw.github.com/OpenLMIS/open-lmis/master/test-data/csv/Program%20Supported%20By%20Facilities.csv](https://raw.github.com/OpenLMIS/open-lmis/master/test-data/csv/Program%20Supported%20By%20Facilities.csv)_


#### <u>Upload Requisition Groups</u>

##### Requisition Group Setup comprises of Five Uploads listed in order of upload to be followed

* Supervisory Nodes Definition
* Requisition Groups Definition
* Requisition Group members
* Requisition Group supported programs and Schedule
* Supply Lines

##### Prerequisite for Requisition Group Upload

* Facilities
* Program
* Schedule

##### File format with sample data

* File should be comma (,) separated CSV file.
* Column headers should be maintained as provided in template.
* If any data value contains comma(,) use double quotes to define that value. Example: Description = “Aspirin,300mg”
* Mandatory columns listed below are must in the file
* Download template (This will be link to download the template)

##### Mandatory fields for Supervisory Nodes Definition file:

* Supervisory Node Code
* Name of Node

##### Mandatory fields for Requisition Groups Definition file:

* RG Code
* Name of RG
* Supervisory Node

##### Mandatory fields for Requisition Group members file:

* RG Code
* Member (Facility Code)


##### Mandatory fields for Requisition Group supported programs and Schedule file:

* RG Code
* Program (Program Code)
* Schedule


##### Mandatory fields for Supply Lines file:

* Supervising Node
* Program (Program Code)
* Facility (Facility code)


##### Download sample csvs from links below:

* Supply Lines [https://raw.github.com/OpenLMIS/open-lmis/master/test-data/csv/Supply%20Lines.csv](https://raw.github.com/OpenLMIS/open-lmis/master/test-data/csv/Supply%20Lines.csv)
* Requisition Group Supported Program and Schedules [https://raw.github.com/OpenLMIS/open-lmis/master/test-data/csv/Requisition%20Group%20Program%20Schedule.csv](https://raw.github.com/OpenLMIS/open-lmis/master/test-data/csv/Requisition%20Group%20Program%20Schedule.csv)
* Requisition Group [https://raw.github.com/OpenLMIS/open-lmis/master/test-data/csv/Requisition%20Group%20Members.csv](https://raw.github.com/OpenLMIS/open-lmis/master/test-data/csv/Requisition%20Group%20Members.csv)
* Supervisory Nodes [https://raw.github.com/OpenLMIS/open-lmis/master/test-data/csv/Supervisory%20Nodes.csv](https://raw.github.com/OpenLMIS/open-lmis/master/test-data/csv/Supervisory%20Nodes.csv)

<hr>

### Users Data

#### <u>Upload Users</u>

##### Prerequisite for Users Upload
None

##### File format with sample data

* File should be comma (,) separated CSV file.
* Column headers should be maintained as provided in template.
* If any data value contains comma(,) use double quotes to define that value. Example: Description = “Aspirin,300mg”
* Mandatory columns listed below are must in the file
* Download template (This will be link to download the template)

##### Mandatory fields for a user file:

* User Name
* Password
* First Name
* Last Name
* Email

##### Download csv file from given link
[https://raw.github.com/OpenLMIS/open-lmis/master/test-data/csv/Users.csv](https://raw.github.com/OpenLMIS/open-lmis/master/test-data/csv/Users.csv)

<hr>

#### <u>Sample CSVs</u>

[https://github.com/OpenLMIS/open-lmis/tree/master/test-data/csv](https://github.com/OpenLMIS/open-lmis/tree/master/test-data/csv)

