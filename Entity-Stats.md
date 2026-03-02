HoD adds a few new Entity Stats that can be used from traits/classes or code to affect HoD mechanics.

## Thirst Rate Multiplier
Identifier: `HoD:ThirstRateMul`<br/>
BlendType: `EnumStatBlendType.WeightedSum`

## Cooling Multiplier
Identifier: `HoD:CoolingMul`<br/>
BlendType: `EnumStatBlendType.WeightedSum`

## Example

Lets say you want to make a trait that makes the player not need to drink, well then you would need to subtract 1 (stats start at 1 so by subtracting 1 it becomes a multiplier of 0):
```json
{
    "code": "nowaterneeded",
    "type": "positive",
    "attributes": {
        "HoD:ThirstRateMul": -1
    }
}
```

**_Note: Realistically you might want to do something like -100 instead to prevent other traits that increase this value from interfering (HoD clamps the final result so it never actually becomes negative)_**