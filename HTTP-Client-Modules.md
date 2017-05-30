**Gradle (Apache):** ```compile group: "org.http4k", name: "http4k-client-apache", version: "1.25.1"```
**Gradle (OkHttp):** ```compile group: "org.http4k", name: "http4k-client-okhttp", version: "1.25.1"```

Supported HTTP client adapter APIs are wrapped to provide an `HttpHandler` interface in 1 LOC:

```kotlin
val client = ApacheClient()
val request = Request(Method.GET, "http://httpbin.org/get").query("location", "John Doe")
val response = client(request)
println(response.status)
println(response.bodyString())
```

Alteratively, all client adapter modules allow for custom configuration of the relevant Client configuration.
