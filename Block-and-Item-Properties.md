## Property Construction
For blocks, use `AbstractBlock.Properties`. A properties object is constructed using `AbstractBlock.Properties#of` passing a `Material` constant.

For items, use `Item.Properties`, which uses a public constructor. For both, properties are set by method chaining setters.
### Food Properties
Food properties can be set using `Item.Properties#food` passing a `Food` object. This can be build using `Food.Builder` with a public constructor, and all the food properties are set by method chaining. Once all properties are set, `Food.Builder#build` returns a `Food` object.
### Item Groups