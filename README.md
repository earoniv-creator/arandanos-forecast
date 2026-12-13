# Pronóstico semanal de cosecha de arándano (miles de kg)

Proyecto final del curso **Forecasting de Series Temporales Aplicado a la Industria**. Fundo en Olmos, Lambayeque.

**Pregunta de negocio:** ¿cuántos **miles de kg** de arándano se cosecharán en el fundo en las próximas semanas? El foco operativo son **3 y 4 semanas de anticipación**, el plazo en que se contrata personal y se planifica la cosecha. El pronóstico se rehace cada semana.

**Target `y`:** kg cosechados por semana en todo el fundo, **reportados en miles de kg** en tablas, métricas de error y gráficos.

## Datos
- **Registros:** 1 566 registros diarios por parcela de 3 campañas (C24-25, C25-26 y C26-27, esta última en curso), agregados en una serie semanal de 109 semanas.
- **Crecimiento del fundo:** pasó de 3 a 7 parcelas, que entran en cosecha de forma escalonada. La campaña C26-27 llegó a **325 mil kg por semana**, muy por encima de los picos anteriores (75 y 193 mil kg).
- **Semana excluida:** la última semana del archivo está incompleta y no se usa.

## Modelos probados

| Familia | Modelo |
|---|---|
| Baselines | Naive, Media móvil 3 semanas |
| Baseline estacional | **Análogo campaña anterior**: `ŷ(t+h) = kg(t) × forma(t+h−52) / forma(t−52)`. Aplica al nivel actual el crecimiento que tuvo la campaña anterior en las mismas semanas del año |
| Estadísticos | ARIMA y SARIMAX sobre log(1+kg) |
| Lineal | Ridge sobre log-cocientes |
| Árboles | XGBoost-Tweedie y LightGBM-Tweedie |
| Combinación | Ensamble (promedio de los mejores de cada familia) |
| Referencia aparte | Seasonal Naive de 52 semanas, simple y ajustado por nivel (solo cuando hay año anterior) |

**Validación:**
- **Partición:** split temporal 80/20 con embargo.
- **Walk-forward:** el modelo se reentrena cada semana, solo con semanas ya observadas.
- **Ajustes previos:** los hiperparámetros, las ventanas (26, 52, 78 semanas o expansiva) y los escenarios de covariables se eligen **solo en validación**.
- **Test:** se usa una sola vez.
- **Fugas de información:** hay pruebas automáticas que lo verifican.

## Cómo se eligió el modelo
1. **Ocho candidatos** compiten sobre los mismos pares (origen, horizonte) de validación.
2. **Gana** el de menor **MAE a 3–4 semanas**, con una regla de parsimonia: si otro modelo más simple queda a 2 % o menos del mejor, se elige el simple.
3. **Resultado en validación:** el **Análogo campaña anterior** tuvo el menor error, 30,4 mil kg (16,3 % mejor que el Naive). Ningún otro quedó a 2 % o menos; el segundo fue Ridge con 31,3 mil kg.
4. **Confirmación en el test:** el modelo quedó congelado y se evaluó una sola vez en el test, donde también fue el mejor.

| Modelo (test, h = 3–4) | MAE (miles de kg) | WAPE | Sesgo | Mejora vs Naive |
|---|---|---|---|---|
| **► Análogo campaña anterior** | **56,5** | **39,7 %** | +6,9 % | **+43,4 %** |
| ARIMA | 87,4 | 61,4 % | +7,6 % | +12,5 % |
| Naive | 99,9 | 70,1 % | −6,8 % | — |
| Ridge | 108,0 | 75,9 % | +52,9 % | −8,2 % |
| Media móvil 3 | 115,8 | 81,3 % | −9,1 % | −15,9 % |
| Ensamble | 133,1 | 93,5 % | +59,0 % | −33,3 % |
| XGBoost-Tweedie | 185,9 | 130,5 % | +83,3 % | −86,2 % |
| LightGBM-Tweedie | 192,4 | 135,1 % | +92,0 % | −92,6 % |

