## FloppPlayer 0.1.0-alpha.16 — Spotify Fix Update

### Correcciones y mejoras

- **Respaldo completo para Spotify, YT Music y YT normal:** las canciones de Spotify ahora comparten todo el motor multi-fuente (9 clientes InnerTube, BotGuard `poToken` vía WebView, descifrado JS, protocolo SABR/UMP, Piped/Invidious, JioSaavn a 320 kbps y búsqueda de espejo en YT Music y YT normal), con invalidación automática de emparejamientos fallidos.
- **Pantalla de carga de Lynx en Spotify y YouTube:** Lynx aparece a pantalla completa con contador en vivo de clientes solo cuando la pista actual está cargando, nunca mientras ya hay música sonando ni durante precargas en segundo plano.
- **Respaldo multi-fuente en YouTube:** si una transmisión falla, FloppPlayer cambia automáticamente entre distintos clientes de YouTube, BotGuard `poToken` vía WebView, descifrado JS (`signatureCipher` y parámetro `n`), protocolo SABR/UMP, instancias alternativas (Piped e Invidious), respaldo externo en JioSaavn a 320 kbps y una versión espejo de la misma canción.
- **Salto automático ante pistas no disponibles:** cuando ninguna fuente logra reproducir una canción, el reproductor pasa automáticamente a la siguiente pista de la cola sin quedarse detenido ni entrar en bucles si no hay conexión.
- **Prevención de cortes y botón Play siempre activo:** verifica los enlaces de audio antes de iniciar la reproducción, prioriza las fuentes sanas, limpia fragmentos dañados de caché, detecta transmisiones colgadas al cargar y recupera la reproducción desde cero al pulsar **Play**.
- **Actualizador con opción «Instalar de igual forma»:** si una actualización tiene el mismo `versionCode` que la versión instalada (o ya estás en la última versión publicada), puedes instalarla igualmente desde el panel de actualización.
