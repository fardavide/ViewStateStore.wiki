An extension for *Android's Paging* is also available.

When using it, instad of `setData( T )`, you would call `setDataFactory( DataSource.Factory<Int, T> )`.

Here's an example:

```kotlin
// ViewModel
val car = PagedViewStateStore( pageSize = 40 )
val carDataFactory: DataSource.Factory<Int, Car> = myRepository.getCars()
car.setDataFactory( carDataFactory )

// Fragment
myViewModel.car.observeData( adapter::submitList )
```

`PagedViewStateStore` also supports `lock` same as `ViewStateStore`