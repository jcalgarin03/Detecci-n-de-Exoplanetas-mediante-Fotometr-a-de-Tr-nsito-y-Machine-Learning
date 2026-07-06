Detección de Exoplanetas mediante Fotometría de Tránsito y Machine Learning

Este proyecto implementa un modelo computacional para clasificar señales astronómicas capturadas por el Telescopio Espacial Kepler, diferenciando entre exoplanetas reales y falsos positivos (como sistemas estelares binarios).
El Problema Físico: 

La detección se basa en el método de tránsito. Cuando un planeta cruza frente a su estrella anfitriona, se produce una disminución periódica en el flujo luminoso (‭$F$‬). La caída fraccional en la luz está directamente relacionada con el radio del planeta (‭$R_p$‬) y el radio de la estrella (‭$R_s$‬):
$$ \frac{\Delta F}{F} = \left( \frac{R_p}{R_s} \right)^2 $$
El desafío computacional radica en aislar estas señales genuinas del ruido instrumental y de fenómenos astrofísicos que imitan este comportamiento.
Arquitectura del Proyecto
	1.	Limpieza de Datos: Procesamiento de la base de datos Kepler Exoplanet Search Results, filtrando observaciones incompletas y aislando variables geométricas clave (período orbital, profundidad del tránsito, radios estelares y planetarios).
	2.	Análisis Exploratorio (EDA): Visualización en escala logarítmica de la relación entre el período orbital y el radio planetario, revelando la frontera física donde los falsos positivos (radios desproporcionados) divergen de los candidatos a planetas.
	3.	Modelación Computacional: Entrenamiento de un algoritmo de Random Forest para la clasificación multiclase.
Resultados del Modelo Base

El modelo clasificador inicial logra identificar los "Falsos Positivos" con un alto nivel de precisión (Recall del 80%). Físicamente, el algoritmo aprendió a descartar anomalías basándose en desviaciones geométricas imposibles para un cuerpo planetario.
Tecnologías Utilizadas
•	Python (Pandas, NumPy)
•	Machine Learning (Scikit-Learn)
•	Visualización de Datos (Matplotlib, Seaborn)
