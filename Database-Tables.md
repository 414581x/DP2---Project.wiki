# Items Sold Table
| Invoice_ID | Item_ID | Qty | Cost |
| ---------- | ------- | --- | ---- |



Primary key is the combination of Item_ID and Invoice_ID. Foreign Key are Item_ID and Invoice_ID. Item_ID, Qty and Invoice_ID are integers. Cost is a double. 
# Items Table
| Item_ID | Category_ID | Brand | Item_Name | Price | Qty |
| ------- | ----------- | ----- | --------- | ----- | --- |


Primary key is Item_ID. Foreign Key is Category_ID. Brand and Item_Name are strings. Price is a double. Item_ID, Qty and Category_ID is an integer.
# Sales Table
| Date_Sold | Staff_ID | Total_Cost | Invoice_ID |
| --------- | -------- | ---------- | ---------- |


Primary key is Invoice_ID. Foreign Key is Staff_ID. Staff_ID is a string. Total_Cost is a double. Invoice_ID is an integer. Date_Sold is a date type.

# Category Table
| Category_ID | Category_Name |
| ----------- | ------------- |


Primary key is Category_ID. Category_ID is an integer. Category_Name is a string.

# Staff Table
| Staff_ID | First_Name | Last_Name | Position | Password |
| -------- | ---------- | --------- | -------- | -------- |


Primary key and Foreign Key is Staff_ID. Staff_ID, First_Name, Last_Name, Password and Position are strings.

# Website for dummy data
https://www.mockaroo.com