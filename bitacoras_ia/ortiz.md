# Bitácora Individual de Uso de IA — Ortiz

**Proyecto:** Fenómeno 7 — ¿Cómo se enfría un tinto?

---

## Interacción 1: Verificación de la derivada simbólica y cociente incremental (Pieza P4)
- **Prompt usado:** *"Calculé a mano la derivada de \(T(t) = 18 + 67e^{-0,055t}\) usando regla de la cadena y me dio \(T'(t) = -3,685e^{-0,055t}\), que en \(t = 7\) da \(-2,51\text{ }^\circ\text{C/min}\). ¿Cómo lo compruebo en Python con `SymPy` y con la tabla del cociente incremental para \(h = 1, 0.1, 0.01, 0.001\)?"*
- **Fragmento de la respuesta:**
  ```python
  derivada_sym = sp.diff(T_sym, t_sym)
  for h in [1, 0.1, 0.01, 0.001]:
      cociente = (formula_newton(7 + h, T0, k) - formula_newton(7, T0, k)) / h
  ```
- **Qué acepté, corregí o rechacé:**
  - **Acepté:** La comprobación simbólica con `sp.diff` y el ciclo `for` del cociente incremental, verificando que para $h = 0,001$ converge a $-2,51\text{ }^\circ\text{C/min}$ igual que nuestro desarrollo en papel (`predicciones/derivada_mano.jpg`).
  - **Corregí:** Redacté personalmente la frase interpretativa con unidades para alguien ajeno al curso (*"En el minuto 7, el tinto se enfría a razón de 2,51 °C por cada minuto"*), explicando el significado físico del signo negativo.

## Interacción 2: Comparación entre tasa por diferencias y derivada exacta (Pieza P4)
- **Prompt usado:** *"En el minuto 7, la tasa por diferencias ($\Delta T / \Delta t$) da $-2,50\text{ }^\circ\text{C/min}$ y la derivada da $-2,51\text{ }^\circ\text{C/min}$. ¿Cómo explico por qué coinciden casi igual?"*
- **Fragmento de la respuesta:** *"Coinciden casi por completo porque el paso entre mediciones consecutivas ($\Delta t = 1\text{ min}$) es pequeño en comparación con la escala de tiempo del enfriamiento y porque la curva exponencial es suave y sin cambios bruscos."*
- **Qué acepté, corregí o rechacé:**
  - **Acepté:** La explicación matemática basada en el tamaño del paso $h = 1$ y la suavidad de la función exponencial, incorporándola tanto en la Celda 3 del cuaderno como en la Decisión 5 de la bitácora grupal.
