# Fases de El Niño / La Niña, Precipitaciones Extremas y Contexto de Pobreza en San Miguel de Tucumán (2003–2026)

Trabajo de análisis de datos desarrollado en **Python** utilizando exclusivamente **`NumPy`**, **`Pandas`** y **`Matplotlib`** sobre tres fuentes públicas oficiales.

---

## Pregunta de Investigación

> **¿Existe una relación entre las fases de El Niño y La Niña y el comportamiento de las precipitaciones en San Miguel de Tucumán durante el período 2003–2026?**

## Organización del Estudio

1. **Parte 1 — Identificación de períodos de El Niño, La Niña y condiciones Neutrales (2003–2026):** aplicación del criterio oficial de la NOAA ($\ge 5$ trimestres móviles consecutivos con $\text{ONI} \ge +0,5\text{ °C}$ o $\le -0,5\text{ °C}$), identificando los 17 episodios históricos del período, su duración e intensidad.
2. **Parte 2 — Comportamiento de las precipitaciones y eventos de lluvias extremas (2003–2026):** análisis de estacionalidad mensual, cuantiles superiores ($P_{90}$, $P_{95}$, $P_{99}$), tasas anualizadas de tormentas severas ($\ge 50\text{ mm}$ y $\ge 70\text{ mm/día}$), temporales pluridiarios de 3 días ($\ge 100\text{ mm}$) e identificación de los 15 días con lluvias excepcionalmente altas de los últimos 24 años.
3. **Parte 3 — Indicadores históricos de pobreza de Tucumán como contexto social (2016–2026):** serie semestral histórica del INDEC para **Gran Tucumán - Tafí Viejo** y Total Nacional, explicando cómo varía la vulnerabilidad social ante lluvias extremas según las condiciones económicas de cada período.

---

## Estructura de Archivos

```text
analisis-final/
├── depurar_datos.py                        # Script reproducible de limpieza de las 3 fuentes crudas
├── README.md                                # Documentación general del proyecto
├── datos/
│   ├── raw/                                 # Únicas 3 bases originales descargadas
│       ├── oni_noaa.txt
│       ├── tucuman_clima_diario.json
│       └── cuadros_pobreza_indec_09_26.xls

```

## Las 3 Fuentes de Datos Oficiales

1. **NOAA Climate Prediction Center (CPC) — Índice ONI:**  
   https://www.cpc.ncep.noaa.gov/data/indices/oni.ascii.txt
2. **Open-Meteo Historical Weather API (Reanálisis ERA5) — Precipitaciones diarias en San Miguel de Tucumán (2003–2026):**  
   https://archive-api.open-meteo.com/v1/archive?latitude=-26.8241&longitude=-65.2226&start_date=2003-01-01&end_date=2026-11-25&daily=precipitation_sum,rain_sum,temperature_2m_max,temperature_2m_min&timezone=America%2FArgentina%2FTucuman
3. **INDEC (EPH) — Serie histórica de Pobreza e Indigencia por aglomerado (Gran Tucumán - Tafí Viejo, 2016–2026):**  
   https://www.indec.gob.ar/ftp/cuadros/sociedad/cuadros_informe_pobreza_09_26.xls
