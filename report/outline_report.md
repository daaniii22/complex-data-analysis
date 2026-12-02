# Esquema detallado para la memoria final (`report/report.tex`)

> **Objetivo:** servir de plano exacto para redactar `report/report.tex` con una extensión máxima estricta de **10 páginas** (formato científico en español, 1 o 2 columnas con márgenes estándar).  
> **Verificación de rutas:** todas las rutas de figuras y tablas CSV están expresadas de forma relativa desde `report/` hacia `../entrega3/results/` (resultados principales de la Entrega 3) y `../figures/` (gráficos complementarios de la Entrega 2), verificadas contra los archivos reales del repositorio.

---

## Presupuesto de páginas recomendado (máx. 10 páginas)

| Bloque | Extensión estimada | Figuras / Tablas previstas |
|---|---:|---|
| Título, autores, resumen (*abstract*) y palabras clave | 0,5 págs. | — |
| **1. Introducción y Dataset FAIR** | 1,25 págs. | Tabla 1 (esquema resumido del dataset) |
| **2. Preprocesado, Indicadores e Hipótesis ($H_1$)** | 1,75 págs. | Tabla 2 (comparativa indicador E2 vs. multi-periodo y diagnóstico de unicidad) |
| **3. Metodología de Análisis Temporal y Modelado** | 1,50 págs. | Tabla 3 (calendario verificado de 11 / 13 informes IPCC) |
| **4. Resultados y Contraste de $H_1$** | 3,50 págs. | Figuras 1–6 (`../entrega3/results/01_...` a `06_...`) + Tablas 4–6 |
| **5. Discusión, Limitaciones y Trabajo Futuro** | 1,00 pág. | — |
| **Referencias** | 0,50 págs. | Bibliografía (fuentes de datos, modelos NLP y referencias estadísticas) |
| **Total estimado** | **10,00 págs.** | **6 figuras principales + 5–6 tablas compactas** |

---

## Encabezado, Resumen y Palabras clave (~0,5 páginas)

- **Título propuesto:** *Dinámica temporal de la narrativa climática en Wikipedia (2008–2026): análisis multimodal y contraste del impacto de los informes del IPCC*.
- **Autores y filiación:** Daniel Moraleda Sánchez, Miguel Ángel Morera Hernández, Víctor Pastor López, David Santiago Ruiz y Juan Pablo Asenjo Seoanes (ETSISI – Universidad Politécnica de Madrid).
- **Resumen (150–200 palabras):**
  - Contexto: estudio longitudinal multimodal de 18 años (`2008-01` a `2026-09`, `978` semanas / `225` meses) combinando la entradilla histórica del artículo *Climate change* de Wikipedia en inglés con señales físicas climáticas, económicas y el calendario oficial del IPCC.
  - Metodología: limpieza de wikitext (`376` textos únicos), construcción de 4 indicadores (volumen editorial con `13.469` revisiones, sentimiento vía traducción + RoBERTuito, tópicos LDA con 5 temas e indicador multi-periodo `terminos_en_auge_multi` con `816` episodios), contraste de $H_1$ mediante permutación circular, perfil de rezagos y modelos SARIMAX, además de modelado predictivo (SARIMA, SES, Holt amortiguado, LSTM) y detección de anomalías ($Z_{\text{MAD}} > 4{,}0$).
  - Conclusión principal: **$H_1$ queda refutada** ($p_{\text{perm}} = 0{,}1324$ en el calendario base de 11 informes; $p_{\text{perm}} = 0{,}1142$ con SREX Completo). Aunque existen respuestas puntuales (p. ej., SROCC 2019 y AR6 WGI 2021), el `68,8 %` de los meses anómalos (11 de 16) ocurre fuera de las ventanas IPCC y responde a reescrituras internas de Wikipedia.
- **Palabras clave:** *series temporales multimodales, cambio climático, Wikipedia, IPCC, procesamiento del lenguaje natural, SARIMAX, permutación circular, datos FAIR*.

---

## 1. Introducción y Dataset FAIR (~1,25 páginas)

### 1.1. Motivación y pregunta de investigación
- Interés científico de medir cómo evoluciona la narrativa enciclopédica sobre el cambio climático a lo largo de casi dos décadas (`2008–2026`) y si responde de manera sistemática a hitos científicos externos (informes del IPCC) o a variables físicas/económicas.
- **Pregunta general:** ¿cambia la entradilla del artículo *Climate change* de Wikipedia en inglés de forma sistemática cuando ocurren eventos externos relevantes?
- Observación preliminar que motiva el análisis temporal riguroso: en niveles aparecen correlaciones altas entre indicadores textuales y series físicas (p. ej., sentimiento frente a CO₂ con $r = -0{,}68$), pero al diferenciar mes a mes desaparecen ($|r| \le 0{,}20$), evidenciando tendencias compartidas espurias y la necesidad de métodos de series temporales.

