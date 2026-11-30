# 🧩 Map Content

Declared inside `KrossMap { }`. Each item is on the map while it is in the composition.

| Element | Description |
|---|---|
| `Marker` | An icon (or the platform pin) with an optional label. |
| `Polyline` | A line through points, solid or dashed. |
| `Polygon` | A filled area, optionally with holes. |
| `Circle` | A circle with a radius in meters. |
| `KrossMarkerState` | The position of a marker; set it to move the marker. |
| `KrossMarkerIcon` | The image of a marker. |

---

## 📌 Marker

| Parameter | Type | Default | Description |
|---|---|---|---|
| `state` | `KrossMarkerState` | — | Where the marker is. Create with `rememberKrossMarkerState(position)`. |
| `title` | `String` | `""` | Shown in a label under the marker. |
| `icon` | `KrossMarkerIcon?` | `null` | The image. `null` shows the platform's standard pin. |
| `iconSize` | `Dp` | `40.dp` | Size of the icon on screen. |
| `rotation` | `Float` | `0f` | Direction the icon points, degrees clockwise from north. Stays correct when the map rotates or tilts. |
| `zIndex` | `Float` | `0f` | Higher values are drawn on top. |
| `animationMillis` | `Int` | `1000` | How long a position change animates. `0` jumps. |
| `onClick` | `(() -> Boolean)?` | `null` | Tap on the marker. Return `true` if handled (Android then skips centering the camera). |

The icon is centered on the coordinate and rotates around its center; the label never rotates.

```kotlin
val car = rememberKrossMarkerState(start)
LaunchedEffect(location.currentLocation) { location.currentLocation?.let { car.position = it } }

Marker(
    state = car,
    title = "My car",
    icon = KrossMarkerIcon.Bytes(Res.readBytes("drawable/car.png")),
    rotation = location.currentLocation?.bearing ?: 0f,
    zIndex = 1f,
)
```

### KrossMarkerIcon

| Type | Use |
|---|---|
| `KrossMarkerIcon.Bytes(data: ByteArray)` | Encoded image bytes, e.g. a PNG from resources. |
| `KrossMarkerIcon.Bitmap(image: ImageBitmap)` | A bitmap. |
| `KrossMarkerIcon.Vector(image: ImageVector, tint: Color = Unspecified)` | A vector, optionally tinted. |
| `KrossMarkerIcon.Image(painter: Painter)` | Any painter, e.g. `painterResource(...)`. |

---

## 📏 Polyline

| Parameter | Type | Default | Description |
|---|---|---|---|
| `points` | `List<KrossCoordinate>` | — | The path. |
| `color` | `Color` | — | Line color. |
| `width` | `Dp` | `6.dp` | Thickness; the same on Android and iOS. |
| `dashLength` | `Dp?` | `null` | If set, the line is dashed with dashes and gaps of this length. |
| `zIndex` | `Float` | `0f` | Higher values are drawn on top. |
| `onClick` | `(() -> Unit)?` | `null` | Tap on the line. |

```kotlin
Polyline(points = route, color = Color.Blue, width = 8.dp)
Polyline(points = walk, color = Color.Gray, width = 4.dp, dashLength = 8.dp)
```

---

## 🔷 Polygon

| Parameter | Type | Default | Description |
|---|---|---|---|
| `points` | `List<KrossCoordinate>` | — | The outline (at least 3 points). |
| `fillColor` | `Color` | — | Fill color. |
| `strokeColor` | `Color` | `Transparent` | Outline color. |
| `strokeWidth` | `Dp` | `2.dp` | Outline thickness. |
| `holes` | `List<List<KrossCoordinate>>` | `emptyList()` | Areas cut out of the polygon. Taps inside a hole count as map taps. |
| `zIndex` | `Float` | `0f` | Higher values are drawn on top. |
| `onClick` | `(() -> Unit)?` | `null` | Tap inside the polygon. |

```kotlin
Polygon(
    points = park,
    holes = listOf(lake),
    fillColor = Color.Green.copy(alpha = 0.25f),
    strokeColor = Color.Green,
    onClick = { showPark() },
)
```

---

## ⭕ Circle

| Parameter | Type | Default | Description |
|---|---|---|---|
| `center` | `KrossCoordinate` | — | Center. |
| `radiusMeters` | `Double` | — | Radius measured on the ground. |
| `fillColor` | `Color` | — | Fill color. |
| `strokeColor` | `Color` | `Transparent` | Outline color. |
| `strokeWidth` | `Dp` | `2.dp` | Outline thickness. |
| `zIndex` | `Float` | `0f` | Higher values are drawn on top. |
| `onClick` | `(() -> Unit)?` | `null` | Tap inside the circle. |

```kotlin
Circle(center = shop, radiusMeters = 500.0, fillColor = Color.Blue.copy(alpha = 0.15f), strokeColor = Color.Blue)
```

---

## 💡 Notes

- Markers are drawn above shapes, so a tap on a marker never reaches a shape underneath.
- Google Maps gives markers a generous touch area on Android.
- On iOS, shape taps are detected by KrossMap itself (MapKit overlays do not report taps).
