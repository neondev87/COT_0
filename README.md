# COT_0

Aplicación de salas de chat grupal temporales con acceso por código QR, hecha en C# y .NET 8. El anfitrión abre la sala desde una aplicación de escritorio para Windows; los invitados entran desde el navegador del celular, sin instalar nada ni crear una cuenta.

Proyecto personal.

## Vista previa

Capturas tomadas en local, sin túnel público y con invitados ficticios.

**Acceso del anfitrión:** aplicación de escritorio en WinUI 3, con modos HOST y ADMIN.

![Acceso del anfitrión en la aplicación de escritorio](docs/images/cot0-acceso-anfitrion.png)

**Panel del anfitrión:** desde aquí se abre la sala, se cambia el fondo, se administran las cuentas y se accede a la tienda de emotes y a la música.

![Panel principal del anfitrión](docs/images/cot0-panel-anfitrion.png)

**Sala activa:** el QR que escanean los invitados, la URL de la sala y la lista de personas conectadas en tiempo real.

![Sala activa con código QR y tres invitados conectados](docs/images/cot0-sala-qr.png)

**Invitados desde el celular:** registro en la sala y chat en tiempo real con emojis.

<p>
  <img src="docs/images/cot0-unirse.png" alt="Pantalla para unirse a la sala" width="300">
  &nbsp;
  <img src="docs/images/cot0-chat.png" alt="Chat de la sala con tres invitados y emojis" width="300">
</p>

## Cómo funciona

1. Al iniciar, la aplicación de escritorio levanta un servidor web interno (Blazor Server y SignalR) en `http://localhost:5050`.
2. Cuando el anfitrión elige **GENERAR QR**, se abre un túnel de Cloudflare que entrega una URL pública temporal.
3. La sala muestra un QR que apunta a `{URL pública}/join`.
4. Cada invitado elige nombre, foto y escudo de facultad, y entra al chat en tiempo real.

Los usuarios conectados, los mensajes, las notas de voz y las imágenes del chat se guardan en memoria y se borran al cerrar la sala. No hay base de datos: el equipo del anfitrión solo conserva archivos locales con sus cuentas, compras de emotes, preferencias, visitas y sesiones. El registro de visitas incluye el nombre de cada invitado y la hora de entrada.

## Funcionalidades

**Chat para invitados**
- Mensajes en vivo agrupados por autor, indicador de escritura y avisos de entrada y salida.
- Imágenes de hasta 5 MB, reducidas en el navegador y validadas en el servidor, con un tope total por sala.
- Notas de voz de hasta 60 segundos. Las grabadas en WebM/Opus se convierten a WAV en el servidor.
- Edición del perfil, reconexión automática y guía de uso en `/manual`.

**Panel del anfitrión**
- Apertura y cierre de la sala, QR, lista de conectados y expulsión de invitados.
- Biblioteca de música con portadas y control de volumen.
- Fondos de imagen o video para el inicio y la sala.
- Manual interactivo con vistas de ejemplo.

**Tienda de emotes**
- Búsqueda en el catálogo público de 7TV, con compra individual o por carrito.
- Compra simulada: los precios son de muestra y no se realiza ningún cobro. Cada cuenta puede obtener 10 emotes cada 24 horas.
- Tickets en PDF por cada compra.
- Los emotes adquiridos por el anfitrión se habilitan en su sala. Los invitados pueden reportarlos y el anfitrión puede quitarlos o restaurarlos.

**Cuentas**
- Modo HOST: hasta 20 cuentas locales con pregunta secreta para recuperar el acceso y foto de perfil.
- Modo ADMIN: hasta 5 administradores, que pueden consultar las compras de todas las cuentas y eliminar cuentas.
- Contraseñas y respuestas secretas protegidas con PBKDF2-SHA256 y sal propia.

## Tecnologías

| Área | Tecnología |
|---|---|
| Lenguaje y plataforma | C#, .NET 8 |
| Aplicación de escritorio | WinUI 3 (Windows App SDK 1.8), CommunityToolkit.Mvvm |
| Aplicación web | ASP.NET Core, Blazor Server, SignalR, CSS y JavaScript |
| Audio | Concentus (decodificación de Opus) |
| QR y documentos | QRCoder, PDFsharp |
| Persistencia local | Archivos JSON |
| Servicios externos | Cloudflare Tunnel (`cloudflared`), API de 7TV |

## Requisitos

