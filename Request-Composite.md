## 1. Overview
<!--Give a brief summary-->
The Request Composite provides functions to help with managing maintenance and supply requests.

## 3. Middle Tier
### 3.1 Business Logic
<!-- summarize and give code example -->
```
public void sendMessage(int associateId, String message)
```
this will send a direct slack message to an associate that has a slackid in the database.
```
public String getMaintenanceRequest(int id)
```
this will return a maintenance request by id along with the respective objects for the unit and associate 
```
public String getSupplyRequest(int id)
```
this will return a supply request by id along with the respective objects for the unit and associate 
```
public String getAllMaintenanceRequests()
```
this will return all maintenance requests along with the respective objects for the unit and associate 
```
public String getAllSupplyRequests()
```
this will return all supply requests along with the respective objects for the unit and associate 

### 3.2 Rest Controllers
<!-- summarize and give code example -->
```
post
requestcomposite/{id}
```
This will send a message to a specific slack user based on their associateId. The message should be in the request body.
```
get
requestcomposite/maintenances/{id}
```
this will return a specific maintenance request along with corresponding unit and associate
```
get
requestcomposite/supplies/{id}
```
this will return a specific supply request along with corresponding unit and associate
```
get
requestcomposite/maintenances
```
this will return all maintenance requests along with corresponding unit and associate
```
get
requestcomposite/supplies
```
this will return all supplies requests along with corresponding unit and associate