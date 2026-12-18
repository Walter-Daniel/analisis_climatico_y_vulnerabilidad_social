# Fases de El Niño / La Niña, Precipitaciones Extremas y Contexto de Pobreza en Gran Tucumán (2003–2026)

Diagnóstico de riesgo pluvial y vulnerabilidad urbana desarrollado en **Python** (`NumPy`, `Pandas`, `Matplotlib` y `Seaborn`) sobre **tres fuentes públicas oficiales**, estructurado como consultoría de datos orientada a la **Planificación Urbana y Defensa Civil de Gran Tucumán – Tafí Viejo**.

---

## Pregunta de Investigación

> **¿Existe una relación entre las fases de El Niño y La Niña y el comportamiento de las precipitaciones en San Miguel de Tucumán durante el período 2003–2026, y sobre qué contexto socioeconómico impactan?**

---

## Resumen de KPIs del Diagnóstico

| Indicador (KPI) | Valor observado | Qué mide y por qué importa |
|---|---:|---|
| **Tormentas severas / verano en El Niño** | **3,8** *(vs. 2,6 La Niña · 1,6 Neutral)* | Días ≥ 50 mm esperados por temporada húmeda (151 días, nov–mar). Cuantifica la exigencia operativa de cada verano sin sesgo invernal (**2,4×** más riesgo en El Niño). |
| **Concentración estacional de extremos** | **87,7%** *(64 de 73 eventos)* | Proporción de tormentas ≥ 50 mm que caen entre noviembre y marzo. Marca la ventana seca invernal (jun–sep) como período obligatorio de obras y limpieza. |
| **Intensidad máxima en 1 y 3 días** | **136,7 mm** / **231,0 mm** | Picos históricos ocurridos en *El Niño 2014/16* (Top 4 diario: 100% El Niño). Mide el estrés máximo sobre drenajes urbanos y saturación del suelo. |
| **Incidencia de brecha de pobreza** | **60%** *(12/20 semestres en Personas)* | Semestres en que Gran Tucumán–Tafí Viejo superó la pobreza nacional (70% en Hogares; pico **55,8%** en 2024-S1). Dimensiona la vulnerabilidad financiera ante anegamientos. |

---

## Fuentes de Datos Oficiales

| Fuente | Período | Registros | Granularidad | Variables principales |
|---|---|---:|---|---|
| **NOAA CPC - Índice ONI** ([fuente](https://www.cpc.ncep.noaa.gov/data/indices/oni.ascii.txt)) | Ene 2003 – Sep 2026 *(serie base desde 1950)* | 285 meses *(17 episodios)* | Mensual (trimestre móvil Niño 3.4) | `trimestre_movil`, `sst_total_c`, `oni`, `fase_enos`, `episodio_enos` |
| **Open-Meteo Historical Weather API (ERA5)** ([fuente](https://archive-api.open-meteo.com/v1/archive?latitude=-26.8241&longitude=-65.2226&start_date=2003-01-01&end_date=2026-11-25&daily=precipitation_sum,rain_sum,temperature_2m_max,temperature_2m_min&timezone=America%2FArgentina%2FTucuman)) | Ene 2003 – Sep 2026 *(cruce con ONI)* | 8.674 días *(47 semestres completos)* | Diaria (núcleo urbano San Miguel de Tucumán) | `fecha`, `precip_mm`, `acum_3dias_mm` |
| **INDEC - EPH Pobreza e Indigencia** ([fuente](https://www.indec.gob.ar/ftp/cuadros/sociedad/cuadros_informe_pobreza_09_26.xls)) | 2016-S2 – 2026-S1 | 20 semestres *(40 filas por cuadro)* | Semestral (Gran Tucumán–Tafí Viejo vs. 31 aglomerados) | `periodo`, `tipo` (Hogares/Personas), `gtucuman_tf_pct`, `total_nacional_pct` |

---

## Organización del Estudio

1. **Limpieza y normalización de fuentes (`df_oni.ipynb` y `df_pobreza.ipynb`):**
   - Detección de los **17 episodios oficiales NOAA** (9 El Niño, 8 La Niña) mediante la regla $|ONI| \ge 0{,}5\text{ °C}$ durante $\ge 5$ trimestres móviles consecutivos.
   - Transposición, estandarización decimal y depuración de los cuadros de pobreza e indigencia del INDEC para Gran Tucumán – Tafí Viejo y el promedio nacional.
2. **Análisis exploratorio, KPIs y visualizaciones (`visualizaciones.ipynb`):**
   - Integración diaria y semestral de clima + ENSO + pobreza con controles de calidad (sin duplicados ni lluvias negativas, exclusión de `2026-S2` por incompleto y control estacional nov–mar).
   - 4 visualizaciones ejecutivas finales (`figuras/`), hallazgos, limitaciones, conclusiones, recomendaciones y próximos pasos.
3. **Presentación ejecutiva (`presentacion.pptx`):**
   - Deck de 13 diapositivas (16:9, sin código) orientado a tomadores de decisión, listo para presentar en PowerPoint o importar en Google Slides.

---

## Estructura del Repositorio

```text
analisis-final/
├── README.md                                  # Documentación general e instrucciones
├── requirements.txt                           # Dependencias de Python
├── df_oni.ipynb                               # Limpieza NOAA ONI y catálogo de 17 episodios
├── df_pobreza.ipynb                           # Limpieza INDEC (pobreza e indigencia 2016–2026)
├── visualizaciones.ipynb                      # Cruce final, EDA, KPIs, gráficos y conclusiones
├── presentacion.pptx                          # Presentación ejecutiva final (13 slides)
├── datos/
│   ├── raw/                                   # 3 bases originales descargadas
│   │   ├── oni_noaa.txt
│   │   ├── tucuman_clima_diario.json
│   │   └── cuadros_pobreza_indec_09_26.xls
│   └── procesados/                            # Catálogos depurados listos para análisis
│       ├── catalogo_oni_2003_2026.csv
│       ├── catalogo_episodios_enso_2003_2026.csv
│       ├── catalogo_pobreza_2016_2026.csv
│       └── catalogo_indigencia_2016_2026.csv
└── figuras/                                   # Gráficos e ilustraciones de la presentación
    ├── 02b_pacifico_vs_lluvia_semestral.png
    ├── 05_eventos_extremos_por_fase.png
    ├── 06_dispersion_oni_vs_anomalia_lluvia.png
    ├── 07_pobreza_brecha_y_extremos_clima.png
    ├── ilustracion_enso_oni.png
    └── ilustracion_tucuman_relieve.png
```

---

## Cómo Reproducir el Análisis

1. **Clonar el repositorio y entrar a la carpeta:**
   ```bash
   git clone <url-del-repositorio>
   cd analisis-final
   ```

2. **Crear y activar un entorno virtual:**
   ```powershell
   # Windows (PowerShell)
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
   ```bash
   # macOS / Linux
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Instalar dependencias:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Ejecutar los notebooks en este orden:**
   1. `df_oni.ipynb` → genera `datos/procesados/catalogo_oni_2003_2026.csv` y `catalogo_episodios_enso_2003_2026.csv`.
   2. `df_pobreza.ipynb` → genera `datos/procesados/catalogo_pobreza_2016_2026.csv` y `catalogo_indigencia_2016_2026.csv`.
   3. `visualizaciones.ipynb` → integra clima + ENSO + pobreza, calcula el EDA/KPIs y regenera los 4 gráficos finales en `figuras/`.
