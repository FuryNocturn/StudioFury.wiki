# 🗂️ Gestión de Proyectos y Archivos

**Studio Fury** elimina el caos de la carpeta `output` predeterminada de ComfyUI. En su lugar, el sistema crea automáticamente una estructura jerárquica profesional para organizar tus activos digitales.

---

## 🏗️ Estructura de Directorios

Cuando inicializas un proyecto con el nodo **`Project Manager`** (por ejemplo, con el nombre `"Cyber_City"`), el sistema genera la siguiente arquitectura en tu disco duro:

```
ComfyUI/
└── output/
    └── StudioFury/              <-- Carpeta Raíz de la Suite
        └── Cyber_City/          <-- Tu Proyecto Actual
            ├── Characters/      # Personajes guardados (.fury + .png)
            ├── Scenes/          # Fondos y entornos (.fury + .png)
            ├── Renders/         # Composiciones finales y tests
            └── Cache/           # Datos temporales de sesión
```

Comportamiento Automático
Detección: Si las carpetas no existen, el nodo Project Manager las crea al instante.

Enrutamiento: El nodo Smart Saver detecta automáticamente si estás guardando un Personaje o una Escena basándose en la información del bus, y envía el archivo a la subcarpeta correcta.

## 💎 El Formato .fury
La mayoría de los flujos de trabajo de IA guardan una imagen PNG con metadatos incrustados. Esto es útil para compartir, pero insuficiente para la producción profesional.

Studio Fury introduce el archivo .fury como estándar de intercambio.

¿Qué contiene un archivo .fury?
Es un contenedor serializado (basado en torch.save) que almacena el "ADN" técnico de tu generación. No es una imagen plana, es un objeto vivo:

Espacio Latente (Latents): Los tensores exactos antes de la decodificación VAE.

Beneficio: Permite re-muestrear, ampliar o modificar la imagen sin generar los artefactos de compresión que provoca guardar y cargar un JPG/PNG repetidamente.

Tensores de Imagen: La data cruda de píxeles en formato tensor de PyTorch.

Metadatos de Entidad: * ID: Nombre único del activo.

Prompts: Los textos positivos y negativos originales que crearon la imagen.

Aspect Ratio: La configuración de forma original.

Flujo de Trabajo: Carga y Reutilización
Guardar en .fury garantiza la fidelidad total de los datos.

Caso de uso: Creas un personaje hoy. Dentro de tres meses, usas el nodo Asset Loader para cargar ese archivo .fury. El sistema recuperará el espacio latente original, permitiéndote realizar inpainting o variaciones con una precisión matemática del 100%, idéntica al momento en que lo creaste.

## 🖼️ Archivos Sidecar (.png)
Aunque el motor trabaja con .fury, el sistema siempre genera una copia visual en PNG con el mismo nombre.

Propósito: Visualización rápida en el explorador de archivos de tu sistema operativo.

Uso: Puedes enviar estos PNG a clientes o usarlos como referencia visual, mientras mantienes el archivo .fury como tu "negativo digital".