# Conclusiones

*Salida de las secciones 15 y 15.1 del notebook. Valores en miles de kg.*

## 15. Conclusiones

**1. Campeón según validación.** analogo. En validación (h=3 y 4, n=110 pares) su MAE fue 30.4 miles de kg, 16.3 % frente al Naive.

**2. Prueba final.** En test (h=3 y 4, n=33 pares) el campeón obtuvo MAE 56.5 miles de kg, WAPE 39.7 %, sesgo 6.9 % y una mejora de 43.4 % frente al Naive → **la ventaja de validación se confirma**.

**3.** El campeón de validación fue también el mejor en test.

**4. Árboles (XGBoost/LightGBM Tweedie).** Mejora vs Naive en test: xgb:xgb|E0|52: -86.2 %; lgbm:lgbm|E0|52: -92.6 %. Sesgo en test: xgb:xgb|E0|52: 83.3 %; lgbm:lgbm|E0|52: 92.0 %. Con ~3 campañas no hay suficientes ciclos para que aprendan puntos de inflexión.

**5. ¿Mejoran las covariables?** (validación, IC95 por bootstrap de bloques) — E0 → E1 (rezagos largos): mejora=1, sin evidencia de efecto=2 | E1 → E2 (+productivas): empeora=2, sin evidencia de efecto=1. Solo se acepta una covariable si el IC queda por encima de 0.

**6. Historia necesaria y ventanas.** Ventana elegida en validación: ridge=52, xgb=52, lgbm=52 (ARIMA: exp). El primer origen evaluable exige ≈ 22 semanas observadas. Con ventana de 26 semanas el MAE de ML/Ridge fue en mediana 1.46× el de la ventana expansiva (valores > 1 = peor): ventanas muy cortas no son viables con tan pocas filas.

**7. Intervalos (test, todos los horizontes).** Cobertura P10–P90 = 71.4 % (nominal 80 %); P1–P99 = 97.1 % (nominal 98 %); amplitud mediana P10–P90 = 103 % del pronóstico. A 3–4 semanas los intervalos son muy anchos y, si la cobertura queda bajo lo nominal, se están subestimando los escenarios de sobrepronóstico.

**8. Benchmarks estacionales (test, subconjunto con año anterior).** seasonal_naive_52: MAE 48.5 miles de kg (51.4 % vs Naive); seasonal_naive_ajustado: MAE 61.0 miles de kg (39.0 % vs Naive); campeón: MAE 56.5 miles de kg (43.4 % vs Naive). Son descriptivos (otro conjunto de orígenes) pero sugieren si el calendario del año anterior aporta información.

**9. Modelo Análogo campaña anterior.** En test (h=3 y 4, mismos pares que el resto) obtuvo MAE 56.5 miles de kg, WAPE 39.7 %, sesgo 6.9 % y 43.4 % de mejora frente al Naive → **es el mejor modelo del test**. No tiene parámetros: toda su información viene de la forma de la campaña anterior y del nivel de la semana actual. **Cómo se eligió:** tuvo el menor MAE de validación a 3–4 semanas entre los 8 candidatos (sección 10), ningún modelo más simple quedó a ≤ 2 % de él y la ventaja se confirmó en el test, que se miró una sola vez.

## 15.1 Pronóstico de las semanas 1, 2 y 3

**analogo** — semana 1 (26-10): **114.4 mil kg** (P10–P90: 82.3–165.1 mil kg; error esperado ±26.1 mil kg, 19.8 % de error); semana 2 (02-11): **125.7 mil kg** (P10–P90: 73.1–209.0 mil kg; error esperado ±41.9 mil kg, 30.6 % de error); semana 3 (09-11): **147.8 mil kg** (P10–P90: 66.5–256.2 mil kg; error esperado ±51.4 mil kg, 36.4 % de error).

**naive** — semana 1 (26-10): **119.3 mil kg** (P10–P90: 80.2–171.1 mil kg; error esperado ±35.0 mil kg, 26.6 % de error); semana 2 (02-11): **119.3 mil kg** (P10–P90: 69.6–216.6 mil kg; error esperado ±64.8 mil kg, 47.3 % de error); semana 3 (09-11): **119.3 mil kg** (P10–P90: 58.0–278.7 mil kg; error esperado ±88.0 mil kg, 62.3 % de error).

*Comprobación analogo* (pronóstico emitido la semana del 28-09-2026): semana 1: pronosticó 70.3 y fueron 63.2 mil kg (error +7.1 mil kg, +11.3 %); semana 2: pronosticó 69.3 y fueron 119.7 mil kg (error -50.4 mil kg, -42.1 %); semana 3: pronosticó 68.2 y fueron 119.3 mil kg (error -51.1 mil kg, -42.8 %).

*Comprobación naive* (pronóstico emitido la semana del 28-09-2026): semana 1: pronosticó 74.6 y fueron 63.2 mil kg (error +11.4 mil kg, +18.1 %); semana 2: pronosticó 74.6 y fueron 119.7 mil kg (error -45.0 mil kg, -37.6 %); semana 3: pronosticó 74.6 y fueron 119.3 mil kg (error -44.6 mil kg, -37.4 %).

**Cómo leerlo.** El pronóstico central es el valor para planificar; el intervalo P10–P90 indica que, si el modelo está bien calibrado, la cosecha real caerá dentro de ese rango 8 de cada 10 semanas (ver la cobertura real en la sección 13). El % de error crece con la anticipación: la semana 1 es la más confiable y la 3 la más incierta.
