### Master R&R Template

####Configuration:

1. Column Display
2. Column Labels
3. Column Position/Order
4. Column Source ( Only for two columns: Total Consumed Quantity and Stock on Hand)

#### Mandatory Fields:

1. Product Code
2. Product Description
3. Units of Issue

#### Business Rules for configuration:

1. Source can be “Derived” between Total Consumed Quantity and Stock on Hand for only one column at a time
2. If one need to “Derive” Total Consumed Quantity© then Beginning balance (A), Quantity received (B), Losses/Adjustments (D) and Stock In hand (E) need to be captured.
3. If one need to “Derive” Stock In hand (E) then Beginning balance (A), Quantity received (B), Total Consumed Quantity© and Losses/Adjustments (D) need to be captured.
4. If Total Consumed Quantity and Stock on Hand both are “User Input” Admin can choose to turn Arithmetic Validation ON/OFF
5. If Stock out days (X) are captured then Consumption data should be Normalized (N) and Vice Versa
6. If user is allowed to Request Quantity (Q) other then Calculated then Reason (T) should be must and Vice versa

#### Global variables used in R&R computation:
<table>
<tr><td>S No</td><td>Field</td><td>Variable Indicator</td><td>Notes</td></tr>
<tr><td>1</td><td>CurrentlyApplicableMaxMonths</td><td>MaxMonthsStock</td><td>found in FacilityApprovedProductList table</td></tr>
<tr><td>2</td><td>No of Months In Reporting Period</td><td>M</td><td>will be in the ProcessingPeriods table</td></tr>
<tr><td>3</td><td>Doses per month</td><td>No of doses per month</td><td>in ProgramProducts table</td></tr>
<tr><td>4</td><td>Doses per Dispensing Unit</td><td>G</td><td>in Products table</td></tr>
<tr><td>5</td><td>PackSize</td><td>PackSize</td><td>in Products table</td></tr>
<tr><td>6</td><td>Price</td><td>Price</td><td>in ProgramProducts table</td></tr>