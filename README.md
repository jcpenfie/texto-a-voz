# Voces del navegador · Don Quijote

Página web que usa la API `SpeechSynthesis` del navegador para leer en voz alta un texto editable, permitiendo escoger entre las voces instaladas en el sistema.

## Demo rápida

1. Abre `index.html` con doble clic en tu navegador (Chrome, Edge o Firefox).
2. Escribe o modifica el texto en la textarea.
3. Selecciona una voz en la lista.
4. Pulsa **Escuchar**.

No necesita instalación, dependencias ni servidor local.

## Estructura

```
voz-quijote/
├── index.html   → marcado de la página y lógica de síntesis de voz
├── style.css    → estilos (tarjeta, degradado, acento dorado)
└── README.md
```

## Cómo funciona

- `speechSynthesis.getVoices()` obtiene las voces disponibles en el navegador y se rellena el `<select>` con nombre e idioma.
- La lista se repuebla cuando el navegador dispara el evento `voiceschanged` (las voces se cargan de forma asíncrona).
- Al cambiar de voz o editar el texto se cancela la reproducción en curso (`speechSynthesis.cancel()`).
- El botón **Escuchar** crea un `SpeechSynthesisUtterance` con el contenido de la textarea y le asigna la voz seleccionada.
- El botón permanece deshabilitado hasta que haya una voz elegida y un texto no vacío.
- Mientras se reproduce, un panel de previsualización sustituye a la textarea y resalta la palabra que se está pronunciando.

## Resaltado de palabras

- Al pulsar **Escuchar**, el texto se divide en palabras y espacios; cada palabra se envuelve en un `<span>` con sus índices de inicio y fin dentro del texto.
- El panel de previsualización se muestra inmediatamente al pulsar el botón, sin esperar al evento `start`, y se superpone a la textarea (cuyo texto se oculta temporalmente), de modo que la caja conserva su tamaño y no hay saltos de maquetación.
- El evento `boundary` del `SpeechSynthesisUtterance` indica en qué carácter empieza cada palabra (`event.charIndex`). Solo se aceptan los eventos de tipo `word`; los de tipo `sentence` se ignoran para que no salten al inicio de la frase.
- La primera palabra se resalta en cuanto la locución arranca, sin esperar a ningún evento.
- Si los eventos de palabra dejan de llegar (motores que solo emiten frases, eventos dispersos o navegadores sin `boundary`), un vigilante (cada 80 ms) estima la palabra actual combinando la duración aproximada de cada palabra, las pausas de puntuación y una calibración con el ritmo real observado entre eventos. El vigilante actúa desde el primer instante si aún no ha llegado ningún evento de palabra, y solo cede el control durante 800 ms tras un evento real.
- Al llegar un evento de palabra real, su índice manda y corrige cualquier desviación de la estimación.
- Al terminar, cancelar, cambiar de voz o si la síntesis no llega a arrancar, se restaura la textarea editable.

## Persistencia

El texto y la voz elegida se guardan en `localStorage`, de modo que se restauran al volver a abrir la página:

| Clave               | Contenido                              |
| ------------------- | -------------------------------------- |
| `voz-quijote:texto` | Contenido actual de la textarea        |
| `voz-quijote:voz`   | JSON con `name` y `lang` de la voz     |

- El texto se guarda en cada pulsación de tecla.
- La voz se guarda al cambiar la selección. Si esa voz ya no existe en el sistema, se mantiene el placeholder y el botón queda deshabilitado hasta elegir otra.
- Si `localStorage` no está disponible (modo privado, permisos), la página sigue funcionando sin persistencia.

## Personalización

- **Texto inicial:** cambia el contenido del `<textarea id="textInput">` en `index.html`.
- **Colores y tipografía:** las variables CSS están al inicio de `style.css` (`--accent`, `--bg-1`, `--bg-2`, etc.).
- **Velocidad, tono o volumen:** añade propiedades al objeto `utterThis` en el script, por ejemplo:

  ```js
  utterThis.rate = 0.9;   // velocidad (0.1 – 10)
  utterThis.pitch = 1;    // tono (0 – 2)
  utterThis.volume = 1;   // volumen (0 – 1)
  ```

## Notas

- Las voces disponibles dependen del sistema operativo y del navegador; no se pueden cargar voces externas con esta API.
- En algunos navegadores la lista puede tardar un instante en aparecer; si está vacía, recarga la página.
- La síntesis de voz requiere interacción del usuario en la mayoría de navegadores, por eso la reproducción se lanza con un botón.
- Si abres el archivo con `file://`, la página funciona igualmente en navegadores modernos de escritorio.
