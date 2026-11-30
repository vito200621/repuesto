# Organización de datos

Mantén el código de transformación en `src/data/` y los archivos de datos fuera de `src/`.

- `annotations/`: manifiestos y etiquetas con identificadores estables y procedencia.
- `raw/`: fuentes originales inmutables.
- `external/`: copias externas descargadas o datos públicos con procedencia/licencia.
- `interim/`: resultados intermedios de limpieza/segmentación.
- `processed/`: dataset final y particiones reproducibles para entrenamiento/evaluación.

Los contenidos de datos están ignorados por Git para evitar commits accidentales de lotes grandes o imágenes recolectadas con información identificable. Versiona manifiestos, etiquetas/esquemas permitidos, scripts, checksums e instrucciones de obtención. Si se necesita compartir el dataset, acuerda un mecanismo institucional autorizado y licencia primero.
