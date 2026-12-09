# Simulador de Corazón y ECG de 12 derivaciones (Edición en Español)

> **Nota de autoría y créditos:**  
> Este repositorio es una **versión modificada y traducida al español** del proyecto original **[heart-ekg-simulator](https://github.com/gelato1337/heart-ekg-simulator)** creado por **[gelato1337](https://github.com/gelato1337)**.  
> La modificación tiene como único propósito traducir la interfaz, los controles, las etiquetas y las descripciones clínicas para facilitar su comprensión y uso educativo en idioma español.

**Versión en español:** https://jorguiloor.github.io/Corazon-en-espa-ol/

**Versión original en vivo (en inglés):** https://gelato1337.github.io/heart-ekg-simulator/

---

## Descripción

Aplicación didáctica de un solo archivo que funciona directamente en el navegador. Muestra un corazón 3D latiendo junto a un electrocardiograma (ECG) en vivo de 12 derivaciones. El frente de onda de conducción y el vector eléctrico neto del corazón (el dipolo cardíaco) se animan en 3D. El trazado de cada derivación corresponde a la proyección del dipolo sobre el eje de esa derivación, lo que permite comprender por qué un mismo latido se ve distinto según la derivación observada.

## Características

- **14 condiciones y ritmos cardíacos:** ritmo sinusal normal, bradicardia sinusal, taquicardia sinusal, fibrilación auricular, extrasístoles ventriculares (EV / CVP), taquicardia ventricular, fibrilación ventricular, bloqueo AV completo (3.er grado), bloqueo de rama izquierda (BRIHH), bloqueo de rama derecha (BRDHH), SCACEST anterior (oclusión de DA), SCACEST inferior (oclusión de CD), hiperpotasemia y asistolia.

- **Dos modelos cardíacos:** anatómico realista (BodyParts3D) o esquemático de 4 cavidades.

- **Controles limpios:** el encabezado muestra la condición, pausa/reproducción y velocidad; el menú **☰ Opciones** agrupa la vista, el modelo cardíaco, los colores de cavidades, el desplazamiento temporal y los interruptores de capas (corazón, vasos, rayos X, conducción, dipolo, torso, electrodos, dirección y cableado de derivaciones, extremidades, precordiales, nombres de cavidades y etiquetas).

- **Cámara «Ver desde esta derivación»** y desplazamiento libre hacia atrás y adelante sobre los últimos 30 segundos de la tira de ritmo.

## Uso

### Opción 1: Abrir directamente en el navegador
Abre el archivo `heart-ekg-simulator.html` en cualquier navegador moderno. No requiere compilación ni servidor obligatorio (`index.html` solo redirige al simulador para servir como punto de entrada).

### Opción 2: Ejecutar con el servidor local incluido (`server.js`)
Si prefieres servirlo mediante `localhost` con Node.js:

1. Abre una terminal en la carpeta del proyecto.
2. Ejecuta:
   ```powershell
   node server.js
   ```
3. Abre en tu navegador `http://localhost:3000`.
4. Para detener el servidor, presiona `Ctrl + C` en la terminal.

## Origen de los recursos y licencias

- **Three.js r128:** se carga en tiempo de ejecución desde el CDN de cdnjs (`https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js`). Es la única petición de red que realiza la aplicación, por lo que necesita conexión a internet la primera vez que se carga.
- **Anatomía cardíaca** (pared cardíaca, grandes vasos y arterias coronarias): está incrustada dentro del propio archivo HTML como datos de malla codificados en base64 (`HEART_DATA`). Las mallas provienen de [BodyParts3D](https://lifesciencedb.jp/bp3d/), © The Database Center for Life Science, bajo licencia [CC BY-SA 2.1 Japón](https://creativecommons.org/licenses/by-sa/2.1/jp/deed.en), segmentadas por cavidades y simplificadas para esta aplicación por el autor original.
- Todo lo demás (generación de ondas del ECG, corazón esquemático, torso, electrodos e interfaz) es código procedimental contenido en el archivo HTML.
