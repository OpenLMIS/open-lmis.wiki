### Order file

##### Order File format

<table>
<tr><th>Fields</th><th>Labels</th></tr>
<tr><td>Order Number</td><td>Order Number</td></tr>
<tr><td>Facility Code</td><td>Facility Code</td></tr>
<tr><td>Product Code</td><td>Product Code</td></tr>
<tr><td>Quantity Ordered</td><td>Quantity Ordered</td></tr>
<tr><td>Pack Size</td><td>Pack Size</td></tr>
</table>

##### Order file Name
Order file is generate with name ‘O’ + order number.csv

##### Validations

* One order file generated per Requisition
* Quantity Ordered = Packs to ship
* Any product with Quantity Ordered as zero is excluded from the file
* If Quantity Ordered for all product in an order is zero no file is generated


##### Still to play

* Genarting order file and placing it on configured FTP server
* Logic to place file as per supplying depot


##### Shipment file

Shipment File format
<table>
<tr><td>Fields</td><td>Labels</td><td>Mandatory?</td></tr>
<tr><td>Order Number</td><td>Order Number</td><td>Y</td></tr>
<tr><td>Product Code</td><td>Product Code</td><td>Y</td></tr>
<tr><td>Quantity Shipped</td><td>Quantity Shipped</td><td>Y</td></tr>
</table>

##### Shipment file Name
Any file with .csv extension is Picked up for processing from configured folder

##### Validations

* One Shipment file can accept multiple orders
* If any order has error, complete file is errored out
* Any other columns in shipment file are ignored
* Mandatory fields required for success processing
* Valid Order number, Product code is checked
* Quantity Shipped – If decimal,is trimmed to Integer and accepted
* File with duplicate entry of order number and product code combination – Accept the last entry


##### Architecture and User flow