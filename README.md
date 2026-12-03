# RutaLog Perú · App Courier

Tercera app del proyecto final (caso 14). La usa el personal que **recoge y entrega en la calle**: ve su ruta del día ordenada, escanea la guía al recoger y entrega con foto, firma, nombre y DNI de quien recibe. Todo funciona **sin señal** y se sincroniza al recuperarla.

```
App Courier (Compose · MVVM · Room) → API RutaLog (Vercel) → Neon (PostgreSQL)
```

La app nunca habla con el banco ni con la base de datos: todo pasa por la API.

## Arquitectura

Patrón **MVVM** con una sola fuente de verdad local: la pantalla observa al ViewModel, el ViewModel pide los datos al repositorio y el repositorio decide si lee de **Room** (sin conexión) o de la **API** (Retrofit). Lo que se registra sin señal queda en una cola con `uuidOperacion` y **WorkManager** lo envía al volver la conexión; el servidor no lo registra dos veces.

```mermaid
flowchart LR
  UI["ui/screens<br>(Jetpack Compose)"] --> VM["viewmodel<br>(StateFlow)"]
  VM --> REPO["data/repository"]
  REPO --> ROOM[("data/local<br>Room + cola de operaciones")]
  REPO --> API["data/remote<br>Retrofit"]
  W["worker<br>WorkManager"] --> REPO
  API -->|HTTPS + JWT| VERCEL["API RutaLog<br>(Vercel)"]
  VERCEL --> NEON[("Neon<br>PostgreSQL")]
  VERCEL --> BANCO["Banco Andino<br>/banco"]
  VERCEL -->|push| FCM["Firebase<br>Cloud Messaging"]
```

La estructura de carpetas está más abajo, en **Estructura (MVVM)**. Las reglas del courier (`model/ReglasCourier.kt`) son las mismas que valida la API, para que lo registrado sin señal no se rechace al sincronizar.

## Capturas

| Ruta del día (ML-04) | Recojo con escaneo | Cobro contraentrega | Entrega con foto y firma |
|---|---|---|---|
| <img src="docs/capturas/18-courier-ruta.jpg" width="200"> | <img src="docs/capturas/19-courier-parada-recojo.jpg" width="200"> | <img src="docs/capturas/23-courier-cobro-qr.jpg" width="200"> | <img src="docs/capturas/29-courier-entrega-evidencia.jpg" width="200"> |

> Capturas de las pruebas en celular (18/11/2026), antes del rediseño visual final; el flujo es el mismo.

## Cómo ejecutarla

**Instalar (lo más rápido):** descargar `RutaLog-Courier.apk` desde **Releases** (columna derecha de esta página) en un celular con Android 10 o superior, permitir "instalar apps de origen desconocido" y abrirla. Con este APK funciona todo, incluido **Entrar con Google**.

**O compilarla:** abrir esta carpeta en Android Studio y pulsar **Run**. Antes, copiar `app/google-services.json` (proyecto Firebase `rutalog-peru`): **no se sube a GitHub** porque contiene la clave del proyecto Firebase; se descarga en la consola de Firebase → Configuración del proyecto → Tus apps, o se pide al autor. Los APK de Releases ya lo traen, así que para instalar y probar no hace falta. En un APK compilado en otra PC, *Entrar con Google* necesita que la huella SHA-1 de esa PC se registre en Firebase; el ingreso con correo y clave funciona siempre.

La app usa la API publicada (`https://app-api-rutalog.vercel.app`), así que no hace falta levantar ningún servidor.

**Entrar:** `courier1@rutalog.pe`, clave `1234` (Rosa Huamán Torres, zona Lima y Callao). Al entrar, aceptar los permisos de **ubicación** y de **notificaciones**.

**Recorrido de 5 pasos:**

1. **Ruta del día:** el mapa muestra las paradas numeradas (naranja = recojo, verde = entrega) y arriba los km del orden ML-04 frente al orden de registro. Con las flechas ↑↓ se reordena a mano.
2. **Recojo:** abrir una parada de **recojo** → *Escanear guía y recoger* (o *Escribir la guía a mano*). Si la guía no es la de la parada, la app lo avisa. Con la correcta, el envío pasa a RECOGIDO con hora y GPS.
3. **Reparto:** en la misma parada, *Salir a la ciudad de destino* y luego *Salir a reparto*. La parada pasa a ser de **entrega**.
4. **Entrega:** *Entregar con foto y firma* → tomar la foto, firmar con el dedo, nombre y DNI de quien recibe → *Cerrar entrega*. Sin foto o firma no deja cerrar.
5. **Entrega fallida:** en otra parada de entrega, *Entrega fallida* → motivo y foto de la fachada. Al tercer intento el envío vuelve al remitente.

