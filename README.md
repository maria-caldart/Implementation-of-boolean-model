# Implementación de un modelo booleano para la búsqueda sobre la colección Cranfield

Notebook: `02cranfield-boolean.ipynb`

## Objetivo
Implementar el **modelo de recuperación booleano** sobre Cranfield (1400 documentos, 225 consultas con juicios de relevancia) y evaluar cómo cambia su rendimiento según el preprocesamiento del texto y el operador que une los términos de la consulta.

## Contenido
1. **Carga de datos** con `ir_datasets`: `docs_df`, `queries_df` y `qrels_df` (relevancia 4 a 1 = relevante, -1 = no relevante).
2. **Preprocesamiento por niveles** (`preprocesamiento(documentos, n_pasos)`):
   1. Tokenización (solo tokens alfabéticos)
   2. + minúsculas
   3. + eliminación de stopwords
   4. + stemming (Porter)
3. **Modelo booleano**
   - `build_matrix`: matriz booleana documento × término (`numpy`).
   - `boolmodel`: evalúa consultas con `AND`, `OR` y `BUTNOT` (forma normal disyuntiva). Los términos fuera de vocabulario no dan resultados.
   - `buscar`: preprocesa los términos de la consulta y llama a `boolmodel`. Incluye pruebas de propiedades (p. ej. `A BUTNOT B = A − B`, `A OR B = A ∪ B`).
4. **Evaluación**: se consideran relevantes los documentos con `relevance > 0`. Por consulta se calculan *recall*, *precision* y *F-measure*, y después la media.
5. **Experimentos**: los 3 niveles de preprocesamiento (2, 3 y 4) × consulta toda con `OR` / toda con `AND`, con boxplots y tablas resumen (también en escala logarítmica).

## Resultados (medias)
| Preprocesamiento | Operador | Recall | Precision | F-measure |
|---|---|---|---|---|
| Hasta minúsculas | OR | 0.994 | 0.0053 | 0.0105 |
| Hasta stopwords | OR | 0.916 | 0.0114 | 0.0223 |
| Hasta stemming | OR | 0.946 | 0.0088 | 0.0174 |
| Hasta minúsculas | AND | 0.005 | 0.0078 | 0.0050 |
| Hasta stopwords | AND | 0.006 | 0.0164 | 0.0076 |
| Hasta stemming | AND | 0.015 | 0.0383 | 0.0186 |

**Lectura:** con `OR` el recall es casi total pero la precisión es mínima (se devuelve media colección); con `AND` ocurre lo contrario, casi no se recupera nada. Quitar stopwords mejora la precisión con `OR`, y el stemming ayuda sobre todo con `AND` al unificar variantes de un mismo término.

## Requisitos
```bash
pip install ir_datasets pandas nltk matplotlib
```
Se descargan los recursos de NLTK `punkt_tab` y `stopwords` al ejecutar.
