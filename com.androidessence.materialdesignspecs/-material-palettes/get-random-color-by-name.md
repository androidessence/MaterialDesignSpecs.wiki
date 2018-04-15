[lib](../../index.md) / [com.androidessence.materialdesignspecs](../index.md) / [MaterialPalettes](index.md) / [getRandomColorByName](./get-random-color-by-name.md)

# getRandomColorByName

`@JvmOverloads @JvmStatic fun getRandomColorByName(colorName: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, useAccents: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)` = true): `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`?`

Retrieves a random material design color for the given shade.

### Parameters

`colorName` - The name of the color to get a shade for.

`useAccents` - Whether or not to include accent shades in the random selection.

### Exceptions

`IllegalAccessException` - If a resource cannot be accessed.

**Return**
A color resource for a randomly generated shade of the specified color.

