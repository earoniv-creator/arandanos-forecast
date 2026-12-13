# Datos

Coloca aquí `Arandanos.csv`. Este archivo **no se versiona** (ver `.gitignore`). En Colab, súbelo al panel *Archivos*: el notebook lo busca en `/content/Arandanos.csv`.

| Columna | Descripción |
|---|---|
| `CAMPAÑA` | ciclo agrícola (C24-25, C25-26, C26-27) |
| `AÑO`, `SEMANA` | año y semana ISO |
| `FECHA` | jornada de cosecha (dd/mm/aaaa) |
| `MODULO` | parcela |
| `KG COSECHA` | kg cosechados en la jornada. Se suman por semana y el target se reporta en **miles de kg** |
| `BAYA` | peso promedio de baya, estimado por muestreo semanal (g) |
| `PLANTAS` | hectáreas cosechadas × densidad de plantas por hectárea |
