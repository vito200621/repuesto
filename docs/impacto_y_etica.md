# Ética e impactos de la clasificación de frutas

Completar esta matriz con decisiones y evidencia del proyecto. No afirmar que el sistema certifica inocuidad o reemplaza la inspección experta.

| Tema | Riesgo/impacto que se debe evaluar | Medida/evidencia |
|---|---|---|
| Recolección y privacidad | Personas, rostros, etiquetas de negocio o geolocalización accidental en imágenes. | Encuadrar solo el producto; pedir consentimiento cuando corresponda; revisar y retirar metadatos EXIF; no publicar imágenes identificables. |
| Sesgo de datos | Rendimiento desigual entre variedades, madurez, defectos, iluminación, fondos o cámaras; clases poco representadas. | Reportar métricas por clase/fuente/condición; agregar ejemplos de grupos faltantes; indicar cuándo abstenerse o pedir revisión humana. |
| Etiquetado | “Calidad” subjetiva o desacuerdos entre anotadores. | Manual con señales observables, doble anotación de las capturas propias y adjudicación documentada. |
| Economía y sociedad | Menos desperdicio y mayor consistencia, con riesgo de rechazar producto por falsos positivos o concentrar beneficios. | Analizar errores y costos de FP/FN con actores del contexto; presentar la predicción como apoyo, no como decisión automática. |
| Ambiente | Energía y hardware requeridos por entrenamiento/inferencia frente al posible desperdicio evitado. | Priorizar un modelo pequeño, limitar búsquedas, medir tiempo/recursos y reportar alcance de la estimación. |
| Aplicación global | Cambios de variedad, condiciones de captura y criterios comerciales por región. | Documentar dominio y límites; probar condiciones diferentes antes de generalizar o desplegar en otro contexto. |

## Decisiones y trazabilidad

Registrar fecha, decisión, responsable, evidencia y mitigación acordada. Cerrar el análisis inicial antes de modelar y revisarlo después de analizar errores y probar la interfaz.
