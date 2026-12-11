# Bitácora Individual de Uso de IA — Heredia

**Proyecto:** Fenómeno 7 — ¿Cómo se enfría un tinto? 

---

## Interacción 1: Verificación de dominios y consistencia de la serie del tinto (Piezas P1 y P2)
- **Prompt usado:** *"Estamos trabajando con la serie simulada del enfriamiento de un tinto en Manizales (`mediciones_tinto.csv`, Corrida 1 con ambiente a 18 °C y Corrida 2 a 20 °C). ¿Qué condiciones físicas debo revisar para asegurarme de que no haya datos ilegales?"*
- **Fragmento de la respuesta:** *"Debes comprobar tres reglas: que el tiempo no sea negativo ($t \ge 0$), que la temperatura nunca caiga por debajo de la temperatura ambiente ($T \ge T_{amb}$) y que la temperatura sea estrictamente decreciente minuto a minuto."*
- **Qué acepté, corregí o rechacé:**
  - **Acepté:** Las tres condiciones físicas de dominio para programar el filtro de verificación en la Celda 1 de `proyecto.ipynb`.
  - **Corregí:** Redacté con mis propias palabras en `datos/FUENTES.md` la justificación de las temperaturas ambiente ($18\text{ }^\circ\text{C}$ y $20\text{ }^\circ\text{C}$) para Manizales y dejé constancia de la autorización verbal del monitor Juan Miguel Galeano.
  - **Rechacé:** Agregar ruido aleatorio adicional a los datos ya congelados, para mantener la reproducibilidad exacta de las dos corridas.

## Interacción 2: Confrontación contra las predicciones hechas a mano (Pieza P6)
- **Prompt usado:** *"¿Cómo redacto de forma clara la comparación entre nuestras gráficas dibujadas a mano en la Semana 1 (donde estimamos que el tinto estaría listo entre 4 y 5 minutos) y el resultado del modelo (7,3 minutos)?"*
- **Fragmento de la respuesta:** *"Destaca que acertaron en la forma cualitativa de la curva (caída rápida al inicio y frenado asintótico hacia el ambiente) y en el signo negativo de la derivada, pero subestimaron el tiempo porque el tinto arranca muy caliente a 85 °C."*
- **Qué acepté, corregí o rechacé:**
  - **Acepté:** La estructura de comparar primero la forma de las curvas y luego el valor numérico del tiempo ideal.
  - **Corregí:** Añadí explícitamente que cambiar el recipiente (por ejemplo, medir con termómetro real en un termo o vaso de cartón) modificaría la constante $k$ y desplazaría ese tiempo.
