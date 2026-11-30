# 📍 `KrossLocationState`

The device location, separate from the map. Create it with `rememberKrossLocationState()` and pass it to
`KrossMap(locationState = …)`.

- All properties are **Compose state**.
- Updates **pause in the background**, resume in the foreground, and **stop when the state leaves composition**.
- Heading comes from the GPS course while moving and ignores jitter while standing still.
- KrossMap does **not** request permission; request it in your app.

---

## 🔹 Properties

| Property | Type | Description |
|---|---|---|
| `currentLocation` | `KrossCoordinate?` | Latest location; its `bearing` is the direction of travel. `null` before the first fix. |
| `isUpdating` | `Boolean` | Continuous updates are on. |
| `hasPermission` | `Boolean` | The app has location permission (refreshed on resume and when updates start). |
| `locationError` | `KrossLocationError?` | Last problem, cleared by the next fix. See [[Enums]]. |

## 🔧 Functions

| Function | Description |
|---|---|
| `startUpdates()` | Start continuous updates. |
| `stopUpdates()` | Stop all updates. |
| `requestCurrentLocation()` | Get one fresh fix; running updates are not affected. |

---

## ✅ Usage Example

```kotlin
val location = rememberKrossLocationState()

LaunchedEffect(location.currentLocation) {
    location.currentLocation?.let { viewModel.onMoved(it) }
}

when (location.locationError) {
    KrossLocationError.PermissionDenied -> Text("Allow location in Settings")
    KrossLocationError.ServicesDisabled -> Text("Turn on location")
    else -> Unit
}

Button(onClick = { location.startUpdates() }) { Text("Track me") }
```
