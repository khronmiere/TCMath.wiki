### `ExponentialDecayInterp`

#### Description
Performs an exponential decay-based interpolation between two values. Unlike standard linear interpolation, this function ensures a smooth and natural decay toward the target over time.

#### Template Signature
```cpp
template<typename T>
T ExponentialDecayInterp(
    const T& Current,
    const T& Target,
    float DeltaTime,
    float InterpSpeed
);
```

#### Parameters
- `Current` (`T`) - The current value.
- `Target` (`T`) - The target value to interpolate toward.
- `DeltaTime` (`float`) - The frame time step.
- `InterpSpeed` (`float`) - The speed factor controlling how fast the value approaches the target.

#### Returns
- `T` - The interpolated value after applying exponential decay.

#### Usage Example (C++)
```cpp
float SmoothedValue = ExponentialDecayInterp(CurrentValue, TargetValue, DeltaTime, 5.0f);
FVector SmoothedVector = ExponentialDecayInterp(CurrentLocation, TargetLocation, DeltaTime, 3.0f);
```

---

### `ExponentialDecayInterpBp` (Blueprint)

#### Description
A Blueprint-exposed version of `ExponentialDecayInterp`, allowing smooth exponential decay interpolation in Blueprints.

#### Blueprint Function Signature
```cpp
/** Smooth follow for float */
UFUNCTION(BlueprintPure, Category = "TC|Math|Interpolation")
static float FExponentialDecayInterp(float Current, float Target, float DeltaTime, float FollowSpeed);

/** Smooth follow for FVector */
UFUNCTION(BlueprintPure, Category = "TC|Math|Interpolation")
static FVector VExponentialDecayInterp(const FVector& Current, const FVector& Target, float DeltaTime, float FollowSpeed);

/** Smooth follow for FVector2D */
UFUNCTION(BlueprintPure, Category = "TC|Math|Interpolation")
static FVector2D V2DExponentialDecayInterp(const FVector2D& Current, const FVector2D& Target, float DeltaTime, float FollowSpeed);
	
/** Smooth follow for FRotator */
UFUNCTION(BlueprintPure, Category = "TC|Math|Interpolation")
static FRotator RExponentialDecayInterp(const FRotator& Current, const FRotator& Target, float DeltaTime, float FollowSpeed);
```

#### Parameters
- `Current` - The current value.
- `Target` - The desired value.
- `DeltaTime` (`float`) - Time step.
- `InterpSpeed` (`float`) - Controls the speed of interpolation.

#### Returns
- The next interpolated step value.

#### Example Blueprint Usage
1. Call **FExponentialDecayInterp** in a Blueprint event.
2. Use it to interpolate between a player's speed smoothly in a framerate indenpendent fashion.