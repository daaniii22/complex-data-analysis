# Dinámica temporal de la narrativa climática en Wikipedia (2008–2026)

Proyecto de **Descubrimiento de Conocimiento en Datos Complejos** (ETSISI – Universidad Politécnica de Madrid, **Grupo F**) que analiza la evolución longitudinal de la entradilla del artículo *Climate change* de Wikipedia en inglés entre enero de 2008 y septiembre de 2026 (`978` observaciones semanales, `225` meses totales, `219` meses evaluables), integrando señales climáticas, económicas, actividad editorial y el calendario oficial de informes del IPCC.

El repositorio cubre de principio a fin las cuatro fases de la asignatura: creación y publicación de un dataset multimodal bajo principios FAIR (**E1**), depuración del corpus, extracción de indicadores NLP y formulación de hipótesis (**E2**), minería de series temporales y evaluación predictiva (**E3**), y síntesis estadística final, ampliación exploratoria, memoria científica y póster de defensa (**E4**).

---

## Hipótesis ($H_1$), calidad metodológica y conclusiones

### Formulación y propiedades de $H_1$
- **Afirmación falsable y medible:** $H_0:\Delta \le 0$ frente a $H_1:\Delta > 0$, donde $\Delta = \overline{Y}_{I=1} - \overline{Y}_{I=0}$ mide la diferencia de episodios mensuales de términos en auge (`terminos_en_auge_multi`) entre los meses de publicación de un informe oficial del IPCC y los dos siguientes ($K=3$, calendario base de 11 informes) y el resto de meses.
- **Tipo de hipótesis:** **comparativa** (ventana post-IPCC frente al resto) con vertiente **predictiva** en E3 (`SARIMAX`), explícitamente **no causal** por tratarse de un registro observacional.
- **Separación exploratoria:** las preguntas adicionales introducidas en E4 sobre redistribución temática ($D_t$), asociaciones con actividad editorial/señales externas, variación del tono y persistencia se formularon tras conocer E3 y quedan etiquetadas explícitamente como **análisis exploratorio post-E3** para no alterar retrospectivamente $H_1$.

### Veredicto final en cuatro ejes
1. **Hipótesis ($H_1$): no se confirma (se matiza).** No rechazamos $H_0$ con la evidencia disponible, aunque tampoco demostramos ausencia de efecto.
2. **Nivel de significación ($\alpha = 0{,}05$):** en el calendario base ($28$ meses en ventana frente a $191$ fuera), observamos `6,071` frente a `3,372` episodios/mes ($\Delta = +2{,}700$), pero la permutación circular unilateral arroja $p = 0{,}1324$ y ninguna de las 24 especificaciones de E3 supera la corrección **FDR** de Benjamini–Hochberg ($q_{\text{base}} = 0{,}2889$; $q_{\min} = 0{,}1644$). La única variante nominal inferior a $0{,}05$ (`13_spm`, $p = 0{,}0137$) se invalida al auditar [`data/processed/dataset_clean.parquet`](data/processed/dataset_clean.parquet): las ediciones de `2011-11` comenzaron el 6 y 13 de noviembre —antes de publicarse el SREX SPM (`2011-11-18`)— y citaban el AR4 (2007). Tampoco ninguna serie climática o económica supera FDR frente a $D_t$.
3. **Certeza:** **no concluyente.** La magnitud estandarizada es moderada ($d = 0{,}355$), pero el intervalo al 95 % por bootstrap circular en bloques de 6 meses (`[-0,86; +6,54]`) incluye el cero, reflejando baja potencia (11 hitos en 18 años) y alta dinámica interna. En E3, añadir `post_ipcc_11` en `SARIMAX` apenas reduce el RMSE un `1,26 %` (`8,5734` frente a `8,6828`) y empeora ligeramente el MAE (`5,6025` frente a `5,5831`), aunque la tasa de meses anómalos ($Z_{\text{MAD}} > 4{,}0$) es `3,1` veces mayor dentro de ventanas IPCC (`5/28 = 17,9 %`) que fuera (`11/191 = 5,8 %`).
4. **Relevancia (ampliación exploratoria E4):** la narrativa de Wikipedia no es un espejo automático del calendario del IPCC ni del clima mensual; evoluciona mediante **actividad editorial**, **auge léxico**, **redistribución temática profunda** ($D_t$) y **consolidación a medio plazo**:
   - **Intensidad temática ($D_t$) más allá del léxico:** en `2013-11` se redistribuyen `11,62 p.p.` de peso LDA con solo `12` revisiones y `0` episodios léxicos; la auditoría del texto muestra la actualización del consenso AR4→AR5 (*«more than 90 % certain»* a *«95–100 % certain»*).
   - **Asociaciones y tono:** la actividad editorial en niveles se asocia con $D_t$ tras FDR ($\rho = 0{,}395$, $q = 0{,}0457$), debilitándose en primeras diferencias; el tono estimado (RoBERTuito) se vuelve más negativo en etapas recientes (`-0,215` a `-0,365` sobre los 219 meses comparables) y la magnitud de su cambio mensual $|\Delta S_t|$ acompaña a $D_t$ ($\rho = 0{,}664$, $q = 0{,}0091$).
   - **Persistencia:** `8 de los 10` grandes picos temáticos espaciados $\ge 6$ meses (`80 %`, y `16/22` en el decil superior completo) permanecen más próximos al estado posterior que al previo a los seis meses.
   - **Pruebas descartadas:** se exploraron modelos `ARCH`/`GARCH`, pero se dejaron fuera del cierre definitivo porque `ARCH-LM` no resistía FDR (`q = 0,0772`), `ARCH(1)` colapsaba a $\alpha = 0$, la ventana cronológica de test (`2024-07..2026-06`) carecía de eventos IPCC y una verosimilitud gaussiana es inadecuada para conteos con `57,3 %` de ceros (se propone `INGARCH` como línea futura).

