`ViewStateStore` has a _Boolean_ param `dropOnSame`: this value defines whether a publishing should be dropped if the same `ViewState` is already the last `ViewStateStore.state`.
`dropOnSame` is defined in `ViewStateStoreConfig` and default is _false_, it can be overridden by `ViewStateStore` constructor and any single publishing method.

### Create a ViewStateStore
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

### Publish to ViewStateStore
Use `set` functions for publish on the same thread, use `post` functions for publish on the **main thread**.

* `setState( ViewState.Success( carUiModel ) )`
* `setState( ViewState.Loading, dropOnSame = false )`

* `postState( ViewState.Error.fromThrowable( someThrowable ) )`
* `postState( ViewState.Success( carUiModel ), dropOnSame = true )`
  

Also some *extension functions* are available, for avoid do declare a `ViewState` explicitly.

Some examples:

* `setData( carUiModel )`
* `postError( someThrowable )`
* `postError( someThrowable, dropOnSame = true )`
* `setLoading( dropOnSame = false )`
* `postLoading()`
