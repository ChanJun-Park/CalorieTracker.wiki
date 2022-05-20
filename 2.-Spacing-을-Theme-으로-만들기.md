## CompositionLocalProvider 를 통해 Theme 추가

CompositionLocalProvider 를 통해 Compose Tree 전체에서 접근할 수 있는 객체를 지정할 수 있다. 이를 활용하여 앱 전반에서 공통적으로 활용할 Spacing 상수들을 Theme 로 적용할 수 있다.

```kt
data class Dimensions(
	val default: Dp = 0.dp,
	val spaceExtraSmall: Dp = 4.dp,
	val spaceSmall: Dp = 8.dp,
	val spaceMedium: Dp = 16.dp,
	val spaceLarge: Dp = 32.dp,
	val spaceExtraLarge: Dp = 64.dp
)

val LocalSpacing = compositionLocalOf { Dimensions() }
```

이렇게 Spacing 값들을 정의해두고

```kt
@Composable
fun CaloryTrackerTheme(darkTheme: Boolean = isSystemInDarkTheme(), content: @Composable() () -> Unit) {
    val colors = if (darkTheme) {
        DarkColorPalette
    } else {
        LightColorPalette
    }
    CompositionLocalProvider(LocalSpacing provides Dimensions()) {
        MaterialTheme(
            colors = colors,
            typography = Typography,
            shapes = Shapes,
            content = content
        )
    }
}
```

MaterialTheme 을 정의하는 곳에서 CompositionLocalProvider 를 통해 하위 Compose Tree 영역에 Dimensions 객체를 전달하여 사용한다.