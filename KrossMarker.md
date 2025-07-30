# 📌 `KrossMarker` Data Class Documentation

A data class representing a marker placed on the map, with support for custom icons and equality checks.

---

## 🔹 Overview

| Element        | Type       | Description                                                    |
|----------------|------------|----------------------------------------------------------------|
| `KrossMarker`  | Data Class | Represents a point-of-interest (POI) marker with optional icon.|

---

## 📦 KrossMarker

**Definition**:  
Defines a marker on the map with location, label, and optional image representation.

### Properties

| Property     | Type           | Default | Description                                                          |
|--------------|----------------|---------|----------------------------------------------------------------------|
| `coordinate` | `KrossCoordinate` | —     | The geographic location where the marker is placed.                  |
| `title`      | `String`       | `""`    | Optional label or name shown with the marker.                        |
| `icon`       | `ByteArray?`   | `null`  | Optional icon image in byte format (e.g. PNG for customization).     |

---

### 🧮 Equality & Hashing

Custom `equals()` and `hashCode()` are implemented to compare:
- Coordinate values
- Title strings
- Byte content of the icon

This ensures that two `KrossMarker` instances are considered equal only if all three match.

---

## ✅ Usage Example

```kotlin
val marker = KrossMarker(
    coordinate = KrossCoordinate(35.0, 72.0),
    title = "My Home",
    icon = null // Optionally provide PNG bytes here
)
```