### 1.2. Construcción, alineación y publicación FAIR del dataset
- **Recurso publicado:** `miguel-mxrxra04/multimodal-climate-change-2008-2026` en Hugging Face Datasets (`https://huggingface.co/datasets/miguel-mxrxra04/multimodal-climate-change-2008-2026`), artefacto local `data/raw/dataset_clima_multimodal_fair.parquet` generado por `1_dataset_creation.ipynb`.
- **Dimensiones reales:** `978` observaciones semanales continuas (`2008-01` a `2026-09`, cuadrícula `W-SUN`, `225` meses) y `16` columnas (`id`, `timestamp`, `text`, `co2_ppm`, `brent_price`, `temp_anomaly_c`, `ch4_ppb`, `n2o_ppb`, `oni_anomaly`, `media_volume_norm`, `rev_id`, `rev_timestamp`, `rev_size`, `source_text`, `source_metrics`, `domain`). *(Nota de transparencia: la tarjeta inicial de Hugging Face menciona 977 registros, mientras que el Parquet congelado contiene 978).*
- **Fuentes públicas integradas:** API de Wikipedia/MediaWiki (entradilla histórica en wikitext bajo CC BY-SA 4.0), NOAA GML (`co2_ppm` semanal de Mauna Loa, `ch4_ppb`, `n2o_ppb` mensuales), NASA GISTEMP (`temp_anomaly_c` mensual), NOAA CPC (`oni_anomaly` mensual), Yahoo Finance (`brent_price` semanal en USD) y GDELT (`media_volume_norm`).
- **Alineación sin fuga futura (*look-ahead bias*):** `merge_asof(direction="backward")` sobre domingos (`W-SUN`), desplazando las series mensuales al día 1 del mes siguiente para respetar su disponibilidad real.
- **Cumplimiento FAIR:** identificadores deterministas UUIDv5 (`id`), metadatos estructurados en `metadata.md`, formato abierto Parquet, trazabilidad de licencias (código MIT; Wikipedia CC BY-SA 4.0; NOAA/NASA dominio público) y ausencia de imputaciones silenciosas (`0` nulos en columnas numéricas).
- **Tabla 1 (resumida en LaTeX):** resumen de las 6 fuentes, variables, frecuencia nativa y porcentaje de semanas repetidas sin cambio respecto a la semana previa (`co2_ppm` 1 %, `brent_price` 1 %, `rev_size` 10 %, `media_volume_norm` 24 %, `ch4_ppb`/`n2o_ppb`/`oni_anomaly` 77 %, `temp_anomaly_c` 78 %; advertencia explícita de que `media_volume_norm` actúa como proxy casi siempre cercano a 0).
- **Figuras en esta sección:** ninguna (se reserva el espacio visual para las 6 figuras de resultados).

---

## 2. Preprocesado, Indicadores e Hipótesis ($H_1$) (~1,75 páginas)

### 2.1. Limpieza de wikitext y diagnóstico de baja unicidad textual
- **Pipeline de limpieza (`2_processing_analysis.ipynb`, `data_cleaning.md`):** eliminación de comentarios HTML, expansión de plantillas con contenido visible (`convert`, `CO2`, `CH4`, `N2O`, `nowrap`, `chem`), borrado de imágenes, referencias y resto de plantillas con `mwparserfromhell`, normalización Unicode NFKC y limpieza de espacios/citas (`text_clean`; `0` textos vacíos).
- **Diagnóstico de unicidad (`../entrega3/results/diagnostico_unicidad_textual.csv`):**
  - Total de semanas observadas: `978`.
  - Textos limpios únicos (`text_id` distintos): `376` (**38,45 %**, por debajo del umbral del 50 %).
  - Semanas con cambio respecto a la semana anterior (`texto_nuevo=True`): `380` (**38,85 %**; `4` semanas corresponden a reversiones a textos previos).
  - Semanas sin cambio (`texto_nuevo=False`): `598` (**61,15 %**).
  - Meses sin ningún cambio textual real: `44` de `225` (**19,56 %**).
  - Duración de rachas de texto idéntico: media `2,57` semanas, mediana `1,0`, P75 `3,0`, P90 `6,0` y máximo **`24` semanas seguidas**.
- **Consecuencia metodológica:** comportamiento en escalón de `sent_medio` (`PACF(1) = 0,9665`) y `topico_0..4` (`PACF(1)` entre `0,9452` y `0,9815`), frente a `revisiones_total` (`0,5884`) y `terminos_en_auge_multi` (`0,2484`). Justifica el paso a **frecuencia mensual** (`data/processed/indicadores_mensual.csv`, 225 meses) y el foco principal en `terminos_en_auge_multi` y `revisiones_total`.

