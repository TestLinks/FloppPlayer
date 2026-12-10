<div align="center">

# FloppPlayer

**Tu música local y YouTube Music, juntas en un solo reproductor para Android.**

[![Release](https://img.shields.io/github/v/release/TestLinks/FloppPlayer?include_prereleases&label=versi%C3%B3n&color=6366f1)](https://github.com/TestLinks/FloppPlayer/releases)
[![Descargas](https://img.shields.io/github/downloads/TestLinks/FloppPlayer/total?label=descargas&color=22c55e)](https://github.com/TestLinks/FloppPlayer/releases)
![Android](https://img.shields.io/badge/Android-8.0%2B-3ddc84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7f52ff?logo=kotlin&logoColor=white)
[![Discord](https://img.shields.io/badge/Discord-Comunidad-5865F2?logo=discord&logoColor=white)](https://discord.gg/rTGF5xhe3h)

[**Descargar la última versión**](https://github.com/TestLinks/FloppPlayer/releases/latest) · [Novedades](RELEASE_NOTES.md) · [Discord](https://discord.gg/rTGF5xhe3h)

</div>

---

FloppPlayer es un reproductor de música gratuito para Android. Junta en un solo lugar las canciones que tienes en el móvil y tu cuenta de YouTube Music: los Me gusta y las playlists se sincronizan con tu cuenta, y el buscador busca a la vez en tu música, en YouTube Music y en YouTube.

Y en toda la app te acompaña **Lynx**, un lince café que surfea la barra de progreso.

> [!NOTE]
> FloppPlayer está en **alpha**. Puede haber errores; si encuentras uno, cuéntalo en [Discord](https://discord.gg/rTGF5xhe3h) o abre un [issue](https://github.com/TestLinks/FloppPlayer/issues).

## Capturas

<div align="center">
  <img src="https://file.garden/alVrmPF1qmak3SyZ/FloppPlayer/buscador.png" width="200" alt="Buscador con filtro Canciones y Videos" />
  <img src="https://file.garden/alVrmPF1qmak3SyZ/FloppPlayer/ajustes.png" width="200" alt="Ajustes con colores de acento" />
  <img src="https://file.garden/alVrmPF1qmak3SyZ/FloppPlayer/actualizacion.png" width="200" alt="Actualizaciones desde GitHub" />
  <img src="https://file.garden/alVrmPF1qmak3SyZ/FloppPlayer/creditos.png" width="200" alt="Créditos" />
</div>

## Funciones

### 🎵 Música local
- Canciones, álbumes, artistas, carpetas y playlists.
- **Manejar carpetas**: elige de qué carpetas se cargan tus canciones.
- **Filtro del sistema**: oculta duplicados y audios o notas de voz de WhatsApp. Las canciones ocultas se pueden escuchar antes de decidir si se restauran.
- Barra de desplazamiento rápido para bibliotecas grandes.

### ▶️ YouTube Music
- Inicia sesión con tu cuenta y escucha tus playlists junto a tu música local.
- Los Me gusta y las playlists se sincronizan con tu cuenta.
- Buscador con filtro **Canciones** y **Videos**. Videos incluye también YouTube normal: edits, slowed, versiones de fans…
- Explorador de géneros y playlist destacada.

### 🔎 Búsqueda en tres ámbitos
- **Mi música**, **Mi YT Music** y **YouTube**, desde una sola barra.

### 🎚️ Reproducción
- **Tempo y tono**: velocidad variable (varispeed) o tono independiente en semitonos, con preajustes.
- Cola, aleatorio que se mantiene hasta que lo apagues, y repetición.
- Reproducción en segundo plano con controles en la notificación y la pantalla de bloqueo.

### 🎨 Apariencia
- Color dinámico tomado de la portada de cada canción, o uno de 18 colores de acento.
- Efecto cristal y tres estilos de reproductor: Líquido, Full y AMOLED.
- Barra de progreso con ondas 3D… y un surfista.

### 🔄 Actualizaciones automáticas
FloppPlayer revisa las [releases de este repositorio](https://github.com/TestLinks/FloppPlayer/releases) al abrirse. Cuando hay una versión nueva, la descarga y la instala desde la propia app. También puedes buscar a mano en **Ajustes › Buscar actualizaciones**.

## Instalación

1. Descarga `FloppPlayer.apk` de la [última release](https://github.com/TestLinks/FloppPlayer/releases/latest).
2. Ábrelo en tu móvil. Si Android lo pide, permite **instalar apps desconocidas** para tu navegador o gestor de archivos.
3. Abre FloppPlayer y dale permiso para leer tu música.

**Requisitos:** Android 8.0 (API 26) o superior.

Después de la primera instalación ya no hace falta repetir estos pasos: la app te avisará de las nuevas versiones.

## Compilar desde el código

Necesitas **JDK 17** y el **Android SDK** (API 34).

```bash
git clone https://github.com/TestLinks/FloppPlayer.git
cd FloppPlayer
./gradlew assembleRelease
```

El APK queda en `app/build/outputs/apk/release/app-release.apk`.

Para ejecutar las pruebas:

```bash
./gradlew testDebugUnitTest
```

### Hecho con
- [Kotlin](https://kotlinlang.org/) y [Jetpack Compose](https://developer.android.com/jetpack/compose)
- [Media3 / ExoPlayer](https://developer.android.com/media/media3) para la reproducción
- [Coil](https://coil-kt.github.io/coil/) para las portadas
- [Haze](https://github.com/chrisbanes/haze) para el efecto cristal
- [Feather Icons](https://feathericons.com/) para los iconos
- [Open Bot Avatar](https://dominikscholz.github.io/open-bot-avatar/) para las animaciones de Lynx y Kola Nose

## Publicar una versión

1. En `app/build.gradle.kts`, sube `versionCode` y `versionName`.
2. Compila el APK de release.
3. Crea una release en GitHub con el tag `v` + versionName (por ejemplo `v0.1.0-alpha.7`) y adjunta el `.apk`.

La app solo se actualiza si el `versionCode` nuevo es mayor y el APK está firmado con la misma llave que la versión instalada.

## Créditos

Creado por **[BanHammer](https://antihambreadoscriptteam.github.io/Bio/TheRealBanHammer)**: diseño, desarrollo y dirección creativa.

Agradecimientos especiales a **Kola Nose** 🐱.

FloppPlayer no está afiliado a YouTube ni a Google. YouTube y YouTube Music son marcas de Google LLC.

<div align="center">

© 2026 BanHammer · FloppPlayer

</div>
