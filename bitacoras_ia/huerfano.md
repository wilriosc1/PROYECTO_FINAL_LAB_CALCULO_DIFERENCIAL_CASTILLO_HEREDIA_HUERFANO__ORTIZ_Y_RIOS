# Bitácora Individual de Uso de IA — Huérfano

**Proyecto:** Fenómeno 7 — ¿Cómo se enfría un tinto? 

---

## Interacción 1: Ajuste de dos familias de funciones en Python (Pieza P3)
- **Prompt usado:** *"Tengo dos columnas (`minutos` y `grados`) del enfriamiento de un tinto. Muéstrame cómo ajustar una parábola con `np.polyfit` y una función exponencial \(T(t) = 18 + (T_0 - 18)e^{-kt}\) con `curve_fit`, y cómo medir el error promedio de cada una."*
- **Fragmento de la respuesta:**
  ```python
  a, b, c = np.polyfit(minutos, grados, 2)
  valores, _ = curve_fit(formula_newton, minutos, grados, p0=[85, 0.05])
  error_newton = np.mean(np.abs(grados - pred_newton))
  ```
- **Qué acepté, corregí o rechacé:**
  - **Acepté:** El uso de `np.polyfit` (grado 2), `scipy.optimize.curve_fit` y el error promedio absoluto (`np.mean(np.abs(...))`), ya que son exactamente las herramientas recomendadas en la guía semanal.
  - **Rechacé:** Que la IA eligiera el modelo ganador basándose únicamente en el menor error numérico ($0,15\text{ }^\circ\text{C}$ vs. $0,25\text{ }^\circ\text{C}$). Como equipo decidimos en `bitacora_decisiones.md` (Decisión 3) argumentar el comportamiento físico cuando $t \to \infty$ y declarar honestamente que el menor error de Newton es esperado por construcción de la serie simulada.

## Interacción 2: Definición del intervalo de validez en la gráfica (Pieza P3)
- **Prompt usado:** *"¿Por qué en la gráfica comparativa extendimos el eje del tiempo hasta el minuto 40 si nuestros datos llegan hasta el minuto 25?"*
- **Fragmento de la respuesta:** *"Extender la gráfica hasta el minuto 40 permite visualizar el vértice de la parábola alrededor del minuto 30 (~34 °C), demostrando visualmente que el modelo cuadrático vuelve a subir y predice que el café frío se calienta solo."*
- **Qué acepté, corregí o rechacé:**
  - **Acepté:** Graficar hasta $t = 40\text{ min}$ para hacer evidente el absurdo físico de la parábola fuera del rango medido.
  - **Corregí:** Fijamos explícitamente el intervalo de validez del modelo elegido en $t \in [0, 25]\text{ minutos}$ (Decisión 4 de la bitácora).