### 2.2. Construcción de los 4 indicadores y refinamiento multi-periodo
- **1) Volumen editorial (`revisiones_total`, `revisiones_por_semana`):** descarga del historial completo del artículo (`13.469` revisiones entre 2008 y 2026); media semanal `13,8` (mediana `7`, máx. `152`), media mensual `59,862` (mediana `35,0`, desv. típ. `60,852`).
- **2) Sentimiento medio agregado (`sent_medio`):** traducción frase a frase inglés→español con `Helsinki-NLP/opus-mt-en-es` y scoring probabilístico con `pysentimiento/robertuito-sentiment-analysis`. Tono enciclopédico neutro/negativo (`84 %` semanas neutras, `16 %` negativas, `0 %` positivas), media mensual `-0,285` (mediana `-0,315`, desv. típ. `0,085`), con deriva gradual más negativa desde `-0,20` (2008) hasta `-0,42` (2023).
- **3) Distribución de tópicos (`topico_0..4`):** LDA en `gensim` con `K = 5` tópicos sobre frases únicas (coherencia $c_v \approx 0{,}44$). Cambio de peso temático: emisiones y límites domina en `2012–2013` (`0,60` y `0,54`), mientras energía y combustibles fósiles asciende hasta `0,37` en `2022`.
- **4) Términos en auge — refinamiento multi-periodo (`terminos_en_auge_multi`):**
  - Preprocesado con `spacy` (`en_core_web_sm==3.8.0`), lemas alfabéticos $> 2$ caracteres, `CountVectorizer(min_df=3)` (`1.011` términos), ventana móvil `VENTANA = 12` semanas antes/después, umbrales `FREC_MIN = 3,0` apariciones por 1.000 palabras y `RATIO_MIN = 3,0` ($\log_2 \ge \log_2 3$).
  - Limitación corregida de la Entrega 2: antes solo se conservaba la semana del máximo salto (`argmax`, `594` episodios: `393` nuevos y `201` reapariciones). En la Entrega 3 se detectan todos los episodios contiguos distintos (seleccionando el pico de `log2_ratio` de cada episodio para evitar doble conteo por la ventana de 12 semanas), exportados en `../entrega3/results/palabras_clave_auge_multiperiodo.csv` y `../entrega3/results/palabras_clave_mensual_multiperiodo.csv`.
  - **Cifras exactas de mejora (`terminos_en_auge_e2` vs. `terminos_en_auge_multi`):**
    - Total de episodios: `594` → **`816`** (`+222`, **`+37,4 %`**).
    - Términos únicos: `594` en ambos; términos con $> 1$ episodio: `0` → **`165`** (máximo `4` episodios).
    - Media mensual (225 meses): `2,640` → **`3,627`** (desv. típ. `7,558`; mediana `0,0` en ambos).
    - Meses en cero: `60,0 %` → **`57,3 %`**.
    - Máximo mensual: `36` → **`45`** (ambos en `2020-09`).
    - Caso ilustrativo (`adaptation`): en E2 solo `2023-04-23` (salto `17,74`, `log2_ratio = 5,19`); en multi-periodo recupera sus 4 episodios (`2009-02` salto `5,17`; `2011-01` salto `6,03`; `2021-01` salto `10,84`; `2023-04` salto `17,74` tras AR6 Síntesis).
- **Tabla 2 (en LaTeX):** resumen cuantitativo del diagnóstico de unicidad textual + comparativa `terminos_en_auge_e2` frente a `terminos_en_auge_multi`.

### 2.3. Formulación formal de la hipótesis ($H_1$) y calendarios IPCC
- **$H_1$:** en el mes de publicación de un informe del IPCC y en los dos siguientes ($K = 3$ meses), la entradilla incorpora más términos en auge (`terminos_en_auge_multi`) que en el resto de meses.
- **$H_0$:** no existe diferencia positiva ($\Delta \le 0$) entre los meses post-IPCC y el resto.
- Ventana evaluable sin sesgo de borde de las 12 semanas iniciales/finales: `2008-04` a `2026-06` (**`219` meses**).
- *(Opcional: si se quisiera añadir un anexo fuera del límite de 10 páginas, existen gráficos exploratorios de Entrega 2 en `../figures/volumen_semanal.png`, `../figures/sentimiento.png`, `../figures/topicos.png`, `../figures/palabras_clave_mensual.png`, `../figures/palabras_clave_top5.png` y `../figures/hipotesis_ipcc.png`; para la memoria principal de 10 páginas se recomiendan exclusivamente las 6 figuras integradas de `../entrega3/results/`).*

---

## 3. Metodología de Análisis Temporal y Modelado (~1,50 páginas)

