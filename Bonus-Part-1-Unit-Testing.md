## mockk

mock 객체를 쉽게 만들어주는 라이브러리. 다음과 같이 의존성 추가

```kotlin
private const val mockkVersion = "1.10.0"
const val mockk = "io.mockk:mockk:$mockkVersion"
const val mockkAndroid = "io.mockk:mockk-android:$mockkVersion"
```

```kt
class CalculateMealNutrientsTest {

	private lateinit var calculateMealNutrients: CalculateMealNutrients
	private lateinit var preferences: Preferences

	@Before
	fun setup() {
		// 이런 식으로 mockk 객체 생성 가능
		preferences = mockk(relaxed = true)

		// 특정 메소드 호출시 임시로 반환하는 값 정의 가능
		every { preferences.loadUserInfo() } returns UserInfo(
			gender = Gender.Male,
			age = 29,
			weight = 70f,
			height = 172,
			goalType = GoalType.LoseWeight,
			activityLevel = ActivityLevel.Low,
			carbRatio = 0.4f,
			proteinRatio = 0.3f,
			fatRatio = 0.3f
		)

		calculateMealNutrients = CalculateMealNutrients(preferences)
	}

	@Test
	fun `CalculateMealNutrients calculate breakfast calories properly`() {
		val trackedFoods = (1..30).map {
			TrackedFood(
				name = "name",
				carbs = Random.nextInt(500),
				protein = Random.nextInt(500),
				fat = Random.nextInt(500),
				imageUrl = null,
				mealType = MealType.fromString(
					listOf("breakfast", "lunch", "dinner", "snack").random()
				),
				amount = Random.nextInt(2000),
				date = LocalDate.now(),
				calories = Random.nextInt(2000)
			)
		}

		val result = calculateMealNutrients(trackedFoods)

		val breakfastCalories = result.mealNutrients.values
			.filter {
				it.mealType is MealType.Breakfast
			}.sumOf {
				it.calories
			}

		val expectedCalories = trackedFoods
			.filter {
				it.mealType is MealType.Breakfast
			}.sumOf {
				it.calories
			}

		assertThat(breakfastCalories).isEqualTo(expectedCalories)
	}

	@Test
	fun `Carbs for dinner properly calculated`() {
		val trackedFoods = (1..30).map {
			TrackedFood(
				name = "name",
				carbs = Random.nextInt(500),
				protein = Random.nextInt(500),
				fat = Random.nextInt(500),
				imageUrl = null,
				mealType = MealType.fromString(
					listOf("breakfast", "lunch", "dinner", "snack").random()
				),
				amount = Random.nextInt(2000),
				date = LocalDate.now(),
				calories = Random.nextInt(2000)
			)
		}

		val result = calculateMealNutrients(trackedFoods)

		val dinnerCarbs = result.mealNutrients.values
			.filter {
				it.mealType is MealType.Dinner
			}.sumOf {
				it.carbs
			}

		val expectedCarbs = trackedFoods
			.filter {
				it.mealType is MealType.Dinner
			}.sumOf {
				it.carbs
			}

		assertThat(dinnerCarbs).isEqualTo(expectedCarbs)
	}

}
```