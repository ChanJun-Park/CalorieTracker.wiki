## MockWebServer

유닛 테스트에서 네트워크 api 호출을 빠르게 테스트해보고 싶을때 사용할 수 있음. 실제 웹서버를 이용한 테스트는 시간도 많이 걸리고, 네트워크 환경 등에 영향을 받아 테스트 코드가 Flaky 해질 수 있음.

의존성

```kt
private const val mockkVersion = "1.10.0"
const val mockk = "io.mockk:mockk:$mockkVersion"
const val mockkAndroid = "io.mockk:mockk-android:$mockkVersion"

private const val mockWebServerVersion = "4.9.3"
const val mockWebServer = "com.squareup.okhttp3:mockwebserver:$mockWebServerVersion"
```

```kt
class TrackerRepositoryImplTest {

	private lateinit var repository: TrackerRepositoryImpl
	private lateinit var mockWebServer: MockWebServer
	private lateinit var okHttpClient: OkHttpClient
	private lateinit var api: OpenFoodApi

	@Before
	fun setUp() {
		mockWebServer = MockWebServer()
		okHttpClient = OkHttpClient.Builder()
			.writeTimeout(1, TimeUnit.SECONDS)
			.readTimeout(1, TimeUnit.SECONDS)
			.connectTimeout(1, TimeUnit.SECONDS)
			.build()
		api = Retrofit.Builder()
			.addConverterFactory(MoshiConverterFactory.create())
			.client(okHttpClient)
			.baseUrl(mockWebServer.url("/"))
			.build()
			.create()

		repository = TrackerRepositoryImpl(
			dao = mockk(relaxed = true),
			api = api
		)
	}

	@After
	fun tearDown() {
		mockWebServer.shutdown()
	}

	@Test
	fun `Search foods, valid response, return results`() = runBlocking {
		mockWebServer.enqueue(
			MockResponse()
				.setResponseCode(200)
				.setBody(validFoodResponse)
		)

		val result = repository.searchFood("banana", 1, 40)

		assertThat(result.isSuccess).isTrue()
	}
...
}
```