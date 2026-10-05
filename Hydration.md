Hydration can be assigned both through attributes and by assigning a handler for it, the latter being useful if you require mutating the hydration based on `ItemStack` attributes.

_Note: blocks just use the `WhenFilled` field of the `waterTightContainerProps` attribute to find out what liquid `Item` it would turn into_
<br/>
<br/>

## With Attributes
Inside of the attributes you simple have to define a `hydration` field with a `integer` value (for example `"attributes": { "hydration": 10 }`)
<br/>
<br/>
$${\color{red}\text{Warning: This is a top level attribute, do not try to put this inside the nutrient properties!}}$$
<br/>
<br/>
## With dedicated patch file
You can add your own dedicated [hod.addblockhydration.json](https://github.com/Chronolegionnaire/HydrateOrDiedrate/blob/master/HydrateOrDiedrate/assets/hydrateordiedrate/config/hod.addblockhydration.json) and [hod.additemhydration.json](https://github.com/Chronolegionnaire/HydrateOrDiedrate/blob/master/HydrateOrDiedrate/assets/hydrateordiedrate/config/hod.additemhydration.json) file in the same location as HoD and it will merge those.

_Note: BlockHydration does not refer to drinking from a block, it simply refers the collectible being a block. Drinking from blocks simply looks at what liquid a container would get filled with on interaction_
<br/>
<br/>
## With Code
In the event that you have an `Item` which should have a different `hydration` depending on `ItemStack` attributes you can make use of [`HydrationManager.RegisterHydrationEvaluator`](https://github.com/Chronolegionnaire/HydrateOrDiedrate/blob/master/HydrateOrDiedrate/src/Hydration/HydrationManager.cs#L13) to define custom logic which will be used for calculating the hydration.
<br/>
### Example
Imagine we want to make a `specialwater` that has a custom `WaterQuality` attribute that decides how good the water is. You could do something like this:
```csharp
const float WaterQualityHydrationRatio = 5;

HydrationManager.RegisterHydrationEvaluator(new AssetLocation("testmod", "specialwater"), (itemStack) =>
{
    if(itemStack.Attributes is null) return 0f;

    var waterQuality = itemStack.Attributes.GetFloat("WaterQuality");
    return waterQuality * WaterQualityHydrationRatio;
});
```

_Note: this does not support wildcards and will throw if you attempt to do so anyway_