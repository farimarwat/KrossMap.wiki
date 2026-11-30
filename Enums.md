# 🏷️ Enums

## KrossMapType

| Value | Android | iOS |
|---|---|---|
| `Normal` | Roads and labels | Standard |
| `Satellite` | Satellite imagery | Satellite imagery |
| `Hybrid` | Satellite with labels | Satellite with labels |
| `Terrain` | Terrain and elevation | Standard (no terrain map on iOS) |

## KrossMapColorScheme

| Value | Description |
|---|---|
| `System` | Follows the system dark mode setting. |
| `Light` | Always light. |
| `Dark` | Always dark (Google "Night" style on Android, Apple's dark map on iOS). |

## KrossLocationError

| Value | Meaning |
|---|---|
| `PermissionDenied` | No location permission. On iOS this also covers Location Services being off. |
| `ServicesDisabled` | Location is turned off in Android settings. |
| `Failed(message)` | Another platform error. |
