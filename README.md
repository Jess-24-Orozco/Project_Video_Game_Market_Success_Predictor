# Project_Video_Game_Market_Success_Predictor
Este proyecto identifica patrones de éxito en la industria de videojuegos utilizando datos históricos hasta 2016 para planificar campañas publicitarias en 2017. A través de un análisis estadístico avanzado y pruebas de hipótesis, se evalúa el impacto de las plataformas, géneros y reseñas de expertos en las ventas globales y regionales. Este proyecto identifica patrones de éxito en la industria de videojuegos utilizando datos históricos hasta 2016 para planificar campañas publicitarias en 2017. A través de un análisis estadístico avanzado y pruebas de hipótesis, se evalúa el impacto de las plataformas, géneros y reseñas de expertos en las ventas globales y regionales.

##1. Descripción del Problema (Éxito Comercial)
El objetivo de este proyecto es identificar los patrones que determinan si un videojuego tendrá éxito comercial o no. Trabajando con datos históricos hasta 2016, el análisis busca detectar proyectos prometedores y planificar campañas publicitarias efectivas para el año 2017. El desafío principal consiste en entender cómo las plataformas, los géneros y las reseñas de críticos/usuarios influyen en las ventas globales y regionales.

##2. Qué datos usaste
Se utilizó un dataset de fuentes abiertas con información detallada de videojuegos lanzados hasta 2016:
* **Variables de Identificación:** Nombre, Plataforma, Año de Lanzamiento y Género.
* **Datos de Ventas:** Desglosados por regiones (Norteamérica - NA, Europa - EU, Japón - JP) y otras regiones.
* **Métricas de Calidad:** Puntuación de críticos (`Critic_Score`), puntuación de usuarios (`User_Score`) y clasificación ESRB (`Rating`).
* **Ventas Totales:** Variable calculada durante la fase de preparación de datos para analizar el rendimiento global.

##3. Qué metodología aplicaste
A diferencia de un modelo de clasificación puro, este proyecto se basó en un **Análisis Estadístico Avanzado y Pruebas de Hipótesis**:
* **Análisis de Ciclo de Vida:** Identificación del tiempo promedio de vigencia de las consolas para determinar el periodo relevante de análisis (2011-2016).
* **Análisis Exploratorio de Datos (EDA):** Uso de diagramas de caja (*boxplots*) para comparar la rentabilidad entre plataformas y gráficos de dispersión para medir la correlación entre reseñas y ventas.
* **Pruebas de Hipótesis Estadísticas:** Se aplicó la **Prueba t de Student** para muestras independientes para comparar:
    * Calificaciones promedio entre plataformas (Xbox One vs. PC).
    * Calificaciones promedio entre géneros (Acción vs. Deportes).

##4. Métricas Principales y Resultados
* **Correlación:** Se analizó el coeficiente de correlación para entender la influencia de los críticos sobre las ventas (siendo esta más fuerte que la de los usuarios).
* **Participación de Mercado (Market Share):** Determinación de las 5 plataformas principales por región.
* **Nivel de Significancia ($\alpha$):** Se utilizó un umbral de **0.05** para las pruebas de hipótesis, permitiendo validar estadísticamente las diferencias de comportamiento de los usuarios.

##5. Conclusión
En base al análisis realizado, se determinaron los siguientes puntos estratégicos para 2017:
1.  **Plataformas Líderes:** Las plataformas de nueva generación (PS4 y Xbox One) son las apuestas más rentables.
2.  **Diferencias Regionales:** Las campañas en Japón deben centrarse en portátiles y RPGs, mientras que en Occidente predominan las consolas de sobremesa y el género Shooter/Acción.
3.  **Impacto de Críticos:** Las puntuaciones de expertos son un mejor predictor de ventas que las de los usuarios, sugiriendo priorizar la prensa especializada en el marketing.
