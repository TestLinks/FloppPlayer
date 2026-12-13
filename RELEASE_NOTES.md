## FloppPlayer 0.1.0-alpha.17 — Spotify Fix V2

### Correcciones y mejoras

- **Corrección de cortes a mitad de canción (Spotify, YT Music y YT normal):** los fragmentos HTTP ahora son de 2 MB (4 veces menos reconexiones en mitad de la canción) y reintentan automáticamente errores transitorios de red antes de interrumpir el audio.
- **Recuperación inteligente en Spotify sin perder la canción:** ante un corte en mitad de una pista de Spotify, FloppPlayer cambia primero de cliente/fuente manteniendo el mismo video y la posición exacta antes de re-emparejar.
- **Animación «Arreglando tu canción...» con Lynx:** cuando una canción se corta y el reproductor la está recuperando, Lynx aparece con una animación distinta (`LynxMood.THINKING`, balanceo y aura ámbar) mostrando en vivo con cuántos clientes está intentando reconectar.
- **Respaldo multi-fuente en YouTube:** si una transmisión falla, FloppPlayer cambia automáticamente entre distintos clientes de YouTube, BotGuard `poToken` vía WebView, descifrado JS (`signatureCipher` y parámetro `n`), protocolo SABR/UMP, instancias alternativas (Piped e Invidious), respaldo externo en JioSaavn a 320 kbps y una versión espejo de la misma canción.
- **Salto automático ante pistas no disponibles:** cuando ninguna fuente logra reproducir una canción, el reproductor pasa automáticamente a la siguiente pista de la cola sin quedarse detenido ni entrar en bucles si no hay conexión.
- **Prevención de cortes y botón Play siempre activo:** verifica los enlaces de audio antes de iniciar la reproducción, prioriza las fuentes sanas, limpia fragmentos dañados de caché, detecta transmisiones colgadas al cargar y recupera la reproducción desde cero al pulsar **Play**.
- **Actualizador con opción «Instalar de igual forma»:** si una actualización tiene el mismo `versionCode` que la versión instalada (o ya estás en la última versión publicada), puedes instalarla igualmente desde el panel de actualización.
