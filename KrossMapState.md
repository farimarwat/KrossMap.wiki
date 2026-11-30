# 🗺️ `KrossMapState` (deprecated)

> ⚠️ **Deprecated in 2.0.** Declare markers and shapes inside `KrossMap { }` ([[Map Content]]) and use
> [[KrossLocationState]] for location. See [[Migration from 1.x]]. `KrossMapState` keeps working as a wrapper.

The 1.x state holder: a list of markers and polylines plus the device location. Create it with
`rememberKrossMapState()` and pass it to `KrossMap(mapState = …)`.

## 🔹 Properties

| Property | Type | Description |
|---|---|---|
| `locationState` | `KrossLocationState` | The location this state wraps; pass it to the 2.0 API while migrating. |
| `currentLocation` | `KrossCoordinate?` | Current location (read-only). |
| `locationError` | `KrossLocationError?` | Last location problem. |
| `isLocationUpdating` | `Boolean` | Continuous updates are on. |
| `onUpdateLocation` | `(KrossCoordinate) -> Unit` | Called on every location update. |

## 🔧 Functions

| Function | Description |
|---|---|
| `addOrUpdateMarker(marker)` | Adds a marker, or updates (and animates) the one with the same `id`. |
| `removeMarker(marker)` | Removes the marker with the same `id`. |
| `addPolyLine(polyline)` | Adds a polyline; one with the same `id` is replaced. |
| `removePolyLine(polyline)` | Removes the polyline with the same `id`. |
| `requestCurrentLocation()` | One fresh fix. |
| `startLocationUpdate()` / `stopLocationUpdate()` | Continuous updates. |
