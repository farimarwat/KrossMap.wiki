# ⬆️ Migration from 1.x

1.x code keeps compiling and working in 2.0: `KrossMapState`, `rememberKrossMapState()` and
`KrossMap(mapState = …)` are deprecated wrappers over the new API. Migrate at your own pace.

| 1.x | 2.0 |
|---|---|
| `rememberKrossMapState()` | `rememberKrossLocationState()`; markers and shapes go in `KrossMap { }` |
| `mapState.addOrUpdateMarker(KrossMarker(coordinate, title, icon))` | `Marker(state = rememberKrossMarkerState(coordinate), title = title, icon = KrossMarkerIcon.Bytes(icon))`; set `state.position` to move it |
| `mapState.removeMarker(marker)` | Stop declaring the `Marker` |
| `mapState.addPolyLine(KrossPolyLine(points, color = c, width = w))` | `Polyline(points, color = c, width = w.dp)` |
| `mapState.removePolyLine(polyline)` | Stop declaring the `Polyline` |
| `mapState.startLocationUpdate()` / `stopLocationUpdate()` | `location.startUpdates()` / `stopUpdates()`, or `KrossMapControl.Follow` |
| `mapState.requestCurrentLocation()` | `location.requestCurrentLocation()`, or `KrossMapControl.MyLocation` |
| `mapState.onUpdateLocation = { }` | Read `location.currentLocation` (Compose state) |
| `mapState.currentLocation` | `location.currentLocation` |
| `KrossMap(mapState = …, onMarkerClick = { })` | `KrossMap(locationState = …) { Marker(onClick = { }) }` |
| `mapSettings = { MyButtons() }` | `controls = listOf(…)`, or overlay your UI in a `Box` |

## Before / after

```kotlin
// 1.x
val mapState = rememberKrossMapState()
LaunchedEffect(Unit) {
    mapState.addPolyLine(KrossPolyLine(points = route, color = Color.Blue, width = 8f))
    mapState.onUpdateLocation = { mapState.addOrUpdateMarker(KrossMarker(it, "Me", icon)) }
    mapState.startLocationUpdate()
}
KrossMap(mapState = mapState, cameraPositionState = camera)

// 2.0
val location = rememberKrossLocationState()
val me = rememberKrossMarkerState(start)
LaunchedEffect(location.currentLocation) { location.currentLocation?.let { me.position = it } }
LaunchedEffect(Unit) { location.startUpdates() }
KrossMap(cameraPositionState = camera, locationState = location) {
    Polyline(points = route, color = Color.Blue, width = 8.dp)
    Marker(state = me, title = "Me", icon = KrossMarkerIcon.Bytes(icon), rotation = location.currentLocation?.bearing ?: 0f)
}
```

## Behaviour changes since 1.3

- Polyline width is in **dp** (1.3 used Android pixels: divide old values by about 2.75).
- Marker icons are centered on their coordinate (on Android they used to sit above it).
- `KrossCoordinate.bearing` and `KrossMarker.coordinate` are `val` (use `copy()`).
- `calculateBearing` returns 0–360° on both platforms.
- `showTraffic` is off by default.
- `KrossMapState.currentLocation` is read-only.
- Kotlin 2.3.21 or newer is required.
