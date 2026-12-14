# Local Photo Search — Edición Personalizada (basada en v0.4.0)

![Plataforma: Windows 10/11](https://img.shields.io/badge/plataforma-Windows%2010%2F11-0078D6)
![IA: EmbeddingGemma 2](https://img.shields.io/badge/b%C3%BAsqueda-EmbeddingGemma%202-4285F4)
![Caras: SCRFD + ArcFace](https://img.shields.io/badge/caras-SCRFD%20%2B%20ArcFace-0F9D58)
[![Licencia: MIT](https://img.shields.io/badge/licencia-MIT-green)](LICENSE)

Versión modificada de **[Local Photo Search](https://github.com/zkwi/local-photo-search)** (v0.4.0), la aplicación de escritorio **100% local y offline** para buscar fotos en tu PC usando lenguaje natural o imágenes con el modelo **EmbeddingGemma 2**.

Este repositorio documenta las nuevas funciones, mejoras de búsqueda y correcciones agregadas sobre el proyecto original.

---

## Qué agregamos al proyecto original

### 1. Reconocimiento facial local y búsqueda por personas
- **100% en tu PC**: detecta y reconoce rostros de forma local usando modelos ONNX (**SCRFD + ArcFace** de InsightFace `buffalo_l`), con aceleración por GPU mediante **DirectML** (funciona con placas AMD, Intel y NVIDIA) y respaldo automático en CPU.
- **Panel de Personas**:
  - Escaneo de caras en segundo plano con barra de progreso, pausa y reanudación.
  - Agrupación automática de caras sin nombre para etiquetarlas en bloque.
  - **Entrenamiento interactivo**: podés confirmar (`✓`), descartar (`✕`) o corregir caras de cada persona. Con cada ajuste el sistema se re-entrena y mejora el reconocimiento en el resto de tus fotos.
  - Permite renombrar personas (fusionándolas si el nombre ya existe) o eliminar una etiqueta sin tocar los archivos originales.
- **Búsqueda combinada por persona**: filtrá desde el botón **Personas** o escribí el nombre directamente en el buscador junto con una descripción (por ejemplo: `María playa` o `Juan cumpleaños`).
- **Detección puntual**: desde el visor podés escanear las caras de una sola foto sin tener que procesar toda la biblioteca.

### 2. Búsqueda más precisa y fácil de filtrar
- **Ordenamiento de resultados**: elegí ordenar por **relevancia** (mayor a menor / menor a mayor) o por **fecha** (más recientes / más antiguas).
- **Selector de precisión**: 4 niveles (**Estricto**, **Normal**, **Amplio** y **Todos**) calibrados estadísticamente (`z-score`) para filtrar resultados poco relevantes y mostrar la cantidad real de coincidencias.
- **Filtro rápido por etiquetas asociadas**: debajo del buscador aparecen las etiquetas más frecuentes de los resultados; podés desmarcar cualquiera para excluir al instante categorías que no querés ver (por ejemplo, capturas o documentos).

### 3. Más información en el visor de fotos
- **Caras detectadas**: muestra los rostros encontrados en la foto y te permite asignarles o cambiarles el nombre con un clic.
- **Etiquetas semánticas automáticas**: analiza el vector de EmbeddingGemma 2 contra un catálogo de más de 130 conceptos en español (como `playa`, `mascota`, `atardecer`, `captura de pantalla`, etc.) para mostrar qué reconoce el modelo en esa imagen. Al hacer clic en cualquier etiqueta, buscás fotos relacionadas.
- **Inspector del vector (768D)**: permite ver los datos técnicos del embedding de la foto (dimensiones, norma, rango, `dHash`), desplegar los 768 valores y copiarlos al portapapeles.

### 4. Mover y borrar fotos desde la aplicación
La versión original era estrictamente de solo lectura. Ahora la barra de selección múltiple suma:
- **Mover a carpeta…**: mueve las fotos seleccionadas (y opcionalmente grupos completos de ráfagas) a otra carpeta, con opción de actualizar las rutas o eliminar sus entradas y miniaturas de la base de datos.
- **Borrar**: envía los archivos seleccionados de forma segura a la **Papelera de reciclaje de Windows**, con opción para limpiar también sus entradas, miniaturas y datos de caras de la base de datos.

### 5. Compatibilidad, formatos y correcciones
- **Arreglo para Windows sin GPU NVIDIA**: soluciona el cierre inesperado (`c10_cuda.dll`) que ocurría al ejecutar PyTorch CUDA 13.0 en equipos sin tarjeta NVIDIA.
- **Soporte nativo para `.avif`**: ahora se pueden indexar, previsualizar y usar para búsqueda por imagen (además de JPG, PNG, WebP, BMP y HEIC/HEIF).
- **Escaneo seguro de discos completos**: ignora automáticamente las carpetas protegidas de Windows (`System Volume Information` y `$RECYCLE.BIN`) y omite subcarpetas sin permisos sin detener el escaneo.

---

## Instalación y primer inicio

1. Descargá y descomprimí la carpeta `LocalPhotoSearch` en una ubicación con permisos de escritura (por ejemplo `D:\Apps` o tu carpeta de usuario; **no** dentro de `Program Files`).
2. Abrí **`Local Photo Search.exe`**.
3. En el primer inicio, la app descarga y configura automáticamente Python, las librerías necesarias y el modelo **EmbeddingGemma 2** (solo una vez; después funciona sin conexión).
   - Los modelos faciales (`det_10g.onnx` y `w600k_r50.onnx`) se descargan automáticamente la primera vez que escaneás caras, o se usan directo si ya están en `index/models/buffalo_l/`.

> **Privacidad:** tus fotos, miniaturas, etiquetas y datos faciales se guardan únicamente en tu computadora (dentro de la carpeta `index/`). Nada se sube a la nube.

---

## Migrar tus datos a otra PC (opcional)

Si querés conservar tus fotos ya indexadas y las personas que entrenaste, copiá estos archivos y carpetas desde tu instalación anterior:

- `index/index.db`
- `index/thumbs/`
- `index/face_thumbs/`
- `index/tag_vectors.npz`
- `config.json` *(ajustando las rutas de tus carpetas si cambiaron)*

---

## Resumen técnico de archivos modificados

Para quienes quieran revisar o compilar el código desde fuente:

| Archivo | Cambio |
| --- | --- |
| `backend/faces.py` *(nuevo)* | Motor facial SCRFD + ArcFace (ONNX Runtime DirectML/CPU), entrenamiento interactivo y clustering |
| `backend/tags.py` *(nuevo)* | Etiquetas semánticas calibradas con `z-score` e inspector del vector 768D |
| `backend/common.py` | Parche `c10_cuda.dll` para PCs sin NVIDIA y nuevas tablas SQLite (`people`, `faces`, `face_rejects`) |
| `backend/indexer.py` | Soporte `.avif`, exclusión de carpetas protegidas de Windows y limpieza de caras al borrar fotos |
| `backend/server.py` | Endpoints para personas/caras, búsqueda con orden/precisión/exclusión de etiquetas, mover y enviar a Papelera |
| `app/src/` | Nueva UI para Personas, barra de orden/precisión/etiquetas, diálogos de Mover/Borrar y panel de visor ampliado |
| `pyproject.toml` | Nuevas dependencias: `onnxruntime-directml` / `onnxruntime` y `opencv-python-headless` |

### Compilar desde fuente (Windows)

Requiere [uv](https://docs.astral.sh/uv/), Node.js 22+, Rust y los prerrequisitos de [Tauri](https://tauri.app/start/prerequisites/):

```powershell
uv sync
cd app
npm ci
npx tauri build
```

---

## Créditos y licencia

- Proyecto base: **[Local Photo Search](https://github.com/zkwi/local-photo-search)** (licencia [MIT](LICENSE)).
- Modelo multimodal de búsqueda: **[EmbeddingGemma 2](https://huggingface.co/google/embeddinggemma-2)** de Google DeepMind (Apache 2.0).
- Modelos de detección y reconocimiento facial: **InsightFace (`buffalo_l`: SCRFD + ArcFace)** ejecutados con ONNX Runtime.
