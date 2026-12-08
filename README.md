# Análisis geoespacial

**Nubosidad, precipitación y desempeño de las plantas solares fotovoltaicas de Colombia: un análisis geoespacial**

Proyecto del curso *Análisis Geoespacial* — Universidad Nacional de Colombia, Sede Medellín, Facultad de Minas, Departamento de Geociencias y Medio Ambiente.
Profesor: Edier Vicente Aristizabal Giraldo · Semestre 2026-02 · Autor: David Moreno Yepes

## Pregunta de investigación

¿Cuánto explican la nubosidad y la precipitación las diferencias espaciales y estacionales del factor de planta de las plantas solares fotovoltaicas de Colombia, y cambia esa relación entre regiones climáticas?

- **Periodo:** enero 2019 – diciembre 2025, paso mensual (se cambia con `INICIO` y `FIN`).
- **Unidad de análisis:** planta solar × mes.
- **Variable respuesta:** factor de planta = energía del mes ÷ (capacidad × horas del mes).

## Estructura del repositorio

```
Analisis-geoespacial/
├── datos/
│   ├── crudos/          # descargas originales (XM, OSM, CHIRPS, EarthEnv…)
│   └── procesados/      # capas y tablas listas para el análisis
└── desarrollo/
    ├── descarga_datos_v2.ipynb          # descarga los datos, arma la tabla panel, mapas y desviaciones real vs. programada (XM)
    ├── descarga_estaciones_ideam.ipynb  # (aparte, lento) series de estaciones del IDEAM desde datos.gov.co
    ├── analisis_fundacion_enso_mjo.ipynb  # planta Fundación (Caribe): desviaciones vs. El Niño / La Niña y la MJO
    ├── resultados_fundacion/     # figuras y tablas de ese análisis
    ├── analisis_el_paso_enso_mjo.ipynb  # el mismo ejercicio con El Paso (Cesar), la planta con la serie más larga (dic-2018)
    ├── resultados_el_paso/
    ├── analisis_celsia_bolivar_enso_mjo.ipynb  # el mismo ejercicio con Celsia Solar Bolívar (8 MW, no despachada)
    ├── resultados_celsia_bolivar/
    ├── mjo_mapa_plantas.ipynb    # MJO y desviaciones en todas las plantas de Colombia: mapas por fase y por región
    ├── resultados_mjo_colombia/
    ├── requirements.txt
    └── mapas/                    # mapas de la presentación (sección 7 del notebook)
```

> Los archivos de `datos/` se generan al ejecutar el notebook; ver `datos/README.md`.

## Datos

| Tipo | Dato | Fuente | Resolución |
|---|---|---|---|
| Punto | Generación real por planta → factor de planta mensual | XM (API Sinergox) | horaria → mensual |
| Punto | Despacho ideal, generación programada (despacho y redespacho), disponibilidad, irradiación y temperatura medidas en cada planta | XM (API Sinergox) | horaria / diaria → mensual |
| Punto | Ubicación de las plantas | Global Energy Monitor + OpenStreetMap | — |
| Punto | Nubosidad, radiación, índice de claridad, lluvia y temperatura en cada planta | NASA POWER | mensual, ~0,5° |
| Punto | Estaciones del IDEAM cercanas (≤ 30 km): precipitación, días de lluvia, temperatura y humedad observadas | IDEAM, Datos Abiertos (datos.gov.co) — notebook aparte | 10 min → diaria → mensual |
| Punto | Normales climatológicas 1981–2010: lluvia, días de lluvia, temperatura, brillo solar, humedad, evaporación (≈340–2.000 estaciones) | IDEAM, «Promedios Climatológicos 1981–2010» | mensual (climatología) |
| Punto | Precipitación diaria CHIRPS en cada planta → días de lluvia y día más lluvioso | UCSB/CHC vía ERDDAP de NOAA | diaria, 0,05° |
| Área | Departamentos y municipios | geoBoundaries (DANE) | — |
| Área | Régimen pluviométrico 1981–2010 | IDEAM (OGC API Features) | — |
| Área | Zonas de radiación solar global promedio multianual | IDEAM (OGC API Features) | — |
| Superficie | Precipitación mensual CHIRPS v2.0 | UCSB/CHC vía ERDDAP de NOAA | 0,05° (~5 km) |
| Superficie | Frecuencia de nubes MODIS | EarthEnv (Wilson y Jetz, 2016) | ~1 km |
| Superficie | Elevación en cada planta | Copernicus GLO-30 | 30 m |

Todas las fuentes son públicas y no requieren cuenta. Ver `datos/README.md`.

## Cómo reproducir

1. `pip install -r desarrollo/requirements.txt`
2. Abrir `desarrollo/descarga_datos_v2.ipynb` (Jupyter o Google Colab) y ejecutar las celdas en orden.
3. Los datos quedan en `datos/` y los mapas en `resultados/mapas_presentacion/`.

## Desviaciones de generación (XM)

La sección 8 de `descarga_datos_v2.ipynb` compara la generación real con la programada en el despacho, hora a hora, por día y por mes. Calcula el tamaño típico de la desviación, el sesgo, la mayor desviación y el % de periodos que pasan el 15 %, por planta, departamento, región natural y régimen de lluvias. Los mapas y gráficos quedan en `resultados/desviaciones/`.

## Planta Fundación: desviaciones, ENSO y MJO

