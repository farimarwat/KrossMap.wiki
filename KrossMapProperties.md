# ⚙️ `KrossMapProperties`

Display and gesture settings. Every field has a default; changes apply immediately.

| Property | Type | Default | Description |
|---|---|---|---|
| `showTraffic` | `Boolean` | `false` | Live traffic. |
| `showCompass` | `Boolean` | `true` | Compass when the map is rotated. |
| `showBuildings` | `Boolean` | `true` | 3D buildings where available. |
| `showPointOfInterest` | `Boolean` | `true` | Shops, schools, etc. (both platforms). |
| `enableRotationGesture` | `Boolean` | `true` | Rotate with two fingers. |
| `enableTiltGesture` | `Boolean` | `true` | Tilt with two fingers. |
| `enableScrollGesture` | `Boolean` | `true` | Pan. |
| `mapType` | `KrossMapType` | `Normal` | Normal, Satellite, Hybrid, Terrain (Android only). See [[Enums]]. |
| `minZoom` | `Float?` | `null` | Lowest zoom the user can reach. |
| `maxZoom` | `Float?` | `null` | Highest zoom the user can reach. |
| `showMyLocation` | `Boolean` | `false` | The platform's location dot (needs permission). |
| `colorScheme` | `KrossMapColorScheme` | `System` | Light, Dark, or follow the system. See [[Enums]]. |
| `androidMapStyleJson` | `String?` | `null` | A Google Maps style JSON (Android). Replaces the built-in dark and POI styles. |
| `iosPointOfInterestCategories` | `Set<String>?` | `null` | iOS only: show only these MapKit categories, e.g. `"MKPOICategoryRestaurant"`. |

---

## ✅ Usage Example

```kotlin
KrossMap(
    cameraPositionState = camera,
    properties = KrossMapProperties(
        mapType = KrossMapType.Hybrid,
        colorScheme = KrossMapColorScheme.Dark,
        showTraffic = true,
        minZoom = 5f,
        maxZoom = 19f,
        showMyLocation = true,
        iosPointOfInterestCategories = setOf("MKPOICategoryRestaurant", "MKPOICategoryCafe"),
    ),
)
```

`KrossMapPropertiesDefaults.defaults()` is the same as `KrossMapProperties()`.
