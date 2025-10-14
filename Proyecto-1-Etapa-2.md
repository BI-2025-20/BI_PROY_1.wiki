## Definiciones de reentrenamiento de modelos

**1. Reentrenamiento total desde cero**
- *Definición:* Consiste en entrenar nuevamente el modelo utilizando todo el conjunto de datos disponible, ignorando el modelo anterior.
- *Ventajas:* Permite aprovechar completamente los nuevos datos y corregir posibles sesgos del modelo original.
- *Desventajas:* Requiere más tiempo y recursos computacionales; puede perder conocimiento útil si los datos nuevos son pocos.

**2. Reentrenamiento incremental (fine-tuning)**
- *Definición:* Se parte del modelo previamente entrenado y se ajusta con los nuevos datos, manteniendo los parámetros aprendidos.
- *Ventajas:* Más eficiente en tiempo y recursos; conserva el conocimiento previo y se adapta a nuevas tendencias.
- *Desventajas:* Puede arrastrar errores o sesgos del modelo original; menos efectivo si los datos nuevos son muy diferentes.

**3. Reentrenamiento por transferencia (transfer learning)**
- *Definición:* Se utiliza un modelo preentrenado en una tarea similar y se adapta a la tarea específica con los nuevos datos.
- *Ventajas:* Útil cuando hay pocos datos; aprovecha conocimiento de modelos robustos entrenados en grandes corpus.
- *Desventajas:* Puede no ajustarse bien si la tarea o los datos son muy distintos; requiere modelos compatibles.

---

**Conclusión:**  
En este proyecto se implementa el **reentrenamiento total desde cero**, utilizando el conjunto de datos ampliado (original + datos nuevos + ejemplos generados por prompting). Esto permite que el modelo aproveche toda la información disponible y mejore su capacidad de clasificación, especialmente en la clase minoritaria ODS 1.

## Estrategia de enriquecimiento de datos mediante prompting

Para abordar el desbalance de clases, especialmente la clase minoritaria ODS 1 (Fin de la pobreza), se implementó una estrategia de enriquecimiento de datos utilizando prompting con IA (Aria de OperaGX).

**Justificación:**  
El prompting permite generar ejemplos adicionales relevantes y variados para la clase minoritaria, mejorando la representatividad y el desempeño del modelo en esa categoría.

**Pasos realizados:**
1. Se identificó que la clase ODS 1 tenía menos ejemplos en el dataset original y en las predicciones del modelo.
2. Se diseñaron prompts específicos para generar opiniones relacionadas con la temática de ODS 1.
3. Se validaron manualmente los ejemplos generados para asegurar su pertinencia y calidad.
4. Se agregaron 15 nuevos ejemplos al dataset, etiquetados como ODS 1.
5. Se verificó el balance de clases tras la inclusión de los nuevos ejemplos.

**Resultados:**  
La inclusión de estos ejemplos permitió equilibrar la clase minoritaria y mejorar las métricas de desempeño del modelo, como se observa en la sección de validación.

---

**Referencia concreta:**  
Los ejemplos generados por prompting están documentados en el bloque de código correspondiente y fueron agregados al DataFrame principal antes del reentrenamiento.

## Usuario/Rol y Conexión con el Proceso de Negocio

**Usuario/Rol:**  
El usuario principal de la aplicación es el **analista de datos** o el **responsable de gestión social** dentro de la organización. Este rol se encarga de analizar opiniones y comentarios recibidos para clasificarlos según los Objetivos de Desarrollo Sostenible (ODS).

**Importancia de la aplicación:**  
La aplicación es crucial para este rol porque automatiza la clasificación de textos, permitiendo identificar rápidamente temas relacionados con pobreza, salud y educación. Esto agiliza la toma de decisiones, la generación de reportes y la focalización de acciones sociales.

**Conexión con el proceso de negocio:**  
La clasificación automática de opiniones facilita el monitoreo de indicadores sociales y la evaluación de impacto de programas, optimizando recursos y mejorando la respuesta institucional.

---

## Preguntas clave

**1. ¿Para qué sirve la aplicación? (Utilidad)**
- Permite clasificar automáticamente textos en categorías ODS relevantes para la organización.
- Ayuda a identificar tendencias y necesidades sociales en tiempo real.
- Reduce el trabajo manual y el error humano en la categorización.

**2. ¿Cuáles son los riesgos?**
- El modelo puede cometer errores si recibe textos fuera del dominio o con lenguaje ambiguo.
- Si los datos de entrenamiento no son representativos, puede haber sesgos en la clasificación.
- Riesgo de sobreajuste si se reentrena con pocos datos nuevos o generados artificialmente.

