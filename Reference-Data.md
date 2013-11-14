Following is the list of reference data required in the system as part of openLMIS set up

###Programs

_This list indicates all programs supported by the system. Each country can define their own set of programs supported._

###### SAMPLE DATA

<table>
<tr><th>Program</th><th>DisplayOrder</th></tr>
<tr><td>HIV</td><td>1</td></tr>
<tr><td>Essential Medicines</td><td>2</td></tr>
<tr><td>ARV</td><td>3</td></tr>
</table>

### Product Form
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

### Dosage Units
_Each product has smallest unit in which it cam be expressed. Each country can define their own list and then each product should be mapped to one of the forms defined in country list. Display order defines country preference in the order they should be displayed in the system._

###### SAMPLE DATA

<table>
<tr><th>DosageUnitsText</th><th>DisplayOrder</th></tr>
<tr><td>mg</td><td>1</td></tr>
<tr><td>ml</td><td>2</td></tr>
<tr><td>each</td><td>3</td></tr>
</table>

### Geographic Zone in countries
_Each Country will have their own GeoPolitical levels and Geographic Zones. This Can be defined and each Facility can be mapped to a geographic zone defined in the system._

### Facility Types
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


### Facility Operated by
_Each country can have set of organization operating facilities. This list is the name of those Organizations and each facility in the system will be mapped to it. Display order defines country preference in the order they should be displayed in the system_

##### SAMPLE DATA

<table>
<tr><th>FacilityOperator</th><th>DisplayOrder</th></tr>
<tr><td>MoH</td><td>1</td></tr>
<tr><td>NGO</td><td>2</td></tr>
<tr><td>Private</td><td>4</td></tr>
<tr><td>FBO</td><td>3</td></tr>
</table>