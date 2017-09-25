## 1. Overview
<!--Give a brief summary-->

## 2. Back-End
### 2.1 Database
<!-- table diagram and a little about it-->
### 2.2 Spring Data
<!--example code and summary-->
```
public interface MaintenanceRepository extends JpaRepository<Maintenance, Integer>
{
        public List<Maintenance> findByUnitId(int unitId);
	
	public Maintenance findByMaintenanceId(int maintenanceId);
}

public interface SupplyRepository extends JpaRepository<Supply, Integer> {

	List<Supply> findByUnitId(int supplyId);

	Supply findBySupplyId(int supplyId);
}
```

## 3. Middle Tier
### 3.1 Business Logic
<!-- summarize and give code example -->
```
example code wow
so cool
```
### 3.2 Rest Controllers
<!-- summarize and give code example -->
```
example code wow
so cool
```