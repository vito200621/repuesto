# Aplicación de CRISP-DM

Cada fase debe cerrar con una evidencia verificable y una decisión que habilite la fase siguiente. El informe no debe limitarse a reproducir el diagrama.

| Fase | Trabajo | Evidencia esperada |
|---|---|---|
| Comprensión del negocio | Precisar usuario, decisión apoyada, impacto de clasificar calidad/tamaño y límites del sistema. | Problema y objetivos medibles; riesgos y supuestos. |
| Comprensión de los datos | Inventariar fuente pública y capturas propias; revisar balance, etiquetas, resolución, duplicados, variabilidad y calidad. | Manifiesto de fuentes; EDA reproducible; tabla de clases y ejemplos anonimizados cuando aplique. |
| Preparación de los datos | Definir etiquetas, segmentar ejemplares de imágenes mixtas y seleccionar reproduciblemente una mitad de grupos públicos con `StratifiedGroupKFold(n_splits=2, shuffle=True, random_state=42)`; conservar las capturas propias requeridas; limpiar y transformar; acordar particiones sin fuga. | Manifiesto completo con incluidos/excluidos, semilla 42, esquema de anotación; script versionado; conteos por split; checksums/configuración. |
| Modelado | Implementar una línea base y comparar al menos dos modelos ML más un modelo DL; ajustar hiperparámetros con validación cruzada o búsqueda en rejilla. | Configuraciones, semillas, búsqueda y artefactos identificados. |
| Evaluación | Evaluar con test reservado y métricas adecuadas; revisar errores por clase, condición y fuente; estudiar generalización y sobreajuste. | Tabla comparativa, matrices de confusión/gráficas vectoriales y análisis conectado al problema. |
| Despliegue | Probar una interfaz sencilla para imagen cargada o cámara; controlar entrada inválida y medir latencia. | Demo reproducible, modelo/versionado, instrucciones y límites de uso. |

Usa el mismo protocolo de datos y evaluación para los tres modelos. El test no participa en selección de características, ajuste de hiperparámetros ni elección del umbral.
