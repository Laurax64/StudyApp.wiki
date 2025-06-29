<img width="600" alt="image" src = https://github.com/Laurax64/StudyApp/blob/master/docs/images/architecture.png>


### [Single Sources of Truth](https://developer.android.com/topic/architecture#single-source-of-truth) 
* Each data type has a SSOT assigned to it.
* Only the SSOT can modify or mutate the data.
* The SSOT exposes the data using an immutable type, and to modify the data, the SSOT exposes functions or receives events.

### [Unidirectional Data Flow](https://developer.android.com/topic/architecture#unidirectional-data-flow)
* State flows in only one direction.
* The events that modify the data flow in the opposite direction.

### Dependency Injection 
* [Hilt](https://developer.android.com/training/dependency-injection/hilt-android?hl=en) for non-assisted dependency injection
* [Dagger](https://developer.android.com/training/dependency-injection/dagger-android#assisted-injection) for assisted dependency injection :arrows_counterclockwise:

# [Modularization](https://developer.android.com/topic/modularization) :arrows_counterclockwise:
## [High cohesion and low coupling principle](https://developer.android.com/topic/modularization/patterns#cohesion-coupling)
### High cohesion
Modules should comprise a collection of code that acts as a system. They should have clearly defined responsibilities and stay within boundaries of certain domain knowledge. Consider a sample e-book application. It might be inappropriate to mix book and payment related code together in the same module, as they are two different functional domains.
### Low coupling
Modules should be as independent as possible from one another, so that changes to one module have zero or minimal impact on other modules. Modules shouldn't have knowledge of the inner workings of other modules.

## Strategies 
### By (architectural) layer
:ui, :domain, :data
#### High cohesion ✅ 
#### Low coupling ❌  
Any change to the UI model will be limited to the UI model itself, however changing the public interface of the domain layer might result in recompilation of the UI layer. Altering the public API of the data module might lead to recompilation of all the modules.

This is not a problem for small code bases, but the code base of StudyApp is expected to grow in size.

### By feature
#### High cohesion ✅ 
#### Low coupling ❌  
For example, in StudyApp most screens and therefore most potential [feature modules](https://developer.android.com/topic/modularization/patterns#feature-modules) depend on the subtopics-database. To avoid redundancy, they would need to depend on each other. 

### By feature and layer
#### High cohesion ✅ 
#### Low coupling  ✅ 
#### Example 
[Now in Android modularization learning journey](https://github.com/android/nowinandroid/blob/main/docs/ModularizationLearningJourney.md)

## [Centralized configuration](https://developer.android.com/topic/modularization/patterns#consistent-configuration)
### Version catalog (By default)
libs.version.toml
### [Convention plugins](https://docs.gradle.org/current/samples/sample_convention_plugins.html)






