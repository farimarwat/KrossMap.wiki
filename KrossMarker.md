# 📌 `KrossMarker` (1.x model)

Used with the deprecated [[KrossMapState]]. In 2.0, use `Marker(...)` inside `KrossMap { }` — see [[Map Content]].

| Property | Type | Default | Description |
|---|---|---|---|
| `coordinate` | `KrossCoordinate` | — | Position. Its `bearing` sets the marker's rotation. |
| `title` | `String` | `""` | Label shown under the marker. |
| `icon` | `ByteArray?` | `null` | Encoded image (e.g. PNG). `null` shows the platform pin. |
| `id` | `String` | `title`, or a random id if the title is empty | Markers with the same id are the same marker; `copy()` keeps it. |

```kotlin
val player = KrossMarker(KrossCoordinate(32.6037, 70.9217), title = "Player", icon = pngBytes)
mapState.addOrUpdateMarker(player)
mapState.addOrUpdateMarker(player.copy(coordinate = newPosition)) // animates to the new position
```