![Real vs pronóstico: Análogo, Ridge y Naive](reports/figures/05_real_vs_pronostico_analogo_ridge_naive.png)

## Pronóstico de las próximas 3 semanas (miles de kg)

Desde la última semana completa (19-10-2026), con el modelo Análogo:

| Semana | Fecha (lunes) | Pronóstico | Intervalo P10–P90 (80 %) | Error esperado | % de error |
|---|---|---|---|---|---|
| 1 | 26-10-2026 | **114,4** | 82,3 – 165,1 | ±26,1 | 19,8 % |
| 2 | 02-11-2026 | **125,7** | 73,1 – 209,0 | ±41,9 | 30,6 % |
| 3 | 09-11-2026 | **147,8** | 66,5 – 256,2 | ±51,4 | 36,4 % |

- **Error esperado:** es el error absoluto medio (MAE) del modelo en el test a ese mismo horizonte.
- **% de error:** es el WAPE del test, es decir, el error absoluto total dividido entre los kg reales totales.
- **Intervalo:** es conformal secuencial; en el test cubrió el 71 % de las semanas, frente a una meta de 80 %.
- **Comprobación con datos reales:** el pronóstico emitido el 28-09 acertó la semana 1 con un error de +11 %. En las semanas 2 y 3 se quedó corto en un 42 %, porque la cosecha saltó de 63 a 120 mil kg.

![Pronóstico semanas 1 a 3](reports/figures/08_pronostico_semanas_1a3.png)

Las conclusiones completas están en [`reports/conclusiones.md`](reports/conclusiones.md) y la ficha del modelo en [`reports/model_card.md`](reports/model_card.md).

## Estructura

```
arandanos-forecast/
├── README.md
├── requirements.txt
├── data/raw/                          # aquí va Arandanos.csv (no se versiona)
├── notebooks/
│   └── Forecasting_arandanos.ipynb    # notebook completo, ejecutado, con resultados
└── reports/
    ├── conclusiones.md                # secciones 15 y 15.1 del notebook
    ├── model_card.md                  # sección 17 del notebook
    └── figures/*.png                  # gráficos de la exposición (miles de kg)
```

## Cómo ejecutar

**En Google Colab** (recomendado): abre `notebooks/Forecasting_arandanos.ipynb`, sube `Arandanos.csv` al panel *Archivos* y elige *Entorno de ejecución → Ejecutar todo*. Tarda entre 8 y 15 minutos en CPU.

**En local:**
```bash
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp /ruta/a/Arandanos.csv notebooks/                     # el notebook lo busca junto a sí o en /content/
jupyter notebook notebooks/Forecasting_arandanos.ipynb
```

**Temperatura:** el notebook descarga la temperatura de NASA POWER. Si no hay conexión, sigue sin ella. Los resultados de esta página se obtuvieron **sin temperatura**. Con temperatura pueden cambiar un poco los modelos con covariables (Ridge, XGBoost y LightGBM), pero no el Análogo ni la tabla de pronóstico.

**Reproducibilidad:** semilla fija (`SEED = 42`) y modelos con 1 hilo.

## Limitaciones y siguientes pasos
1. **Pocos datos:** solo hay 3 campañas (una en curso) y el fundo sigue creciendo, así que el test tiene pocas semanas.
2. **Datos de entrada que faltan:** incorporar las **fechas de poda** y el **plan de entrada de parcelas**. Es lo que más mejoraría el arranque de campaña.
3. **Pasar de kg a personal:** registrar la productividad real (miles de kg por cosechador por semana) y fijarla en `KG_POR_COSECHADOR_SEMANA`.
4. **Repetir la selección:** al cerrar C26-27, volver a elegir el modelo con 3 campañas completas.
5. **Monitoreo semanal:** comparar siempre contra el Naive y vigilar la cobertura del intervalo.
