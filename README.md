# RustCord para Android 📱

**Cliente nativo y ligero de Discord para Android**, hecho desde el proyecto de escritorio [VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord) reutilizando su crate de red (`crates/discord`: REST + gateway con TLS estilo Chrome).

Sin Electron, sin navegador, sin WebView: **un solo proceso nativo** (Rust + egui/OpenGL ES), arranque directo y consumo mínimo (una única conexión WebSocket al gateway, sin polling).

> ⚠️ **Aviso:** RustCord no es oficial ni está respaldado por Discord. Los clientes de terceros van contra los Términos de Servicio de Discord y tu cuenta podría ser marcada. Úsalo bajo tu propio riesgo y solo con tu propia cuenta.

## 📦 Instalar

1. Descarga **`RustCord-Android.apk`** (arm64-v8a, Android 8.0 o superior) desde este repo o desde la sección [Releases](https://github.com/4lexzx/RustCordApK/releases).
2. Ábrelo en el teléfono y acepta instalarlo (Android pedirá permiso para instalar desde el navegador/archivos si es la primera vez).
3. Abre **RustCord**: entra **de frente a la página oficial de Discord** (discord.com/login) dentro de la app, igual que el login del RustCord de PC abre su página al arrancar. Escribes tu correo y contraseña ahí —solo la página de Discord los ve— y al terminar, la app entra con tu sesión y la recuerda. Si sales sin entrar, la tarjeta de acceso te deja reintentarlo, **«Probar el modo demo»** sin cuenta o pegar un token a mano (avanzado).

> La APK pesa ~13 MB: es el binario nativo de Rust, sin Electron ni motor de navegador para la interfaz (el WebView solo aparece en el acceso, como en PC).

La APK va firmada con clave de debug: sirve para probar; las actualizaciones se instalan encima sin perder el token guardado.

## ✨ Qué hace esta versión

- ✅ Acceso con tu cuenta real: página oficial de Discord dentro de la app (correo, contraseña, 2FA, captcha o QR los pone Discord), igual que el login del RustCord de PC
- ✅ Interfaz estilo Discord: barra de servidores, canales por categorías, chat con avatares y mensajes agrupados, panel de miembros, pantalla de mensajes directos
- ✅ Servidores, canales de texto/foro/hilos y mensajes directos (DMs)
- ✅ Leer mensajes (historial REST) y recibirlos en vivo por el gateway — sin sondear, por eso gasta poco
- ✅ Enviar mensajes
- ✅ Modo demo sin cuenta para probar la interfaz
- ✅ **Canales de voz funcionando**: unirse/salir con el mismo crate `voice` del desktop (Opus + cifrado DAVE), ver quién está en cada sala, anillo verde al hablar, silenciarse/ensordecerse y salir desde el panel «Conectado» (pide permiso de micrófono al tocar una sala)
- ✅ Fotos reales: iconos de servidores y avatares de usuarios/DMs/miembros desde el CDN de Discord
- 🚧 En camino: video/Go Live (cámaras y compartir pantalla del crate `voice`), imágenes/adjuntos en el chat, notificaciones push

## 🖼️ Capturas (Galaxy A34, hardware real)

| Acceso real de Discord | Chat (demo) | Canales |
|---|---|---|
| ![Login de Discord](capturas/login-discord-real.png) | ![Chat demo](capturas/chat-demo.png) | ![Canales](capturas/canales.png) |

## 🔒 Privacidad

- Sin telemetría ni rastreo.
- El token solo se envía a `discord.com` y se guarda en el almacenamiento privado de la app (`token.txt` en los datos internos).
- `android:allowBackup="false"`: el token no sale en copias de seguridad.

## 🛠️ Compilarla tú mismo

Necesitas: Rust (1.98+), el SDK/NDK de Android, CMake + Ninja. En Windows, desde la raíz del proyecto RustCord:

```powershell
cd apps\rustcord-android
.\build-apk.ps1            # debug
.\build-apk.ps1 -Release   # release optimizada (origen de la APK de este repo)
.\build-apk.ps1 -Release -Install   # compila e instala con adb
```

El script pone solo el entorno de cross-compilación (el NDK 30 exige el triple versionado `aarch64-linux-android26` y BoringSSL necesita Ninja).

## 📄 Licencia

RustCord se distribuye bajo la **PolyForm Noncommercial License 1.0.0** (uso no comercial). Toda copia debe conservar este aviso:

`Required Notice: Copyright (c) 2026 VRonGitHub (https://github.com/VRonGitHub/RustCord)`

Hecho con 🦀 Rust. No afiliado a Discord Inc.; los nombres/logos de Discord pertenecen a Discord Inc.
