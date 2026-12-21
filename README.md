# sprint7-final-project

# Análisis de uso de servicios móviles – ConnectaTel

Proyecto de análisis de datos sobre el comportamiento de uso (llamadas y mensajes) de los clientes de **ConnectaTel**, una empresa de telecomunicaciones con operaciones en México y Colombia. Incluye integración y limpieza de tres fuentes de datos, estadística descriptiva, detección de valores atípicos y segmentación de clientes.


---

## 1. Objetivo del proyecto

Entender cómo usan realmente los clientes los servicios móviles para optimizar la oferta comercial y mejorar la experiencia del usuario. El análisis busca responder:

- ¿Qué segmentos de clientes muestran mayor o menor uso de llamadas y mensajes?
- ¿Qué usuarios presentan valores atípicos que puedan indicar comportamientos inusuales, fraude o errores de registro?
- ¿Cómo varía el uso según la edad y el tipo de plan contratado?
- ¿Qué patrones pueden ayudar a diseñar mejores planes y optimizar la oferta?

---

## 2. Datasets utilizados

| Archivo | Descripción | Filas | Columnas principales |
|---|---|---|---|
| `plans.csv` | Catálogo de planes (precio, beneficios incluidos y costo por extra) | 2 | `plan_name`, `messages_included`, `gb_per_month`, `minutes_included`, `usd_monthly_pay`, `usd_per_gb`, `usd_per_message`, `usd_per_minute` |
| `users_latam.csv` | Información de los clientes | 4,000 | `user_id`, `first_name`, `last_name`, `age`, `city`, `reg_date`, `plan`, `churn_date` |
| `usage.csv` | Registro de actividad: llamadas (duración) y mensajes (longitud) | 40,000 | `id`, `user_id`, `type`, `date`, `duration`, `length` |

Los registros llegan hasta el año **2024**.


---

## 3. Etapas del análisis

1. **Carga y exploración:** lectura de los tres datasets, revisión de dimensiones y tipos de datos.
2. **Identificación de problemas de calidad:** conteo de nulos, detección de valores sentinel y revisión de fechas fuera de rango.
3. **Limpieza básica:**
   - `age`: el sentinel `-999` se reemplazó con la mediana.
   - `city`: el sentinel `"?"` se unificó con los nulos (565 registros sin ciudad, 14.1%).
   - `reg_date`: 40 fechas imposibles (año 2026) se marcaron como nulas.
   - `usage`: se eliminaron 28 filas inconsistentes (campo de duración o longitud que no correspondía al tipo de actividad). Los nulos restantes en `duration` y `length` son estructurales (dependen de `type`) y se conservan.
4. **Estadísticas por usuario:** agregación de `usage` por cliente (`cant_mensajes`, `cant_llamadas`, `cant_minutos_llamada`) y unión con `users` en el dataframe `user_profile`.
5. **Visualización y outliers:** histogramas por plan y boxplots; límites por el método IQR.
6. **Segmentación:** por nivel de uso (`Bajo uso`, `Uso medio`, `Alto uso`) y por edad (`Joven`, `Adulto`, `Adulto Mayor`).
7. **Insight ejecutivo:** conclusiones y recomendaciones comerciales.

### Reglas de segmentación

| Segmento | Regla |
|---|---|
| Bajo uso | llamadas < 5 **y** mensajes < 5 |
| Uso medio | llamadas < 10 **y** mensajes < 10 (y no es bajo uso) |
| Alto uso | el resto |
| Joven | edad < 30 |
| Adulto | 30 ≤ edad < 60 |
| Adulto Mayor | edad ≥ 60 |

---

## 4. Principales hallazgos

- **Uso medio** concentra a la mayoría de los clientes (73.6%), seguido de **Bajo uso** (19.5%) y **Alto uso** (6.9%).
- Por edad: **Adulto** 50.5%, **Adulto Mayor** 30.6% y **Joven** 19.0%. La edad se distribuye de forma casi uniforme entre 18 y 79 años.
- Los outliers son solo superiores: 96 usuarios en minutos de llamada (2.40%), 46 en mensajes (1.15%) y 30 en llamadas (0.75%). Se conservaron por ser plausibles de uso intenso.
- En los histogramas, los planes **Basico** y **Premium** tienen distribuciones de uso muy parecidas, por lo que la diferencia de precio entre planes no se refleja en un mayor consumo de llamadas y mensajes.

Las conclusiones completas y las recomendaciones están en el Paso 7 del notebook.

---

## 5. Cómo ejecutar el notebook

1. Obtén los tres CSV y verifica sus dimensiones: `plans` (2, 8), `users` (4000, 8) y `usage` (40000, 6).
2. Ejecuta las celdas **en orden**, de arriba hacia abajo. Varios pasos dependen de transformaciones anteriores (por ejemplo, `user_profile` se construye en el Paso 4 con los datos ya limpios).
3. Comprobaciones intermedias para confirmar que la ejecución es correcta:
   - Tras la limpieza de `usage`: **39,972** filas.
   - Nulos de `city` tras el Paso 3: **565**.
   - Fechas de registro fuera de rango marcadas como nulas: **40**.
   - Distribución de `plan`: 64.88% Basico y 35.12% Premium.
4. Si ejecutas el notebook en un entorno distinto, los resultados deben coincidir porque no hay componentes aleatorios.

---

## 6. Herramientas

- Python 3
- pandas
- numpy
- seaborn
- matplotlib
- Jupyter Notebook / Google Colab

El notebook se desarrolló con Python 3.9.

---


## 7. Autor

**<EDUARDO GERALDO FLORES MARTINEZ>** – [GitHub](https://github.com/eduardogfm) · 
