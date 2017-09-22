## 1. Overview
<!--Give a brief summary-->
The Complex Composite provides functions for the complexes tab of the manager page, such as providing occcupancy numbers and adding associates to units.

## 3. Middle-Tier
### 3.1 Business Logic
<!-- summarize and give code example -->
```
public JsonObject getAllComplexes()
```
This function returns all complexes and attaches the corresponding units and associates and also attaches occupancy and capacity fields to  the complexes and units.
```
public JsonObject getComplex(String id)
```
this returns a specific complexes with the occupancies and capacities attached.
```
public void unitReassignment(String jsonString)
```
this creates a notification object that specifies the details of a unit transfer request. the jsonString should hold references to unitId, targetUnitID, and associateId.
```
private JsonObject getJsonFromService(String url)
```
this consumes the REST endpoints from the services and turns them into jsonobjects
```
public Object assignUnitToAssociate(int unitId, int associateId)
```
this function will assign an associate to a unit
### 3.2 Rest Controllers
<!-- summarize and give code example -->
```
get
/complexcomposite
```
This will return a bulk list of all of the complexes
```
get
/complexcomposite/{id}
```
this will return a specific complex
```
post
/complexcomposite/reassignment
```
this will create a notification alerting management that the associate specified in the request body would like to transfer units
```
post
/complexcomposite/{unitId}/assign/{associateId}
```
this will assign an associate specified by the associateId to the unit specified by the unitId.