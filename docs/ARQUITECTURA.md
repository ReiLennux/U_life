# Arquitectura de U_life

U_life es una aplicación Android para buscar y publicar viviendas en renta. Está construida con Kotlin, Jetpack Compose, Hilt y Firebase, y separa la aplicación en capas de presentación, dominio, datos y núcleo.

## Capas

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

El flujo de dependencias va de presentación a dominio y de dominio a datos. Los ViewModels reciben casos de uso inyectados con Hilt y exponen estado mediante `StateFlow`.

## Módulos y responsabilidades

- `core/constants`: colecciones de Firestore (`Users`, `Rentas`, `Messages`, `Chats`, `ComCatPropertyType`), campos de rentas, ruta de fotos en Storage, preferencias y configuración de Retrofit.
- `core/di`: `AppModule` registra casos de uso; `NetworkModule` provee Gson, OkHttp, Retrofit y clientes de Firebase. La URL base de Retrofit está en `Network.BASE_URL` y es un marcador (`https://api.example.com/`).
- `data/network`: servicios de catálogos, chat, rentas, usuarios, Firebase Auth, Cloud Messaging y DataStore. `CryptoManager` cifra preferencias con AES/GCM.
- `data/repository`: fachadas que combinan fuentes remotas y locales.
- `domain/models`: modelos `data class`, `sealed class Response` con estados `Success`, `Error`, `Loading` e `Idle`, y modelos temporales para formularios.
- `presentation`: pantallas agrupadas por rol, navegación con rutas enum, componentes reutilizables y validaciones centralizadas.

## Roles y navegación

Las rutas están definidas en `presentation/enums/Routes.kt`: `HOME`, `CHAT`, `INBOX`, `PROFILE`, `LOGIN`, `SIGN_UP` y `VERIFY_PROFILE`.

- `studentRoutes` registra las pantallas del inquilino: inicio, inbox, chat, perfil, login, registro y verificación.
- `landlordRoutes` registra login y registro para propietarios.
- La barra inferior usa `launchSingleTop` y `restoreState` para no duplicar destinos.

## Estado y formularios

- Los formularios usan eventos sellados (`LoginFormEvent`, `AddPropertyFormEvent`) procesados en un único `onEvent`.
- Las llamadas remotas devuelven `Response<T>`; la UI hace un `when` exhaustivo sobre carga, éxito, error e inactivo.
- `Validations` centraliza reglas de correo, contraseña, CURP, clave de elector, precio mínimo, imágenes y ubicación.
- Los componentes de UI reciben textos e iconos por recursos (`@StringRes`, `@DrawableRes`) y tienen `@Preview`.

## Datos y seguridad

- Firestore almacena usuarios, rentas, chats y mensajes; Firebase Storage guarda fotos en `Photos`.
- Firebase Auth gestiona el inicio y cierre de sesión; `MainScreenViewModel` observa el estado de autenticación.
- Firebase Messaging registra el token FCM en Firestore al iniciar sesión y al renovarse.
- DataStore guarda preferencias del usuario; los valores se cifran con AES/GCM/NoPadding, IV aleatorio de 12 bytes y tag de 128 bits.
- El manifest declara internet, ubicación, cámara y notificaciones. La cámara se marca como hardware opcional.
- Las reglas de backup y extracción de datos están declaradas en `res/xml`.

## Configuración

El proyecto usa `google-services.json` para Firebase y `compileSdk 35`, `minSdk 26` y `targetSdk 35` en `app/build.gradle.kts`. El version catalog está en `gradle/libs.versions.toml`.

Antes de compilar con un proyecto propio:

1. Crea un proyecto de Firebase con Authentication, Firestore, Storage, Realtime Database y Cloud Messaging si vas a usar todas las funciones.
2. Sustituye los archivos `google-services.json` por los de tu proyecto.
3. Configura la URL de API en `core/constants/Network.kt` si usas Retrofit.
4. Revisa la clave de Maps en `AndroidManifest.xml` y muévela a `local.properties` o a un recurso local.
5. Revisa las reglas de seguridad de Firestore y Storage antes de exponer datos.

Los archivos de configuración incluidos en el repositorio son de ejemplo; no reutilices claves ni proyectos ajenos en producción.

## Compilación y CI

Requisitos: JDK 21 y Android SDK con el nivel de compilación 35.

```bash
./gradlew :app:assembleDebug
./gradlew :app:testDebugUnitTest
```

`azure-pipelines.yml` ejecuta `assembleDebug` en Azure Pipelines con Gradle y JDK configurado por el agente. El proyecto incluye pruebas instrumentadas de ejemplo en `app/src/androidTest`; no hay una suite unitaria de negocio en el repositorio.

## Alcance y limitaciones

- El enlace de descarga en Google Play está marcado como "under construction".
- La URL base de Retrofit es un marcador y parte de la app depende de Firebase.
- El repositorio no declara licencia.
