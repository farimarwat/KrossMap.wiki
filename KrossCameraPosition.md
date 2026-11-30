# 📐 `KrossCameraPosition`

Where the camera is. Returned by `KrossCameraPositionState.position` and `onCameraIdle`.

| Property | Type | Description |
|---|---|---|
| `target` | `KrossCoordinate` | Coordinate at the center of the map. |
| `zoom` | `Float` | Google Maps zoom level (0 = world, ~21 = building). Same meaning on iOS. |
| `bearing` | `Float` | Direction the camera faces, degrees clockwise from north. |
| `tilt` | `Float` | Angle from straight down, in degrees (0 = 2D). |

```kotlin
KrossMap(
    cameraPositionState = camera,
    onCameraIdle = { position -> viewModel.loadAround(position.target, position.zoom) },
)
```