### 3.1. Escenarios verificados del calendario IPCC
- Fuente: `../entrega3/results/eventos_ipcc_verificados.csv`.
- Verificación oficial de fechas pendientes de E2: **AR5** (`2013-09-27`, `2014-03-31`, `2014-04-12`, `2014-11-02`) y **SR1.5** (`2018-10-08`).
- **Tres calendarios evaluados** para analizar la sensibilidad a los informes especiales de 2011:
  1. **Base E2 (`11` informes, `2013–2023`):** AR5 (WGI, WGII, WGIII, Síntesis), SR1.5, SRCCL (`2019-08-07`), SROCC (`2019-09-25`), AR6 (`2021-08-09`, `2022-02-28`, `2022-04-04`, `2023-03-20`) → **`28` meses** post-IPCC con $K = 3$.
  2. **Ampliado 2011 con SREX SPM (`13` informes):** añade SRREN (`2011-05-09`) y SREX SPM (`2011-11-18`) → **`34` meses** post-IPCC.
  3. **Ampliado 2011 con SREX Completo (`13` informes):** añade SRREN (`2011-05-09`) y SREX Completo (`2012-03-28`) → **`34` meses** post-IPCC.
- **Tabla 3 (compacta en LaTeX):** listado de los 14 hitos de `../entrega3/results/eventos_ipcc_verificados.csv` con fecha exacta y escenario al que pertenece.

### 3.2. Diagnóstico de series temporales
- **Estacionariedad:** test aumentado de Dickey-Fuller (**ADF**) en niveles y en primeras diferencias ($\Delta^1$).
- **Autocorrelación:** contraste de **Ljung-Box** (retardos `1` y `12`) y correlogramas **ACF/PACF** hasta `24` meses.
- **Estacionalidad y tendencia:** contraste no paramétrico de **Kruskal-Wallis** por mes del año, fuerza estacional de descomposición aditiva (periodo 12) y tendencia mediante filtro **Hodrick-Prescott** ($\lambda = 129.600$).

### 3.3. Estrategia de contraste formal de $H_1$
- **Test de permutación circular (no paramétrico):** desplaza circularmente el vector binario `post_ipcc` preservando la autocorrelación de la serie y el agrupamiento natural de informes. Evaluado en los 3 calendarios, para $K \in \{1, 2, 3, 4\}$ meses y en ambos indicadores (`terminos_en_auge_multi` y `terminos_en_auge_e2`).
- **Perfil de rezagos ($\tau \in [-3, +5]$ meses):** media y mediana de episodios antes y después de cada publicación (`../entrega3/results/perfil_rezagos_ipcc.csv`), complementado con inspección directa del texto en `dataset_clean.parquet` para `2011-11`.
- **Modelos SARIMAX con intervención (`post_ipcc`):** especificación `SARIMAX(1,0,0)` en niveles y en transformación `log1p(...)` (para mitigar la asimetría y el `57,3 %` de ceros), añadiendo control por volumen editorial (`log1p(revisiones_total)`) y verificando ruido blanco de residuos con Ljung-Box (`lag = 12`). También se ajusta `SARIMAX(1,0,1)` sobre `log1p(revisiones_total)` para verificar si los informes elevan la actividad editora.

### 3.4. Validación predictiva, detección de anomalías y regímenes históricos
- **Partición cronológica estricta y selección por AIC solo en entrenamiento:**
  - `revisiones_total` (sobre `log1p`) y `sent_medio`: test de **`24` meses** (`2024-09`..`2026-08`) en modos **1 paso adelante** y **multi-paso (24m)** + pronóstico futuro de **`12` meses** (`2026-09`..`2027-08`).
  - `terminos_en_auge_multi`: test de **`48` meses** (`2021-01`..`2024-12`, ciclo completo AR6) comparando `SARIMA(1,0,0)`, `SARIMAX(1,0,0)` con `post_ipcc_11` / `post_ipcc_13_spm` (niveles y `log1p`), Suavizado Exponencial (**SES** y **Holt amortiguado**), **RNN/LSTM en PyTorch** y baselines (`Naive`, `Naive estacional 12m`, `Media histórica`, `Cero constante`). Métricas: **MAE** y **RMSE**.
- **Detección de anomalías:** Z-score robusto basado en **MAD** sobre los residuos de `SARIMAX(1,0,0)` en `log1p(terminos_en_auge_multi)` con umbral **$Z_{\text{MAD}} > 4{,}0$**.
- **Comparación de 4 periodos históricos** (`2008–2012`, `2013–2018`, `2019–2022`, `2023–2026`) mediante Kruskal-Wallis.

---

## 4. Resultados y Contraste de $H_1$ (~3,50 páginas)

