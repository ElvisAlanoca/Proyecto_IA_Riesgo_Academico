# Sistema de Clasificación del Riesgo Académico utilizando K-Nearest Neighbors (KNN)

## Integrante
**Alanoca Chambilla Elvis Jheyson**

## Docente
**Dr. Condori Alejo Henry Ivan**

## Universidad
Universidad Nacional del Altiplano – Puno

## Facultad
FIMEES – Facultad de Ingeniería Mecánica Eléctrica, Electrónica y Sistemas

## Escuela Profesional
Ingeniería en Inteligencia Artificial y Ciencia de Datos

---

## Descripción del proyecto

El presente proyecto tiene como finalidad desarrollar un sistema de clasificación del riesgo académico de estudiantes mediante el algoritmo **K-Nearest Neighbors (KNN)**. Para ello se utilizó el conjunto de datos **Student Performance Dataset** de la UCI Machine Learning Repository.

El sistema permite clasificar a los estudiantes en tres categorías:

- Sin Riesgo
- Riesgo Medio
- Alto Riesgo

---

## Tecnologías utilizadas

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

---

## Estructura del proyecto

```
Proyecto_IA_Riesgo_Academico/
│
├── dataset/
├── modelos/
├── notebooks/
├── README.md
└── requirements.txt
```

---

## Dataset

El conjunto de datos empleado corresponde al **Student Performance Dataset**, disponible en la **UCI Machine Learning Repository**, el cual contiene información relacionada con el rendimiento académico de estudiantes.

---

## Resultados

Después de evaluar diferentes valores de **K**, el mejor desempeño se obtuvo con:

- **Algoritmo:** K-Nearest Neighbors (KNN)
- **K óptimo:** 11
- **Precisión:** 84.81 %

---

## Conclusión

Los resultados obtenidos demuestran que el algoritmo KNN puede utilizarse para clasificar el riesgo académico de estudiantes con un nivel de precisión aceptable, constituyendo una herramienta de apoyo para la toma de decisiones en el ámbito educativo.