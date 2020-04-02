### Sample
The [sample](https://github.com/shynline/VerticalCardSwipe/tree/master/sample) demonestrates all the usages of this view.

### Basic usage
You need an adapter extending `VerticalCardAdapter<T, V>`.

-`T` is the class representing your data model

-`V` is the ViewHolder class extending RecyclerView's ViewHolder

It looks like this:

```
class SpecialAdapter(private val context: Context) :
                      VerticalCardAdapter<ItemModelView, ViewHolder>() {

    override fun createItemView(parent: ViewGroup): View {
        return LayoutInflater.from(parent.context).inflate(R.layout.pagercell, parent, false)
    }

    override fun createViewHolder(itemView: View): ViewHolder {
        return ViewHolder(itemView, context)
    }

    override fun onUpdateViewHolder(holder: ViewHolder, position: Int) {
        ...
    }

    override fun onViewExpired(holder: ViewHolder, position: Int) {
        super.onViewExpired(holder, position)
        ...
    }

    override fun onBindViewHolder(holder: ViewHolder, position: Int) {
        ...
    }

}
```

and the view should be initialized by the `initialize` method.

`verticalCardSwipe.initialize(adapter)`

the `initialize` method accepts a few more optional arguments as well.