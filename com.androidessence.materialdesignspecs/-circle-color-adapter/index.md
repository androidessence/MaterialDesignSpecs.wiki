[lib](../../index.md) / [com.androidessence.materialdesignspecs](../index.md) / [CircleColorAdapter](./index.md)

# CircleColorAdapter

`class CircleColorAdapter : `[`BaseColorAdapter`](../-base-color-adapter/index.md)

Adapter that displays a bunch of circular color choices.

Created by ankitagrawal on 5/15/17.

### Types

| Name | Summary |
|---|---|
| [CircleColorViewHolder](-circle-color-view-holder/index.md) | `inner class CircleColorViewHolder : `[`BaseColorViewHolder`](../-base-color-adapter/-base-color-view-holder/index.md) |

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `CircleColorAdapter(listener: `[`OnColorSelectedListener`](../-color-dialog/-on-color-selected-listener/index.md)`)`<br>`CircleColorAdapter(colors: `[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<`[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`>, listener: `[`OnColorSelectedListener`](../-color-dialog/-on-color-selected-listener/index.md)`)`<br>`CircleColorAdapter(colors: `[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<`[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`>, listener: `[`OnColorSelectedListener`](../-color-dialog/-on-color-selected-listener/index.md)`, selectedPos: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`)` |

### Inherited Properties

| Name | Summary |
|---|---|
| [colors](../-base-color-adapter/colors.md) | `var colors: `[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<`[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`>` |
| [onColorSelectedListener](../-base-color-adapter/on-color-selected-listener.md) | `var onColorSelectedListener: `[`OnColorSelectedListener`](../-color-dialog/-on-color-selected-listener/index.md)`?` |
| [selectedPosition](../-base-color-adapter/selected-position.md) | `var selectedPosition: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |

### Functions

| Name | Summary |
|---|---|
| [getRVItemLayout](get-r-v-item-layout.md) | `fun getRVItemLayout(): `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)<br>Abstract method that retrieves the item layout for a row in the RecyclerView. |
| [getViewHolder](get-view-holder.md) | `fun getViewHolder(view: `[`View`](https://developer.android.com/reference/android/view/View.html)`): `[`BaseColorViewHolder`](../-base-color-adapter/-base-color-view-holder/index.md)<br>Abstract method for the ViewHolder used by this adapter. |

### Inherited Functions

| Name | Summary |
|---|---|
| [getItemCount](../-base-color-adapter/get-item-count.md) | `open fun getItemCount(): `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [onBindViewHolder](../-base-color-adapter/on-bind-view-holder.md) | `open fun onBindViewHolder(holder: `[`BaseColorViewHolder`](../-base-color-adapter/-base-color-view-holder/index.md)`, position: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onCreateViewHolder](../-base-color-adapter/on-create-view-holder.md) | `open fun onCreateViewHolder(parent: `[`ViewGroup`](https://developer.android.com/reference/android/view/ViewGroup.html)`, viewType: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`): `[`BaseColorViewHolder`](../-base-color-adapter/-base-color-view-holder/index.md) |
