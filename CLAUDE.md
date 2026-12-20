# Robots Max y Chocolatito

Familia que programa dos robots LEGO Boost (Move Hub) desde el móvil, con niños. Habla siempre en español, con explicaciones sencillas.

## Una página por robot (para las olimpiadas)

| Robot | Página | Dirección publicada |
|---|---|---|
| Max | `index.html` | https://valeta85design.github.io/Max-Robotito/ |
| Chocolatito | `chocolatito/index.html` | https://valeta85design.github.io/Max-Robotito/chocolatito/ |

- Cada robot lo programa un niño distinto, en su propia conversación de Claude.
- **Cambia solo la página del robot de tu conversación.** No toques la del otro robot: así no se pisan los cambios.
- Cada página tiene `const SOLO = 'max'` o `'choco'` y guarda sus ajustes en localStorage con su prefijo (`max_` / `choco_`).
- Publicación: GitHub Pages desde `main` (carpeta raíz). Tras publicar, los móviles guardan la versión vieja ~10 minutos: abrir con `?v=N` y subir el número de versión visible (`<div id="version">`).

## Técnica
- Web Bluetooth (Chrome Android, https) con el protocolo LEGO Wireless (LWP3). Servicio `00001623-1212-efde-1623-785feabcd123`, característica `00001624-…`.
- Motores internos (tipo 0x27) = orugas; motor gris (0x26) = disparo; sensor color/distancia (0x25) = freno ante obstáculos; sensor de inclinación del bloque (0x28) = antivuelco.
- Voz con SpeechRecognition (es-ES), cara animada en SVG, cámara entre móviles con PeerJS (en su red falla el enlace de vídeo; usan videollamada de WhatsApp/Meet).
- Probar con Playwright y un `navigator.bluetooth` simulado antes de publicar; nunca se ha probado aquí con el robot real.
