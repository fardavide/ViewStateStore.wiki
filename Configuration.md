Use `ViewStateStoreConfig` for setup the library.
The available params are:
* `dropOnSame ( Boolean )`

   default is _false_
* `errorStateGenerator`

   default is `{ default }`

`ViewStateStoreConfig` also has an `invoke` function for being compatible with this pattern:
```kotlin
ViewStateStoreConfig {
    dropOnSame = true
    errorStateGenerator = appErrorStateGenerator + domainErrorStateGenerator
}
```