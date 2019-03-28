`ViewState.Error` is an *open class* so it can be extended with some custom implementations.

```kotlin
class ClassCastError( t: ClassCastException ): ViewState.Error( t ) {
    override val customMessageRes get() = R.string.error_class_cast
}
class NPError( t: NullPointerExeption ): ViewState.Error( t ) {
    override val customMessageRes get() = R.string.error_npe
}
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
