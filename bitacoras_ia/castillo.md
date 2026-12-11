# Bitácora Individual de Uso de IA — Emanuel Castillo

**Proyecto:** Fenómeno 7 — ¿Cómo se enfría un tinto?

---

## Interacción 1: Limpieza de datos y definición del umbral ideal (Piezas P1 y P2)
- **Prompt usado:** *"Tengo el archivo `cotter_dataset.csv` con evaluaciones de café negro. ¿Cómo filtro en Python con pandas solo las filas donde la temperatura fue calificada como justa (`Temp == 3`) para sacar el promedio de `90Sec Temp`?"*
- **Fragmento de la respuesta:**
  ```python
  temperatura_justa = datos_cafe[datos_cafe["Temp"] == 3]
  temp_ideal = temperatura_justa["90Sec Temp"].mean()
  ```
  *"El resultado es aproximadamente 62,8 °C, que puedes usar como tu umbral óptimo de consumo."*
- **Qué acepté, corregí o rechacé:**
  - **Acepté:** El filtro directo con `pandas` porque es claro y fácil de verificar.
  - **Rechacé:** Una sugerencia inicial de la IA de hacer un remuestreo estadístico (*bootstrap* de 2.000 iteraciones) y centrado de medias por juez, ya que son técnicas avanzadas que no hemos visto en Cálculo Diferencial y no aportaban claridad al problema.
  - **Corregí:** Aclaré en `datos/FUENTES.md` que el valor de temperatura inicial \(T_0 = 85\text{ }^\circ\text{C}\) de nuestra serie simulada no salió de la columna `Pour Temp` de Cotter (que promedia \(69,8\text{ }^\circ\text{C}\)), sino del servido inmediato tras hervir agua en Manizales (~92,6 °C).

## Interacción 2: Simplificación del cuaderno para ejecución limpia (Piezas P1–P6)
- **Prompt usado:** *"Necesito organizar el código de `proyecto.ipynb` en español sencillo usando únicamente `polyfit`, `curve_fit` y `SymPy` como dice la guía del curso, y verificar que no existan valores ilegales en los dominios."*
- **Fragmento de la respuesta:**
  ```python
  ilegales = datos_tinto[(datos_tinto["minuto"] < 0) | (datos_tinto["temperatura_C"] < 18) | (datos_tinto["temperatura_C"] > 93)]
  ```
- **Qué acepté, corregí o rechacé:**
  - **Acepté:** La validación explícita de dominios ($t \ge 0$ y $18 \le T \le 93\text{ }^\circ\text{C}$) y los nombres de variables en español (`minutos`, `grados`, `taza1`).
  - **Corregí:** Ajusté las rutas de lectura de los archivos (`datos/cotter_dataset.csv` y `datos/mediciones_tinto.csv`) con un bloque `try/except` para que el cuaderno corra sin error tanto en Google Colab como al ejecutarlo directamente desde GitHub.