### 4.1. Evolución temporal, estacionariedad y estacionalidad
- **Figura 1 (obligatoria):** `../entrega3/results/01_evolucion_indicadores_y_periodos.png` — Evolución mensual de los 4 indicadores, tendencia Hodrick-Prescott, cuatro periodos históricos y fechas del IPCC.
- **Figura 2 (obligatoria):** `../entrega3/results/02_descomposicion_acf_pacf.png` — Descomposición (media móvil 12m), ACF y PACF de `terminos_en_auge_multi`, `revisiones_total` y `sent_medio`.
- **Datos exactos (`../entrega3/results/estacionariedad_y_estacionalidad.csv`):**
  - `terminos_en_auge_multi`: media `3,627`, mediana `0,000`, `57,3 %` ceros; **estacionaria en niveles** (`ADF = -3,413`, `p = 0,0105`; $\Delta^1$ `p = 0,0000`), autocorrelación significativa (`LB lag 1 p = 0,0002`), sin estacionalidad anual (`KW p = 0,8053`, fuerza `0,038`).
  - `terminos_nuevos_multi`: media `1,920`, `64,9 %` ceros, estacionaria (`ADF p = 0,0002`), sin estacionalidad (`KW p = 0,7986`, fuerza `0,036`).
  - `revisiones_total`: media `59,862`, mediana `35,000`, `0,0 %` ceros; **no estacionaria en niveles** (`ADF = -1,656`, `p = 0,4541`), estacionaria en $\Delta^1$ (`p = 0,0000`), fuerte persistencia (`LB lag 1 p = 0,0000`), sin estacionalidad (`KW p = 0,9826`, fuerza `0,023`).
  - `sent_medio`: media `-0,285`, mediana `-0,315`, `0,0 %` ceros; no estacionaria en niveles (`ADF = -2,309`, `p = 0,1691`), estacionaria en $\Delta^1$ (`p = 0,0000`), sin estacionalidad (`KW p = 0,9999`, fuerza `0,068`).
  - Referencia física `co2_ppm`: media `406,517`, no estacionaria en niveles (`ADF p = 0,9875`; $\Delta^1$ `p = 0,0054`), **fuerte estacionalidad anual** (`fuerza = 0,982`), en claro contraste con todos los indicadores de Wikipedia (`fuerza ≤ 0,068`, `KW p ≥ 0,798`).

### 4.2. Contraste de hipótesis ($H_1$): permutación circular, perfil de rezagos y SARIMAX
- **Figura 3 (obligatoria):** `../entrega3/results/03_contraste_hipotesis_ipcc.png` — Perfil de rezagos ($\tau \in [-3, +5]$) y distribución nula del test de permutación circular ($K = 3$).
- **Tabla 4 (obligatoria en LaTeX; fuentes `../entrega3/results/contraste_hipotesis_ipcc.csv` y `../entrega3/results/sarimax_intervencion_hipotesis.csv`):**
  - **Permutación circular ($K = 3$, 219 meses evaluables):**
    - `terminos_en_auge_multi` | **11 informes (base E2, $n=28$):** media post `6,071` vs. resto `3,372` (mediana `1,5 / 0,0`), $\Delta = +2{,}700$, **`p = 0,1324`** (no significativo).
    - `terminos_en_auge_multi` | **13 informes SREX SPM ($n=34$):** media post `7,559` vs. resto `3,011` (mediana `2,0 / 0,0`), $\Delta = +4{,}548$, **`p = 0,0137`** (único escenario significativo; también en $K=2$: `p = 0,0228`; no en $K=1$ `p = 0,0913` ni $K=4$ `p = 0,0868`).
    - `terminos_en_auge_multi` | **13 informes SREX Completo ($n=34$):** media post `6,118` vs. resto `3,276` (mediana `1,5 / 0,0`), $\Delta = +2{,}842$, **`p = 0,1142`** (no significativo).
    - Comparativa con E2 (`terminos_en_auge_e2`, $K=3$): 11 informes $\Delta = +1{,}651$ (`p = 0,1826`), 13 SREX SPM $\Delta = +3{,}346$ (`p = 0,0137`), 13 SREX Completo $\Delta = +1{,}953$ (`p = 0,1279`).
  - **Perfil de rezagos (`../entrega3/results/perfil_rezagos_ipcc.csv`, escenario 11 informes):** pico descriptivo en $\tau = +1$ mes (`media = 7,727`, `mediana = 7,0`, error estándar `2,461`), frente a $\tau = 0$ (`4,545`), $\tau = +2$ (`5,727`) y $\tau = -1$ (`3,364`).
  - **SARIMAX con intervención (`../entrega3/results/sarimax_intervencion_hipotesis.csv`):**
    - `terminos_en_auge_multi` + `post_ipcc_11`: $\beta = +2{,}7564$, **`p = 0,0978`** (`AIC = 1503,12`, `LB p = 0,0055`). Con control `log_rev`: $\beta_{\text{IPCC}} = +2{,}6025$ (**`p = 0,0555`**), $\beta_{\log(\text{rev})} = +3{,}4692$ (`p = 0,0000`, `AIC = 1465,67`, `LB p = 0,1219`).
    - `log1p(auge_multi)` + `post_ipcc_11`: $\beta = +0{,}3437$, **`p = 0,1372`** (`AIC = 638,18`, `LB p = 0,0074`). Con control `log_rev`: $\beta_{\text{IPCC}} = +0{,}3561$ (**`p = 0,0432`**), $\beta_{\log(\text{rev})} = +0{,}5750$ (`p = 0,0000`, **`AIC = 587,54`**, **`LB p = 0,8278`**).
    - `terminos_en_auge_multi` + `post_ipcc_13_spm`: $\beta = +4{,}2620$ (`p = 0,0010`); en `log1p`: $\beta = +0{,}5234$ (`p = 0,0124`).
    - `terminos_en_auge_multi` + `post_ipcc_13_full`: $\beta = +2{,}6554$ (`p = 0,0962`); en `log1p`: $\beta = +0{,}3534$ (`p = 0,1056`).
    - Volumen editorial `log1p(revisiones)` + `post_ipcc_11` (`SARIMAX(1,0,1)`): $\beta = +0{,}0459$, **`p = 0,7872`** (`LB p = 0,7268`) — los informes IPCC no aumentan el número total de ediciones.

