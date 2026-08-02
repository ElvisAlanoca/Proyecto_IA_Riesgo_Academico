# Sistema de Clasificación del Riesgo Académico utilizando K-Nearest Neighbors (KNN)

## Integrante
Alanoca Chambilla Elvis Jheyson

**Código:** 261061

## Docente
Dr. Condori Alejo Henry Iven

## Universidad
Universidad Nacional del Altiplano – Puno

## Facultad
FIMEES – Facultad de Ingeniería Mecánica Eléctrica, Electrónica y Sistemas

## Escuela Profesional
Ingeniería en Inteligencia Artificial y Ciencia de Datos

---

# Descripción del proyecto

El presente proyecto tiene como finalidad desarrollar un sistema de clasificación del riesgo académico de estudiantes mediante el algoritmo K-Nearest Neighbors (KNN). Para ello se utilizó el conjunto de datos Student Performance Dataset de la UCI Machine Learning Repository.

El sistema permite clasificar a los estudiantes en tres categorías:

- Sin Riesgo
- Riesgo Medio
- Alto Riesgo

---

# Tecnologías utilizadas

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

---

# Estructura del proyecto

```
Proyecto_IA_Riesgo_Academico/
│
├── dataset/
├── modelos/
├── notebooks/
│   └── EDA.ipynb
├── README.md
└── requirements.txt
```

---

# Dataset

El conjunto de datos empleado corresponde al Student Performance Dataset, disponible en la UCI Machine Learning Repository, el cual contiene información relacionada con el rendimiento académico de estudiantes.

---

# Resultados

Después de evaluar diferentes valores de K, el mejor desempeño se obtuvo con:

- Algoritmo: K-Nearest Neighbors (KNN)
- K óptimo: 11
- Precisión: 84.81 %

---

# Cómo ejecutar el proyecto

## Requisitos

- Python 3.12 o superior
- Jupyter Notebook

## Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/ElvisAlanoca/Proyecto_IA_Riesgo_Academico.git
```

### 2. Entrar a la carpeta

```bash
cd Proyecto_IA_Riesgo_Academico
```

### 3. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 4. Abrir el notebook

Abrir el archivo:

```
notebooks/EDA.ipynb
```

### 5. Ejecutar el proyecto

Seleccionar **Run All** para ejecutar todas las celdas del notebook.

Al finalizar se generarán automáticamente:

- Preprocesamiento de datos.
- Entrenamiento del modelo KNN.
- Búsqueda del valor óptimo de K.
- Matriz de confusión.
- Métricas de evaluación.
- Precisión aproximada de **84.81 %**, correspondiente a los resultados presentados en el informe.

---

# Conclusión

Los resultados obtenidos demuestran que el algoritmo KNN puede utilizarse para clasificar el riesgo académico de estudiantes con un nivel de precisión aceptable, constituyendo una herramienta de apoyo para la toma de decisiones en el ámbito educativo.