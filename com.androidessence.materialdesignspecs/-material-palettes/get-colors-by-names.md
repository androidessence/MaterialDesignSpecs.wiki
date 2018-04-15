[lib](../../index.md) / [com.androidessence.materialdesignspecs](../index.md) / [MaterialPalettes](index.md) / [getColorsByNames](./get-colors-by-names.md)

# getColorsByNames

`@JvmOverloads @JvmStatic fun getColorsByNames(colorNames: `[`Array`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)`<`[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`>?, getAccents: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)` = true): `[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<`[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`>`

Retrieves a list of colors for multiple color names.

### Parameters

`colorNames` - The names of the colors to return.

`getAccents` - A flag variable that will either fetch the accent level colors or not.

### Exceptions

`IllegalAccessException` - Thrown if any resources cannot be accessed.

**Return**
An array list of color resources for each of the colors given.