`desarrollo/analisis_fundacion_enso_mjo.ipynb` toma la planta Fundación (Magdalena, código XM `3HF5`) desde el primer dato en XM (julio de 2023). Une la desviación real − programada con:
- el ONI (El Niño / La Niña, NOAA CPC);
- el índice RMM de la MJO (BoM);
- 25 años de radiación y lluvia diarias de NASA POWER en el sitio.

Así separa el efecto del clima del de las etapas de operación de la planta. Datos en `datos/crudos/fundacion`, `datos/crudos/indices` y `datos/crudos/MJO`.

| | |
|---|---|
| ![](desarrollo/resultados_fundacion/f1_serie_completa.png) | ![](desarrollo/resultados_fundacion/f4_desviacion_vs_radiacion.png) |
| Serie completa, etapas de operación y fases ENSO | La desviación diaria sigue a la radiación (r ≈ 0.7) |
| ![](desarrollo/resultados_fundacion/f3_enso_recurso.png) | ![](desarrollo/resultados_fundacion/f5_mjo_recurso.png) |
| ENSO y recurso solar en el sitio (2001-2026) | MJO y recurso solar en el sitio (2001-2026) |
| ![](desarrollo/resultados_fundacion/f2_enso_planta.png) | ![](desarrollo/resultados_fundacion/f6_mjo_planta.png) |
| Desviaciones por fase ENSO | Desviaciones por fase MJO |

### El Paso (Cesar): la serie más larga

`desarrollo/analisis_el_paso_enso_mjo.ipynb` repite el ejercicio con El Paso (`EPFV`, desde dic-2018). Es la planta solar despachada con más días de generación real y programada. Con ocho años de datos:
- el efecto de ENSO se estima quitando la etapa de operación y el mes del año;
- se usa la irradiancia medida en la planta que publica XM (`IrrGlobal`).

| | |
|---|---|
| ![](desarrollo/resultados_el_paso/f1_serie_completa.png) | ![](desarrollo/resultados_el_paso/f2_enso_planta.png) |
| Serie completa y etapas de operación | Desviación por fase ENSO, sin etapa ni mes del año |
| ![](desarrollo/resultados_el_paso/f5_mjo_recurso.png) | ![](desarrollo/resultados_el_paso/f6_mjo_planta.png) |
| MJO y recurso solar en el sitio (2001-2026) | Desviaciones por fase MJO |

### Celsia Solar Bolívar (Bolívar)

`desarrollo/analisis_celsia_bolivar_enso_mjo.ipynb` usa la siguiente planta del Caribe con más datos (`2VJS`, desde nov-2018). Es pequeña (~8 MW) y no despachada: su generación programada viene en MW enteros y XM no publica su irradiancia, así que se compara con cuidado con las otras dos.

| | |
|---|---|
| ![](desarrollo/resultados_celsia_bolivar/f1_serie_completa.png) | ![](desarrollo/resultados_celsia_bolivar/f6_mjo_planta.png) |
| Serie completa y etapas de operación | Desviaciones por fase MJO |

### MJO en todas las plantas de Colombia

`desarrollo/mjo_mapa_plantas.ipynb` aplica el mismo método a las 91 plantas con al menos un año de datos (2019-2025):
- se usa la anomalía intraestacional de la desviación diaria;
- la MJO cuenta como activa solo con amplitud RMM ≥ 1.

Muestra un mapa de Colombia por fase y un resumen por región.

| | |
|---|---|
| ![](desarrollo/resultados_mjo_colombia/m1_mjo_desviacion_fases.png) | ![](desarrollo/resultados_mjo_colombia/m4_mjo_regiones.png) |
| Anomalía de la desviación por fase MJO | Por región y temporada |

## Mapas

![Resumen de los mapas](desarrollo/mapas/00_resumen_mapas.png)

| | | |
|---|---|---|
| ![](desarrollo/mapas/01_plantas_factor_planta.png) | ![](desarrollo/mapas/02_nubosidad_plantas.png) | ![](desarrollo/mapas/03_regimen_pluviometrico.png) |
| Plantas y factor de planta (XM) | Nubosidad en cada planta (NASA POWER) | Régimen de lluvias (IDEAM) |
| ![](desarrollo/mapas/04_zonas_radiacion.png) | ![](desarrollo/mapas/05_precipitacion_chirps.png) | ![](desarrollo/mapas/06_nubes_modis.png) |
| Zonas de radiación (IDEAM) | Lluvia media anual (CHIRPS) | Frecuencia de nubes (MODIS) |

## Referencias principales

- Funk, C., et al. (2015). The climate hazards infrared precipitation with stations—a new environmental record for monitoring extremes. *Scientific Data*, 2, 150066.
- Wilson, A. M., y Jetz, W. (2016). Remotely sensed high-resolution global cloud dynamics for predicting ecosystem and biodiversity distributions. *PLoS Biology*, 14(3), e1002415.
- NASA Langley Research Center. Prediction Of Worldwide Energy Resources (POWER). https://power.larc.nasa.gov
- XM S.A. E.S.P. Sinergox. https://sinergox.xm.com.co
- NOAA Climate Prediction Center. Oceanic Niño Index (ONI). https://www.cpc.ncep.noaa.gov/data/indices/oni.ascii.txt
- Wheeler, M. C., y Hendon, H. H. (2004). An all-season real-time multivariate MJO index: Development of an index for monitoring and prediction. *Monthly Weather Review*, 132(8), 1917-1932. Datos RMM: Bureau of Meteorology, http://www.bom.gov.au/climate/mjo/
- IDEAM. Visualizador de información geográfica. https://visualizador.ideam.gov.co
