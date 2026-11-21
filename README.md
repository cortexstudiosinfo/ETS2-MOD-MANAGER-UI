<div align="center">

<img src="assets/truck-manager-header.svg" alt="Truck Manager — Your mods. Your routes. Your setup." width="1200">

# Truck Manager

**One Windows app for your mods, profiles, jobs and driving setup in ETS2 & ATS.**

[![Latest release](https://img.shields.io/github/v/release/cortexstudiosinfo/ETS2-MOD-MANAGER-UI?style=flat-square&color=6ce4cf&label=Download)](https://github.com/cortexstudiosinfo/ETS2-MOD-MANAGER-UI/releases/latest)
![Platform](https://img.shields.io/badge/Windows-Desktop-173f50?style=flat-square)
![New release](https://img.shields.io/badge/Update-V5.9.0-6ce4cf?style=flat-square)

[**Download**](https://github.com/cortexstudiosinfo/ETS2-MOD-MANAGER-UI/releases/latest) · [**Join Discord**](https://discord.gg/UUfsc89HNv) · [**Support**](mailto:cortex.studios.info@gmail.com) · [**Español**](#español)

</div>

## What's new in V5.9.0

- **ETS2 bus routes:** create bus routes with Job Dispatcher from the desktop app or the in-game F8 panel.
- **Bug fixes.**
- **Translations:** the full interface is available in all 13 supported languages.

[**Download V5.9.0 for Windows**](https://github.com/cortexstudiosinfo/ETS2-MOD-MANAGER-UI/releases/tag/V5.9.0)

### Previous release highlights: V5.8.0

- **F8 map:** company logos, grouping of nearby locations and responsive layout improvements.
- **3D previews:** better handling of original textures, materials, paint, transparency and normal maps for trucks, trailers and cargo in ETS2 and ATS.
- **Recovery and diagnostics:** improved handling of incomplete texture resources and preview details in the diagnostic export.
- **Live jobs:** guarded discovery has been updated for recent game builds, including ATS 1.62. A company-trailer job in ATS was tested by a user; availability depends on the game version, profile, job type and active mods.

Some shader effects and reflections remain approximate in the 3D preview. Steam Cloud profiles have feature restrictions. The existing Job Dispatcher job types remain available where supported; consult readiness messages before accepting a job.

### Previous release: V5.7.0


Create custom jobs from the desktop or directly inside **ETS2 and ATS**, with expanded map support, more control over your delivery and improved profile editing.

### Video preview / Vista previa

[![Watch Truck Manager V5.7.0 on YouTube](https://img.youtube.com/vi/RGKkeQpaihk/maxresdefault.jpg)](https://www.youtube.com/watch?v=RGKkeQpaihk)

[▶ Watch the demonstration / Ver la demostración](https://www.youtube.com/watch?v=RGKkeQpaihk)

### Job Dispatcher inside the game

Press **F8** to open the in-game Job Dispatcher without switching away from your game. The desktop and in-game interfaces provide the same job-creation features:

- **Current location:** detect your departure location when you are at a company.
- **3D preview:** review your cargo and, for Quick Jobs, the selected truck before creating the job.
- **Route preferences and delivery difficulty:** adjust the available options to suit the delivery you want to create.
- **Freight jobs:** collect a company trailer, use your own attached trailer, or choose a Quick Job with a supplied truck.
- **Bus routes in ETS2:** select your departure, destination and a compatible bus.

### Expanded maps and mod compatibility

V5.7.0 improves compatibility with installed mods and adds support for map expansions such as **ProMods**, including their cities and map data.

Prepare the Job Dispatcher resources in Truck Manager for your selected game and profile. If the F8 map is missing information or the preparation is outdated, return to **Job Dispatcher in the desktop application** and run the preparation again. Compatibility depends on the installed game version and active mod combination.

### More choice for Quick Jobs

Choose a truck from a list of recommendations for your selected cargo. The 3D preview includes both the cargo and the chosen Quick Job truck, so you can review the combination before continuing.

### Faster profile editing and Steam Cloud support

Profile editing is faster and smoother, with additional Job Dispatcher fixes. Profiles with **Steam Cloud enabled** are now supported, although some features remain unavailable for those profiles.

### Keep Truck Manager running in the background

Closing the window keeps Truck Manager running in the **Windows system tray**, including the hidden-icons area. You can reopen it from its tray icon.

For F8 to work, Truck Manager must remain running with the correct game and profile selected. Choosing **Exit** from the tray closes the application completely.

## Your tools at a glance

| Tool | What you can do |
|---|---|
| **Load order** | Find local and Steam Workshop mods, enable or disable them, organize categories, use Auto Sort and save the load order to your selected profile. |
| **Presets** | Save mod combinations, share them with codes and import another player's setup. |
| **Profiles & saves** | Detect ETS2 and ATS profiles, select a save and use a custom game home directory. Steam Cloud profiles have feature restrictions. |
| **Profile Editor** | Edit player/company details, money, level and skills; unlock map progress, dealerships and recruitment agencies where supported. |
| **Job Dispatcher** | Create freight jobs in ETS2 and ATS and bus routes in ETS2 from the desktop app or the F8 panel. |
| **RPM & LED Studio** | Configure Logitech G923 RPM LEDs, engine-start effects, gear-change blinking and reverse effects. Adjust thresholds and wheel-centering settings. |
| **Account** | Link Discord, view your account information and manage language preferences. |

Presets share a **mod configuration**, not the mod files. Install the required local or Workshop mods separately.

### Choose your job type

| Mode | Your setup |
|---|---|
| **Company trailer / Pick up trailer** | Use your truck and collect the job's trailer at the selected company. |
| **Your trailer** | Use your attached personal trailer and select compatible cargo, departure and destination companies. |
| **Quick job** | Choose a supplied truck recommended for the selected cargo, without needing to own one. |
| **Bus route (ETS2)** | Choose a departure, a destination and a compatible bus. |

Job preparation depends on the loaded profile and game state. Follow the application's readiness message before accepting a generated offer.

Adapters validate the running game before applying changes. A game update may require an application or adapter update; support for every future version or mod combination is not guaranteed.

## Truck Tuning — Beta Testers only

**Exclusive to Beta Testers.** Link your Discord account with the **Beta Tester** role to access Truck Tuning.

Live controls for the currently loaded truck in **ETS2 and ATS**:

- **Engine power** adjustment.
- **Gear length** adjustment.
- **Default truck** reset.
- **No Damage** control.
- **Local speed-limiter** control.

Availability depends on the detected truck and game version. Truck Manager automatically retries detection and reconnects when the loaded session changes. Wait until the controls are ready before applying an adjustment.

> [!WARNING]
> **Use Truck Tuning in single player only.** Engine, gearing, No Damage and speed-limiter modifications can result in a **TruckersMP ban**. Detection by the app does not mean a feature is permitted on a multiplayer server.

## Get started

1. Download the official executable from [Releases](https://github.com/cortexstudiosinfo/ETS2-MOD-MANAGER-UI/releases/latest).
2. Open Truck Manager, select **ETS2** or **ATS**, then choose your profile.
3. Open **Job Dispatcher** in Truck Manager and complete the resource preparation when prompted.
4. Start the selected game and load the matching profile.
5. Keep Truck Manager running, either with its window open or in the system tray, and press **F8** in the game.
6. Select your job type, departure and destination. For freight, choose compatible cargo and delivery options. For a bus route in ETS2, choose a compatible bus.

**Current location works when you are at a company.** If you are elsewhere, choose the departure manually.

Keep a recent manual save before editing profile or save data. Link your Discord account when a feature requires verified access. Available local tools can be used offline; online services require a connection.

No Python installation or database configuration is required for the official executable.

**V5.0.0 and later are closed source.** This repository does not contain the current application source code. GitHub's automatic source-code ZIP is not the Windows installer.

### Need help?

Include your app version, game, selected feature, reproduction steps and latest log when contacting support. Remove personal information before posting logs publicly.

[Discord support](https://discord.gg/UUfsc89HNv) · [Email](mailto:cortex.studios.info@gmail.com)

---

## Español

<details>
<summary><strong>Funciones, novedades y primeros pasos</strong></summary>

### Tu configuración de ETS2 y ATS en una aplicación

Truck Manager reúne mods, orden de carga, presets, perfiles, trabajos y ajustes de conducción en Windows.

### Novedades de V5.9.0

- **Rutas de autobús en ETS2:** créalas desde Job Dispatcher en la aplicación o en el panel F8 del juego.
- **Corrección de errores.**
- **Traducciones:** toda la interfaz está disponible en los 13 idiomas compatibles.

[**Descargar V5.9.0 para Windows**](https://github.com/cortexstudiosinfo/ETS2-MOD-MANAGER-UI/releases/tag/V5.9.0)

#### Cambios destacados de V5.8.0

- **Mapa F8:** mejora de logos, agrupación de ubicaciones y diseño adaptable.
- **Vistas previas 3D:** mejor tratamiento de texturas, materiales, pinturas, transparencias y normales de camiones, remolques y cargas de ETS2 y ATS.
- **Recuperación y diagnósticos:** mejor tratamiento de recursos de textura incompletos y detalles de la vista previa en el diagnóstico exportado.
- **Trabajos en vivo:** detección protegida actualizada para versiones recientes, incluido ATS 1.62. Un usuario ha probado un trabajo con remolque de empresa en ATS; la disponibilidad depende de la versión, perfil, modalidad y mods activos.

Algunos efectos y reflejos de la vista 3D siguen siendo aproximados. Los perfiles Steam Cloud mantienen restricciones en algunas funciones. Las modalidades existentes del Job Dispatcher están disponibles cuando son compatibles; revisa los avisos de preparación antes de aceptar un trabajo.

#### Versión anterior: V5.7.0


Crea trabajos personalizados desde Truck Manager o directamente dentro de **ETS2 y ATS**, con compatibilidad ampliada para mapas, más opciones de entrega y un editor de perfiles más rápido.

#### Job Dispatcher dentro del juego

Pulsa **F8** para abrir el Job Dispatcher sin cambiar de ventana. La aplicación y la interfaz del juego ofrecen las mismas funciones para crear trabajos:

- **Ubicación actual:** detecta el punto de salida cuando estás en una empresa.
- **Vista previa 3D:** revisa la carga y, en los trabajos rápidos, el camión seleccionado.
- **Preferencias de ruta y dificultad de entrega:** ajusta las opciones disponibles para preparar el trabajo.
- **Trabajos de mercancías:** recoge el remolque de una empresa, usa tu propio remolque enganchado o elige un trabajo rápido con un camión proporcionado.
- **Rutas de autobús en ETS2:** elige el origen, el destino y un autobús compatible.

#### Mapas ampliados y compatibilidad con mods

Se mejora la compatibilidad con los mods instalados y se añade soporte para expansiones de mapa como **ProMods**, incluyendo sus ciudades y datos del mapa.

Prepara los recursos del Job Dispatcher para el juego y perfil seleccionados. Si faltan datos en el mapa de F8 o la preparación está desactualizada, entra en **Job Dispatcher desde Truck Manager** y vuelve a realizarla. La compatibilidad depende de la versión del juego y de la combinación de mods activos.

#### Más opciones en trabajos rápidos

Elige un camión de la lista de recomendaciones para la carga seleccionada. La vista 3D muestra tanto la carga como el camión elegido antes de continuar.

#### Editor más rápido y perfiles Steam Cloud

La edición de perfiles es más rápida y fluida, y se incorporan correcciones del Job Dispatcher. Se añade compatibilidad con perfiles que tienen **Steam Cloud activado**, aunque algunas funciones permanecen deshabilitadas en esos perfiles.

#### Funcionamiento en segundo plano

Al cerrar la ventana, Truck Manager permanece en la **bandeja del sistema de Windows**, incluida la zona de iconos ocultos. Puedes volver a abrirlo desde su icono.

Para utilizar F8, Truck Manager debe seguir ejecutándose con el juego y perfil correctos seleccionados. La opción **Salir** de la bandeja cierra la aplicación por completo.

### Herramientas principales

- **Orden de carga:** mods locales y de Workshop, categorías, activación, orden automático y guardado en el perfil.
- **Presets:** guarda combinaciones, compártelas mediante códigos e importa las de otros jugadores. Los presets no descargan los mods.
- **Perfiles y partidas:** detección de ETS2/ATS, selección de partidas, directorios personalizados y perfiles Steam Cloud con restricciones.
- **Editor de perfiles:** datos del jugador y empresa, dinero, nivel, habilidades, mapa, concesionarios y agencias, según la compatibilidad.
- **Job Dispatcher:** crea trabajos de mercancías en ETS2 y ATS y rutas de autobús en ETS2 desde la aplicación o el panel F8.
- **RPM y LED Studio:** LEDs del Logitech G923, efectos de arranque, cambio de marcha y marcha atrás, umbrales y centrado del volante.
- **Cuenta:** vinculación con Discord, información de roles y selección de idioma.

Los adaptadores validan el juego antes de aplicar cambios. Las actualizaciones del juego pueden requerir actualizar Truck Manager o sus adaptadores.

### Truck Tuning — exclusivo para Beta Testers

**Esta función es exclusiva para Beta Testers.** Vincula tu cuenta de Discord con el rol **Beta Tester** para acceder a Truck Tuning.

Controles en tiempo real de potencia, longitud de marchas, restauración **Default truck**, **No Damage** y limitador local para ETS2 y ATS. Su disponibilidad depende del camión y la versión del juego. Truck Manager reintenta la detección y se reconecta automáticamente cuando cambia la sesión cargada. Espera a que los controles estén listos antes de aplicar un ajuste.

**Úsalo solo en un jugador. Modificar potencia, marchas, daños o limitadores puede provocar un baneo en TruckersMP.** Que la aplicación detecte el juego no implica que un servidor permita esas modificaciones.

### Empezar y obtener ayuda

1. Descarga el ejecutable oficial desde [Releases](https://github.com/cortexstudiosinfo/ETS2-MOD-MANAGER-UI/releases/latest).
2. Abre Truck Manager y selecciona el juego y tu perfil.
3. Entra en **Job Dispatcher** y completa la preparación de recursos cuando se solicite.
4. Inicia el juego y carga el mismo perfil.
5. Mantén Truck Manager abierto o en segundo plano y pulsa **F8**.
6. Elige el tipo de trabajo, el origen y el destino. Para mercancías, selecciona la carga y las opciones de entrega. Para una ruta de autobús en ETS2, elige un autobús compatible.

**La detección de ubicación requiere estar en una empresa.** Si estás en otro lugar, selecciona la salida manualmente.

Conserva una partida manual reciente antes de editar perfiles o partidas. Vincula Discord si la función requiere acceso verificado. Las herramientas locales disponibles pueden utilizarse sin conexión; los servicios online requieren conexión.

No necesitas Python ni configurar una base de datos. Para obtener ayuda, entra en [Discord](https://discord.gg/UUfsc89HNv).

Al solicitar ayuda, indica versión, juego, pasos para reproducir el problema y el último registro, eliminando datos personales antes de publicarlo.

**V5.0.0 y posteriores son de código cerrado.** Este repositorio no contiene el código actual de la aplicación; el ZIP de código fuente de GitHub no es el instalador.

</details>

---

<div align="center">

**Cortex Studios · Truck Manager**

[Download](https://github.com/cortexstudiosinfo/ETS2-MOD-MANAGER-UI/releases/latest) · [Discord](https://discord.gg/UUfsc89HNv) · [Email](mailto:cortex.studios.info@gmail.com)

</div>

