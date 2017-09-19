## 1. Overview
<!--Give a brief summary-->
Associate Service provides the basis for information about an associate participating in Revature Housing.
## 2. Back-End

### 2.1 Database
<!-- table diagram and a little about it-->
![](https://github.com/java24july-ank-meh/homes/blob/master/wiki-resources/2017-09-19%20(1).png?raw=true)  
* ASSOCIATE_ID : reference id for the associate  
* ABOUT : an about that the associate can write for themselves  
* EMAIL :  an associates e-mail  
* FIRST_NAME : an associates first name  
* LAST_NAME : an associates last name  
* GENDER : an associates gender  
* OFFICE_ID : the id of the office that an associate is training in  
* PHONE :  an associates phone number  
* SLACK_ID : the slack id relating to the associates slack account  
* UNIT_ID :  the id of the unit that the associate is staying in  
* HAS_CAR : indicates if a resident has a car for apartment matching with non car owners  
* MOVE_IN_DATE : the date the associate is scheduled to arrive to receive their housing assignment  
* MOVE_OUT_DATE : the date the associate will move out from the housing assignment   
* HOUSING_AGREED : the date the associate signed their housing agreement. null indicates they have not signed yet  
* HAS_KEYS : the date the resident picked up keys to their current assignment. null indicates they have turned in their keys 
or have not picked them up yet. Used mostly when transferring.  
### 2.2 Spring Data
<!--example code and summary-->
```
public Associate findByAssociateId(Long id);    //returns an associate based on associateId
```

```
public Associate findByEmail(String email);     //returns an associate based on email
```

```
public List<Associate> findByUnitId(Long id);   //returns a list of associates based on the unitId
```

```
public void deleteByAssociateId(Long id);       //deletes and associate based on associate id

```

## 3. Middle Tier
### 3.1 Rest Controllers
<!-- summarize and give code example -->
```
@GetMapping("associates")
/associates
```
Returns a list of all of the associates in the Revature housing program.
```
@GetMapping("associates/{id}")
/associates/1
```
returns an associate specified by their associateId.
```
@GetMapping("associates/{id}/unit")
/associates/1/unit
```
returns a list of all of the associates that live in the unit specified by its unitId
```
@PostMapping("associates/createOrUpdate")
/associates/createOrUpdate
```
creates a new associate or updates an existing one if the associateIds match
```
@GetMapping("associates/{email:.+}/email")
/associates/email@email.com/email
```
returns an associate based on the specified email
```
@DeleteMapping("associates/{id}")
/associates/1
```
deletes a specified associate based on their associateId
