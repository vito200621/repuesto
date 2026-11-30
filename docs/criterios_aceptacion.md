# Criterios de aceptación

Lista de trabajo derivada del documento **Proyecto Final 2026-2**, para el caso confirmado de clasificación de frutas.

## Problema y datos

- [ ] Describir el problema, contexto, usuario, antecedentes e importancia de clasificar la calidad.
- [ ] Usar el dataset público **Fruit Quality Classification** indicado por la guía y registrar su procedencia/licencia.
- [ ] Para reducir el volumen, seleccionar aproximadamente la mitad de los grupos públicos con `StratifiedGroupKFold(n_splits=2, shuffle=True, random_state=42)`; estratificar por calidad y auditar balance por fruta. Registrar grupos incluidos/excluidos y conservar todas las 30–50 imágenes propias requeridas.
- [ ] Añadir al menos 30–50 imágenes propias del grupo, con variaciones de madurez, tamaño y defectos; documentar cómo se recolectaron.
- [ ] Definir clases de calidad (tres o más) y reglas de etiquetado para calidad y tamaño.
- [ ] Segmentar individualmente las frutas de imágenes mixtas que se incorporen.
- [ ] Analizar la distribución de clases, desbalance, calidad de imagen y variabilidad entre fuentes.

## Modelado y evaluación

- [ ] Documentar las seis fases de CRISP-DM y producir un diagrama de flujo específico del proyecto.
- [ ] Entrenar al menos dos modelos de machine learning y uno de deep learning.
- [ ] Ajustar hiperparámetros con validación cruzada o búsqueda en rejilla.
- [ ] Definir métricas antes de entrenar, comparar con una línea base y evaluar en datos reservados.
- [ ] Presentar métricas, gráficas, análisis de errores, generalización y sobreajuste.
- [ ] Justificar las técnicas y las decisiones de preprocesamiento con relación al problema.

## Aplicación y entrega

- [ ] Implementar una interfaz sencilla para cargar una imagen o capturarla con cámara y mostrar calidad/tamaño estimados.
- [ ] Analizar los aspectos éticos y los impactos iniciales y finales de la solución en el contexto abordado.
- [ ] Referenciar explícitamente los datos, código y materiales de terceros; documentar el código propio.
- [ ] Entregar un informe de máximo siete páginas con título, resumen, introducción, fundamentos teóricos, metodología, resultados, análisis, conclusiones/trabajo futuro y referencias IEEE.
- [ ] Preparar un video de máximo diez minutos que presente contexto, técnicas, resultados y logros.

## Métricas recomendadas para este clasificador

Para calidad multiclase, usar macro-F1 como métrica primaria, acompañada de balanced accuracy, precision/recall por clase y matriz de confusión. Para tamaño por clases ordenadas, reportar macro-F1 y error absoluto medio en pasos ordinales; si se predice diámetro normalizado, reportar MAE/RMSE y explicar cómo se calibra la escala. No comparar modelos con particiones distintas.
