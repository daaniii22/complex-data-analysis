# Multimodal Climate Time Series (2008–2026)

Proyecto de **Descubrimiento de Conocimiento en Datos Complejos** (ETSISI – Universidad Politécnica de Madrid) que analiza la evolución temporal del artículo *Climate change* de Wikipedia en inglés entre enero de 2008 y septiembre de 2026, y su relación con señales físicas climáticas, económicas, mediáticas y el calendario oficial de informes del IPCC.

El repositorio cubre el ciclo completo del proyecto a lo largo de cuatro entregas: creación y publicación de un dataset multimodal FAIR (Entrega 1), limpieza, extracción de indicadores NLP y formulación de hipótesis (Entrega 2), análisis de series temporales, contraste formal y modelado predictivo (Entrega 3), y preparación de la memoria y presentación final (Entrega 4).

---

## Resumen del proyecto, hipótesis ($H_1$) y veredicto

- **Objetivo:** estudiar si el texto de la entradilla del artículo *Climate change* de Wikipedia cambia de forma sistemática en respuesta a eventos científicos externos (publicación de informes del IPCC) y cómo co-evoluciona con series climáticas y económicas (CO₂, anomalía de temperatura, CH₄, N₂O, índice ONI, precio del crudo Brent y cobertura mediática).
- **Hipótesis principal ($H_1$):** *En el mes de publicación de un informe del IPCC y en los dos siguientes ($K = 3$ meses), la entradilla del artículo incorpora más términos con un aumento súbito de frecuencia («términos en auge») que en el resto de meses.*
- **Hipótesis nula ($H_0$):** *No existe diferencia positiva en el número de términos en auge entre los meses posteriores a un informe del IPCC y el resto de meses.*
- **Veredicto final:** **$H_1$ refutada (no se rechaza $H_0$).**
  - Con el indicador multi-periodo refinado (`terminos_en_auge_multi`, 816 episodios en 225 meses) y el calendario base de 11 informes del IPCC (2013–2023, 28 meses en ventana), la media post-IPCC es mayor (6,071 frente a 3,372; $\Delta = +2{,}700$ episodios/mes), pero la diferencia **no es estadísticamente significativa** en el test de permutación circular ($p = 0{,}1324$) ni en `SARIMAX(1,0,0)` sin controles ($p = 0{,}0978$ en niveles; $p = 0{,}1372$ en `log1p`). Tampoco se observa efecto significativo en el calendario ampliado con SREX Completo (13 informes, $p_{\text{perm}} = 0{,}1142$) ni en el volumen de revisiones ($p = 0{,}7872$).
  - El único escenario que resulta significativo (`13_spm` con SREX SPM en noviembre de 2011, $p_{\text{perm}} = 0{,}0137$) se debe a un artefacto temporal: las ediciones de `2011-11` (37 episodios) comenzaron el 6 y 13 de noviembre —antes de la publicación del SREX (`2011-11-18`)— e incorporaban citas del AR4 (2007).
  - En predicción fuera de muestra durante el ciclo AR6 (2021–2024), añadir la variable de intervención IPCC apenas reduce el RMSE un 1,3 % (`8,5734` frente a `8,6828`) y no mejora el MAE (`5,6025` frente a `5,5831`). Además, el 68,8 % de los meses anómalos detectados (11 de 16, incluidos los dos mayores picos históricos en `2020-09` y `2020-03`) caen fuera de las ventanas IPCC y responden a reescrituras editoriales internas de Wikipedia.

---

## Dataset FAIR en Hugging Face

El dataset multimodal semanal (978 observaciones semanales de enero de 2008 a septiembre de 2026; 16 columnas) está publicado bajo principios FAIR en Hugging Face Datasets:

