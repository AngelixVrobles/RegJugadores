# RegJugadores

> App **Android nativa** para registrar jugadores, partidas y logros, con un juego de **Tic-Tac-Toe** integrado que guarda cada resultado. Construida con Jetpack Compose, Room y MVVM.

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white)
![Material 3](https://img.shields.io/badge/Material%203-757575?logo=materialdesign&logoColor=white)
![Room](https://img.shields.io/badge/Room%20DB-003B57?logo=sqlite&logoColor=white)
![minSdk](https://img.shields.io/badge/minSdk-26-green)
![Licencia](https://img.shields.io/badge/licencia-MIT-blue)

![Portada](docs/hero.png)

---

## Qué es

App Android que gestiona **jugadores**, **partidas** y **logros** con persistencia local, e incluye un **Tic-Tac-Toe** jugable que guarda cada partida con su ganador o como empate. Es un proyecto para practicar el stack moderno de Android: Compose, Room y MVVM con repositorios.

## Funcionalidades

- **Jugadores:** registro y edición, sin nombres repetidos (la comparación no distingue mayúsculas).
- **Partidas entre dos jugadores** con su ganador o empate; cada partida trae a sus jugadores con `@Relation` de Room.
- **Logros** por jugador, que se registran y se consultan.
- **Tic-Tac-Toe** jugable: al terminar, la partida se guarda sola.
- **Persistencia local** con Room: los datos sobreviven al cierre de la app.
- **Navegación** entre pantallas con una barra inferior propia.

## Arquitectura

MVVM con repositorios, en el paquete `com.example.regjugadores`:

```
MainActivity.kt
data/
  local/        Entidades Room (Jugador, Partida, Logro), DAOs, la base de datos
                y PartidaConJugadores
  repository/   Repositorios: la capa entre los ViewModels y los DAOs
  Navigation/   NavHost, rutas y la barra inferior
ui/theme/       Pantallas en Compose, ViewModels y sus Factories, junto con el
                tema Material 3
```

**Flujo de datos:** jugadores y logros llegan a la UI como `Flow` de Room → `Repository` → `ViewModel (StateFlow)` → `Compose`, y la pantalla se recompone sola al cambiar los datos. Las partidas se cargan bajo demanda con funciones `suspend`.

## Lo que ordenaría a continuación

- Separar las pantallas y los ViewModels del tema (`ui/screens`, `ui/viewmodel`) y llevar la navegación de `data/` a `ui/`.
- Cambiar el paquete `com.example` por uno propio.
- Hacer reactivas también las partidas, con `Flow` en `PartidaDao`.
- Añadir pruebas de lo que tiene lógica: la validación de nombres repetidos y quién gana el Tic-Tac-Toe.

## Stack tecnológico

| Área | Tecnología |
|------|-----------|
| Lenguaje | Kotlin |
| UI | Jetpack Compose, Material 3 |
| Arquitectura | MVVM + Repository pattern |
| Estado | StateFlow + Coroutines (`viewModelScope`, `stateIn`) |
| Persistencia | Room (entidades, DAOs, `@Relation`) |
| Navegación | Navigation Compose |
| Ciclo de vida | Lifecycle / ViewModel |

## Cómo ejecutar

Requisitos: Android Studio (Hedgehog o más reciente) y un emulador o un teléfono con Android 8.0 (API 26) o superior.

1. Clona el repositorio.
2. Ábrelo en Android Studio y deja que sincronice Gradle.
3. Pulsa **Run** sobre el emulador o el teléfono.

## Licencia

[MIT](LICENSE): puedes usar, copiar y modificar el código, citando al autor.

---

**Angelix Vásquez R.** · [GitHub](https://github.com/AngelixVrobles)
