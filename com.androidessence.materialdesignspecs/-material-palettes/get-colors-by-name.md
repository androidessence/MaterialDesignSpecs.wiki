[lib](../../index.md) / [com.androidessence.materialdesignspecs](../index.md) / [MaterialPalettes](index.md) / [getColorsByName](./get-colors-by-name.md)

# getColorsByName

`@JvmOverloads @JvmStatic fun getColorsByName(colorName: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, getAccents: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)` = true): `[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<`[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`>`

Builds a list of color resources for a Material Design color palette of a specific color.
NOTE: For Brown, Grey, or Blue Grey this will not return any accent colors.

### Parameters

`colorName` - The name of the color to build the palette for.

`getAccents` - A flag variable that will either fetch the accent level colors or not.

### Exceptions

`IllegalAccessException` - The resource could not be accessed.

**Return**
The list of relevant color resources for the specific color name.