**3. ¿Cuáles son los beneficios?**
- Ahorro de tiempo y recursos en el análisis de grandes volúmenes de opiniones.
- Mejora la precisión y consistencia en la clasificación de temas sociales.
- Facilita la toma de decisiones basada en datos y la priorización de acciones para los ODS.

---

**Referencia concreta al caso:**  
En este proyecto, la aplicación permitió aumentar la representación de la clase minoritaria (ODS 1: Fin de la pobreza) mediante técnicas de prompting y reentrenamiento, logrando métricas de desempeño superiores y una mejor utilidad para el analista de datos en la organización.

## Sección 5. Trabajo en equipo

### Roles y tareas realizadas

**Andres Molano**
- Rol: Líder de proyecto e Ingeniero de datos.
- Tareas realizadas:
    - Coordinación general del proyecto, definición de fechas y seguimiento de entregables.
    - Revisión y limpieza de los datos originales y nuevos.
    - Implementación y ajuste del proceso de vectorización TF-IDF.
    - Supervisión del reentrenamiento del modelo y análisis de métricas.
- Tiempo dedicado: 18 horas.
- Retos enfrentados:
    - Integrar correctamente los datos generados por prompting sin afectar la calidad.
    - Asegurar la representatividad de la clase minoritaria en el dataset.
- Soluciones:
    - Validación manual de ejemplos generados.
    - Pruebas iterativas de balanceo y reentrenamiento.

**Sebastian Ramirez**
- Rol: Ingeniero de software responsable del diseño y desarrollo de la aplicación y resultados.
- Tareas realizadas:
    - Diseño de la estructura de la aplicación y preparación del guion para el video explicativo.
    - Desarrollo de scripts para la automatización de la clasificación y generación de reportes.
    - Implementación de la exportación de modelos y vectorizadores con joblib.
    - Elaboración de la documentación y presentación de resultados.
- Tiempo dedicado: 17 horas.
- Retos enfrentados:
    - Integrar el modelo y el vectorizador en la aplicación de forma eficiente.
    - Explicar de manera clara los resultados y el funcionamiento del sistema.
- Soluciones:
    - Uso de pipelines de scikit-learn para simplificar la integración.
    - Redacción de guiones y documentación detallada.

### Distribución de puntos

- Sebastian Ramirez: 50 puntos
- Andres Molano: 50 puntos

La distribución es equitativa, reflejando el compromiso y la calidad de la contribución de ambos integrantes.

### Puntos a mejorar para la siguiente entrega

- Mejorar la comunicación y documentación interna para facilitar la integración de componentes.
- Realizar pruebas de usuario más exhaustivas en la aplicación final.
- Optimizar el proceso de generación de ejemplos para clases minoritarias.

---


### Roles y tareas realizadas

**Andres Molano**
- Rol: Líder de proyecto e Ingeniero de datos.
- Tareas realizadas:
    - Coordinación general del proyecto, definición de fechas y seguimiento de entregables.
    - Revisión y limpieza de los datos originales y nuevos.
    - Implementación y ajuste del proceso de vectorización TF-IDF.
    - Supervisión del reentrenamiento del modelo y análisis de métricas.
- Tiempo dedicado: 18 horas.
- Retos enfrentados:
    - Integrar correctamente los datos generados por prompting sin afectar la calidad.
    - Asegurar la representatividad de la clase minoritaria en el dataset.
- Soluciones:
    - Validación manual de ejemplos generados.
    - Pruebas iterativas de balanceo y reentrenamiento.

**Sebastian Ramirez**
- Rol: Ingeniero de software responsable del diseño y desarrollo de la aplicación y resultados.
- Tareas realizadas:
    - Diseño de la estructura de la aplicación y preparación del guion para el video explicativo.
    - Desarrollo de scripts para la automatización de la clasificación y generación de reportes.
    - Implementación de la exportación de modelos y vectorizadores con joblib.
    - Elaboración de la documentación y presentación de resultados.
- Tiempo dedicado: 17 horas.
- Retos enfrentados:
    - Integrar el modelo y el vectorizador en la aplicación de forma eficiente.
    - Explicar de manera clara los resultados y el funcionamiento del sistema.
- Soluciones:
    - Uso de pipelines de scikit-learn para simplificar la integración.
    - Redacción de guiones y documentación detallada.

### Distribución de puntos

- Sebastian Ramirez: 50 puntos
- Andres Molano: 50 puntos

La distribución es equitativa, reflejando el compromiso y la calidad de la contribución de ambos integrantes.

### Puntos a mejorar para la siguiente entrega

- Mejorar la comunicación y documentación interna para facilitar la integración de componentes.
- Realizar pruebas de usuario más exhaustivas en la aplicación final.
- Optimizar el proceso de generación de ejemplos para clases minoritarias.

video : https://youtu.be/3PBySW8Uf-c
---

video : https://youtu.be/3PBySW8Uf-c