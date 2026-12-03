# Mapa Unifor

An iOS campus map for the University of Fortaleza (Unifor), built with SwiftUI and MapKit. It shows the campus on satellite imagery, marks the stops of the internal shuttle cart ("carrinho") and its loop, lets students pick a building ("bloco") to see the points of interest inside it, open a detail sheet with a photo and description, ask MapKit for a route there, and call or message the main campus services.

The app was built as a team project in a university iOS course (November 2025). UI text is in Portuguese.

## Screenshots

| Campus map | Zoomed out: cart stops | Cart loop toggled | Campus contacts |
|---|---|---|---|
| ![Map](docs/screenshots/01-map.png) | ![Cart stops](docs/screenshots/02-campus-overview.png) | ![Cart route](docs/screenshots/03-cart-route.png) | ![Contacts](docs/screenshots/04-contacts.png) |

Captured on the iOS Simulator (iPhone 18 Pro, iOS 27.0) with the simulated location set on campus. The building picker and the **Lista** tab are empty in these shots because their data comes from the team's Node-RED server on the classroom LAN, which is not reachable from outside it (see [Data source](#data-source)).

## Features

- **Satellite campus map** – `Map` with `.imagery(elevation: .realistic)`, starting centred on campus, with the user's location (`UserAnnotation`).
- **Shuttle cart stops and loop** – ten hard-coded cart stops; tapping any stop toggles the cart's loop, drawn as an `MKPolyline`.
- **Building picker** – a menu `Picker` of blocos; picking one zooms the camera to it and reveals its points of interest (labs, cafeterias, secretariats, auditoriums…) with an SF Symbol per category.
- **Detail sheet** – photo (loaded with `AsyncImage` from a Cloudflare R2 bucket), name, building and floor, category and description.
- **Walking route** – "Mostrar Rota" asks `MKDirections` for a route and draws it on the map.
- **List tab** – collapsible list of blocos and their points of interest; tapping the info icon switches to the map tab and focuses that place.
- **Contacts tab** – 15 campus services with email/WhatsApp and a one-tap `tel:` call button.

## Stack

- Swift 5, SwiftUI, iOS 17.2+ deployment target
- MapKit for SwiftUI (`Map`, `Annotation`, `MapPolyline`, `MapCameraPosition`), `MKDirections`
- Core Location (`CLLocationManager`, when-in-use permission)
- `URLSession` + `Codable` against a Node-RED HTTP backend
- No third-party dependencies

## Requirements

- macOS with Xcode (built here with Xcode 27.2; the project's deployment target is iOS 17.2)
- An iOS Simulator runtime or device on iOS 17.2+

## Build and run

Open `MapaUnifor.xcodeproj` in Xcode, select the **MapaUnifor** scheme and an iPhone simulator, then Run. From the command line:

```bash
xcodebuild -project MapaUnifor.xcodeproj -scheme MapaUnifor -sdk iphonesimulator -configuration Debug -derivedDataPath build CODE_SIGNING_ALLOWED=NO build
```

```bash
xcrun simctl install booted build/Build/Products/Debug-iphonesimulator/MapaUnifor.app
```

```bash
xcrun simctl launch booted joaovictor.MapaUnifor
```

To see the map centred on yourself, give the simulator a location on campus and allow location access when prompted:

```bash
xcrun simctl location booted set -3.7685,-38.4785
```

The project builds unchanged on Xcode 27.2 (only deprecation and asset warnings).

## Data source

Buildings and points of interest are fetched on appear from a Node-RED server (`http://<ip>:1880/blocos` and `/interesses`); the IP is hard-coded in `DefaultView.swift` and `ListView.swift` (`192.168.128.14`). To populate the picker and the list, run a server that returns JSON arrays matching `Bloco` and `LocalizacaoDeInteresse` in [`Structs.swift`](MapaUnifor/Structs.swift) and point those calls at it. Cart stops, the cart loop and the contacts are bundled in the app. The raw coordinates the team surveyed are in [`Informacoes`](Informacoes).

## Architecture

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).