### 4.3. Evaluación predictiva y pronóstico a 12 meses (`2026-09`..`2027-08`)
- **Figura 4 (obligatoria):** `../entrega3/results/04_modelos_pronostico_revisiones.png` — Comparativa en test (24 meses) y proyección futura (`2026-09`..`2027-08`) para `revisiones_total` y `sent_medio`.
- **Figura 5 (obligatoria):** `../entrega3/results/05_sarimax_hipotesis_y_auge.png` — Pronóstico sobre `terminos_en_auge_multi` durante el ciclo AR6 (`2021–2024`) y ACF de residuos de `SARIMAX(1,0,0) + post_ipcc_11`.
- **Tabla 5 (obligatoria en LaTeX; fuente `../entrega3/results/metricas_modelos_temporales.csv`):**
  - `revisiones_total` (1-paso, 24m): **SARIMA `(0,1,1)×(1,0,0,12)` (`log1p`)** logra el mejor resultado (**`MAE = 15,1603`**, **`RMSE = 23,6397`**), superando a RNN/LSTM (`18,8057` / `27,8937`) y Naive $t-1$ (`21,2917` / `33,0221`). En multi-paso (24m), el baseline Naive (último valor) obtiene `15,7500` / `23,7785`, seguido de cerca por SARIMA (`18,9588` / `25,0564`), SES (`19,2607` / `25,2221`), Holt amortiguado (`19,4396` / `25,3032`), LSTM (`28,2776` / `36,7328`) y Media histórica (`46,9619` / `48,3659`).
  - `sent_medio` (1-paso, 24m): empate técnico por la alta persistencia (`PACF(1) = 0,9665`): Naive $t-1$ (`MAE = 0,0042`, `RMSE = 0,0082`), **SARIMA `(1,0,0)`** (`0,0043` / **`0,0078`**), LSTM (`0,0046` / `0,0081`). En multi-paso (24m), **SARIMA `(1,0,0)`** gana claramente (**`MAE = 0,0206`**, **`RMSE = 0,0228`**), frente a LSTM (`0,0288` / `0,0303`) y SES/Naive (`0,0415` / `0,0435`).
  - `terminos_en_auge_multi` (multi-paso AR6, 48m `2021–2024`): `SARIMAX(1,0,0) + post_ipcc_13_spm` (`MAE = 5,5707`, **`RMSE = 8,5512`**), `SARIMAX(1,0,0) + post_ipcc_11` (`5,6025` / `8,5734`), Media entrenamiento (`5,5739` / `8,6457`), `SARIMA(1,0,0)` sin exógena (`5,5831` / `8,6828`), `SARIMAX log1p + post_ipcc_11` (`4,7130` / `9,1179`), LSTM (`4,9337` / `9,4875`), SES (`8,3412` / `9,5784`), Cero constante (**`MAE = 4,6458`** por el exceso de ceros / `RMSE = 9,7820`). Conclusión predictiva: incluir `post_ipcc_11` solo reduce el RMSE un `1,3 %` respecto a SARIMA sin exógena y empeora ligeramente el MAE.
  - **Diagnóstico de residuos (`Ljung-Box lag = 12`):** ruido blanco confirmado en `revisiones_total` (`p = 0,7092` train; `p = 0,6206` serie completa) y `sent_medio` (`p = 0,6051` train; `p = 0,5204` completa); rechazado en `terminos_en_auge_multi` sin `log_rev` (`p = 0,0055` niveles; `p = 0,0074` `log1p`).
  - **Pronóstico futuro (`../entrega3/results/pronostico_futuro_12m.csv`, `2026-09`..`2027-08`):** volumen estable y bajo (`12,35–12,37` revisiones/mes; IC 95 % de `[2,05; 57,56]` en `2026-09` a `[1,03; 86,81]` en `2027-08`) y sentimiento estable entre `-0,3235` y `-0,3163` (IC 95 % `[-0,4383; -0,1943]` en `2027-08`).

