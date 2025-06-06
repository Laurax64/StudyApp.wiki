<img width="600" alt="image" src = https://github.com/Laurax64/StudyApp/blob/master/docs/images/architecture.png>


### [Single Sources of Truth](https://developer.android.com/topic/architecture#single-source-of-truth) 
* Each data type has a SSOT assigned to it.
* Only the SSOT can modify or mutate the data.
* The SSOT exposes the data using an immutable type, and to modify the data, the SSOT exposes functions or receives events.

### [Unidirectional Data Flow](https://developer.android.com/topic/architecture#unidirectional-data-flow)
* State flows in only one direction.
* The events that modify the data flow in the opposite direction.
  
### [Modularization](https://developer.android.com/topic/modularization) :arrows_counterclockwise:

### Dependency Injection 
* [Hilt](https://developer.android.com/training/dependency-injection/hilt-android?hl=en) for non-assisted dependency injection
* [Dagger](https://developer.android.com/training/dependency-injection/dagger-android#assisted-injection) for assisted dependency injection :arrows_counterclockwise:
### Data Storage 
* [Room](https://developer.android.com/training/data-storage/room?hl=en)


