# 🚀 Getting Started

## 1. Add the dependency

In your shared module's `build.gradle.kts`:

```kotlin
commonMain.dependencies {
    implementation("io.github.farimarwat:krossmap:2.0")
}
```

- **Kotlin:** 2.3.21 or newer.
- **Android:** add your Google Maps API key to `AndroidManifest.xml`:
  ```xml
  <meta-data android:name="com.google.android.geo.API_KEY" android:value="YOUR_KEY" />
  ```
- **iOS:** add `NSLocationWhenInUseUsageDescription` to `Info.plist` if you use location.
- **Permission:** KrossMap does not ask for location permission itself. Request it in your app
  (for example with moko-permissions); `KrossLocationState.hasPermission` reflects it.

## 2. Show a map

```kotlin
val camera = rememberKrossCameraPositionState(latitude = 32.6037, longitude = 70.9217, zoom = 15f)

KrossMap(
    modifier = Modifier.fillMaxSize(),
    cameraPositionState = camera,
)
```

## 3. Put things on it

```kotlin
KrossMap(cameraPositionState = camera) {
    Marker(
        state = rememberKrossMarkerState(KrossCoordinate(32.6037, 70.9217)),
        title = "Shop",
        onClick = { println("tapped"); true },
    )
    Polyline(points = route, color = Color.Blue, width = 6.dp)
    Circle(center = start, radiusMeters = 150.0, fillColor = Color.Green.copy(alpha = 0.2f))
}
```

What is inside `KrossMap { }` is on the map. Stop declaring it and it is removed. See [[Map Content]].

## 4. Follow the device

```kotlin
val location = rememberKrossLocationState()

KrossMap(
    cameraPositionState = camera,
    locationState = location,
    properties = KrossMapProperties(showMyLocation = true),
    controls = listOf(KrossMapControl.MyLocation, KrossMapControl.Toggle3D, KrossMapControl.Follow),
)
```

Tapping **Follow** starts location updates and the camera follows position and heading; dragging the map
stops following. See [[KrossLocationState]] and [[KrossMapControl]].

## 5. Move the camera

```kotlin
val scope = rememberCoroutineScope()
scope.launch { camera.animateCamera(latitude = 32.61, longitude = 70.92, zoom = 17f) }
scope.launch { camera.animateToBounds(route) }
```

See [[KrossCameraPositionState]].
