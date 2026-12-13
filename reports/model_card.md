# Model card

*Salida de la sección 17 del notebook.*

```
MODEL CARD — Forecast semanal de cosecha de arándano en miles de kg (Valle del Olmos)
Versión: 2026-12-13 | Código: este notebook | Semilla: 42
Uso previsto: apoyar la planificación de cosecha y dotación de personal a 1–4 semanas (foco 3–4). No es un sistema de decisión automática.
Datos: 1566 registros, 3 campañas (C24-25, C25-26, C26-27); serie semanal de 109 semanas (2024-04-29 a 2026-10-19).
Partición: temporal 80/20 — frontera 2026-05-25; validación walk-forward con reentrenamiento semanal; test usado una vez.
Modelo seleccionado por regla de validación: analogo. Hiperparámetros: n/a.
Entradas: kg históricos (rezagos 1,2,3,4,8,12; medias móviles), semana de campaña, parcelas activas/iniciadas, baya, esfuerzo de cosecha y, si hubo respuesta de NASA POWER, temperatura rezagada (NO disponible en esta ejecución).
Modelos probados: Naive, Media móvil 3, Análogo campaña anterior, ARIMA/SARIMAX, Ridge, XGBoost-Tweedie, LightGBM-Tweedie y ensamble.
Salidas: pronóstico central y cuantiles P1, P10, P90, P99 por horizonte, en miles de kg.
Desempeño (test, h=3–4): MAE 56.5 miles de kg | WAPE 39.7 % | sesgo 6.9 % | mejora vs Naive 43.4 %.
Supuestos: semana sin registro dentro de campaña = 0 kg; pausas entre campañas no se rellenan; PLANTAS y BAYA no se suman; objetivos relativos para que los modelos extrapolen la escala.
Monitoreo sugerido (umbrales a calibrar con el fundo):
  • cada semana: MAE/WAPE móvil de 8 semanas por horizonte vs. el de validación (alerta si lo supera en >25 %);
  • sesgo móvil de 4 semanas fuera de ±15 % → revisar subdotación/sobredotación;
  • cobertura móvil de P10–P90 (12 semanas) fuera de 65–92 %;
  • comparar siempre contra el Naive: si el modelo no lo supera 8 semanas seguidas, usar el Naive;
  • reentrenar semanalmente y re-seleccionar modelo/ventana al cerrar cada campaña.
```
