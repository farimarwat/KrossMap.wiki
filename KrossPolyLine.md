# 📏 `KrossPolyLine` (1.x model)

Used with the deprecated [[KrossMapState]]. In 2.0, use `Polyline(...)` inside `KrossMap { }` — see [[Map Content]].

| Property | Type | Default | Description |
|---|---|---|---|
| `points` | `List<KrossCoordinate>` | — | The path. |
| `title` | `String` | `""` | Optional name. |
| `color` | `Color` | — | Line color. |
| `width` | `Float` | — | Thickness in **dp** (since 2.0; 1.3 used Android pixels). |
| `id` | `String` | `title`, or a random id if the title is empty | Adding a polyline with an existing id replaces it. |

```kotlin
mapState.addPolyLine(KrossPolyLine(points = route, title = "Route", color = Color.Blue, width = 8f))
```
