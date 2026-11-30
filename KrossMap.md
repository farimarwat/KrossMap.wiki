# 🗺️ `KrossMap` Composable

Displays a map: **Google Maps** on Android and **Apple MapKit** on iOS. Markers and shapes are declared in
its `content` lambda.

---

## ⚙️ Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `modifier` | `Modifier` | `Modifier` | Layout modifier for the map. |
| `cameraPositionState` | `KrossCameraPositionState` | — | Controls and observes the camera. See [[KrossCameraPositionState]]. |
| `properties` | `KrossMapProperties` | `KrossMapProperties()` | Map type, dark mode, gestures, zoom limits. See [[KrossMapProperties]]. |
| `locationState` | `KrossLocationState?` | `null` | Device location for following, the location controls and the location dot. If null, the map keeps its own. See [[KrossLocationState]]. |
| `controls` | `List<KrossMapControl>` | `emptyList()` | Native buttons in the bottom-end corner, top to bottom. See [[KrossMapControl]]. |
| `contentPadding` | `PaddingValues` | `PaddingValues()` | Space covered by your own UI. Controls, map logo and compass stay clear of it; on Android the camera center moves too. |
| `onMapClick` | `((KrossCoordinate) -> Unit)?` | `null` | Tap on the map (not on a marker, shape or button). |
| `onMapLongClick` | `((KrossCoordinate) -> Unit)?` | `null` | Long-press on the map. |
| `onCameraIdle` | `((KrossCameraPosition) -> Unit)?` | `null` | Called with the final position whenever the camera stops moving. |
| `content` | `@Composable KrossMapScope.() -> Unit` | `{}` | Markers and shapes. See [[Map Content]]. |

---

## ✅ Usage Example

```kotlin
val camera = rememberKrossCameraPositionState(latitude = 32.6037, longitude = 70.9217, zoom = 16f)
val location = rememberKrossLocationState()

KrossMap(
    modifier = Modifier.fillMaxSize(),
    cameraPositionState = camera,
    locationState = location,
    properties = KrossMapProperties(mapType = KrossMapType.Hybrid, showMyLocation = true),
    controls = listOf(KrossMapControl.MyLocation, KrossMapControl.Follow),
    contentPadding = PaddingValues(bottom = 120.dp),
    onMapLongClick = { coordinate -> pins += coordinate },
    onCameraIdle = { position -> loadPlaces(position.target) },
) {
    pins.forEach { pin ->
        key(pin) { Marker(state = rememberKrossMarkerState(pin), title = "Pin") }
    }
}
```

---

## 🕰️ 1.x overload (deprecated)

`KrossMap(mapState = …, cameraPositionState = …, onMarkerClick = …, mapSettings = { })` still works. It is a
thin wrapper over the 2.0 composable. See [[Migration from 1.x]].
