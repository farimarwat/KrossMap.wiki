# 📍 `KrossCoordinate`

A geographical point with an optional bearing.

| Property | Type | Default | Description |
|---|---|---|---|
| `latitude` | `Double` | — | Latitude in degrees. |
| `longitude` | `Double` | — | Longitude in degrees. |
| `bearing` | `Float` | `0f` | Direction in degrees clockwise from north. `KrossLocationState.currentLocation` sets it to the direction of travel. |

All properties are `val`; use `copy()` to change one.

```kotlin
val shop = KrossCoordinate(latitude = 32.6037, longitude = 70.9217)
val heading = location.currentLocation?.bearing ?: 0f
```

### Utility

`calculateBearing(start, end): Float` — the bearing from one coordinate to another, 0–360°.
