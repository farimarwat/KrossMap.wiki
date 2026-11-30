# 🎥 `KrossCameraPositionState`

Controls and observes the map camera. Create it with `rememberKrossCameraPositionState`.

Zoom uses **Google Maps zoom levels on both platforms** (iOS converts them to MapKit camera distances), so the
same values show the same area.

---

## 🧭 rememberKrossCameraPositionState(...)

| Parameter | Type | Default | Description |
|---|---|---|---|
| `latitude` | `Double` | — | Initial center latitude. |
| `longitude` | `Double` | — | Initial center longitude. |
| `zoom` | `Float` | `0f` | Initial zoom level. |
| `tilt` | `Float` | `0f` | Initial tilt in degrees. |
| `bearing` | `Float` | `0f` | Initial bearing in degrees. |
| `cameraFollow` | `Boolean` | `true` | Whether the camera follows the location. |

---

## 🔹 Properties

| Property | Type | Description |
|---|---|---|
| `position` | `KrossCameraPosition` | Live camera position (Compose state). See [[KrossCameraPosition]]. |
| `isMoving` | `Boolean` | Whether the camera is moving, by animation or gesture (Compose state). |
| `tilt` | `Float` | Requested tilt; changing it animates the camera. Used by the 2D/3D control. |
| `cameraFollow` | `Boolean` | Follow `KrossLocationState.currentLocation` (position and heading). Dragging the map turns it off. |

---

## 🌀 animateCamera(...)

`suspend` — returns when the animation finishes.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `latitude` | `Double?` | `null` | Target latitude; null keeps the current one. |
| `longitude` | `Double?` | `null` | Target longitude. |
| `bearing` | `Float?` | `null` | Direction the camera faces. |
| `tilt` | `Float?` | `null` | Camera tilt. |
| `zoom` | `Float?` | `null` | Zoom level. |
| `durationMillis` | `Int` | `1000` | Animation length; `0` or less moves without animation. |

## ⚡ moveCamera(...)

Same parameters as `animateCamera` without `durationMillis`; moves at once.

## 🔲 animateToBounds(...)

`suspend` — fits all points on screen, north up and flat. Turns `cameraFollow` off.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `points` | `List<KrossCoordinate>` | — | Points to show. Empty does nothing. |
| `paddingDp` | `Float` | `48f` | Space around the points. |
| `durationMillis` | `Int` | `1000` | Animation length. |

---

## ✅ Usage Example

```kotlin
val camera = rememberKrossCameraPositionState(latitude = 32.6037, longitude = 70.9217, zoom = 16f)
val scope = rememberCoroutineScope()

Button(onClick = { scope.launch { camera.animateToBounds(route) } }) { Text("Show route") }
Text("Zoom ${camera.position.zoom}${if (camera.isMoving) " (moving)" else ""}")
```
