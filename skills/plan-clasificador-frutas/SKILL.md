---
name: plan-clasificador-frutas
description: Contexto de equipo y plan técnico para continuar el proyecto final de clasificación de calidad y tamaño de frutas en este repositorio.
---

# Proyecto final: clasificador de frutas

Usa este skill cuando trabajes en este repositorio o cuando el segundo integrante necesite incorporarse al plan. Resume el alcance autorizado, las reglas de datos y la división de trabajo; los detalles mantenidos están enlazados abajo.

## Fuentes de verdad del proyecto

- [README del repositorio](../../README.md)
- [Requisitos del proyecto final](../../docs/criterios_aceptacion.md)
- [Arquitectura recomendada](../../docs/arquitectura.md)
- [Fases CRISP-DM](../../docs/metodologia_crisp_dm.md)
- [Ética e impactos](../../docs/impacto_y_etica.md)
- [Esquema de anotación](../../data/annotations/README.md)
- Documento normativo: `../../context/0_Proyecto Final 26-2 (1).pdf`

El alcance confirmado es clasificación de calidad de frutas a partir de imágenes y una estimación de tamaño. No uses los materiales de otro contexto como requisitos. Los datos Ames y ejercicios RDBMS/MongoDB en `sources/` son ajenos al proyecto.

## Requisitos que no se deben perder

- Aplicar y documentar las seis fases CRISP-DM, con diagrama propio.
- Usar el dataset público Fruit Quality Classification y agregar 30–50 imágenes propias con variaciones relevantes.
- Definir tres o más clases de calidad y reglas de anotación observables.
- Segmentar cada fruta por separado si se usan imágenes mixtas.
- Comparar al menos dos modelos de machine learning y uno de deep learning; ajustar hiperparámetros con validación cruzada o búsqueda en rejilla.
- Evaluar con métricas y análisis de errores; explicar limitaciones y aspectos éticos.
- Entregar una interfaz de imagen/cámara, informe de máximo siete páginas con referencias IEEE y video de máximo diez minutos.

La guía menciona grupos de tres estudiantes. El plan operativo de este repositorio reparte responsabilidades entre dos personas porque esa es la división solicitada; no cambia la regla administrativa del curso.

## Regla de reducción de datos

El corpus público es grande. Para el flujo de modelado, conserva aproximadamente el **50 % de sus grupos de origen**. Mantén todas las 30–50 imágenes propias requeridas. La proporción del corpus combinado podrá superar el 50 % por esa obligación.

1. No borres ni sobrescribas los originales de `data/external/` o `data/raw/`.
2. Define `source_group_id` como la foto original, espécimen o sesión de captura que deba permanecer junta. Todos sus recortes y aumentos pertenecen al mismo grupo.
3. Selecciona una mitad reproducible de los grupos públicos con `StratifiedGroupKFold(n_splits=2, shuffle=True, random_state=42)`. Usa como estrato la combinación `fruit_type` + `quality_label` cuando haya suficientes grupos por combinación; en caso contrario, estratifica por calidad y registra el balance por tipo de fruta.
4. Conserva en el manifiesto las filas incluidas y excluidas, `sampling_status`, semilla `42`, grupo y fuente. Si las restricciones de grupo impiden un 50 % exacto o un buen balance, prioriza no separar grupos y documenta el porcentaje y las desviaciones reales.
5. Aplica el split train/test solo después del muestreo. Reserva aproximadamente 20 % de grupos para test final; ajusta modelos en el 80 % restante con validación cruzada por grupos. Ningún grupo, recorte ni duplicado puede aparecer en ambos lados.

Esta regla reduce cómputo sin perder trazabilidad ni incumplir el mínimo de imágenes propias. `StratifiedGroupKFold` busca mantener la distribución de clases a la vez que separa grupos; el balance puede ser aproximado cuando los grupos o clases son escasos.

## Recomendación técnica

- **Machine learning:** extrae HOG para contornos/textura y un histograma HSV para color. Compara `SVC(kernel="rbf")` con `RandomForestClassifier`. Para SVC, incluye `StandardScaler` dentro de un `Pipeline`; ajusta `C`, `gamma`, profundidad y tamaño de hoja con `GridSearchCV` y macro-F1.
- **Deep learning:** comienza con una CNN pequeña en PyTorch entrenada desde cero, con 2–3 bloques convolucionales. Aumenta datos solo en train y mantén transformaciones de validación/test deterministas. Prueba ResNet18 con capas congeladas solo como extensión si la CNN pequeña no generaliza.
- **Evaluación:** macro-F1 como métrica principal de calidad, junto con balanced accuracy, precisión/recall por clase y matriz de confusión. Para diámetro normalizado, reporta MAE/RMSE. Mantén un único test congelado para comparar todos los modelos.
- **Tamaño:** con fondo uniforme, estima diámetro aparente desde una máscara validada y normalízalo por la diagonal de la imagen. Si se informa una medida física, incorpora una escala o calibración; el tamaño en píxeles no equivale a centímetros.
- **Interfaz:** usa Tkinter + OpenCV `VideoCapture` para cargar imágenes y mostrar cámara en vivo. Ejecuta inferencia periódica para no bloquear la interfaz y libera la cámara al cerrar.

## División entre dos personas

### Persona A: procesamiento de datos y CNN

- Descargar/versionar el dataset público, recolectar 30–50 imágenes propias y registrar procedencia/licencia.
- Definir e implementar el manifiesto, muestreo de 50 %, segmentación/preprocesamiento y particiones sin fuga en `src/data/`.
- Entrenar una CNN pequeña en `src/models/cnn.py` y `src/training/train_cnn.py`; usar el mismo test y métricas acordados.
- Entregar manifiesto muestreado, splits congelados, medidas de tamaño y artefacto/configuración de CNN.

### Persona B: EDA y modelos clásicos

- Empezar `notebooks/01_eda.ipynb` cuando Persona A publique la primera selección/manifiesto; analizar balance de clases, frutas, fuentes, duplicados, resolución y condiciones de captura.
- Implementar HOG + HSV, `SVC` y `RandomForestClassifier` en `src/models/` y `src/training/`.
- Ajustar con `GridSearchCV`, `f1_macro` y partición por grupos; no crear un split alternativo ni usar el test para elegir modelos.
- Preparar evaluación comparativa en `src/evaluation/` y liderar la interfaz Tkinter/OpenCV en `src/deployment/` después de acordar el contrato `predict(image)` con Persona A.

### Integración entre ambos

1. Congelar conjuntamente taxonomía, columnas del manifiesto, `source_group_id`, semilla y métricas.
2. Persona A publica una selección/manifiesto preliminar; Persona B hace EDA y devuelve hallazgos antes del congelamiento.
3. Persona A aplica cambios acordados y publica manifiesto y particiones finales; Persona B consume esos splits sin volver a muestrear.
4. Persona A entrega inferencia CNN y estimación de tamaño; Persona B conecta ambos resultados a la interfaz. Los tres modelos deben generar resultados para los mismos IDs del test.
5. Ambos revisan análisis de errores, impactos éticos, resultados reproducibles, informe IEEE y video.

Mientras llega el manifiesto, Persona B puede preparar el notebook y modelos con fixtures pequeños; Persona A puede implementar validadores con el esquema acordado. No inventar etiquetas ni publicar predicciones de prueba como métricas finales.

## Uso del skill

Antes de cambiar el pipeline, revisa los documentos enlazados y conserva los invariantes de muestreo y partición. Si cambia el alcance o el docente aclara un requisito, actualiza primero `docs/criterios_aceptacion.md` y este skill.
