`ViewState.Error` is an *open class* so it can be extended with some custom implementations.

```kotlin
// Pass a CharSequence
class OOError( t: OutOfMemoryException ) : ViewState.Error( "Out of memory!" )

// Pass a StringRes without arguments
class NPError( t: NullPointerExeption ) : ViewState.Error( t, R.string.error_npe )

// Pass a StringRes with arguments
class ClassCastError( t: ClassCastException, original: Any, cast: KClass<*> ) : 
    ViewState.Error( t, R.string.error_class_cast_args, original::class.simpleName, cast.simpleName )
```

Then set your custom `ErrorStateGenerator`

```kotlin
ViewStateStoreConfig.errorStateGenerator = { throwable -> // this = ErrorStateFactory
    when ( throwable ) {
        is ClassCastException -> ClassCastErrro( throwable ) 
        is NullPointerException -> NPError( throwable )
        else -> /* this. */default // ViewState.Error default constructor is called
    }
}
```

`ErrorStateGenerator`s can also be merged by `plus` operator: consider using that for declare more *generators* in different modules, for handle *module specific Exceptions*:

```kotlin
val generator1: ErrorStateGenerator = { ... }
val generator2: ErrorStateGenerator = { ... }
val generator3: ErrorStateGenerator = { ... }

ViewStateStoreConfig.errorStateGenerator = generator1 + generator2 + generator3
```

Optionally you can define an `ErrorResolution` when creating the `ViewState.Error`.

`ViewState.Error.fromThrowable( throwable ) { tryAgain() }`

Example:
```kotlin
// CarsViewModel
    init {
        loadCars()
    }

    private fun loadCars() {
        cars.setLoading()
        viewModelScope.launch {
            runCatching { withContext( IO ) { getCars() } }
                .onSuccess( cars::setData )
                .onFailure { cars.setError( it, ::loadCars ) }
        }
    }
}

// CarsFragment
    override fun onActivityCreated( savedInstanceState: Bundle? ) {
        carsViewModel.cars.observe {
            ...
            doOnError( ::showError )
        }
    }

    fun showError( error: ViewState.Error ) {
        Snackbar.make( 
            coordinatorLayout,
            error.getMessage( requireContext() ),
            Snackbar.LENGTH_SHORT
        ).apply { 
            if ( error.hasResolution() )
                setAction( "Retry" ) { error.getResolution() } }
            show()
        }
    }
}
```