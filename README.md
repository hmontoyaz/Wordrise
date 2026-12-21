# WordRise

**WordRise** es una aplicación web de estudio de inglés diseñada para practicar vocabulario, expresiones y estructuras gramaticales mediante repetición espaciada.

Incluye prácticas guiadas, repaso rápido, reconocimiento de voz y un diccionario integrado. La interfaz está disponible en español e inglés y puede ejecutarse directamente desde un archivo HTML.

## Funciones principales

- Banco de vocabulario organizado en nueve categorías.
- Aprendizaje mediante tres modos de ejercicio:
  - elegir el significado en español;
  - elegir la traducción en inglés;
  - escribir la palabra o frase en inglés.
- Repetición espaciada con niveles SRS del 0 al 5.
- Repaso rápido con temporizador, vidas y preguntas configurables.
- Práctica de speaking con reproducción de audio y reconocimiento de voz.
- Español e inglés seleccionables desde la interfaz.
- Búsqueda y filtrado de frases en el diccionario.
- Favoritos e historial de los últimos errores.
- XP, meta diaria y racha de práctica.
- Exportación e importación de progreso en formato JSON.
- Persistencia local mediante `localStorage`; no requiere cuenta ni base de datos.

## Uso

No hay proceso de compilación ni dependencias externas.

### Abrir directamente

Abre [`index.html`](./index.html) en un navegador moderno.

Para habilitar el reconocimiento de voz y evitar restricciones de permisos, se recomienda servir el proyecto con un servidor local:

```bash
python3 -m http.server 8000
```

Después visita:

```text
http://localhost:8000
```

También puedes usar cualquier servidor estático, como Live Server o GitHub Pages.

## Reconocimiento de voz

La práctica de speaking utiliza `SpeechRecognition` o `webkitSpeechRecognition` del navegador. Google Chrome ofrece el soporte más completo; la API puede no estar disponible en otros navegadores.

La aplicación no evalúa la pronunciación mediante una puntuación fonética. Compara la transcripción reconocida con la frase objetivo y considera una coincidencia de al menos el 75% como acierto.

## Progreso y respaldos

El progreso se guarda automáticamente en el navegador bajo la clave `wordrise_state_v1`.

Desde el panel principal puedes:

- exportar el estado a `wordrise-backup-AAAA-MM-DD.json`;
- importar un respaldo para combinarlo con el progreso existente;
- reiniciar todo el progreso.

Los datos se almacenan únicamente en el navegador actual. Cambiar de navegador, dispositivo o perfil puede hacer que el progreso no esté disponible.

## Archivos

La aplicación principal es [`index.html`](./index.html). También se conservan versiones históricas o alternativas del proyecto:

- `index-v3.html`
- `index-v4_001.html`
- `index-v4_002.html`
- `index_20-12-2026_Gemini.html`
- `index_20-12-2026_Gemini_v2.html`

Todos los archivos son páginas HTML autocontenidas que incluyen estilos y JavaScript.