### 4.4. Detección de anomalías y comparación de periodos históricos
- **Figura 6 (obligatoria):** `../entrega3/results/06_deteccion_anomalias_y_regimenes.png` — Meses anómalos ($Z_{\text{MAD}} > 4{,}0$) dentro y fuera de las ventanas IPCC y medias por periodo histórico.
- **Anomalías detectadas (`../entrega3/results/anomalias_detectadas.csv`):**
  - Total: **`16` meses anómalos de `219` (`7,3 %`)**.
  - Dentro de ventanas de los 11 informes IPCC: solo **`5` (`31,2 %`)** — `2021-10` (`36` ep., `Z = 5,44`, `adapt, forest, action`), `2019-11` (`23` ep., `Z = 4,72`, `acidification, ocean, express`), `2014-12` (`16` ep., `Z = 4,37`, `ice, evidence, multiple`), `2019-09` (`24` ep., `Z = 4,23`, `article, various, direct`) y `2022-05` (`17` ep., `Z = 4,23`, `industrial, reduce, need`).
  - Fuera de las ventanas de los 11 informes: **`11` (`68,8 %`)**, incluyendo los **dos mayores picos absolutos de toda la serie**:
    - `2020-09`: **`45` episodios**, `301` rev., `Z = 5,13` (`health, warm, result`).
    - `2020-03`: **`43` episodios**, `212` rev., `Z = 4,96` (`impact, development, technology`).
    - Otros picos relevantes fuera de E2: `2011-11` (`37` ep., `110` rev., `Z = 4,55`, `synthesis, section, uncertainty` — solo capturado por `13_spm`) y `2021-01` (`32` ep., `221` rev., `Z = 5,25`, `adaptation, risk, people`).
- **Tabla 6 (en LaTeX; fuente `../entrega3/results/comparacion_periodos.csv`):** diferencias altamente significativas entre los 4 periodos (Kruskal-Wallis: `terminos_en_auge_multi` $H = 40{,}26$, $p = 9{,}37 \times 10^{-9}$; `revisiones_total` $H = 80{,}29$, $p = 2{,}66 \times 10^{-17}$; `sent_medio` $H = 98{,}52$, $p = 3{,}23 \times 10^{-21}$):
  - `2008–2012 (AR4 / SRREN-SREX)` (`60` m): `91,5` rev/mes (med. `84,0`), `4,55` ep/mes (`273` tot.), sent. `-0,215`, `T0 = 0,128`, `T3 = 0,333`, `T4 = 0,147`.
  - `2013–2018 (Ciclo AR5 / SR1.5)` (`72` m): `28,7` rev/mes (med. `21,5`), `1,39` ep/mes (`100` tot.), sent. `-0,261`, `T0 = 0,162`, **`T3 = 0,408`**, `T4 = 0,087`.
  - `2019–2022 (SRs + Ciclo AR6)` (`48` m): **`95,8`** rev/mes (med. `66,0`), **`8,21`** ep/mes (**`394`** tot.), sent. `-0,337`, `T0 = 0,304`, `T3 = 0,136`, `T4 = 0,230`.
  - `2023–2026 (Post-AR6)` (`45` m): `29,3` rev/mes (med. `24,0`), `1,09` ep/mes (`49` tot.), **`-0,362`** sent., **`T0 = 0,316`**, `T3 = 0,222`, **`T4 = 0,301`**.

---

## 5. Discusión, Limitaciones y Trabajo Futuro (~1,00 página)

### 5.1. Síntesis del veredicto: por qué se refuta $H_1$
- **Veredicto explícito:** no se rechaza $H_0$; **$H_1$ queda refutada** como mecanismo general.
- Cuatro líneas convergentes de evidencia:
  1. **No significación estadística robusta:** ni en el calendario base de 11 informes ($p_{\text{perm}} = 0{,}1324$; SARIMAX niveles $p = 0{,}0978$; `log1p` $p = 0{,}1372$) ni con SREX Completo ($p_{\text{perm}} = 0{,}1142$), y efecto nulo en volumen de ediciones ($p = 0{,}7872$).
  2. **Explicación causal del falso positivo en `13_spm` ($p = 0{,}0137$):** auditoría directa sobre `dataset_clean.parquet` demuestra que la reescritura de `2011-11` (`37` episodios) comenzó los días **`2011-11-06` y `2011-11-13`** (hasta **12 días antes** de la publicación del SREX SPM el `2011-11-18`) y sus términos en auge (`synthesis`, `section`, `uncertainty`, `projections`, `chap`, `meehl`) provenían de citas del **AR4 (2007)**, no del SREX.
  3. **Aporte predictivo marginal nulo:** en el ciclo AR6 (`2021–2024`), la exógena IPCC apenas baja el RMSE un `1,3 %` y no mejora el MAE frente a `SARIMA(1,0,0)`.
  4. **Matiz editorial:** existen reacciones léxicas concretas en $\tau = +1$ tras informes específicos (`SROCC 2019` con `acidification, ocean`; `AR6 WGI 2021` con `adapt, forest, action`) y significación limítrofe en `log1p` al controlar por `log_rev` ($p = 0{,}0432$; en niveles $p = 0{,}0555$), pero la dinámica dominante (`68,8 %` de las anomalías, incluyendo `2020-09` y `2020-03`) obedece a **ciclos de reescritura interna de Wikipedia** (etapa `2019–2022`), no a las fechas de publicación del IPCC.

