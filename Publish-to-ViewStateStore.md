`ViewStateStore` has a _Boolean_ param `dropOnSame`: this value defines whether a publishing should be dropped if the same `ViewState` is already the last `ViewStateStore.state`.
`dropOnSame` is defined in `ViewStateStoreConfig` and default is _false_, it can be overridden by `ViewStateStore` constructor and any single publishing method.

## Create a ViewStateStore
No extra params
```kotlin
val user = ViewStateStore<User>()
```
With initial state
```kotlin
val user = ViewStateStore( EmptyUser )
val user = ViewStateStore( ViewState.Loading )
```
Overriding `dropOnSame`
```kotlin
val user = ViewStateStore( ViewState.Loading, dropOnSame = true )
val user = ViewStateStore( dropOnSame = true )
```

## Publish to ViewStateStore
Use `set` functions for publish on the same thread, use `post` functions for publish on the **main thread**.

* `set( ViewState.Success( carUiModel ) )`
* `setState( ViewState.Success( carUiModel ) )`
* `setState( ViewState.Loading, dropOnSame = false )`

* `post( carUiModel )`
* `postState( ViewState.Error.fromThrowable( someThrowable ) )`
* `postState( ViewState.Success( carUiModel ), dropOnSame = true )`
  

Also some *extension functions* are available, for avoid do declare a `ViewState` explicitly.

Some examples:

* `setData( carUiModel )`
* `postError( someThrowable )`
* `postError( someThrowable, dropOnSame = true )`
* `setLoading( dropOnSame = false )`
* `postLoading()`

## Locking a ViewStateStore
A `ViewStateStore` can be locked for being mutable only within a `ViewStateStoreScope`. This is useful for forbid our View ( whether Activity, Fragment or whatever ) to publish to ViewStateStore, but only to observe it.
For lock a `ViewStateStore` simply call `ViewStateStore.lock`.
You have to options for handle that:
1) Let your **ViewModel** implement `ViewStateStoreScope`
```kotlin
class CarsViewModel: ViewModel(), ViewStateStoreScope {
    /**
     * Instance of [LockedViewStateStore]
     * `set` and `post` functions cannot be called without a `ViewStateStoreScope`. 
     * This ViewModel can publish, since it implements [ViewStateStoreScope]
     * while our `Fragment` or `Activity` can't.
     */
    val cars = ViewStateStore<List<Cars>>().lock
}
```
2) Declare a `private ViewStateStore` and expose only its **locked** variant
```Kotlin
class CarsViewModel: ViewModel() {
    /** Private instance of ( mutable ) [ViewStateStore] */
    private val _cars = ViewStateStore<List<Cars>>().lock

    /** Exposes a [LockedViewStateStore] from [_cars] */
    val cars get() = _cars.lock
}
```