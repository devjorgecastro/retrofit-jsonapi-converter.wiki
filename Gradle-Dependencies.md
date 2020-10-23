# Gradle Dependencies

- implementation('com.squareup.okhttp3:okhttp:4.9.0')
- testImplementation("com.squareup.okhttp3:mockwebserver:4.9.0")

⚠️ Versions of **okhttp** and **mockwebserver** must be the same otherwise when executing the Test where mockwebserver is used
the following error will be presented:

```kotlin
java.lang.NoSuchFieldError: okHttpName
```