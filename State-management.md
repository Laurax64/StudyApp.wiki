## Flow APIs Overview

### [Flow](https://developer.android.com/kotlin/flow#jetpack)
* A type that can emit multiple values sequentially
* A terminal operator like collect is needed to trigger the flow to start listening for values

### [LiveData](https://developer.android.com/topic/libraries/architecture/livedata)
* Observable data holder class
* Only updates app component observers that are in an active lifecycle state

### [StateFlow](https://developer.android.com/kotlin/flow/stateflow-and-sharedflow#stateflow)
* Observable data holder class

### [SharedFlow](https://developer.android.com/kotlin/flow/stateflow-and-sharedflow#sharedflow)
* Configurable generalization of StateFlow 

### [stateIn](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/state-in.html)
* Converts a cold Flow into a hot StateFlow that is started in the given coroutine scope, sharing the most recently emitted value from a single running instance of the upstream flow with multiple downstream subscribers.

### [shareIn](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/share-in.html)
* Converts a cold Flow into a hot SharedFlow that is started in the given coroutine scope, sharing emissions from a single running instance of the upstream flow with multiple downstream subscribers, and replaying a specified number of replay values to new subscribers.