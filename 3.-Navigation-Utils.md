## UiEvent

ViewModel 에서 Ui 쪽으로 이벤트를 전달하고 싶은 경우 사용하는 클래스이다. 계속해서 보여져야 할 State 가 아니라 One Shot 이벤트를 구현할때 사용한다.

```kt
sealed class UiEvent {
	data class Navigate(val route: String) : UiEvent()
	object NavigateUp : UiEvent()
}
```

## Compose Navigation

NavHost 라는 Composable 에 Navigation 의 Destination 이 될 수 있는 화면들을 composable 함수로 정의한다. 각각의 화면들은 route 라는 String 으로 identify 할 수 있다. 각 화면들의 Route String 을 상수들로 정의하여 사용한다.

```kt
object Route {
	const val WELCOME = "welcome"
	const val AGE = "age"
	const val GENDER = "gender"
	const val HEIGHT = "height"
	const val WEIGHT = "weight"
	const val NUTRIENT_GOAL = "nutrient_goal"
	const val ACTIVITY = "activity"
	const val GOAL = "goal"

	const val TRACKER_OVERVIEW = "tracker_overview"
	const val SEARCH = "search"
}
```

```kt
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            CaloryTrackerTheme {
                val navController = rememberNavController()
                NavHost(
                    navController = navController,
                    startDestination = Route.WELCOME
                ) {
                    composable(Route.WELCOME) {
                        WelcomeScreen(onNavigate = navController::navigate) // UiEvent 를 이용하여 바로 Navigate 할 수 있는 확장 함수를 정의함
                    }
                    composable(Route.AGE) {

                    }
                    composable(Route.GENDER) {

                    }
                    composable(Route.HEIGHT) {

                    }
                    composable(Route.WEIGHT) {

                    }
                    composable(Route.NUTRIENT_GOAL) {

                    }
                    composable(Route.ACTIVITY) {

                    }
                    composable(Route.GOAL) {

                    }

                    composable(Route.TRACKER_OVERVIEW) {

                    }
                    composable(Route.SEARCH) {

                    }
                }
            }
        }
    }
}
```