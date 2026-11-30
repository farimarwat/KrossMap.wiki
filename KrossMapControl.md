# 🔘 `KrossMapControl`

Buttons drawn **natively** in the bottom-end corner of the map, passed in `KrossMap(controls = …)`.

- **iOS:** UIKit buttons with SF Symbols — Liquid Glass on iOS 26+, system blur material on earlier versions.
- **Android:** Material 3 buttons in your app's `MaterialTheme` colors.

---

## 🔹 Controls

| Control | What it does |
|---|---|
| `KrossMapControl.MyLocation` | Centers the camera on the device, requesting a fresh fix. |
| `KrossMapControl.Toggle3D` | Switches between 2D and a 45° tilted view; shows "3D" or "2D". |
| `KrossMapControl.Follow` | Starts/stops following: location updates plus camera follow with heading. Highlighted while on. |
| `KrossMapControl.Custom(...)` | Your own button. |

### Custom

| Parameter | Type | Default | Description |
|---|---|---|---|
| `id` | `String` | — | Stable identifier. |
| `iosSymbol` | `String` | — | SF Symbol name used on iOS, e.g. `"square.3.layers.3d"`. |
| `icon` | `ImageVector` | — | Icon used on Android. |
| `contentDescription` | `String` | — | Accessibility label on both platforms. |
| `isActive` | `Boolean` | `false` | Shows the button highlighted. |
| `onClick` | `() -> Unit` | — | Called on tap. |

---

## ✅ Usage Example

```kotlin
KrossMap(
    cameraPositionState = camera,
    locationState = location,
    controls = listOf(
        KrossMapControl.Custom(
            id = "layers",
            iosSymbol = "square.3.layers.3d",
            icon = Icons.Default.Layers,
            contentDescription = "Map type",
            isActive = mapType != KrossMapType.Normal,
            onClick = { mapType = nextType(mapType) },
        ),
        KrossMapControl.MyLocation,
        KrossMapControl.Toggle3D,
        KrossMapControl.Follow,
    ),
)
```
