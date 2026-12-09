# Bitácora de Decisiones del Equipo — Fenómeno 7: El tinto se enfría

**Integrantes:** Castillo, Heredia, Huérfano, Ortiz y Ríos (Cálculo Diferencial 2026-II, UNAL Manizales).

---

## Decisión 1: Definición del umbral de temperatura ideal de consumo ($c$)
- **Qué decidimos:** Fijar la temperatura ideal para tomarse el tinto en **$c = 62,8\text{ }^\circ\text{C}$**, calculando el promedio de `90Sec Temp` para los catadores que calificaron la temperatura como "justa en su punto" (`Temp == 3`) en el dataset experimental de Cotter et al. (2022).
- **Alternativa descartada:** Escoger una temperatura subjetiva al ojo o por opinión personal del grupo (por ejemplo, decir "a 60 °C" sin datos).
- **Por qué:** Apoyarnos en 3.186 pruebas de 118 jueces reales nos da un criterio objetivo y reproducible. Reconocemos como límite que el estudio evaluó café filtrado en California y no tinto preparado en Manizales.

## Decisión 2: Origen de la serie temporal de enfriamiento $T(t)$
- **Qué decidimos:** Construir una serie simulada de dos corridas (del minuto 0 al 25) parametrizada para las condiciones de Manizales ($T_0 = 85,0\text{ }^\circ\text{C}$ y $84,0\text{ }^\circ\text{C}$; temperatura ambiente $T_{amb} = 18,0\text{ }^\circ\text{C}$ y $20,0\text{ }^\circ\text{C}$), con autorización expresa del monitor Juan Miguel Galeano.
- **Alternativa descartada:** Realizar el montaje experimental físico midiendo con termómetro de cocina en casa.
- **Por qué:** Por indicación del monitor en laboratorio para priorizar el modelado matemático y ante la falta de termómetro propio, dejamos documentado con total transparencia en `datos/FUENTES.md` qué parte es dato real y qué parte es simulación.

## Decisión 3: Elección de la familia de funciones para el modelo (Pieza P3)
- **Qué decidimos:** Elegir la familia **Exponencial (Ley de Enfriamiento de Newton)**:
  $$T(t) = 18 + (T_0 - 18)e^{-kt}$$
  ajustada mediante `scipy.optimize.curve_fit` ($T_0 \approx 85,0\text{ }^\circ\text{C}$, $k \approx 0,055\text{ min}^{-1}$).
- **Alternativa descartada:** Familia **Polinómica Cuadrática** $T(t) = at^2 + bt + d$ ajustada con `numpy.polyfit`.
- **Por qué:** Aunque reconocemos honestamente que el menor error promedio de la exponencial ($0,15\text{ }^\circ\text{C}$ vs. $0,25\text{ }^\circ\text{C}$) es esperado porque la serie fue simulada bajo Newton, la razón física definitiva es su comportamiento a largo plazo: cuando $t \to \infty$, la exponencial se estabiliza en $18\text{ }^\circ\text{C}$ (equilibrio térmico con el cuarto). En cambio, la parábola toca un mínimo cerca del minuto 30 ($\approx 34\text{ }^\circ\text{C}$) y luego vuelve a subir hacia $+\infty$, prediciendo absurdamente que el tinto frío se calienta solo.

## Decisión 4: Intervalo de validez del modelo
- **Qué decidimos:** Declarar que el modelo es válido en el intervalo **$t \in [0, 25]\text{ minutos}$** (y extensible asintóticamente hacia adelante mientras la temperatura ambiente permanezca constante en $18\text{ }^\circ\text{C}$).
- **Alternativa descartada:** Extrapolar el modelo cuadrático fuera del rango de 25 minutos.
- **Por qué:** Dentro de $[0, 25]\text{ minutos}$ el ajuste mantiene un error mínimo y captura por completo el enfriamiento activo y el cruce por la temperatura ideal de consumo ($62,8\text{ }^\circ\text{C}$, alrededor del minuto 7,3).

## Decisión 5: Elección del punto de interés $a$ y pasos $h$ para la derivada (Pieza P4)
- **Qué decidimos:** Escoger **$a = 7\text{ minutos}$** como punto de interés y construir la tabla del cociente incremental $\frac{T(7+h)-T(7)}{h}$ para **$h \in \{1,\; 0,1,\; 0,01,\; 0,001\}$**.
- **Alternativa descartada:** Evaluar únicamente en $t = 0$ o usar un solo incremento grande ($h = 2\text{ min}$).
- **Por qué:** El minuto 7 coincide con el momento en que el tinto alcanza la temperatura ideal de consumo ($62,8\text{ }^\circ\text{C}$). Reducir $h$ hasta $0,001$ demuestra numéricamente cómo la tasa promedio converge a la derivada exacta calculada a mano y con SymPy ($T'(7) \approx -2,51\text{ }^\circ\text{C/min}$). Además, coincide casi igual con la tasa por diferencias ($\Delta T/\Delta t \approx -2,50\text{ }^\circ\text{C/min}$) porque el paso de 1 minuto es corto y la curva es suave.

## Decisión 6: Separación de datos vs. supuestos y confrontación final (Piezas P5 y P6)
- **Qué decidimos:** Diferenciar explícitamente en las conclusiones qué proviene de datos experimentales reales (el umbral $c = 62,8\text{ }^\circ\text{C}$ de Cotter et al., 2022) y qué corresponde a supuestos físicos parametrizados (la curva $T(t)$, $T_0 = 85\text{ }^\circ\text{C}$ y $k \approx 0,055\text{ min}^{-1}$ para Manizales), confrontando además el resultado ($7,3\text{ min}$) con nuestra predicción a mano de la semana 1 ($4\text{--}5\text{ min}$).
- **Alternativa descartada:** Presentar el minuto $7,3$ como una verdad absoluta universal sin discutir las limitaciones del montaje.
- **Por qué:** Garantiza rigor científico y honestidad académica: un dato adicional como medir con termómetro real en un vaso de cartón o un termo cambiaría la constante $k$ y desplazaría el minuto óptimo de consumo.
