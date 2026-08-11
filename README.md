# Análisis de Segmentación de Clientes

Análisis exploratorio, limpieza y segmentación de la base de clientes de ConnectaTel, una empresa de telecomunicaciones en Latinoamérica, a partir de sus datos de altas y de uso real del servicio durante el primer semestre de 2024.

---

Objetivo

Construir un perfil estadístico del cliente de ConnectaTel a partir de su comportamiento real de uso (llamadas y mensajes), detectar problemas de calidad de datos, identificar comportamientos atípicos y crear segmentos de clientes por nivel de uso y por edad, con el fin de detectar oportunidades de negocio y evaluar si la oferta de planes actual está bien dimensionada.

---

Datasets utilizados

| Archivo | Filas | Columnas | Contenido |
|---|---|---|---|
| `plans.csv` | 2 | 8 | Catálogo de planes: precio mensual, mensajes/minutos/GB incluidos y tarifas por excedente. |
| `users.csv` | 4 000 | 9 | Clientes: `user_id`, nombre, `age`, `city`, `reg_date`, `plan`, `churn_date`. |
| `usage.csv` | 40 000 | 7 | Eventos de uso: `type` (`call`/`text`), `date`, `duration` (minutos) y `length` (caracteres). |

Cobertura temporal: las altas (`reg_date`) van de 2022 a 2024; el uso (`date`) cubre únicamente del 1-ene-2024 al 30-jun-2024 (6 meses).


---

Etapas del análisis

1. **Carga y exploración inicial** — estructura, tipos de datos y vista previa de los tres datasets.
2. **Identificación de problemas de calidad** — conteo y proporción de nulos, detección de sentinels en columnas numéricas y categóricas, y validación de rangos de fecha.
3. **Limpieza básica** — corrección de sentinels (`-999` en `age`, `"?"` en `city`), marcado de fechas imposibles y verificación formal de que los nulos de `duration`/`length` son MAR (Missing At Random) explicados por `type`.
4. **Agregación de uso por usuario** — construcción de `cant_mensajes`, `cant_llamadas` y `cant_minutos_llamada`, y combinación con `users` para formar `user_profile`.
5. **Visualización de distribuciones y outliers** — histogramas por plan (normalizados por densidad) y boxplots + método IQR.
6. **Segmentación de clientes** — por nivel de uso (`Bajo uso`, `Uso medio`, `Alto uso`) y por grupo de edad (`Joven`, `Adulto`, `Adulto Mayor`).
7. **Resumen ejecutivo** — cruce del uso real contra la economía de los planes (`plans.csv`), análisis de churn y recomendaciones de negocio.
8. **Entrega** — versionado en GitHub con este README.

---

Problemas de calidad de datos encontrados

| Problema | Magnitud | Tratamiento |
|---|---|---|
| Sentinel **`-999`** en `age` | 55 filas (**1.38 %**) | Imputado con la mediana (48 años). Distorsionaba gravemente los estadísticos: con el sentinel la desviación estándar de la edad era 123.23 y la media 33.74; tras la corrección, 17.69 y 48.14. |
| Sentinel **`"?"`** en `city` | 96 filas (**2.40 %**) | Convertido a `pd.NA`. Sumado a los 469 nulos previos (11.73 %), deja 565 clientes (14.13 %) sin ciudad. |
| **`reg_date` en 2026** (posterior al cierre de datos) | 40 filas (**1.00 %**) | Marcadas como `NaT`. |
| Nulos en **`duration`** | 22 076 (**55.19 %**) | **No es un error:** faltan en `type == 'text'` (99.93 %). Se dejan como nulos. |
| Nulos en **`length`** | 17 896 (**44.74 %**) | Ídem, faltan en `type == 'call'`. Se dejan como nulos. |
| Contaminación cruzada: `text` con `duration` / `call` con `length` | 16 + 12 filas (**0.07 %**) | Los minutos se agregan solo sobre `type == 'call'`. |
| Nulos en **`usage.date`** | 50 filas (**0.125 %**) | Se dejan como `NaT`; no afectan la agregación por usuario. |
| **1 usuario sin registros de uso** (`user_id` 11082) | 1 fila | Rellenado con 0 tras el merge. |

---

Hallazgos principales