- Windows 10 (versión 1809 o posterior) o Windows 11, de 64 bits.
- [SDK de .NET 8](https://dotnet.microsoft.com/download/dotnet/8.0). Con un SDK más reciente también hace falta el runtime de .NET 8.
- `cloudflared` para abrir salas desde la aplicación de escritorio.
- Conexión a internet para el túnel y los emotes.
- `ffmpeg` es opcional: si está en el `PATH`, se usa para obtener el cuadro fijo de los videos de fondo.

El Windows App SDK se incluye en la carpeta de compilación, por lo que no requiere instalación aparte.

## Instalación

```powershell
git clone https://github.com/neondev87/COT_0.git
cd COT_0
winget install Cloudflare.cloudflared
dotnet build COT_0.sln
```

## Configuración

La configuración está en `COT_0.Host/appsettings.json` y se copia junto al ejecutable al compilar.

| Clave | Uso |
|---|---|
| `Paths:MediaRoot` | Carpeta local de multimedia; debe ajustarse en cada equipo |
| `Web:Url` | Dirección del servidor interno (`http://localhost:5050`) |
| `Tunnel:CloudflaredPath` | Ruta de `cloudflared`, si no está en el `PATH` |
| `Tunnel:StartTimeoutSeconds` | Tiempo máximo de espera del túnel |
| `Audio:InitialTrack`, `Audio:DefaultVolume` | Pista y volumen iniciales |
| `Background:DefaultFile` | Fondo inicial |
| `Store:DailyLimit`, `Store:CooldownHours` | Cupo de la tienda de emotes |
| `Usuarios:Maximo`, `Admin:Maximo` | Límite de cuentas |

### Archivos multimedia

La música, los fondos y los videos no forman parte del repositorio. `Paths:MediaRoot` debe apuntar a una carpeta con esta estructura:

```
COT_0_P\
├── fondos\      ← imágenes o videos de fondo
├── musica\      ← .mp3, .wav, .m4a, .aac o .wma; la pista inicial es Audio_02
├── portadas\    ← .jpg, .png o .webp con el mismo nombre que la canción
├── gifs\        ← lain_tele_web.mp4 y lain_despedida.mp4 (manual del anfitrión)
└── manual\      ← notificacion.mp3, estatica.wav, lain.mp4 y lain-poster.jpg
```

Ejemplo:

```json
"Paths": { "MediaRoot": "C:\\Users\\TU_USUARIO\\Documents\\COT_0_P" }
```

Si falta una carpeta, la aplicación funciona sin ese contenido y lo indica en la pantalla correspondiente.

## Uso

```powershell
dotnet run --project COT_0.Host
```

1. En la primera ejecución, elige **Registrar usuario**. El nombre admite solo letras y la contraseña debe tener de 8 a 20 caracteres, con al menos un número y un carácter especial.
2. Inicia sesión y configura la pregunta secreta.
3. Elige **GENERAR QR** y comparte el código con los invitados.
4. Al terminar, elige **CERRAR SALA** para desconectar a todos y detener el túnel.

Para probar solo la aplicación web, sin el escritorio ni el túnel:

```powershell
dotnet run --project COT_0.Web
```

La sala se abre automáticamente en `http://localhost:5050`.

### Ejecución comprobada

El 21 de diciembre de 2026 se comprobó en Windows 11 con el SDK de .NET 8.0.428, instalado con `winget install --id Microsoft.DotNet.SDK.8 -e`:

- `dotnet build COT_0.sln` compiló sin advertencias ni errores.
- `dotnet run --project COT_0.Web` levantó la sala en `http://localhost:5050`, solo en la interfaz local. Desde un navegador en vista de celular se probó la entrada a la sala con nombre y facultad y el envío de mensajes entre dos invitados.
- En la aplicación de escritorio se registró una cuenta de anfitrión ficticia, se configuró la pregunta secreta y se abrió una sala con **GENERAR QR**, con tres invitados conectados desde el navegador. Para las capturas, `cloudflared` se reemplazó por un script local que solo devuelve una URL ficticia (`cot0-demo-local.trycloudflare.com`), así que no se abrió ningún túnel público y el QR de la captura no lleva a ninguna sala. No se probó la tienda de emotes.
- La guía `/manual` carga, pero sus videos e imágenes dependen de la carpeta `Paths:MediaRoot`, que no está en el repositorio.

## Estructura del proyecto

```
COT_0/
├── COT_0.sln
├── COT_0.Core/    ← modelos e interfaces compartidas, sin dependencias
├── COT_0.Web/     ← aplicación de los invitados: páginas, hub, voz, imágenes y emotes
├── COT_0.Host/    ← aplicación de escritorio: cuentas, sala, tienda, música y fondos
└── docs/          ← documentación técnica y de pruebas
```

`COT_0.Host` depende de `COT_0.Web` y `COT_0.Core`; `COT_0.Web` depende de `COT_0.Core`. El árbol comentado está en [`docs/ESTRUCTURA.md`](docs/ESTRUCTURA.md).

Los datos locales se guardan en `%LocalAppData%\COT_0\`. Para restablecer la aplicación, ciérrala y elimina esa carpeta; se perderán las cuentas, las compras, las fotos y los registros.

## Solución de problemas

| Problema | Qué revisar |
|---|---|
| No se encuentra `cloudflared` | Instálalo y abre una terminal nueva, o indica su ruta en `Tunnel:CloudflaredPath` |
| El túnel tarda o no responde | Conexión a internet, firewall y `Tunnel:StartTimeoutSeconds` |
| El puerto 5050 está ocupado | Cierra otra instancia de la aplicación o cambia `Web:Url` |
| No hay música, fondo o sonido | Que `Paths:MediaRoot` y los nombres de archivo coincidan con la configuración |
| La búsqueda de emotes tarda | La API de 7TV puede demorar; el límite es `Chat:EmoteRequestTimeoutSeconds` |
| El micrófono no funciona en el celular | El navegador lo permite solo por HTTPS: usa la URL del túnel, no la IP local |
| El enlace anterior dejó de funcionar | La URL del túnel cambia en cada sesión; comparte el QR nuevo |

## Estado del proyecto

**Implementado:** las funciones descritas en este documento están presentes en el código.

**Limitaciones:**

- La aplicación del anfitrión funciona solo en Windows de 64 bits.
- Cada instancia administra una sola sala.
- Cualquier persona con el enlace puede entrar mientras la sala está abierta; el código de sala es informativo y no se solicita.
- La música se agrega copiando archivos a la carpeta; no hay carga desde la interfaz.
- No hay un proyecto de pruebas automatizadas. Las pruebas manuales y los casos sin verificar están en [`docs/PRUEBAS_MANUALES.md`](docs/PRUEBAS_MANUALES.md) y [`docs/qa/`](docs/qa/).
- Los pendientes técnicos están en [`docs/PENDIENTES_LIMPIEZA.md`](docs/PENDIENTES_LIMPIEZA.md).
