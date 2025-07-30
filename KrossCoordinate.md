# 📍 `KrossCoordinate` Data Class Documentation

A simple data class representing a geographical coordinate with an optional bearing.

---

## 🔹 Overview

| Element           | Type       | Description                                            |
|-------------------|------------|--------------------------------------------------------|
| `KrossCoordinate` | Data Class | Represents latitude, longitude, and optional bearing. |

---

## 📦 KrossCoordinate

**Definition**:  
Encapsulates a point on the Earth's surface with optional direction facing.

### Properties

| Property   | Type      | Default | Description                                              |
|------------|-----------|---------|----------------------------------------------------------|
| `latitude` | `Double`  | —       | Latitude value in degrees.                              |
| `longitude`| `Double`  | —       | Longitude value in degrees.                             |
| `bearing`  | `Float`   | `0f`    | Optional direction (in degrees) the object is facing.   |

---

## ✅ Usage Example

```kotlin
val location = KrossCoordinate(
    latitude = 34.0522,
    longitude = -118.2437,
    bearing = 90f
)
```
