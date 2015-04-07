1.) What class handles seeding the database?  
-Configuration 

2.) What method do you use to add initial data?  
-Add or Update

3.) How do you make sure you don't add the data twice?  
-AddorUpdate plus the "(x => x.Id," is ensuring that if there is already a record that "=x.Id" we are simply updating it rather than duplicating the record.