### 5.2. Limitaciones metodológicas y de datos
- **Baja unicidad textual (`38,45 %` único):** `61,15 %` de semanas repetidas y `19,56 %` de meses sin cambios inducen `PACF(1) ≈ 0,97` en sentimiento y tópicos y suavizan la señal narrativa.
- **Exceso de ceros (`57,3 %`) y supuesto gaussiano en SARIMAX:** produce residuos no gaussianos sin control de volumen (`LB p = 0,0055`), mitigado mediante transformación `log1p` y permutación circular no paramétrica.
- **Baja potencia estadística del calendario IPCC:** solo `11–13` informes en 18 años con solapamiento de ventanas (`SRCCL`/`SROCC` en 2019; `AR6 WGII`/`WGIII` en 2022).
- **Sesgos de fuente e indicadores:** análisis restringido a la entradilla de un único artículo en inglés; traducción automática + RoBERTuito (entrenado en tuits) mide tono del contenido en vez de polaridad de opinión; `revisiones_total` cubre el artículo completo (incluye bots y reversiones); `media_volume_norm` (GDELT) actúa como proxy; no se controla por otros eventos exógenos (cumbres COP, crisis mediáticas).

### 5.3. Líneas de trabajo futuro
- **Modelos de series temporales de conteo:** sustituir SARIMAX gaussiano por modelos **INGARCH (Poisson / Binomial Negativa)** o **Zero-Inflated** con regresores de intervención.
- **Expansión del corpus:** analizar el **artículo completo** (no solo la entradilla) y ediciones multilingües de Wikipedia, donde las citas de nuevos informes aparecen antes.
- **Señales externas e internas adicionales:** incorporar calendarios de cumbres **COP**, series mediáticas nativas no proxy y actividad de la página de discusión (*Talk*) de Wikipedia para separar debates editoriales internos de impactos científicos externos.

---

## Mapa rápido de figuras y tablas para `report/report.tex`

### Figuras principales (todas verificadas en `../entrega3/results/`)
1. **Figura 1** (Sección 4.1): `../entrega3/results/01_evolucion_indicadores_y_periodos.png`
2. **Figura 2** (Sección 4.1): `../entrega3/results/02_descomposicion_acf_pacf.png`
3. **Figura 3** (Sección 4.2): `../entrega3/results/03_contraste_hipotesis_ipcc.png`
4. **Figura 4** (Sección 4.3): `../entrega3/results/04_modelos_pronostico_revisiones.png`
5. **Figura 5** (Sección 4.3): `../entrega3/results/05_sarimax_hipotesis_y_auge.png`
6. **Figura 6** (Sección 4.4): `../entrega3/results/06_deteccion_anomalias_y_regimenes.png`

### Tablas recomendadas y sus CSV fuente
- **Tabla 1** (Sección 1.2): esquema multimodal, fuentes y estabilidad semanal (`metadata.md` y `data_cleaning.md`).
- **Tabla 2** (Sección 2.1–2.2): diagnóstico de unicidad textual y mejora del indicador multi-periodo (`../entrega3/results/diagnostico_unicidad_textual.csv` y `../entrega3/results/palabras_clave_mensual_multiperiodo.csv`).
- **Tabla 3** (Sección 3.1): calendario verificado de los 11/13 informes IPCC (`../entrega3/results/eventos_ipcc_verificados.csv`).
- **Tabla 4** (Sección 4.2): resultados consolidados de permutación circular ($K=3$) y modelos SARIMAX (`../entrega3/results/contraste_hipotesis_ipcc.csv` y `../entrega3/results/sarimax_intervencion_hipotesis.csv`).
- **Tabla 5** (Sección 4.3): comparativa fuera de muestra (MAE / RMSE) de modelos predictivos y baselines (`../entrega3/results/metricas_modelos_temporales.csv`).
- **Tabla 6** (Sección 4.4): comparación de los 4 periodos históricos por Kruskal-Wallis (`../entrega3/results/comparacion_periodos.csv`).
