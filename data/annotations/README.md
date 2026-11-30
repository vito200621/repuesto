# Anotaciones

Empieza desde `manifest_template.csv`. Mantén el manifiesto versionable (CSV o Parquet) separado de los binarios. `source_group_id` identifica la foto original/sesión y se usa para que sus recortes no se repartan entre train y test. Muestrea el 50 % de los grupos de la fuente pública con semilla fija `42`, aproximadamente estratificado por tipo de fruta y calidad; conserva todas las imágenes propias exigidas. Registra qué grupos entran y cuáles se excluyen, sin borrar originales. Usa identificadores seudónimos; no almacenes nombres de personas ni ubicación precisa.

Define antes de etiquetar un manual de clases con criterios observables para cada fruta y cada nivel de calidad. Registra desacuerdos y su resolución sin borrar la etiqueta original de cada anotador.