**Sin señal:** activar el modo avión y repetir los pasos 2 a 5. Todo queda guardado con su hora real; la pestaña *Sincronizar* muestra la cola, y al quitar el modo avión se envía sola.

**Para ver el resultado en las otras apps:**
- **App Admin** (`supervisor@rutalog.pe` / `1234`): asignar más envíos a Rosa (*Asignar*) y ver y reprogramar las entregas fallidas.
- **App Cliente** (`cliente@rutalog.pe` / `1234`): en el seguimiento del envío aparecen los pasos con su hora y la prueba de entrega.

**Dos límites que pide la ficha:**
- Un envío **contraentrega** no se entrega sin el cobro con QR confirmado (RN-02). Ese cobro llega en la fase de pagos con Banco Andino; por ahora la app explica el motivo y no deja cerrar la entrega.
- Para escanear, la guía debe estar en un código QR o de barras. Si no se tiene impresa, se usa *Escribir la guía a mano*.

## Requisitos que cubre

| Requisito | Cómo se cumple |
|---|---|
| RF-C01 Ruta del día | Paradas ordenadas con ML-04 (vecino más cercano + 2-opt) en el mapa (OpenStreetMap) y en lista |
| RF-C02 Reordenar | Flechas para subir o bajar cada parada; el orden manual se guarda en el servidor |
| RF-C03 Recojo | Escanear la guía (o escribirla): el envío pasa a RECOGIDO con hora y GPS; si no es la guía de la parada, avisa |
| RF-C04 Entrega | Foto, firma en pantalla, nombre y DNI de quien recibe; sin foto y firma no se cierra (RN-03) |
| RF-C05 Contraentrega | Si el envío cobra contraentrega, no se entrega sin cobro confirmado (RN-02). El cobro con QR llega en la fase de pagos |
| RF-C07 Entrega fallida | Motivo y foto de la fachada; al tercer intento el envío vuelve al remitente (RN-05) |
| RF-C08 Offline | Cola local con UUID y hora real de cada registro (RN-06); WorkManager la envía al volver la señal |
| Notificaciones | Aviso cuando el operador asigna paradas nuevas (revisión cada 15 minutos) |

## Estructura (MVVM)

```
com.example.rutalogcourier
├── data/
│   ├── local/        Room: usuarios, paradas, resumen_ruta, operaciones_pendientes, sync_metadata
│   ├── remote/       Retrofit: ApiService, DTOs y clasificación de respuestas (ResultadoApi)
│   └── repository/   AuthRepository, RutaRepository (registra en Room + cola), SyncRepository
├── di/               AppContainer
├── model/            Parada, EstadoEnvio, ReglasCourier (las mismas reglas de la API)
├── ui/
│   ├── components/   MapaRuta (osmdroid), PanelFirma, Cámara, componentes comunes
│   ├── navigation/   AppNavigation
│   └── screens/      Splash, Login, Ruta del día, Parada, Entrega, Fallida, Sincronizar
├── util/             GPS, escáner de guías, compresión de imágenes, notificaciones
├── viewmodel/        AuthViewModel, RutaViewModel, SyncViewModel
└── worker/           SyncWorker
```

## Librerías propias de esta app

| Librería | Para qué |
|---|---|
| `osmdroid` | Mapa de OpenStreetMap, gratis y sin clave |
| `play-services-location` | GPS de cada recojo, entrega o fallida |
| `play-services-code-scanner` | Escanear la guía. Trae su propia pantalla de cámara: la app no pide permiso de cámara |

La foto se toma con la app de cámara del teléfono y se comprime (máximo 1280 px y ~350 KB) antes de guardarla.

## Cuentas de prueba

`courier1@rutalog.pe` … `courier10@rutalog.pe` (clave `1234`). Cada courier ve solo los envíos que el operador le asignó desde la App Admin.

## Pruebas

- `gradlew testDebugUnitTest`: reglas del courier y clasificación de respuestas de la API.
- En la API: `pruebas/probar-courier.js` recorre todo el flujo (ruta, reorden, recojo, entrega, fallida, fotos y permisos).
