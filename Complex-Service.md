## 1. Overview
<!--Give a brief summary-->

The complex service provides the information about the complex, the unit, and the office which are related to our housing application called HOMES. 

## 2. Back-End
### 2.1 Database
<!-- table diagram and a little about it-->
### 2.2 Spring Data
<!--example code and summary-->

Utilizing Spring Data to connect to the entities in the database and mapped them with the classes in the model package. Through the use of JPA repository, in the background create the DAOs for the basic CRUD methods.

    public interface ComplexRepository extends JpaRepository<Complex, Integer> {
        //Enter here customizable queries
    }
 

## 3. Middle Tier
### 3.1 Business Logic
<!-- summarize and give code example -->
This is included in the Service package where we used the repository to fetch the data and use that to compose the logic

### 3.2 Rest Controllers
<!-- summarize and give code example -->

Created rest controllers using Spring MVC begin the class with the @RestController annotation to tell Spring that you want to make rest calls and include @RequestMapping to map the URL which in this case with the complex is "/complex".

    @GetMapping("{id}/units")
	public Object findUnits(@PathVariable("id") int id) {
		return cs.findByComplexId(id).getUnits();
	}




