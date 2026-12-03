# Bitácora de decisiones del equipo

## Decisión 1: Cómo definimos la temperatura ideal para tomarse el tinto
- **Qué hicimos:** Usamos los datos reales de Cotter et al. (2022) y sacamos el promedio de temperatura cuando los catadores marcaron que estaba "justo en su punto" (`Temp == 3`), lo que nos dio **62,8 °C**.
- **Qué descartamos:** Inventarnos una temperatura al ojo o decir "a nosotros nos gusta a tal grado" sin respaldo.
- **Por qué:** Es más confiable apoyarnos en 118 personas reales que en una opinión, aunque sabemos que allá probaron café filtrado y nosotros hablamos de tinto en Manizales.

## Decisión 2: Cómo armamos la tabla de enfriamiento
- **Qué hicimos:** Generamos dos corridas simuladas (de 0 a 25 minutos) con temperaturas típicas de Manizales, siguiendo lo que nos permitió el monitor Juan Miguel Galeano.
- **Qué descartamos:** Hacer el montaje físico con termómetro de cocina.
- **Por qué:** Para avanzar rápido en el modelado matemático como nos indicó el monitor, dejando aclarado con total sinceridad en `datos/FUENTES.md` que son datos simulados.

## Decisión 3: Qué fórmula elegimos para el modelo (Hito 2)
- **Qué hicimos:** Ajustamos dos curvas a nuestros datos: una **Exponencial** (Ley de Newton) y una **Parábola** (cuadrática). Elegimos la **Exponencial**.
- **Qué descartamos:** La Parábola (`np.polyfit` grado 2).
- **Por qué:** La exponencial tiene menos error promedio frente a los datos, y además tiene sentido físico: si dejamos el tinto mucho tiempo, la exponencial se frena en 18 °C (la temperatura del cuarto). En cambio, la parábola baja hasta el minuto 30 y después vuelve a subir hacia arriba, como si el tinto frío se calentara solo.

## Decisión 4: Hasta dónde vale el modelo (Intervalo de validez)
- **Qué hicimos:** Declaramos que nuestro modelo vale entre el **minuto 0 y el minuto 25**.
- **Qué descartamos:** Confiar en la parábola fuera de esos 25 minutos.
- **Por qué:** En ese rango de tiempo el error es mínimo y alcanzamos a ver perfectamente cuando el tinto pasa por los 62,8 °C ideales (alrededor del minuto 7).

## Decisión 5: Punto de interés y pasos h para la derivada (Hito 3)
- **Qué hicimos:** Escogimos el minuto $a = 7$ y calculamos el cociente incremental para $h = 1, 0.1, 0.01, 0.001$.
- **Qué descartamos:** Evaluar en $t = 0$ o usar un solo paso grande.
- **Por qué:** El minuto 7 es cuando el tinto llega a su temperatura ideal ($62,8\text{ }^\circ\text{C}$), y achicar $h$ hasta $0,001$ muestra cómo el promedio se acerca a la derivada exacta ($-2,51\text{ }^\circ\text{C/min}$).

## Decisión 6: Separar datos reales de supuestos en la conclusión (Hito 4)
- **Qué hicimos:** Aclarar que el umbral de $62,8\text{ }^\circ\text{C}$ sale de datos reales (Cotter, 2022), mientras que la curva $T(t)$ y $k \approx 0,055\text{ min}^{-1}$ son supuestos simulados para Manizales.
- **Qué descartamos:** Presentar todo como medición física de laboratorio propia.
- **Por qué:** Para ser honestos con los límites del modelo y señalar que cambiar el material del pocillo (cerámica vs. cartón) cambiaría $k$ y el minuto ideal.
