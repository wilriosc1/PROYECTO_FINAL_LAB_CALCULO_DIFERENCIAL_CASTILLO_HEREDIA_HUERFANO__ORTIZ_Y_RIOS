# ¿Cómo se enfría un tinto? — Proyecto Final Cálculo Diferencial

- **Integrantes:** Castillo, Heredia, Huérfano, Ortiz y Ríos (UNAL Manizales, 2026-II).
- **Pregunta:** ¿Con qué rapidez se enfría un tinto recién servido en Manizales y en qué minuto exacto llega a la temperatura ideal para tomárselo?
- **Datos:** `datos/cotter_dataset.csv` (118 catadores reales para fijar la temperatura ideal en **62,8 °C**) y `datos/mediciones_tinto.csv` (serie simulada autorizada por el monitor de 0 a 25 min para Manizales).
- **Modelo elegido:** Ley de Enfriamiento de Newton $T(t) = 18 + 67e^{-0,055t}$ (descartamos la parábola porque después del minuto 30 predice que el café frío se calienta solo).
- **Respuesta:** En el minuto **7**, el tinto se enfría a **2,51 °C/min** y alcanza los **62,8 °C** ideales en el **minuto 7,3** (un poco después de los 4–5 minutos que habíamos estimado a mano).
