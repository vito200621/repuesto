# Proyecto final — estructura de trabajo

Repositorio preparado para desarrollar una entrega reproducible de analítica y visión por computador: clasificar la calidad y estimar el tamaño de frutas a partir de imágenes, siguiendo CRISP-DM.

## Estado

**Alcance confirmado: clasificación de frutas.** El material preexistente de `sources/` corresponde a Ames (características/precios de viviendas) y ejercicios de bases de datos; es ajeno al proyecto y no se conecta al flujo de visión por computador. Falta acordar las reglas de etiquetado y la salida de tamaño.

## Estructura

```text
.
├── context/                 # Fuentes recibidas; el PDF del proyecto final rige el alcance
├── data/
│   ├── annotations/         # Manifiestos y etiquetas auditables
│   ├── external/            # Datos externos, con fuente/licencia registradas
│   ├── interim/             # Datos intermedios derivados
│   ├── processed/           # Datos preparados y particiones reproducibles
│   └── raw/                 # Imágenes originales inmutables
├── docs/                    # Arquitectura, instalación y método
├── experiments/             # Logs, checkpoints y resultados
├── notebooks/               # Exploración y experimentos
├── sources/                 # Material preexistente Ames; fuera del flujo nuevo
├── src/
│   ├── data/                # Ingesta, validación y preparación
│   ├── deployment/          # Interfaz e inferencia
│   ├── evaluation/          # Métricas y análisis de errores
│   ├── models/              # Modelos tradicionales y CNN
│   ├── training/            # Entrenamiento y búsqueda de hiperparámetros
│   ├── utils/               # Configuración y utilidades compartidas
│   └── main.py              # Entrada provisional
├── tests/                   # Pruebas unitarias y de integración
├── skills/                  # Skill portable con contexto para el segundo integrante
├── requirements.txt         # Dependencias base; versiones por fijar al validar el entorno
└── estructura_proyecto.md   # Recomendación original del curso
```

## Inicio

Consulta [la documentación del proyecto](docs/README.md), la [arquitectura propuesta](docs/arquitectura.md), la [guía de instalación](docs/instalacion.md) y el [mapeo de CRISP-DM](docs/metodologia_crisp_dm.md). Los criterios que se deben cerrar antes de la entrega están en [docs/criterios_aceptacion.md](docs/criterios_aceptacion.md).

## Plan de acción paralelizable

### Contrato conjunto

Antes de separar tareas, acuerden las frutas incluidas, las tres o más clases de calidad, las reglas observables de anotación y la salida de tamaño. Usen `data/annotations/manifest_template.csv` como contrato común. `source_group_id` debe identificar la foto original, espécimen o sesión; recortes, duplicados y aumentos asociados permanecen juntos. Para tamaño, la propuesta inicial es diámetro aparente normalizado a la diagonal de la imagen; requiere fondo controlado y no representa centímetros sin calibración.

### Persona A — procesamiento de datos y CNN

1. Organiza las fuentes públicas y las 30–50 capturas propias exigidas en `data/external/` y `data/raw/`; documenta procedencia, licencia y condiciones de captura.
2. Construye el manifiesto completo y selecciona aproximadamente el 50 % de los grupos públicos con `StratifiedGroupKFold(n_splits=2, shuffle=True, random_state=42)`. Conserva todas las capturas propias y registra grupos incluidos/excluidos, semilla y balance. No borra ni altera originales.
3. Implementa en `src/data/` validación de imágenes, segmentación individual para imágenes mixtas, preprocesamiento y cálculo de diámetro normalizado. Mantiene los identificadores de grupo en todas las salidas.
4. Entrena en `src/models/` y `src/training/` una CNN pequeña de PyTorch desde cero (2–3 bloques convolucionales). Usa aumentos solo en entrenamiento, semilla fija y parada temprana basada en validación por grupos.
5. Entrega el manifiesto muestreado, particiones congeladas, máscaras/medidas verificadas y checkpoint con su configuración y métricas.

### Persona B — EDA y modelos clásicos

1. Comienza el EDA cuando Persona A entregue el primer manifiesto y la selección pública; puede preparar desde el inicio el notebook y el lector del contrato. Analiza conteos por fruta/calidad, desbalance, resolución, duplicados, condiciones de captura y ejemplos de errores de anotación en `notebooks/01_eda.ipynb`.
2. Extrae HOG y color HSV, y entrena dos clasificadores de calidad: `SVC(kernel="rbf")` y `RandomForestClassifier`, en `src/models/` y `src/training/`. Para SVC integra `StandardScaler` dentro de `Pipeline`.
3. Ajusta hiperparámetros mediante `GridSearchCV` con `f1_macro` y validación por grupos; usa exactamente las particiones congeladas por Persona A. Registra configuraciones, semillas y resultados bajo `experiments/`.
4. Implementa evaluación común en `src/evaluation/`: macro-F1, balanced accuracy, precision/recall por clase, matriz de confusión y análisis de error sobre el test reservado.
5. Integra la interfaz en `src/deployment/` con Tkinter + OpenCV: carga de imagen y cámara en vivo, inferencia periódica, predicción de calidad y estimación de tamaño. Consume el contrato de inferencia acordado con Persona A.

### Dependencias y puntos de integración

- **Punto 1:** ambos congelan etiquetas, columnas del manifiesto, identificadores de grupo, semilla y métricas. Persona B puede preparar el EDA mientras Persona A crea la primera selección.
- **Punto 2:** Persona A entrega una primera selección y manifiesto; Persona B hace EDA y devuelve hallazgos antes de congelar los datos.
- **Punto 3:** Persona A aplica las correcciones acordadas y congela manifiesto y particiones. Persona B los consume sin volver a muestrear ni crear un split alternativo.
- **Punto 4:** ambos guardan predicciones del mismo test con `image_id`, etiqueta real, etiqueta predicha y configuración del modelo. Comparan modelos sin volver a ajustar con el test.
- **Cierre:** Persona A estabiliza `predict(image)` para la CNN y su estimación de tamaño; Persona B conecta esa API a la interfaz. Ambos revisan errores, límites, ética, resultados, informe IEEE de máximo siete páginas y video de máximo diez minutos.

El contexto operativo para la otra persona está en el [skill del clasificador de frutas](skills/plan-clasificador-frutas/SKILL.md).

Los datasets, checkpoints y logs generados no se guardan por defecto en Git. Registra la procedencia, licencia, versión y checksum de cada fuente; no incluyas datos personales o credenciales.

## Seguridad pendiente

Los documentos de conexión heredados bajo `sources/` incluyen material de autenticación. Deben tratarse como expuestos: rota esas credenciales antes de volver a utilizarlas y usa variables de entorno o un gestor de secretos. No copies esos valores a código, notebooks, informes ni archivos de configuración versionados.