---

## Dataset FAIR en Hugging Face

El conjunto multimodal semanal (`978` observaciones semanales completas de enero de 2008 a septiembre de 2026; `16` columnas) está publicado en Hugging Face Datasets:

- **Repositorio:** [miguel-mxrxra04/multimodal-climate-change-2008-2026](https://huggingface.co/datasets/miguel-mxrxra04/multimodal-climate-change-2008-2026)
- **Copia local congelada:** [`data/raw/dataset_clima_multimodal_fair.parquet`](data/raw/dataset_clima_multimodal_fair.parquet)
- **Ficha técnica y metadatos FAIR:** [`metadata.md`](metadata.md)

```python
from datasets import load_dataset
import pandas as pd

# Opción A: carga desde Hugging Face Hub
ds = load_dataset("miguel-mxrxra04/multimodal-climate-change-2008-2026")
df_hf = ds["train"].to_pandas()

# Opción B: carga local desde el Parquet congelado
df_local = pd.read_parquet("data/raw/dataset_clima_multimodal_fair.parquet")
print(df_local.shape)
```

> **Notas de auditoría:** (1) La ficha inicial en Hugging Face indicaba 977 registros, pero el Parquet congelado contiene **978 semanas completas** (`376` textos limpios únicos); todos los cálculos trabajan sobre el recuento verificado. (2) Durante la captura de E1 la API de GDELT no respondió y `media_volume_norm` se rellenó con una proxy interna de variación de longitud textual, por lo que queda excluida como fuente de prensa externa.

---

## Ciclo de entregas y entregables principales

| Fase | Enfoque principal | Código / Notebook | Documentación y salidas |
|---|---|---|---|
| **E1** | Recolección multimodal (`W-SUN`, `merge_asof` hacia atrás) y publicación FAIR | [`notebooks/1_dataset_creation.ipynb`](notebooks/1_dataset_creation.ipynb) | [`metadata.md`](metadata.md), [`data/raw/`](data/raw/) |
| **E2** | Limpieza wikitext, corpus único (`376`), traducción + RoBERTuito, LDA ($K=5$) y auge léxico | [`notebooks/2_processing_analysis.ipynb`](notebooks/2_processing_analysis.ipynb) | [`motivation.md`](motivation.md), [`data_cleaning.md`](data_cleaning.md), [`figures/`](figures/), [`data/processed/`](data/processed/) |
| **E3** | Indicador multi-periodo (`816` episodios), diagnóstico temporal, permutación circular, `SARIMA`/`SARIMAX`, `SES`, `LSTM` y anomalías | [`notebooks/3_temporal_analysis.ipynb`](notebooks/3_temporal_analysis.ipynb) | [`report/analysis_entrega3.md`](report/analysis_entrega3.md), [`results/`](results/) (`13` CSV y figuras `01`–`06`) |
| **E4** | Contraste integrado ($d$ Cohen, bootstrap bloques, FDR), $D_t$, asociaciones, tono, persistencia y presentación final | [`notebooks/4_sintesis_y_contraste.ipynb`](notebooks/4_sintesis_y_contraste.ipynb), [`poster/generar_poster.py`](poster/generar_poster.py) | [`results/entrega4/`](results/entrega4/) (`16` CSV y figuras `07`–`10`), [`report/report.pdf`](report/report.pdf), [`poster/Poster_GrupoF_Final.pdf`](poster/Poster_GrupoF_Final.pdf), [`poster/guion_presentacion.pdf`](poster/guion_presentacion.pdf) |

---

## Estructura del repositorio

```text
complex-data-analysis/
├── README.md                                  # Visión general, resultados integrados y guía de reproducción
├── LICENSE                                    # Licencia MIT para el código
├── requirements.txt                           # Dependencias principales fijadas (Python 3.12)
├── metadata.md                                # Ficha FAIR, esquema, procedencia y auditoría (E1)
├── motivation.md                              # Motivación, indicadores, hipótesis inicial y límites (E2)
├── data_cleaning.md                           # Limpieza de wikitext y auditoría del corpus (E2)
├── notebooks/
│   ├── 1_dataset_creation.ipynb               # E1: descarga, alineación temporal y exportación FAIR
│   ├── 2_processing_analysis.ipynb            # E2: limpieza, NLP, indicadores e hipótesis inicial
│   ├── 3_temporal_analysis.ipynb              # E3: series temporales, contraste, pronóstico y anomalías
│   └── 4_sintesis_y_contraste.ipynb           # E4: integración, bootstrap, FDR, D_t, tono y persistencia
├── data/
│   ├── raw/
│   │   ├── dataset_clima_multimodal.parquet
│   │   └── dataset_clima_multimodal_fair.parquet
│   └── processed/
│       ├── dataset_clean.parquet              # Serie semanal limpia (978 semanas)
│       ├── textos_unicos.parquet              # 376 textos limpios únicos
│       ├── indicadores_mensual.csv            # Serie mensual consolidada (225 meses)
│       ├── volumen_semanal.csv / volumen_mensual.csv
│       ├── sentimiento_semanal.csv / sentimiento_mensual.csv
│       ├── topicos_semanal.csv / topicos_mensual.csv
│       ├── palabras_clave_auge.csv / palabras_clave_mensual.csv
│       └── traducciones.csv
├── figures/                                   # 6 gráficos exploratorios de E2
├── results/
│   ├── 01..06_*.png                           # 6 figuras finales de E3 y 13 tablas CSV
│   └── entrega4/
│       └── 07..10_*.png                       # 4 figuras finales de E4 y 16 tablas CSV
├── report/
│   ├── analysis_entrega3.md                   # Informe técnico de resultados temporales (E3)
│   ├── report.tex                             # Código fuente LaTeX de la memoria final
│   └── report.pdf                             # Memoria científica final (10 páginas)
└── poster/
    ├── fonts/                                 # Fuentes tipográficas locales (Inter, Lora, Manrope, Space Grotesk)
    ├── requirements_poster.txt                # Dependencias ligeras para regenerar el póster
    ├── generar_poster.py                      # Script reproducible del póster definitivo (4K + PDF)
    ├── Poster_GrupoF_Final.png                # Póster final en resolución 4K (3840x2160)
    ├── Poster_GrupoF_Final.pdf                # Póster final vectorial/alta resolución para defensa
    └── guion_presentacion.pdf                 # Guion cronometrado (5 min exposición + Q&A)
```

---

## Guía de reproducción

### 1. Entorno base (Python 3.12)
```bash
python3 -m venv venv
source venv/bin/activate
python3 -m pip install -r requirements.txt
python3 -m spacy download en_core_web_sm
```
*(Versión del modelo de spaCy utilizada en E2: `en_core_web_sm==3.8.0`.)*

### 2. Reproducir el cierre de Entrega 4, la memoria y el póster (sin APIs externas)
El **Notebook 4** lee directamente los artefactos locales congelados de `data/processed/` y `results/` sin reentrenar modelos pesados ni consultar APIs externas:

```bash
# 1. Regenerar todas las tablas y figuras de E4 (results/entrega4/)
python3 -m nbconvert --to notebook --execute --inplace notebooks/4_sintesis_y_contraste.ipynb

# 2. Compilar la memoria final (report/report.pdf)
cd report && pdflatex report.tex && pdflatex report.tex && cd ..

# 3. Regenerar el póster final 4K y PDF (poster/Poster_GrupoF_Final.*)
python3 poster/generar_poster.py
```

Para reproducir desde cero el pipeline completo histórico de **E1 → E2 → E3 → E4**, ejecuta secuencialmente `notebooks/1_dataset_creation.ipynb`, `notebooks/2_processing_analysis.ipynb`, `notebooks/3_temporal_analysis.ipynb` y `notebooks/4_sintesis_y_contraste.ipynb`. Ten en cuenta que re-ejecutar el Notebook 1 consulta APIs vivas cuyas series históricas pueden recibir revisiones retroactivas.

---

## Limitaciones y licencias

- **Limitaciones principales:** alcance limitado a la entradilla de Wikipedia en inglés (frente a `revisiones_total`, que abarca todo el artículo), elevada rigidez editorial (`61,15 %` de semanas repetidas y `57,3 %` de ceros en auge léxico), estimación de sentimiento mediante traducción automática + `RoBERTuito`, entrenamiento retrospectivo de LDA y ventanas léxicas centradas, exclusión de `media_volume_norm` como prensa externa y carácter observacional (sin inferencia causal).
- **Licencias:** código bajo **MIT** ([`LICENSE`](LICENSE)). Datos sujetos a las condiciones de origen: texto de Wikipedia bajo **CC BY-SA 4.0**, NOAA y NASA de dominio público (EE. UU.), y condiciones de Yahoo Finance y GDELT (véase [`metadata.md`](metadata.md)).

### Autores
Daniel Moraleda Sánchez · Miguel Ángel Morera Hernández · Víctor Pastor López · David Santiago Ruiz · Juan Pablo Asenjo Seoanes  
**ETSISI – Universidad Politécnica de Madrid (Diciembre de 2026)**
