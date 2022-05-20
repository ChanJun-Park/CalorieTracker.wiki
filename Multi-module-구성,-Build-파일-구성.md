## Feature-Layered 전략

- Feature 별로 모듈을 분리하되, 각각의 Feature Module 에서 Clean Architecture 구조로 Layered 를 나눈다.
- 앱 전반적으로 사용될 수 있는 모듈은 따로 분리하기도 한다.

<img width="448" alt="스크린샷 2022-05-20 오후 9 30 45" src="https://user-images.githubusercontent.com/31771548/169528517-61c46a0b-0083-4d12-97a3-932c4872e404.png">

- app : 전체 앱 실행을 담당하는 모듈
- buildSrc : kotlin 으로 build 구성을 하기 위한 별도 모듈. 모듈 추가가 아니라 직접 디렉토리 파일 추가한 다음 build.gradle 파일 추가. 다른 gradle 파일에서 사용할 수 있는 코틀린 상수들을 정의할 수 있다.
- core : 앱 전체에서 사용될 수 있는 모듈
- core-ui : 앱 전체에서 공유되어 사용될 수 있는 ui 관련 코드 모듈
- feature1, 2, 3... : 각각의 Feature 별로 모듈 분리
  - data : Feature Module 안에서 Submodule 형태로 layer 분리
  - domain : Feature Module 안에서 Submodule 형태로 layer 분리
  - presentation : Feature Module 안에서 Submodule 형태로 layer 분리

## Build 파일 작성

- base-module.gradle : Presentation dependency 를 제외한 공통 dependency 포함
- compose-module.gradle : 다른 모듈들에서 공통적으로 포함되어야 하는 compose presentation dependency 들을 포함

각각의 모듈에서 아래와 같이 위의 공통 gradle 파일을 포함시킨다.

```kt
apply {
	from("$rootDir/base-module.gradle")
}

// 각 모듈에서 필요한 dependency 들은 아래와 같이 따로 명시
dependencies {
	"implementation"(project(Modules.core))  // 다른 모듈 포함시키는 방법
	"implementation"(project(Modules.trackerDomain))

	"implementation"(Retrofit.okHttp)
	"implementation"(Retrofit.retrofit)
	"implementation"(Retrofit.okHttpLoggingInterceptor)
	"implementation"(Retrofit.moshiConverter)

	"kapt"(Room.roomCompiler)
	"implementation"(Room.roomKtx)
	"implementation"(Room.roomRuntime)
}
```