- **Repositorio en Hugging Face:** [miguel-mxrxra04/multimodal-climate-change-2008-2026](https://huggingface.co/datasets/miguel-mxrxra04/multimodal-climate-change-2008-2026)
- **Artefacto local en Parquet:** [`data/raw/dataset_clima_multimodal_fair.parquet`](data/raw/dataset_clima_multimodal_fair.parquet)
- **Ficha técnica y metadatos FAIR:** [`metadata.md`](metadata.md)

### Carga rápida

```python
from datasets import load_dataset
import pandas as pd

# Opción A: carga directa desde Hugging Face Hub
ds = load_dataset("miguel-mxrxra04/multimodal-climate-change-2008-2026")
df_hf = ds["train"].to_pandas()

# Opción B: carga local desde el archivo Parquet
df_local = pd.read_parquet("data/raw/dataset_clima_multimodal_fair.parquet")
print(df_local.shape)
```

> **Nota:** El Parquet publicado no contiene partición `train`/`test` (Hugging Face muestra `train` por defecto). Cualquier división experimental debe respetar estrictamente el orden cronológico. La ficha original indicaba 977 registros; el artefacto final contiene 978 observaciones semanales completas (`376` textos limpios únicos).

---

## Ciclo de entregas y documentación

| Entrega | Enfoque | Notebook principal | Documentación |
|---|---|---|---|
| **Entrega 1** | Recolección multimodal, alineación temporal (`W-SUN`) y publicación FAIR | [`1_dataset_creation.ipynb`](1_dataset_creation.ipynb) | [`metadata.md`](metadata.md) |
| **Entrega 2** | Limpieza de wikitext, extracción de indicadores (volumen, sentimiento, tópicos LDA y términos en auge) y formulación de $H_1$ | [`2_processing_analysis.ipynb`](2_processing_analysis.ipynb) | [`motivation.md`](motivation.md), [`data_cleaning.md`](data_cleaning.md) |
| **Entrega 3** | Indicador multi-periodo, diagnóstico de unicidad, estacionariedad, permutación circular, SARIMAX, pronóstico (SARIMA/SES/Holt/LSTM) y anomalías | [`entrega3/notebooks/3_temporal_analysis.ipynb`](entrega3/notebooks/3_temporal_analysis.ipynb) | [`entrega3/analysis.md`](entrega3/analysis.md) |
| **Entrega 4** | Integración final, memoria científica en LaTeX (máx. 10 páginas) y presentación | — | [`report/outline_report.md`](report/outline_report.md) |

---

## Estructura del repositorio

```text
complex-data-analysis/
├── README.md                                  # Visión general del proyecto (Entregas 1–4)
├── LICENSE                                    # Licencia MIT para el código
├── requirements.txt                           # Dependencias fijadas (Python 3.11+, probado en 3.12)
├── metadata.md                                # Ficha FAIR, esquema, procedencia y citación (Entrega 1)
├── motivation.md                              # Objetivos, indicadores, hipótesis y limitaciones (Entrega 2)
├── data_cleaning.md                           # Auditoría numérica y limpieza de wikitext (Entrega 2)
├── 1_dataset_creation.ipynb                   # Notebook 1: descarga, alineación y exportación FAIR
├── 2_processing_analysis.ipynb                # Notebook 2: limpieza, NLP, indicadores e hipótesis inicial
├── data/
│   ├── raw/
│   │   ├── dataset_clima_multimodal.parquet
│   │   └── dataset_clima_multimodal_fair.parquet
│   └── processed/
│       ├── dataset_clean.parquet              # Serie semanal limpia (978 semanas)
│       ├── textos_unicos.parquet              # 376 textos limpios únicos
│       ├── indicadores_mensual.csv            # Tabla mensual consolidada (225 meses)
│       ├── volumen_semanal.csv / volumen_mensual.csv
│       ├── sentimiento_semanal.csv / sentimiento_mensual.csv
│       ├── topicos_semanal.csv / topicos_mensual.csv
│       ├── palabras_clave_auge.csv / palabras_clave_mensual.csv
│       └── traducciones.csv
├── figures/                                   # Gráficos exploratorios de la Entrega 2 (6 PNG)
├── entrega3/
│   ├── analysis.md                            # Informe detallado de resultados temporales (Entrega 3)
│   ├── notebooks/
│   │   └── 3_temporal_analysis.ipynb          # Notebook 3: análisis temporal, contraste y modelado
│   └── results/                               # 6 figuras finales (01–06 PNG) y 13 tablas CSV
└── report/
    └── outline_report.md                      # Esquema detallado con cifras y figuras para report.tex
```

> **Nota sobre archivos auxiliares:** en la raíz se conservan los enunciados (`Enunciado1.pdf`–`Enunciado3.pdf`), archivos de respaldo (`Entrega3_Analisis_Temporal_Completo.ipynb`, copia de `dataset_clima_multimodal_fair.parquet` y `.zip` de entregas previas) e `intent.md`, que no forman parte del flujo de ejecución reproducible principal.

---

## Guía de reproducción (ejecución de los 3 notebooks en orden)

### 1. Requisitos e instalación

Se requiere **Python 3.11 o superior** (las versiones fijadas en [`requirements.txt`](requirements.txt) fueron verificadas en Python 3.12; en particular `scikit-learn==1.9.0` no está disponible para Python 3.10).

```bash
python3 -m venv venv
source venv/bin/activate
python3 -m pip install -r requirements.txt
python3 -m spacy download en_core_web_sm
```

*(Versión del modelo de spaCy utilizada: `en_core_web_sm==3.8.0`.)*

### 2. Orden de ejecución de los notebooks

1. **Entrega 1 — [`1_dataset_creation.ipynb`](1_dataset_creation.ipynb)**
   - Descarga y alinea las fuentes públicas (Wikipedia/MediaWiki, NOAA GML/CPC, NASA GISTEMP, Yahoo Finance y GDELT) sobre la cuadrícula semanal `W-SUN` mediante `merge_asof(direction="backward")`.
   - Genera `data/raw/dataset_clima_multimodal.parquet` y `data/raw/dataset_clima_multimodal_fair.parquet`.
   - *Alternativa rápida:* si deseas replicar exactamente los resultados congelados de las Entregas 2 y 3 sin volver a consultar APIs vivas, utiliza directamente el Parquet ya incluido en `data/raw/dataset_clima_multimodal_fair.parquet` o descárgalo desde Hugging Face.

2. **Entrega 2 — [`2_processing_analysis.ipynb`](2_processing_analysis.ipynb)**
   - Limpia el wikitext (`mwparserfromhell`), deduplica las entradillas, descarga el historial completo de revisiones (13.469 ediciones), traduce al español (`Helsinki-NLP/opus-mt-en-es`) para aplicar sentimiento (`pysentimiento/robertuito-sentiment-analysis`), entrena LDA (5 tópicos en `gensim`) y detecta términos en auge.
   - Genera todos los ficheros de `data/processed/` (incluido `indicadores_mensual.csv`) y las figuras exploratorias en `figures/`.

3. **Entrega 3 — [`entrega3/notebooks/3_temporal_analysis.ipynb`](entrega3/notebooks/3_temporal_analysis.ipynb)**
   - Lee en modo solo lectura los artefactos de `data/processed/`, construye el indicador multi-periodo (`terminos_en_auge_multi`), ejecuta el diagnóstico de unicidad, pruebas de estacionariedad/estacionalidad, contraste de $H_1$ (permutación circular, perfil de rezagos y SARIMAX con intervención), modelado predictivo (SARIMA, SARIMAX, SES, Holt amortiguado, LSTM en PyTorch y baselines) y detección de anomalías ($Z_{\text{MAD}} > 4{,}0$).
   - Genera las 6 figuras y 13 tablas CSV en `entrega3/results/`.

---

## Reproducibilidad, limitaciones y licencias

- **Fuentes vivas:** volver a ejecutar el Notebook 1 consulta APIs públicas cuyas series históricas pueden recibir revisiones retroactivas. Si GDELT no responde, `media_volume_norm` cae en un proxy basado en variación de longitud textual que debe tratarse con cautela.
- **Limitaciones principales:** baja unicidad textual semanal (`38,45 %` de semanas con texto único; `61,15 %` sin cambios), exceso de ceros en `terminos_en_auge_multi` (`57,3 %` de meses), alcance limitado a la entradilla de Wikipedia en inglés y número reducido de informes IPCC (11–13 eventos en 18 años). Véase el análisis detallado en [`entrega3/analysis.md`](entrega3/analysis.md) y [`motivation.md`](motivation.md).
- **Licencias:** el código de este repositorio se distribuye bajo licencia **MIT** ([`LICENSE`](LICENSE)). Los datos respetan los términos de sus fuentes originales: texto de Wikipedia bajo **CC BY-SA 4.0**, NOAA y NASA de dominio público (EE. UU.), y condiciones de uso de GDELT y Yahoo Finance (detalles en [`metadata.md`](metadata.md)).

### Autores

Daniel Moraleda Sánchez, Miguel Ángel Morera Hernández, Víctor Pastor López, David Santiago Ruiz y Juan Pablo Asenjo Seoanes — **ETSISI, Universidad Politécnica de Madrid (2026)**.
