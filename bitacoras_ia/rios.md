# Bitácora Individual de Uso de IA — Ríos

**Proyecto:** Fenómeno 7 — ¿Cómo se enfría un tinto?

---

## Interacción 1: Resolución de \(T(t) = c\) y recálculo con la familia descartada (Pieza P5)
- **Prompt usado:** *"¿Cómo despejo el tiempo \(t\) en Python para resolver \(18 + (T_0 - 18)e^{-kt} = 62,8\) y cómo calculo cuánto cambia ese minuto si uso la parábola descartada (\(at^2 + bt + c = 62,8\))?"*
- **Fragmento de la respuesta:**
  ```python
  minuto_ideal_newton = -np.log((temp_ideal - 18) / (T0 - 18)) / k
  raices = np.roots([a, b, c - temp_ideal])
  ```
  *"Con Newton da 7,3 minutos y con la parábola da 7,5 minutos (una diferencia de 0,2 minutos dentro del intervalo medido)."*
- **Qué acepté, corregí o rechacé:**
  - **Acepté:** El despeje analítico mediante logaritmo natural (`np.log`) y el uso de `np.roots` filtrando la raíz positiva dentro de \([0, 25]\text{ min}\) para comparar ambas familias.
  - **Corregí:** Añadí la interpretación práctica de esa diferencia: aunque dentro de los primeros 10 minutos ambos modelos dan tiempos parecidos (7,3 vs. 7,5 min), la parábola sigue siendo inválida porque falla completamente fuera de los 25 minutos.

## Interacción 2: Cálculo del límite al infinito y separación de datos vs. supuestos (Pieza P6)
- **Prompt usado:** *"¿Cómo calculo con `SymPy` el límite de nuestro modelo exponencial cuando \(t \to \infty\) y cómo estructuro la diferencia entre lo que es dato real y lo que es supuesto en nuestro trabajo?"*
- **Fragmento de la respuesta:**
  ```python
  limite_inf = sp.limit(T_sym, t_sym, sp.oo)
  ```
  *"El límite es 18 °C (temperatura ambiente). Separa claramente que el umbral de 62,8 °C proviene de datos experimentales reales, mientras que la curva $T(t)$ y la constante $k$ son parámetros simulados."*
- **Qué acepté, corregí o rechacé:**
  - **Acepté:** El cálculo simbólico con `sp.limit` y la estructura de separación entre datos y supuestos.
  - **Corregí:** Redacté la ficha resumen en `README.md` y la Decisión 6 de `bitacora_decisiones.md` integrando los resultados numéricos exactos de todo el equipo.
