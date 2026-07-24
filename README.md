# FlowApp Challenge — Python Run: Debug the Future (Reto 1)

**Autor:** Betzabet del Carmen Mera Espinoza

## Descripción

Análisis exploratorio y de limpieza de un conjunto de reseñas de usuarios de FlowApp (aplicación ficticia), con el objetivo de:

1. Limpiar el texto de las reseñas (minúsculas, sin caracteres especiales/emojis, sin duplicados).
2. Calcular las palabras más frecuentes por nivel de rating (1 a 5).
3. Generar un resumen estadístico del rating (media, mediana, distribución).

El notebook sigue una secuencia lógica de diez etapas, en la que **ningún dato se limpia antes de haber sido evaluado**:

1. Introducción
2. Objetivo
3. Metodología
4. Exploración inicial del conjunto de datos
5. Evaluación de la calidad de los datos *(diagnóstico — no se modifica el dataset)*
6. Estrategia de limpieza *(decisión — no se modifica el dataset)*
7. Limpieza del conjunto de datos *(duplicados y `rating`)*
8. Limpieza del texto
9. Análisis solicitado *(estadísticas de rating + palabras frecuentes + bonus)*
10. Conclusiones

Esta separación entre **explorar → evaluar → decidir → limpiar → analizar → concluir** asegura que cada decisión de limpieza esté sustentada en evidencia cuantificada, y no en una impresión de la exploración inicial.

## Estructura del repositorio

```
FlowApp-Challenge/
│
├── data/
│   └── resenas_flowapp.csv
│
├── notebooks/
│   └── main.ipynb
│
├── output/
│   ├── distribucion_ratings.png
│   ├── palabras_mas_frecuentes.png
│   ├── satisfaccion_agrupada.png
│   └── valores_faltantes.png
│
├── .gitignore
├── README.md
└── requirements.txt

## Cómo ejecutar

```bash
pip install -r requirements.txt
jupyter notebook notebooks/main.ipynb
```

El notebook lee el dataset desde `../data/resenas_flowapp.csv` y guarda los gráficos en `../output/`, por lo que debe ejecutarse desde la carpeta `notebooks/`. Se recomienda `Kernel → Restart & Run All` antes de revisar los resultados, para confirmar que todas las cifras se reproducen de forma consistente de arriba a abajo.

## Bitácora de hallazgos de calidad de datos

| ID | Hallazgo | Magnitud | Tratamiento |
|---|---|---|---|
| H-01 | Nulos en `texto` | 26 (+5 tras limpieza = 31) | Excluidos del análisis de texto, no imputados |
| H-02 | Nulos en `rating` | 10 | Excluidos del análisis estadístico, no imputados |
| H-03 | Duplicados exactos | 14 pares (28 filas) | Eliminados con `drop_duplicates()`; validada la ausencia de duplicados ocultos por formato |
| H-04 | `rating` en palabras / fuera de rango / no numérico | 3 recuperables (`"cinco"`) + 19 inválidos | `"cinco"` → `5`; el resto marcado como `NaN` |
| H-05 | Sospecha de cadena literal `"NaN"` en texto | 0 casos | Descartado tras verificación — era un `NaN` real |
| H-06 | Formato no estándar en texto | 90 en mayúsculas, 217 con emojis/símbolos | Normalizado con `limpiar_texto()` |

Tras la limpieza: **564/597** reseñas con rating válido, **533/597** con rating y texto válidos simultáneamente.

## Resultados principales

- **Rating promedio:** 3.87 / 5 (mediana: 4, moda: 5). El 70.2% de las reseñas califica con 4 o 5.
- **Vocabulario por rating:** cambia de forma coherente — de *"terrible", "rompe", "dinero"* en rating 1, a *"excelente", "perfecto", "increíble"* en rating 5.
- **Bonus:** la longitud de la reseña no se correlaciona con el rating (Pearson ≈ 0.04); el contenido semántico es el factor discriminante, no la extensión del texto.

## Notas de diseño

- La lista de *stopwords* en español está declarada directamente en el código (sin `nltk.download`) para que el notebook sea reproducible sin conexión a internet.
- Las tildes y la `ñ` se conservan durante la limpieza de texto, ya que alteran el significado de palabras en español.
- Los registros con datos faltantes o inválidos se excluyen de forma explícita y documentada de cada análisis, en lugar de imputarse.
- **Color con significado:** el rating (variable ordinal) usa siempre la misma paleta secuencial de un solo tono en todos los gráficos del notebook, y el mismo tono representa siempre el mismo nivel de rating. La paleta divergente (rojo-gris-verde) se reserva únicamente para el gráfico de categorías negativa/neutra/positiva, donde sí existe un punto neutro real.
