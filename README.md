# ConnectaTel — Análisis de Uso, Valores Atípicos y Segmentación de Clientes (LATAM)

Análisis exploratorio y estadístico del comportamiento de clientes de **ConnectaTel** en **México** y **Colombia** con información registrada hasta **2024**, enfocado en entender el uso real de llamadas y mensajes, detectar valores atípicos y definir segmentos accionables para la oferta comercial y la retención.

## Objetivo del proyecto

Evaluar cómo los clientes de **ConnectaTel** utilizan los servicios móviles (`call` y `text`), identificar diferencias entre los planes **Basico** y **Premium**, detectar valores extremos o inconsistencias en los datos y construir segmentaciones por nivel de uso y edad que respalden decisiones de producto y estrategia comercial.

## Datasets utilizados

- **`plans.csv`** (2 filas, 8 columnas): catálogo de planes (`Basico` y `Premium`) con tarifas mensuales, minutos y mensajes incluidos, gigabytes mensuales y costos por excedentes.
- **`users_latam.csv`** (4,000 filas, 8 columnas): información demográfica y de suscripción de los usuarios (`user_id`, nombre, apellido, `age`, `city`, `reg_date`, `plan` y `churn_date`).
- **`usage.csv`** (40,000 filas, 6 columnas): registro detallado de eventos de uso (`id`, `user_id`, `type`, `date`, `duration` para llamadas y `length` para mensajes).

## Etapas del análisis realizadas

1. **Carga y exploración inicial:** revisión de dimensiones (`.shape`), estructura y tipos de datos (`.info()`) y primeras filas (`.head()`) de `plans`, `users` y `usage`.
2. **Calidad y limpieza de datos:** cuantificación y proporción de valores nulos, detección de valores centinela (`-999` en `age`, `?` en `city`) y fechas fuera de rango frente a **2024**, estandarización de fechas a `datetime` y verificación del patrón `MAR` en `duration` y `length` según `type`.
3. **Limpieza básica y agregación por usuario:** corrección de sentinels y fechas imposibles, agregación de actividad por `user_id` (`cant_mensajes`, `cant_llamadas`, `cant_minutos_llamada`) y cruce con el perfil de cada cliente (`user_profile`).
4. **Estadísticas descriptivas, distribuciones y outliers:** análisis de medidas de tendencia central, dispersión y distribución porcentual de `plan`, histogramas comparativos entre `Basico` y `Premium`, y detección de valores atípicos mediante *boxplots* y el método **IQR**.
5. **Segmentación y conclusiones para stakeholders:** creación de los segmentos `grupo_uso` (`Bajo uso`, `Uso medio`, `Alto uso`) y `grupo_edad` (`Joven`, `Adulto`, `Adulto Mayor`), visualización de su distribución y síntesis de recomendaciones comerciales y de calidad de datos.

## Cómo ejecutar el notebook y reproducir el análisis

1. Clona o descarga este repositorio en tu equipo y asegúrate de contar con Python 3 y las librerías `pandas`, `numpy`, `matplotlib` y `seaborn`.
2. Coloca los archivos `plans.csv`, `users_latam.csv` y `usage.csv` en la ruta `/datasets/` (o actualiza la ruta de carga en la celda inicial si los guardas en otra carpeta local).
3. Abre el Jupyter Notebook en JupyterLab o Jupyter Notebook y ejecuta las celdas en orden secuencial de arriba hacia abajo (`Run All` o celda por celda con `Shift + Enter`).
