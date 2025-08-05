# 🗺️ `KrossMap` Composable Documentation

Cross-platform composable for rendering an interactive map, with support for custom styling, camera control, and overlay widgets.

---

## 🔹 Overview

| Element      | Type       | Description                                       |
|--------------|------------|---------------------------------------------------|
| `KrossMap`   | Composable | Displays an interactive map across platforms.     |

---

## ⚙️ Parameters

| Parameter            | Type                             | Default                            | Description                                                                 |
|----------------------|----------------------------------|------------------------------------|-----------------------------------------------------------------------------|
| `modifier`           | `Modifier`                       | `Modifier`                          | Modifier for styling and layout control.                                    |
| `mapState`           | `KrossMapState`                  | —                                  | Holds the state and interactions like tap, long press, polylines, etc.     |
| `cameraPositionState`| `KrossCameraPositionState`       | —                                  | Manages and observes the camera’s current position.                         |
| `properties`         | `KrossMapProperties`             | `KrossMapPropertiesDefaults.defaults()` | Customizes visual and gesture behavior of the map.                          |
| `mapSettings`        | `@Composable () -> Unit`         | `{}`                                | A composable placed at the **bottom right** corner for buttons or widgets. |

---

## ✅ Usage Example

```kotlin
KrossMap(
    modifier = Modifier.fillMaxSize(),
    mapState = rememberKrossMapState(),
    cameraPositionState = rememberKrossCameraPositionState(),
    properties = KrossMapPropertiesDefaults.defaults(),
    mapSettings = {
        FloatingActionButton(onClick = { /* zoom or reset */ }) {
            Icon(Icons.Default.Refresh, contentDescription = "Reset Map")
        }
    }
)
