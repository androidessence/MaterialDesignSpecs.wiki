[lib](../../index.md) / [com.androidessence.materialdesignspecs](../index.md) / [MaterialPalettes](index.md) / [getColorsByLevel](./get-colors-by-level.md)

# getColorsByLevel

`@JvmStatic fun getColorsByLevel(colorLevel: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`): `[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<`[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`>`

Builds a list of color resources for a Material Design color palette of a specific color level.
NOTE: For accent levels, this will not return Brown, Grey, or Blue Grey.

### Parameters

`colorLevel` - The level of the colors to build the palette with.

### Exceptions

`IllegalAccessException` - The resource could not be accessed.

**Return**
The list of relevant color resources for the specific color level.

