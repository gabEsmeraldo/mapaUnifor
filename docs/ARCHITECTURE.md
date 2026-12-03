# Architecture

Mapa Unifor is a single-target SwiftUI app (~1,000 lines, all in `MapaUnifor/`). It has no package dependencies; state lives in a few `ObservableObject` classes owned by the views.

```mermaid
flowchart TD
    App[MapaUniforApp] --> CV[ContentView<br/>TabView]
    CV -->|tab 0| DV[DefaultView<br/>Map]
    CV -->|tab 1| LV[ListView]
    CV -->|tab 2| CTV[ContatosView]

    MC[(MapCoordinator<br/>selectedTab, selectedLocalizacao)]
    CV -- owns & injects --> MC
    LV -- sets place + tab --> MC
    MC -- onChange --> DV

    DV --> VM1[ViewModel]
    LV --> VM2[ViewModel]
    VM1 & VM2 -- URLSession GET /blocos, /interesses --> NR[(Node-RED :1880)]

    DV --> LM[LocationManager<br/>CLLocationManager]
    DV --> RM[RouteManager<br/>MKDirections]
    DV -- sheet --> DS[DetalhesSheetView]
    DS -- AsyncImage --> R2[(Cloudflare R2 images)]
    DS -- Mostrar Rota --> RM
    CTV --> C[contatos: static array]
```

## Views and navigation

| File | Role |
|---|---|
| `MapaUniforApp.swift` | `@main` entry; shows `ContentView`. |
| `ContentView.swift` | `TabView` bound to `coordinator.selectedTab`: **Mapa** (0), **Lista** (1), **Contatos** (2). Owns the `MapCoordinator` as `@StateObject` and injects it with `.environmentObject`. |
| `DefaultView.swift` | The map screen: annotations, polylines, bloco picker, camera control, detail sheet. |
| `DetalhesSheetView.swift` | Sheet for a point of interest: image, name, bloco + floor, category, description and the "Mostrar Rota" button. |
| `ListView.swift` | Accordion of blocos → points of interest; the info icon jumps to the map. |
| `ContatosView.swift` | Scrolling cards for campus services, with `scrollTransition` effects and a `tel:` `Link`. |

Navigation is tab-based; there is no `NavigationStack` push flow. Cross-tab navigation goes through `MapCoordinator`: `ListView` sets `selectedLocalizacao` and `selectedTab = 0`; `DefaultView` observes `selectedLocalizacao` with `onChange`, finds its bloco, zooms the camera and opens the detail sheet.

## Model (`Structs.swift`, `Contato.swift`)

- `Location` – `id`, `latitude`, `longitude`, optional `andar` (floor) and `descricao`; `Codable`. An extension in `DefaultView.swift` adds `coordinate: CLLocationCoordinate2D`.
- `Bloco` – a building: `id`, `positionID`, `nome`, optional `localizacao`. Equality and hashing use `id`.
- `LocalizacaoDeInteresse` – a point of interest: `blocoID` (foreign key to `Bloco`), `nome`, `categoria`, `localizacao`, `imageId` (used to build the R2 image URL).
- `Categoria` – string enum (lab, cafeteria, secretariat, auditorium, cart stop…) with a tolerant decoder that maps unknown values to `.unknown`, and a Portuguese `displayName`. `getLocationPin` maps each category to an SF Symbol.
- `Banheiro` – restroom model (sex, accessibility); only local sample data uses it.
- `Contato` – name, phone, optional WhatsApp and email; a static `contatos` array.

## Data loading (`ViewModel.swift`)

`ViewModel.fetch(ip:db:)` performs a `URLSession` GET to `http://<ip>:1880/<db>` (a Node-RED flow), decodes the JSON array into `[Bloco]` or `[LocalizacaoDeInteresse]` according to the `dbVarDict` lookup, and publishes it on the main queue. `DefaultView` and `ListView` each own their own `ViewModel` and call `fetch` for `blocos` and `interesses` in `onAppear`. Errors are only printed, so without the server the picker and list simply stay empty.

Static data embedded in the app: the ten cart stops and the 16-point cart loop (`DefaultView`), and the contacts list.

## MapKit usage

- `Map(position: $position)` with a `MapCameraPosition` state. It starts as a `.region` centred on campus (−3.7700, −38.4788) with a 0.001° span. `zoomInto(_:)` animates to a `.camera(MapCamera(centerCoordinate:distance: 100, ...))`.
- `.mapStyle(.imagery(elevation: .realistic))` for satellite imagery.
- `UserAnnotation()` shows the device location; `LocationManager` requests when-in-use authorisation and tracks `lastKnownLocation`.
- `Annotation` with custom `Button` labels for blocos (red when selected), points of interest of the selected bloco, restrooms and cart stops.
- `MapPolyline(MKPolyline)` for the cart loop (toggled by tapping a stop) and `MapPolyline(MKRoute)` for the computed route.
- `RouteManager` builds an `MKDirections.Request` from a fixed campus origin (−3.768171, −38.478447) to the selected place and stores `response.routes.first`, which the map draws when `showingRoute` is true.

## Known limitations

- The backend IP is hard-coded to a classroom LAN address; there is no configuration or offline fallback.
- The route origin is a fixed point, not the user's live location.
- `ListView` keeps unused local sample arrays, and `DetalhesSheetView` force-unwraps the floor (`andar`), so a place without a floor would crash the sheet.
