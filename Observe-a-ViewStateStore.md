A `ViewStateStore` can be observed in 2 ways:
1) Within a `Lifecycle` with `observe`
2) Without a `Lifecycle` with `observeForever` ( you may wanna use this only in a test scenario )

`observe` and `observeForever` accept a lambda `ViewStateObserver.() -> Unit`.
There are also `observeData` and `observeDataForever` that accept a `(V) -> Unit`, where `V` is the generic for `ViewStateStore`.
_Example:_
```kotlin
val store = ViewStateStore<String>()
viewStateStore.observeData { someString ->
    doSomethingWithString( someString )   
}
```

## ViewStateStoreObserver
`ViewStateStoreObserver<V>` has the following functions:
* `doOnEach( (ViewState<V> -> Unit )`
* `doOnData( (V) -> Unit )`
* `doOnError( ViewState.Error -> Unit )`
* `doOnLoadingChange( (Boolean) -> Unit )`
_Usage example:_
```kotlin
val store = ViewStateStore<String>()
viewStateStore.observe { 
    doOnEach { viewState -> ... }
    doOnData { string -> ... }
    doOnError { errorViewState -> ... }
    doOnLoadingChange { isLoading -> ... } 
}
```

## Within a `Lifecycle`
For observe within a `Lifecycle` you have 2 options:
1) Pass directly a `LifecycleOwner` with `observe` functions
  
   `observe( this /* Activity or Fragment */ ) { ... }`
2) Implement `ViewStateActivity` for your `Activity` or `ViewStateFragment` for your `Fragment`

   ```kotlin
   class MainActivity(): AppCompatActivity, ViewStateActivity {
       override fun onCreate( savedInstanceState: Bundle? ) {
           myViewModel.store.observe { 
               doOnError( ::showError )
           }
           myViewModel.store.observeData( ::updateUi )
       }
   }
   ```