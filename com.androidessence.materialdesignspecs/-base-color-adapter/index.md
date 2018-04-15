[lib](../../index.md) / [com.androidessence.materialdesignspecs](../index.md) / [BaseColorAdapter](./index.md)

# BaseColorAdapter

`abstract class BaseColorAdapter : Adapter<`[`BaseColorViewHolder`](-base-color-view-holder/index.md)`>`

Base adapter class for displaying colors in a RecyclerView.

Created by adam.mcneilly on 5/17/17.

### Types

| Name | Summary |
|---|---|
| [BaseColorViewHolder](-base-color-view-holder/index.md) | `abstract inner class BaseColorViewHolder : ViewHolder, `[`OnClickListener`](https://developer.android.com/reference/android/view/View/OnClickListener.html)<br>Base ViewHolder for a color adapter. |

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `BaseColorAdapter(listener: `[`OnColorSelectedListener`](../-color-dialog/-on-color-selected-listener/index.md)`, colors: `[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<`[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`>)`<br>`BaseColorAdapter(listener: `[`OnColorSelectedListener`](../-color-dialog/-on-color-selected-listener/index.md)`, colors: `[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<`[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`>, selectedPosition: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`)``BaseColorAdapter(onColorSelectedListener: `[`OnColorSelectedListener`](../-color-dialog/-on-color-selected-listener/index.md)`?)`<br>Base adapter class for displaying colors in a RecyclerView. |

### Properties

| Name | Summary |
|---|---|
| [colors](colors.md) | `var colors: `[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<`[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`>` |
| [onColorSelectedListener](on-color-selected-listener.md) | `var onColorSelectedListener: `[`OnColorSelectedListener`](../-color-dialog/-on-color-selected-listener/index.md)`?` |
| [selectedPosition](selected-position.md) | `var selectedPosition: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |

### Functions

| Name | Summary |
|---|---|
| [getItemCount](get-item-count.md) | `open fun getItemCount(): `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [getRVItemLayout](get-r-v-item-layout.md) | `abstract fun getRVItemLayout(): `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)<br>Abstract method that retrieves the item layout for a row in the RecyclerView. |
| [getViewHolder](get-view-holder.md) | `abstract fun getViewHolder(view: `[`View`](https://developer.android.com/reference/android/view/View.html)`): `[`BaseColorViewHolder`](-base-color-view-holder/index.md)<br>Abstract method for the ViewHolder used by this adapter. |
| [onBindViewHolder](on-bind-view-holder.md) | `open fun onBindViewHolder(holder: `[`BaseColorViewHolder`](-base-color-view-holder/index.md)`, position: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onCreateViewHolder](on-create-view-holder.md) | `open fun onCreateViewHolder(parent: `[`ViewGroup`](https://developer.android.com/reference/android/view/ViewGroup.html)`, viewType: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`): `[`BaseColorViewHolder`](-base-color-view-holder/index.md) |

### Inheritors

| Name | Summary |
|---|---|
| [CircleColorAdapter](../-circle-color-adapter/index.md) | `class CircleColorAdapter : `[`BaseColorAdapter`](./index.md)<br>Adapter that displays a bunch of circular color choices. |
| [SquareColorAdapter](../-square-color-adapter/index.md) | `class SquareColorAdapter : `[`BaseColorAdapter`](./index.md)<br>Adapter that displays a bunch of square color choices. |
