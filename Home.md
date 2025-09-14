# 📊 Wiki del Proyecto – BI\_PROY\_1
## Bienvenida

Welcome to the **BI\_PROY\_1 wiki**.

Este proyecto tuvo como objetivo desarrollar modelos supervisados para la **categorización de opiniones** en relación con los Objetivos de Desarrollo Sostenible (ODS).

Se siguió una metodología colaborativa de trabajo en equipo, integrando la gestión de datos, analítica y negocio, y utilizando herramientas de aprendizaje automático para obtener resultados útiles y accionables para la organización.

Canvas de referencia:
*(Adaptación de OWNML MACHINE LEARNING CANVAS. \[CRISP-ML(Q). The ML Lifecycle Process])*

<img width="1080" height="684" alt="canvas" src="https://github.com/user-attachments/assets/ce4e3e30-aa4f-45d9-a8a6-d7a54bfdc25a" />  

---

## 📈 Resultados obtenidos

Se entrenaron y compararon tres modelos supervisados:

* **LinearSVC**
* **DecisionTreeClassifier**
* **Complement Naive Bayes**

El modelo seleccionado como mejor fue **LinearSVC**, ya que obtuvo el mayor puntaje de **f1-score macro ≈ 0.98** en validación cruzada.

### 📊 Métricas evaluadas

* **Precisión (Precision):** mide la exactitud de las predicciones positivas.
* **Recall (Cobertura):** mide qué tan bien se identifican los casos positivos.
* **F1-Score:** balance entre precisión y recall, métrica principal del proyecto.
* **Matriz de confusión:** usada para detectar los errores más frecuentes entre clases.

Esto significa que el modelo logra identificar correctamente la mayoría de las opiniones y asignarlas al ODS correspondiente, minimizando tanto los falsos positivos como los falsos negativos.

### ✅ Utilidad para la organización

Un alto **f1-score macro** indica que el modelo es confiable para **automatizar la clasificación de opiniones**, permitiendo a la organización analizar grandes volúmenes de texto y tomar decisiones informadas sobre el impacto y percepción de sus acciones en cada ODS.

---

## 🔤 Análisis de palabras y relación con ODS

El modelo utiliza un vectorizador **TF-IDF con stemming y stopwords en español**, lo que permite identificar las palabras más relevantes para cada ODS.

Ejemplos de palabras clave identificadas:

* **ODS 1 (Fin de la pobreza):** *pobreza, acceso, servicios*.
* **ODS 3 (Salud y bienestar):** *salud, bienestar, atención*.
* **ODS 4 (Educación de calidad):** *educación, calidad, formación*.

### 📌 Estrategias derivadas

* **Monitoreo temático:** las palabras más frecuentes ayudan a identificar tendencias, preocupaciones y oportunidades.
* **Comunicación focalizada:** usar las palabras clave para campañas alineadas con las preocupaciones reales de la población.
* **Priorización de intervenciones:** detectar necesidades no cubiertas para orientar recursos y acciones en esos temas.

### Justificación

Este análisis no solo clasifica opiniones, sino que permite entender el **“por qué” detrás de cada asignación**, facilitando el diseño de **estrategias más efectivas** para el cumplimiento de los ODS.

---

## 📂 Datos de prueba

En la carpeta **`/data`** del repositorio se encuentra el archivo:

* **`labeled_test_data.xlsx`**

Este archivo contiene los datos de prueba originales más una columna adicional con la etiqueta asignada por el modelo seleccionado (**LinearSVC**).

👉 Este dataset fue usado para calcular el **f1-score final** y comparar resultados entre grupos.

---

## 🎥 Video explicativo

Se entrega un video de máximo **5 minutos** que incluye:

* Explicación del proyecto, metodología y resultados.
* Justificación del modelo seleccionado.
* Retos enfrentados y cómo fueron resueltos.
* Uso que el grupo dio a **ChatGPT** como apoyo en el proceso.

---

## 👥 Roles y tareas del grupo

El trabajo se realizó de forma colaborativa, con roles asignados y reuniones de planeación, ideación, seguimiento y finalización.

### Roles y tareas de los integrantes

* **Adrián Velásquez** (Líder de proyecto y líder de analítica):
  Coordinó la planeación, definió entregables y lideró la reunión de lanzamiento.
  Consolidó la entrega final y gestionó los modelos analíticos, evaluando métricas y seleccionando el mejor modelo.
  ⏱ Dedicó \~20 horas.
  🔎 Algoritmo trabajado: **LinearSVM**.

* **Andrés Molano** (Líder de datos):
  Gestionó los datos, aplicó transformaciones de texto (tokenización, stopwords, lematización) y garantizó disponibilidad de datasets procesados.
  ⏱ Dedicó \~8 horas.
  🔎 Algoritmo trabajado: **Naive Bayes**.

* **Sebastián Ramírez** (Líder de negocio):
  Aseguró la alineación con los objetivos del UNFPA y la Agenda 2030.
  Redactó los apartados de impacto esperado y propuso estrategias de uso de resultados.
  ⏱ Dedicó \~12 horas.
  🔎 Algoritmo trabajado: **DecisionTreeClassifier**.

---

## 🚧 Retos enfrentados

* **Desbalance de clases (ODS):** resuelto con preprocesamiento y selección de métricas robustas (f1-score).
* **Selección de algoritmos comparables:** se discutió y acordó en reuniones de seguimiento.
* **Documentación y justificación:** se apoyó con ChatGPT para entender conceptos, generar ejemplos de código y comparar enfoques de modelado.

---

## 📊 Distribución de puntos (100 en total)

* Adrián Velásquez → 40 puntos (mayor carga de liderazgo y analítica).
* Andrés Molano → 30 puntos.
* Sebastián Ramírez → 30 puntos.

---

## 🔄 Puntos a mejorar

* Mejorar la documentación del preprocesamiento y justificación de algoritmos.
* Incrementar la frecuencia de reuniones cortas de seguimiento para garantizar avances balanceados.

---

✅ Con esta wiki, la organización puede comprender los resultados del proyecto, el aporte de los modelos al negocio, la relación con los ODS, los datos de prueba, la evidencia de roles y tareas del grupo, así como las estrategias para mejorar en futuras entregas.

---

¿Quieres que te deje también una **plantilla tipo guion para el video de 5 minutos** (en bullets con qué decir en cada parte) para que ustedes solo la lean y graben?
