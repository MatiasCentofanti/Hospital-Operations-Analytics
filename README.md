# Análisis operativo de un hospital

Análisis de capacidad y flujo de pacientes de un hospital durante 2025 (datos sintéticos), de punta a punta: limpieza en Python, modelo dimensional en SQL Server y tablero en Power BI.

**En una línea:** el hospital rechazó el 56,6% de las solicitudes de ingreso, y el problema no fue el personal sino las camas.

![Tablero Hospital Operations Analytics](powerbi/hospital_dashboard_background.png)

## El punto de partida

Cuatro CSV sueltos que no cruzaban entre sí: internaciones (1.000 filas), operación semanal por servicio (208), maestro de personal (110) y agenda semanal (6.552). Terminé con un modelo estrella de seis dimensiones y tres tablas de hechos.

## Lo que encontré en los datos

- **Las claves del personal no cruzaban:** cero coincidencias en 6.552 filas. Reconstruí la clave foránea usando el nombre como clave natural, que cruza para 110 de las 126 personas.
- **16 personas de la agenda no existían en el maestro.** Era contaminación del generador de datos. Mandé sus 832 filas a cuarentena en lugar de borrarlas.
- **17 semanas con el hospital entero ausente.** Sin filtrarlas, el ausentismo del año daba 40%; filtrándolas, 10,8%. Las marqué con una bandera para que el dato original siga siendo trazable.

## Lo que mostró el análisis

- **Guardia es el cuello de botella:** concentra el 46% de la demanda, rechaza el 80,9% y tuvo las camas al 100% todo el año. En UTI el rechazo es del 17,9%.
- **Los brotes de gripe duplican el rechazo:** 65,7% en semanas con brote contra 31,9% en semanas normales.
- **El ausentismo no explica los rechazos:** por cuartiles de ausentismo semanal, la tasa de rechazo no sigue ninguna tendencia. Lo que la predice es la presión de demanda sobre las camas.
- **Los paros afectan el clima, no la capacidad:** la moral cae 19,4 puntos, pero el rechazo baja porque también cae la demanda.
- **Diciembre concentró el 19% de la demanda anual**, un 147% más que noviembre.

## Decisiones de diseño

- **Tres tablas de hechos y no una tabla ancha:** los granos son incompatibles (1.000 internaciones no se reconcilian con 5.851 admisiones semanales) y mezclarlos da números que parecen correctos y no lo son.
- **Reglas de negocio en el ETL, no en DAX:** las bandas de edad, estadía y satisfacción viven en un solo lugar, versionado.
- **Calidad de datos visible:** 32 controles registrados con las filas afectadas y la decisión tomada, y una página del tablero dedicada a calidad.

## Limitaciones

Los datos son sintéticos: la satisfacción de los dos archivos no correlaciona y no hay costos, diagnósticos ni reingresos. Alcanza para un análisis de capacidad y flujo, y por eso evité conclusiones que crucen tablas de hechos.

## Stack y contenido

`Python` · `Pandas` · `SQL Server` · `Power BI` · `DAX`

- `etl_hospital.py`: limpieza, modelo estrella y 32 controles de calidad
- `sql/`: esquema, carga y 10 consultas analíticas (LAG, NTILE, DENSE_RANK, ROWS BETWEEN)
- `powerbi/`: tablero de 5 páginas y medidas DAX
- `data/`: los 4 CSV originales

Python 3.11 con pandas y numpy · SQL Server 2019 · Power BI Desktop · Google Colab
