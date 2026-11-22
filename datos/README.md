# Datos

Archivos generados por `desarrollo/descarga_datos_v2.ipynb`.

## `crudos/`
- `ideam_normales_1981_2010.xlsx` — normales climatológicas del IDEAM (incluido en el repositorio; el notebook lo lee de aquí)
- `xm_listado_recursos.csv`, `xm/gene_AAAA-MM.csv` — generación horaria por recurso (XM)
- `xm/<Métrica>_AAAA-MM.csv` — GeneIdea, GeneProgDesp, GeneProgRedesp, DispoReal, DispoDeclarada (horarias) e IrrGlobal, IrrPanel, TempPanel, TempAmbSolar (diarias) de las plantas solares
- `osm_plantas_solares.json` — plantas solares de OpenStreetMap (Overpass)
- `chirps_mensual_colombia.nc` — precipitación mensual CHIRPS 2023–2024
- `chirps_diario_plantas.csv` — precipitación diaria CHIRPS en el píxel de cada planta
- `ideam_catalogo_estaciones.csv` — Catálogo Nacional de Estaciones del IDEAM
- (notebook `descarga_estaciones_ideam.ipynb`) `ideam_precipitacion_diaria.csv`, `ideam_temperatura_diaria.csv`, `ideam_humedad_diaria.csv` — series diarias de las estaciones cercanas a las plantas
- `earthenv_nubes/nubes_MM_colombia.tif`, `nubes_anual_colombia.tif` — frecuencia de nubes (valores × 100)

- `fundacion/xm_3HF5_<Métrica>_AAAA-MM.csv` — Gene, GeneProgDesp, GeneProgRedesp y DispoReal horarias de la planta Fundación para los meses que no cubre el notebook principal (2026), y `fundacion/power_diario_3HF5.csv` — NASA POWER diario en la planta desde 2001 (`analisis_fundacion_enso_mjo.ipynb`)
- `el_paso/` — lo mismo para la planta El Paso (`EPFV`): meses de XM que no cubre el notebook principal (dic-2018 y 2026), NASA POWER diario e irradiancia `IrrGlobal` medida en la planta (XM, diaria); `fundacion/xm_irrglobal_3HF5.csv` es la de Fundación
- `celsia_bolivar/` — lo mismo para Celsia Solar Bolívar (`2VJS`): meses de XM fuera del notebook principal (nov-dic 2018 y 2026) y NASA POWER diario (XM no publica su irradiancia)
- `indices/oni.ascii.txt` — Oceanic Niño Index (NOAA CPC)
- `MJO/rmm.74toRealtime.txt` — índice RMM de la MJO (Bureau of Meteorology, Australia)

## `procesados/`
- `departamentos.gpkg`, `municipios.gpkg` — geoBoundaries
- `regimen_pluviometrico_ideam.gpkg`, `zonas_radiacion_ideam.gpkg` — IDEAM
- `xm_recursos_solares.csv`, `xm_generacion_mensual.csv` — plantas solares y energía / factor de planta mensual
- `xm_despacho_mensual.csv` — despacho ideal, generación programada, disponibilidad, desvío real − programada, irradiación y temperatura medidas, por planta y mes
- `plantas_solares.gpkg` — ubicación de las plantas con departamento, régimen, zona de radiación y elevación
- `power_mensual_plantas.csv` — variables NASA POWER por planta y mes
- `ideam_estaciones_por_planta.csv` — estaciones del IDEAM a ≤ 30 km de cada planta y su distancia
- `ideam_estaciones_mensual.csv`, `ideam_estaciones.gpkg` — lluvia, días de lluvia, temperatura y humedad mensual por estación
- `ideam_normales_1981_2010.csv` — normales en formato largo (estación, variable, mes, valor) con coordenadas decimales
- `ideam_normales_por_planta.csv` — normal de la estación más cercana a cada planta (y brillo solar interpolado por IDW)
- `chirps_diario_mensual_plantas.csv` — lluvia mensual, días de lluvia y día más lluvioso (CHIRPS diario) por planta
- `panel_plantas_mes.csv` — panel planta × mes (sección 5)
- `desviaciones_horarias.csv`, `desviaciones_diarias.csv`, `desviaciones_mensuales.csv` — generación real vs. programada (sección 8)
- `desviaciones_resumen_plantas.csv`, `_regiones.csv`, `_departamentos.csv`, `_regimen.csv` — indicadores de desviación
- `desviaciones_eventos_sobre_15pct.csv` — días y meses con |desviación| > 15 %

> GitHub no acepta archivos de más de 100 MB (25 MB si se suben desde la web). Si algún archivo los supera (p. ej. el NetCDF de CHIRPS), se puede regenerar con el notebook o guardar con Git LFS.
