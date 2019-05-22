An extension for *Android's Paging* is also available.

When using it, instad of `setData( T )`, you would call `setDataFactory( DataSource.Factory<Int, T> )`.

Here's an example:

```kotlin
// ViewModel
val carsDataFactory: DataSource.Factory<Int, Car> = myRepository.getCars()
val cars = ViewStateStore.from( 
    carsDataFactory, 
    /* optional */ pageSize = 30, 
    /* optional */ dropOnSame = true 
)

// Fragment
myViewModel.cars.observeData( adapter::submitList )
```

`PagedViewStateStore` also supports `lock` same as `ViewStateStore`