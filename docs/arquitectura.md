# Arquitectura propuesta para clasificación de frutas

## Flujo

```text
Fuentes públicas + capturas propias
              ↓
       data/raw y data/external
              ↓  validación, etiquetas en data/annotations, segmentación
        data/interim / processed
              ↓
      características ───── imágenes
          ↓                     ↓
   ML tradicional             CNN
          └──── evaluación común ────┘
                         ↓
             inferencia + interfaz
```

El diagrama corresponde al alcance confirmado y aún es una propuesta, no una implementación. Los originales deben permanecer inmutables; cada transformación debe ser repetible y guardar su configuración, versión de datos y semilla.

## Módulos y responsabilidades

| Ruta | Responsabilidad prevista |
|---|---|
| `src/data/` | Inventariar fuentes, validar etiquetas, segmentar imágenes mixtas, preparar transformaciones y particiones. |
| `src/models/` | Definir baselines de machine learning y la arquitectura de deep learning; no leer ni escribir rutas globales. |
| `src/training/` | Entrenar, ajustar hiperparámetros usando solo train/validación y guardar configuración/semillas. |
| `src/evaluation/` | Calcular métricas de calidad y tamaño, matrices de confusión, curvas y análisis de errores sobre conjuntos separados. |
| `src/deployment/` | Cargar un modelo serializado, validar entrada y mostrar predicción/confianza mediante una interfaz simple. |
| `src/utils/` | Configuración, logging y funciones compartidas sin lógica de negocio duplicada. |
| `notebooks/` | EDA y experimentos exploratorios; la lógica estable se migra a `src/`. |
| `experiments/` | Logs y checkpoints regenerables; resultados pequeños y relevantes con metadatos. |
| `tests/` | Pruebas de contratos de datos, transformaciones, métricas e inferencia. |

## Stack técnico recomendado

- `scikit-image` para extraer HOG y `OpenCV` para lectura de imagen, histogramas HSV y acceso a la cámara.
- `scikit-learn` para `SVC`, `RandomForestClassifier`, pipelines, validación cruzada y búsqueda de hiperparámetros.
- `PyTorch` + `torchvision` para la CNN pequeña y las transformaciones de imágenes.
- `Tkinter` para la interfaz local. Junto con `cv2.VideoCapture`, permite mostrar la cámara en vivo y ejecutar inferencia periódica sobre fotogramas sin añadir un servidor web.
- `Pillow` para convertir y presentar imágenes en la interfaz; `NumPy`/`pandas` para manifiestos y arreglos; `matplotlib` para resultados.

## Contratos que deben definirse antes del código de modelos

1. Ontología de calidad con al menos tres clases y reglas observables para asignarlas.
2. Objetivo de tamaño: clase ordinal (pequeño/mediano/grande) o diámetro normalizado. No mezclar ambas salidas sin acordar cómo se evaluarán.
3. Registro por imagen con identificador, fuente, etiqueta, grupo de captura y licencia; usar el grupo para evitar fuga entre particiones.
4. Muestreo reproducible de la mitad de los grupos públicos (semilla 42), sin eliminar originales ni reducir las capturas propias exigidas.
5. Protocolo de partición fijo y compartido entre modelos, con test reservado hasta la evaluación final.
6. Interfaz objetivo: carga de imagen y cámara en vivo; definir dispositivo y presupuesto de latencia.

## Decisiones de implementación pendientes

El lineamiento permite modelos clásicos con características extraídas y pide al menos dos modelos de machine learning y uno de deep learning. La propuesta es empezar con `SVC` y `RandomForestClassifier` sobre características HOG + color, y una CNN pequeña en PyTorch. Antes de entrenar, aún se deben acordar la taxonomía de calidad, la etiqueta de tamaño (clases ordinales o diámetro normalizado), el split por grupos y las versiones compatibles con el equipo disponible. Los archivos de Ames bajo `sources/` no forman parte del proyecto de frutas.
