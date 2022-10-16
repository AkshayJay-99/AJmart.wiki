# Welcome to the AJmart wiki!
The entire code is written in Scala using the apache spark engine<br/>  
The code can be found at https://github.com/AkshayJay-99/AJmart/tree/master/src/main/scala <br/>
## Functionality of the scala objects in the program:-
 ### DailyDataIngestandRefine
* Due to network failure, columns in the tables might be missing
<br/> * Hold the data till updates are received for Quantity_Sold and Vendor_ID
<br/> * The held data is released in case the updates of the missing values is received in the consecutive day's data.<br/>
### EnrichProductReference<br/>
* This object helps in deriving the sales amount based on the product price received from the headquarters<br/>
### VendorEnrichment<br/>
* The purpose of the object is to combine sales data along with vendor data to get a dataset that would be meaningful during reporting<br/>
### ajfunctions<br/>
* The above object is used to avoid hardcoding of the schema. It'll read it directly from the config file rather than hardcoding<br/>
## Sample output from PowerBI reporting<br/>
### Day 1 report<br/>
![Day1report](https://user-images.githubusercontent.com/89893927/196040740-ecce557c-15dd-461e-b9e7-49987ce30e1b.jpg)
<br/>
### Day 2 report<br/>
![Day2report](https://user-images.githubusercontent.com/89893927/196040846-c15ed360-4b7f-4af9-bbf5-a98b700fc7b9.jpg)



