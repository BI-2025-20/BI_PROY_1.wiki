Welcome to the BI_PROY_1 wiki!

Canvas: (Adaptación de OWNML
MACHINE LEARNING CANVAS. [CRISP-ML(Q). The ML Lifecycle Process])

<img width="1080" height="684" alt="image" src="https://github.com/user-attachments/assets/ce4e3e30-aa4f-45d9-a8a6-d7a54bfdc25a" />


Resultados:


# En conclusión:
En este proyecto se entrenaron y compararon tres modelos supervisados para la categorización de opiniones según los ODS 1 (Fin de la pobreza), 3 (Salud y bienestar) y 4 (Educación de calidad):

**LinearSVC**

**DecisionTreeClassifier**

**Complement Naive Bayes**

El modelo seleccionado como mejor fue LinearSVC, ya que obtuvo el mayor puntaje de f1-score macro durante la validación cruzada (aproximadamente 0.98).
Las métricas de calidad evaluadas fueron: precisión, recall y f1-score para cada clase, además del promedio macro.
Esto significa que el modelo logra identificar correctamente la mayoría de las opiniones y asignarlas al ODS correspondiente, minimizando tanto los falsos positivos como los falsos negativos.

**¿Por qué es útil para la organización?**
Un alto f1-score indica que el modelo es confiable para automatizar la clasificación de opiniones, permitiendo a la organización analizar grandes volúmenes de texto y tomar decisiones informadas sobre el impacto y percepción de sus acciones en cada ODS.

Como se habia mencionado El modelo utiliza un vectorizador TF-IDF con stemming y stopwords en español, lo que permite identificar las palabras más relevantes para cada ODS.
Por ejemplo, palabras como “pobreza”, “salud”, “educación”, “acceso”, “servicios”, “calidad”, “bienestar”, etc., fueron seleccionadas como importantes.



### Estrategias :

**Monitoreo Temático**: Analizar las palabras más frecuentes y relevantes para cada ODS permite identificar tendencias, preocupaciones y oportunidades de mejora en la percepción pública.

**Comunicación Focalizada**: Utilizar las palabras clave identificadas para diseñar campañas de comunicación más efectivas y alineadas con las preocupaciones reales de la población.

**Priorización de Intervenciones**: Si se detectan palabras asociadas a necesidades no cubiertas o problemáticas recurrentes, la organización puede priorizar acciones en esos temas.


### Justificación:
Esta información es útil porque permite a la organización entender no solo la clasificación, sino también el “porqué” detrás de cada asignación, facilitando la toma de decisiones basada en datos y el diseño de estrategias más efectivas.

Video explicando proyecto y resultados.