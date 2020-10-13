### Setting up the dependency
Add retrofit-jsonapi-converter as Gradle build dependency.
```gradle
repositories {
  mavenCentral()
  google()
}

dependencies {
  implementation 'tech.jorgecastro:retrofit-jsonapi-converter:LAST_VERSION'
}
```

# Basic setup
add the following lines when creating the retrofit instance:
* **addConverterFactory(JsonApiConverterFactory())**
* **addCallAdapterFactory(JsonApiCallAdapterFactory.create())**
```kotlin
Retrofit.Builder()
  .baseUrl(baseUrl)
  .client(httpClient)
  .addConverterFactory(JsonApiConverterFactory())
  .addCallAdapterFactory(JsonApiCallAdapterFactory.create())
  .build()
```

# Retrofit setup with Moshi and Rxjava
Adding **MoshiConverterFactory** and **RxJava2CallAdapterFactory**. </br>
:warning:Note: In the case of RxJava, it is not necessary to add **RxJava2CallAdapterFactory** when the responses are of the JsonApi type (annotated with **@JsonApiMethod**). Retrofit JsonApi Converter allows working with Observable and Single responses.
```kotlin
val moshi = 
  Moshi.Builder()
    .add(KotlinJsonAdapterFactory())
    .build()
            
Retrofit.Builder()
  .baseUrl(baseUrl)
  .client(httpClient)
  .addConverterFactory(JsonApiConverterFactory())
  .addConverterFactory(MoshiConverterFactory.create(moshi))
  .addCallAdapterFactory(JsonApiCallAdapterFactory.create())
  .addCallAdapterFactory(RxJava2CallAdapterFactory.create())
  .build()
```