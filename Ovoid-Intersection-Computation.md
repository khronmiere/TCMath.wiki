#### Description
Calculates the intersection point of a direction vector with an **ovoid (elliptical)** path. This is useful for movement prediction, AI navigation, and physics-based interactions.

### `VComputeOvoidIntersection` (Blueprint and C++)

#### Description
A Blueprint-exposed function that computes the intersection of an ovoid path and a given direction vector.

#### Blueprint Function Signature
```cpp
// Specialization for FVector
UFUNCTION(BlueprintPure, Category = "TC|Math|Ovoid")
static FVector VComputeOvoidIntersection(
	const FOvoidPathData& OvoidData,
	const FVector& ForwardVector);

// Specialization for FVector2D
UFUNCTION(BlueprintPure, Category = "TC|Math|Ovoid")
static FVector2D V2DComputeOvoidIntersection(
	const FOvoidPathData& OvoidData,
	const FVector2D& ForwardVector);
```

#### Parameters
- `OvoidData` (`FOvoidPathData`) - Defines the ovoid properties (center, radii).
- `ForwardVector` - The direction vector.

#### Returns
- The intersection point.

#### Example Blueprint Usage
1. Define an **OvoidPathData** struct in Blueprint.
2. Use **VComputeOvoidIntersection** to determine where an object will intersect the ovoid.
3. Debug the result using `DrawDebugOvoid`.

#### Usage Example (C++)
```cpp
FVector IntersectionPoint = VComputeOvoidIntersection(OvoidData, ForwardVector);
FVector2D Intersection2D = V2DComputeOvoidIntersection(OvoidData, ForwardVector2D);
```

---

## 📌 Debug Utilities

### `DrawDebugOvoid`

#### Description
Visualizes the ovoid path in the world for debugging purposes.
The same function can be used in both C++ and Blueprint environments.

#### Function Signature
```cpp
UFUNCTION(BlueprintCallable, Category = "TC|Math|Ovoid", meta = (DevelopmentOnly))
void DrawDebugOvoid(
    const UObject* WorldContextObject,
    const FOvoidPathData& OvoidData,
    const FVector& Intersection,
    float DebugDuration,
    FColor PathColor,
    FColor IntersectionColor
);
```

#### Parameters
- `WorldContextObject` - The context for retrieving the world.
- `OvoidData` - Defines the ovoid shape.
- `Intersection` - The computed intersection point.
- `DebugDuration` - How long the debug visualization should remain.
- `PathColor` - The color of the ovoid path.
- `IntersectionColor` - The color of the intersection point.

#### Example Usage (C++)
```cpp
DrawDebugOvoid(World, OvoidData, IntersectionPoint, 5.0f, FColor::Blue, FColor::Red);
```

---