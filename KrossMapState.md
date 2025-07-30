# 🗺️ `KrossMapState` Component Documentation

A cross-platform map state manager for Kotlin Multiplatform apps, providing location control, markers, and polyline support.

---

## 🔹 Overview

| Element              | Type         | Description                                                             |
|----------------------|--------------|-------------------------------------------------------------------------|
| `KrossMapState`      | Expect Class | Maintains interactive state of the map including location, markers, etc.|
| `rememberKrossMapState` | Composable | Provides a persistent instance of `KrossMapState` in a Compose scope.   |

---

## 🧭 KrossMapState

**Definition**:  
An expect class that encapsulates the state and behavior of a map, such as handling markers, polylines, and user location.

### Properties

| Property                  | Type                       | Visibility | Description                                                                 |
|---------------------------|----------------------------|------------|-----------------------------------------------------------------------------|
| `currentLocation`         | `KrossCoordinate?`         | Public     | The current location of the user/device, if available.                      |
| `markers`                 | `SnapshotStateList<KrossMarker>` | Internal | List of markers currently displayed on the map.                            |
| `polylines`               | `SnapshotStateList<KrossPolyLine>` | Internal | List of polylines currently drawn on the map.                              |
| `currentLocationRequested`| `Boolean`                  | Internal   | Whether a one-time location request was initiated.                          |
| `previousCoordinates`     | `KrossCoordinate?`         | Internal   | The previously known location before the current update.                    |
| `onUpdateLocation`        | `(KrossCoordinate) -> Unit`| Public     | Callback triggered on location updates.                                     |

---

### 🧩 Marker & Polyline Control

#### ➕ addOrUpdateMarker(...)

Adds a new marker or updates an existing one.

| Parameter | Type          | Description                     |
|-----------|---------------|---------------------------------|
| `marker`  | `KrossMarker` | The marker to add or update.   |

#### ❌ removeMarker(...)

Removes a marker from the map.

| Parameter | Type          | Description                   |
|-----------|---------------|-------------------------------|
| `marker`  | `KrossMarker` | The marker to remove.        |

#### ➕ addPolyLine(...)

Adds a new polyline to the map.

| Parameter  | Type             | Description                  |
|------------|------------------|------------------------------|
| `polyLine` | `KrossPolyLine`  | The polyline to add.         |

#### ❌ removePolyLine(...)

Removes a polyline from the map.

| Parameter  | Type             | Description                    |
|------------|------------------|--------------------------------|
| `polyline` | `KrossPolyLine`  | The polyline to remove.        |

---

### 📍 Location Control

#### 📦 requestCurrentLocation()

Requests the user's current location once. Automatically starts and stops updates.

#### ▶️ startLocationUpdate()

Begins continuous location updates.

#### ⏹️ stopLocationUpdate()

Stops ongoing location updates.

---

## 🧠 rememberKrossMapState

Creates and retains a `KrossMapState` instance across recompositions.

### Parameters

_None_

### Returns

| Type           | Description                                                       |
|----------------|-------------------------------------------------------------------|
| `KrossMapState`| A retained state holder for managing map UI, markers, and location.|

---

## ✅ Usage Example

```kotlin
val mapState = rememberKrossMapState()

LaunchedEffect(Unit) {
    mapState.onUpdateLocation = { location ->
        println("User moved to: $location")
    }

    mapState.requestCurrentLocation()
    
    mapState.addOrUpdateMarker(
        marker = KrossMarker(
            id = "home",
            coordinate = KrossCoordinate(35.0, 72.0),
            title = "My Location"
        )
    )
}
```
