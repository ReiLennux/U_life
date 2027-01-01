# 🏗️ Arquitectura de U_life

<div align="center">

[![Kotlin](https://img.shields.io/badge/Kotlin-2.0-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-Material_3-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)
[![Hilt](https://img.shields.io/badge/Hilt-Inyección-2496ED?style=flat-square)](https://dagger.dev/hilt/)
[![Firebase](https://img.shields.io/badge/Firebase-Auth_·_Firestore_·_Storage-FFCA28?style=flat-square&logo=firebase&logoColor=black)](https://firebase.google.com)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](https://developer.android.com)

</div>

U_life es una aplicación Android para buscar y publicar viviendas en renta. Está construida con Kotlin, Jetpack Compose, Hilt y Firebase, y separa la aplicación en capas de presentación, dominio, datos y núcleo.

## 🗺️ Flujo de capas

```mermaid
flowchart LR
    UI["Screens y componentes Compose"] --> VM["ViewModels (Hilt)"]
    VM --> UC["Casos de uso"]
    UC --> Repo["Repositorios"]
    Repo --> Net["Servicios Retrofit / DataStore"]
    Repo --> Firebase["Firebase Auth · Firestore · Storage · Messaging"]
```

El flujo de dependencias va de presentación a dominio y de dominio a datos. Los ViewModels reciben casos de uso inyectados con Hilt y exponen estado mediante `StateFlow`.

## 📂 Capas

```text
app/src/main/java/mx/com/u_life/
├── core/
│   ├── constants/       # Nombres de colecciones, preferencias y red
│   └── di/              # Módulos de Hilt y cámara
├── data/
│   ├── network/         # Servicios Retrofit, Firebase, DataStore y cifrado
│   └── repository/      # Implementaciones de repositorios por dominio
├── domain/
│   ├── models/          # Modelos de usuario, renta, chat y catálogos
│   └── useCases/        # Casos de uso por dominio
└── presentation/
    ├── components/      # Campos, botones, tarjetas, chips y shimmer
    ├── enums/           # Rutas de navegación
    ├── navigation/      # Grafos por rol y barra inferior
    ├── screens/         # Pantallas de auth, inquilino y propietario
    ├── ui/theme/        # Tema Compose
    └── utils/           # Validaciones
```

## 🧩 Módulos y responsabilidades

- `core/constants`: colecciones de Firestore (`Users`, `Rentas`, `Messages`, `Chats`, `ComCatPropertyType`), campos de rentas, ruta de fotos en Storage, preferencias y configuración de Retrofit.
- `core/di`: `AppModule` registra casos de uso; `NetworkModule` provee Gson, OkHttp, Retrofit y clientes de Firebase. La URL base de Retrofit está en `Network.BASE_URL` y es un marcador (`https://api.example.com/`), con timeouts de 60 segundos para conexión, lectura y escritura.
- `data/network`: servicios de catálogos, chat, rentas, usuarios, Firebase Auth, Cloud Messaging y DataStore. `CryptoManager` cifra preferencias con AES/GCM.
- `data/repository`: fachadas que combinan fuentes remotas y locales.
- `domain/models`: modelos `data class`, `sealed class Response` con estados `Success`, `Error`, `Loading` e `Idle`, y modelos temporales para formularios.
- `presentation`: pantallas agrupadas por rol, navegación con rutas enum, componentes reutilizables y validaciones centralizadas.

## 🧭 Roles y navegación

Las rutas están definidas en `presentation/enums/Routes.kt`: `HOME`, `CHAT`, `INBOX`, `PROFILE`, `LOGIN`, `SIGN_UP` y `VERIFY_PROFILE`.

- `studentRoutes` registra las pantallas del inquilino: inicio, inbox, chat, perfil, login, registro y verificación.
- `landlordRoutes` registra login y registro para propietarios.
- El propietario usa `OwnerRoutes` (`OWNER_HOME`, `OWNER_ADD_PROPERTY`, `OWNER_PROFILE`, `OWNER_CHAT`, `OWNER_INBOX`) y su propio grafo `ownerRoutes`.
- La barra inferior usa `launchSingleTop` y `restoreState` para no duplicar destinos y muestra badges cuando corresponde.
- `MainActivity` usa `MainScreen` y `MainScreenViewModel` para decidir el flujo inicial; el `SplashScreen` espera a que la carga inicial termine.

## 🧠 Estado y formularios

- Los formularios usan eventos sellados (`LoginFormEvent`, `AddPropertyFormEvent`) procesados en un único `onEvent`.
- Las llamadas remotas devuelven `Response<T>`; la UI hace un `when` exhaustivo sobre carga, éxito, error e inactivo.
- `Validations` centraliza reglas de correo, contraseña, CURP, clave de elector, precio mínimo, imágenes y ubicación.
- Los componentes de UI reciben textos e iconos por recursos (`@StringRes`, `@DrawableRes`) y tienen `@Preview`.

## 🔐 Datos y seguridad

- Firestore almacena usuarios, rentas, chats y mensajes; Firebase Storage guarda fotos en `Photos`.
- Firebase Auth gestiona el inicio y cierre de sesión; `MainScreenViewModel` observa el estado de autenticación.
- Firebase Messaging (`MessagingService`) registra el token FCM en Firestore al iniciar sesión y al renovarse.
- Firebase Realtime Database está incluido como dependencia y en la configuración de Firebase.
- DataStore guarda preferencias del usuario; los valores se cifran con AES/GCM/NoPadding, IV aleatorio de 12 bytes y tag de 128 bits.
- El manifest declara internet, ubicación, cámara y notificaciones. La cámara se marca como hardware opcional.
- Las reglas de backup y extracción de datos están declaradas en `res/xml`.

## ⚙️ Configuración

El proyecto usa `google-services.json` para Firebase y `compileSdk 35`, `minSdk 26` y `targetSdk 35` en `app/build.gradle.kts`. El version catalog está en `gradle/libs.versions.toml`.

Antes de compilar con un proyecto propio:

1. Crea un proyecto de Firebase con Authentication, Firestore, Storage, Realtime Database y Cloud Messaging si vas a usar todas las funciones.
2. Sustituye los archivos `google-services.json` (`app/google-services.json` y `app/src/google-services.json`) por los de tu proyecto.
3. Configura la URL de API en `core/constants/Network.kt` si usas Retrofit.
4. Revisa la clave de Maps en `AndroidManifest.xml` (`com.google.android.geo.API_KEY`) y muévela a `local.properties` o a un recurso local.
5. Revisa las reglas de seguridad de Firestore, Storage y Realtime Database antes de exponer datos.

Los archivos de configuración incluidos en el repositorio son de ejemplo; no reutilices claves ni proyectos ajenos en producción.

## 🛠️ Tecnologías principales

- Kotlin 2.0, Jetpack Compose y Material 3.
- Hilt 2.51 y Hilt Work para inyección de dependencias.
- Firebase BOM 33: Auth, Firestore, Storage, Realtime Database, Messaging y Analytics.
- Retrofit 2.11, OkHttp 4.12 y Gson.
- DataStore Preferences con cifrado AES/GCM.
- CameraX, ML Kit Text Recognition, Maps Compose, Play Services Location, Coil y Splash Screen.
- Volley y osmdroid figuran en las dependencias; el flujo visible usa Retrofit y Maps Compose.

## 🚀 Compilación y CI

Requisitos: JDK 21 y Android SDK con el nivel de compilación 35.

```bash
./gradlew :app:assembleDebug
./gradlew :app:testDebugUnitTest
```

`azure-pipelines.yml` ejecuta `assembleDebug` en Azure Pipelines con Gradle y JDK configurado por el agente (`gradleWrapperFile: gradlew`, tarea `Gradle@2`).

Pruebas presentes:

- `app/src/test/java/mx/com/u_life/ExampleUnitTest.kt`.
- `app/src/androidTest/java/mx/com/u_life/ExampleInstrumentedTest.kt`.

No hay una suite de negocio en el repositorio.

## 📌 Alcance y limitaciones

- El enlace de descarga en Google Play está marcado como "under construction".
- La URL base de Retrofit es un marcador y parte de la app depende de Firebase.
- Los archivos de configuración de Firebase y la clave de Maps están incluidos en el repositorio y deben rotarse o reemplazarse.
- El repositorio no declara licencia.
