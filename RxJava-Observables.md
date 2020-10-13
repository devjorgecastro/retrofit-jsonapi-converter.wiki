**Retrofit JsonApi Converter** supports observer types: Observable and Single
# Usage example
:warning:Note: add the `@JsonApiMethod` annotation to each method that responds with jsonapi format
```kotlin
interface TestApi {

    @JsonApiMethod
    @GET("PATH_URL")
    fun getArticles(): Observable<List<Article>>
    
    @JsonApiMethod
    @GET("PATH_URL/{id}")
    fun getArticle(@Path("id") id: Int): Single<Article>
}
```

### Make the request
```kotlin
val dataApi = getRetrofitApi()
dataApi.getArticles()
    .subscribeOn(Schedulers.io())
    .observeOn(AndroidSchedulers.mainThread())
    .subscribe({
        // List<Article>
    }, {
        // Code for Error
    })
    
dataApi.getArticle(1)
    .subscribeOn(Schedulers.io())
    .observeOn(AndroidSchedulers.mainThread())
    .subscribe({
        // Article
    }, {
        // Code for Error
    })
```

### Catch JsonApi Errors
```kotlin
val dataApi = getRetrofitApi()
dataApi.getDataWithObservableError()
    .subscribeOn(Schedulers.io())
    .observeOn(AndroidSchedulers.mainThread())
    .subscribe({
        // Success
    }, {
        if (it is JsonApiResponseException) { // Exception type for JsonApi errors
            val errorData = it.data // List of errors with data attribute.
        }
    })
```