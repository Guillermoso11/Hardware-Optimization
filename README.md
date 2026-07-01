# Hardware-Optimization
Establecimiento de una línea base térmica (baseline) y optimización de hardware para un entorno de laboratorio utilizando un procesador AMD Ryzen 7 7700X y una GPU XFX Radeon RX 6950 XT (16GB). El proyecto analiza el rendimiento bruto y la eficiencia en la disipación térmica tras un mantenimiento crítico del sistema (limpieza profunda del flujo de aire de la torre y sustitución de la interfaz térmica original tras 3 años de uso continuo).

## 🛠️ Herramientas Utilizadas
Cinebench: Software de renderizado para someter a la CPU a una carga de trabajo masiva multihilo (100% de utilización).

Unigine Superposition Benchmark (1080p Extreme): Prueba de estrés sintético para evaluar el rendimiento máximo, estabilidad y consumo de la GPU.

HWMonitor: Herramienta de telemetría y monitorización en tiempo real para el registro de frecuencias, voltajes y curvas de temperatura.

## 📊 Análisis de Resultados y Conclusiones
Los datos obtenidos tras el mantenimiento demuestran una mejora sustancial en la eficiencia termodinámica y el rendimiento del sistema:

Optimización en CPU: La temperatura media de los núcleos se estabilizó en 94.3 °C (frente a los 95.1 °C previos), erradicando el thermal throttling severo. Esto permitió al procesador sostener frecuencias de reloj más altas, traduciéndose en una ganancia limpia de +490 puntos en Cinebench.

Eficiencia de la GPU: El impacto de la limpieza del flujo de aire redujo la temperatura global un 6.8% (pasando de 87 °C a 81 °C), manteniendo el Hot Spot bajo control estricto (95 °C) con picos de consumo de 304W. A nivel de rendimiento gráfico, se obtuvo un incremento de +182 puntos y una mejora en los FPS medios.

<img width="427" height="284" alt="image" src="https://github.com/user-attachments/assets/a22097cf-d2ab-405f-9eb5-f9f8318975db" />


### 🧠 Lecciones Aprendidas y Siguientes Fases

* **Monitoreo de picos térmicos:** Aunque la media de los núcleos de la CPU se ha estabilizado de forma óptima, la telemetría de HWMonitor registró un pico aislado de 100.4 °C en el CCD #0 durante el estrés máximo. Esto apunta a un ligero exceso en el grosor de la capa de la pasta térmica (debido a la alta viscosidad de la Arctic MX-6)
  
* **Fase 2 del proyecto:** Se monitorizará el comportamiento del sistema en entornos de uso real (juegos y laboratorios de red). De persistir los picos térmicos por encima de los 95 °C en cargas puntuales, se procederá al reasentamiento de la interfaz térmica aplicando el método del punto central (grano de arroz) y se evaluará la activación del *Eco Mode (105W)* en la BIOS para optimizar la curva de voltaje.
