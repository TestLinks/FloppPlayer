## FloppPlayer 0.1.0-alpha.15

### Correcciones y mejoras

- **Pantalla de carga de Lynx corregida:** ahora solo aparece cuando la canción actual está realmente cargando y nunca se muestra mientras ya hay música sonando ni al precargar la siguiente pista en segundo plano.
- **Respaldo multi-fuente en YouTube:** si una transmisión falla, FloppPlayer cambia automáticamente entre distintos clientes de YouTube, BotGuard `poToken` vía WebView, descifrado JS (`signatureCipher` y parámetro `n`), protocolo SABR/UMP, instancias alternativas (Piped e Invidious), respaldo externo en JioSaavn a 320 kbps y una versión espejo de la misma canción.
- **Salto automático ante pistas no disponibles:** cuando ninguna fuente logra reproducir una canción, el reproductor pasa automáticamente a la siguiente pista de la cola sin quedarse detenido ni entrar en bucles si no hay conexión.
- **Prevención de cortes y botón Play siempre activo:** verifica los enlaces de audio antes de iniciar la reproducción, prioriza las fuentes sanas, limpia fragmentos dañados de caché, detecta transmisiones colgadas al cargar y recupera la reproducción desde cero al pulsar **Play**.
- **Actualizador con opción «Instalar de igual forma»:** si una actualización tiene el mismo `versionCode` que la versión instalada (o ya estás en la última versión publicada), puedes instalarla igualmente desde el panel de actualización.