- **La base es madura y homogénea.** Mediana de edad 48 años; la distribución es prácticamente uniforme entre 18 y 79 (asimetría 0.047). Adultos 50.45 %, Adultos Mayores 30.55 %, Jóvenes 19.00 %.
- **La edad no explica el uso.** Las correlaciones entre `age` y las tres métricas de consumo son -0.009, 0.013 y -0.001 — indistinguibles de cero.
- **El plan tampoco explica el uso.** Basico promedia 5.53 mensajes / 4.45 llamadas / 22.57 min; Premium, 5.52 / 4.52 / 23.31. Un cliente que paga USD 25 se comporta igual que uno que paga USD 12.
- **Los planes están sobredimensionados.** El cliente Basico mediano consume 0.83 % de sus mensajes incluidos y 3.25 % de sus minutos; el Premium mediano, 0.17 % y 0.56 %. Ningún cliente (0 de 4 000) excede su tope, por lo que el ingreso por excedentes es USD 0.
- **Segmentos por uso:** Uso medio **2 943 (73.58 %)**, Bajo uso 779 (19.48 %), Alto uso 278 (6.95 %).
- **Outliers solo en minutos:** **96 clientes (2.40 %)** por encima de 61.32 min, con máximo de 155.69. Consumen 81.46 min de media contra 21.39 del resto (3.8×)**, el 64 % está en el plan Basico y se dan de baja al 15.62 % frente al 11.65 % general. `age` no tiene outliers.
- **Churn: 466 bajas (11.65 %)** = **USD 7 776 de MRR** = **USD 93 312 anualizados**. Es mayor en Premium (11.96 %) que en Basico (11.48 %) y máximo en CDMX (14.38 %) frente a GDL (8.67 %).

---

Limitaciones del análisis

1. La densidad de eventos es baja: 1.67 eventos por usuario al mes. Las comparaciones relativas entre segmentos son válidas, pero los niveles absolutos de consumo no deben tomarse literalmente — la conclusión "nadie agota su plan" debe confirmarse contra el log completo antes de mover precios.
2. Solo hay 6 meses de uso (ene–jun 2024): no se puede evaluar estacionalidad ni tendencia.
3. No se registra consumo de datos móviles, aunque `plans.csv` vende 5 GB vs. 20 GB — el diferencial de 4× que probablemente justifica el precio de Premium está sin medir.
4. `churn_date` no se cruzó con la antigüedad del cliente; un análisis de supervivencia por cohorte de `reg_date` daría una lectura más precisa de la fuga.

---

Cómo ejecutar el notebook

1. Clona este repositorio:
   ```bash
   git clone https://github.com/tu-usuario/tu-repo.git
   cd tu-repo
   ```
2. Instala las librerías necesarias:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
3. Abre `S7 ConnectaTel - LOM - checked.ipynb` en Jupyter local o en [Google Colab](https://colab.research.google.com).
4. Coloca `plans.csv`, `users.csv` y `usage.csv` en la misma carpeta que el notebook. El notebook los carga con rutas relativas:
   ```python
   plans = pd.read_csv('plans.csv', index_col=0)
   users = pd.read_csv('users.csv', index_col=0)
   usage = pd.read_csv('usage.csv', index_col=0)
   ```
   > Si trabajas en Colab, súbelos con el panel de archivos o monta tu Google Drive y ajusta la ruta.
5. Ejecuta las celdas **en orden, de arriba hacia abajo** (`Kernel → Restart & Run All`).

Entorno verificado: Python 3.10 · pandas 2.3.3 · numpy · seaborn 0.13.2 · matplotlib 3.10.9. El notebook se ejecuta completo sin errores ni advertencias.

---

Guía de reproducción

- El notebook está organizado en pasos secuenciales (Paso 1 a Paso 8); cada paso depende de que el anterior se haya ejecutado correctamente. No se pueden ejecutar celdas sueltas.
- Dependencias críticas entre pasos:
  - `user_profile` (Paso 4) es la base de todas las secciones de visualización, outliers y segmentación. Si se omite, los Pasos 5, 6 y 7 fallan.
  - El `fillna(0)` sobre las columnas de uso en el Paso 4 es necesario, no cosmético: sin él, el usuario sin registros de uso quedaría clasificado como "Alto uso" en el Paso 6, porque `NaN < 5` evalúa `False`.
- Sobre los histogramas por plan: se grafican con `stat='density'` y `common_norm=False`. Con conteos absolutos, Basico siempre se ve más alto por el desbalance *65/35 de la base, lo que lleva a concluir erróneamente que un plan "usa más" el servicio. Normalizando por densidad se compara la forma de las distribuciones y se ve que son equivalentes.
- Sobre los minutos: `cant_minutos_llamada` agrega `duration` solo de las filas `type == 'call'`. Agregar la columna completa infla el total con los minutos de 16 registros de texto contaminados.
- Sobre la escala temporal: las métricas de uso son acumulados de 6 meses. Para compararlas con los topes de `plans.csv`, que son mensuales, hay que dividir entre 6 (constante `MESES` en el Paso 7).
- Los porcentajes y conclusiones escritos en las celdas Markdown corresponden *a este dataset específico; si se usan otros datos, deben recalcularse.

---

Estructura del repositorio

```
.
├── S7 ConnectaTel - LOM - Rev 01.ipynb    # Notebook con el análisis completo y ejecutado
├── plans.csv                              # Catálogo de planes
├── users.csv                              # Clientes
├── usage.csv                              # Eventos de uso
└── README-Rev01.md                        # Este archivo
```

---

Repositorio

https://github.com/lauravirtualpro/sprint7-final-project.git
