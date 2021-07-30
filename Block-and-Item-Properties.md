## Property Construction
For blocks, use `AbstractBlock.Properties`. A properties object is constructed using `AbstractBlock.Properties#of` passing a `Material` constant.

For items, use `Item.Properties`, which uses a public constructor. For both, properties are set by method chaining setters.
### Food Properties
Food properties can be set using `Item.Properties#food` passing a `Food` object. This can be build using `Food.Builder` with a public constructor, and all the food properties are set by method chaining. Once all properties are set, `Food.Builder#build` returns a `Food` object.
### Item Groups
The creative tab in which an item appears is set using `Item.Properties#tab` passing an `ItemGroup`. Various vanilla item groups are available as constants in the `ItemGroup` class, and custom tabs can be made by building an `ItemGroup` constant:
```
public static final ItemGroup TAB_CUSTOM_ITEMS = new ItemGroup("custom_items") {
    @Override
    public ItemStack makeIcon() {
        return new ItemStack(itemProvider);
    }
};
```
`itemProvider` is either a `Block` or `Item` object which gives the block or item used as the icon for the creative tab.