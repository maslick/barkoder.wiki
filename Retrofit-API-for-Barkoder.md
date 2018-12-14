```kt
interface IBarkoderApi {
    @GET("items")
    fun getAllItems(): Observable<List<Item>>

    @GET("item/{id}")
    fun getItemWithId(@Path("id") id: Int): Observable<Item>

    @GET("barcode/{barcode}")
    fun getItemWithBarcode(@Path("barcode") barcode: String): Observable<Item>

    @POST("item")
    fun postItem(@Body item: Item): Observable<Response>

    @POST("items")
    fun postItems(@Body items: List<Item>): Observable<Response>

    @PUT("item")
    fun editItem(@Body item: Item): Observable<Response>

    @DELETE("item/{id}")
    fun deleteItemWithId(@Path("id") id: Int): Observable<Response>

    @DELETE("barcode/{barcode}")
    fun deleteItemWithBarcode(@Path("barcode") barcode: String): Observable<Response>
}
```

```kt
val interceptor = HttpLoggingInterceptor(HttpLoggingInterceptor.Logger { mess -> println(mess) })
    .setLevel(HttpLoggingInterceptor.Level.BODY)

val okHttpClient = OkHttpClient()
    .newBuilder()
    .addInterceptor(interceptor)
    .readTimeout(30, TimeUnit.SECONDS)
    .writeTimeout(30, TimeUnit.SECONDS)
    .build()


val retrofit = Retrofit.Builder()
    .baseUrl("https://barkoder-dev.herokuapp.com/")
    .client(okHttpClient)
    .addConverterFactory(GsonConverterFactory.create(GsonBuilder().setLenient().create()))
    .addCallAdapterFactory(RxJava2CallAdapterFactory.create())
    .build()

api = retrofit.create(IBarkoderApi::class.java)
```


```kt
data class Item(
    var id: Int? = null,
    var title: String? = null,
    var category: String? = null,
    var description: String? = null,
    var barcode: String? = null,
    var quantity: Int? = null
)

enum class Status { ERROR, OK }
data class Response(val status: Status, val errorMessage: String? = null)
```