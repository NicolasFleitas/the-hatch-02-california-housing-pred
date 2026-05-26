# Predicción de Precios Residenciales en California mediante Modelos Lineales Regularizados

## 📊 Descripción del Proyecto

Este proyecto implementa modelos de regresión lineal regularizados (**Ridge** y **Lasso**) para predecir los precios promedio de viviendas en California. El análisis incluye exploración de datos, ingeniería de características y optimización de hiperparámetros mediante validación cruzada.

El proyecto utiliza el dataset de viviendas de California, que contiene información sobre bloques censales incluyendo ubicación geográfica, características demográficas y precios de viviendas.

## 🔗 Enlaces del Proyecto

- **Ejecución en Vivo en Kaggle:** [Linear Regression - California Housing](https://www.kaggle.com/code/nicolasfleitas/linear-regression-california-housing)
- **Perfil en Kaggle:** [Nicolas Fleitas](https://www.kaggle.com/nicolasfleitas)

## 📋 Estructura del Proyecto

```
02-california-housing-pred/
├── housing_predict.ipynb      # Notebook principal con análisis completo
├── housing.csv                # Dataset de viviendas de California
├── requirements.txt           # Dependencias del proyecto
└── README.md                  # Este archivo
```

## 🚀 Instalación y Configuración

### Requisitos Previos

- Python 3.7 o superior
- pip (gestor de paquetes de Python)
- Git (para control de versiones)

### Paso 1: Clonar el Repositorio

```bash
git clone <URL-del-repositorio>
cd the-hatch-02-california-housing-pred
```

### Paso 2: Crear un Entorno Virtual

Para aislar las dependencias del proyecto, crea un entorno virtual:

**En Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**En macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### Paso 3: Instalar Dependencias

Una vez activado el entorno virtual, instala las dependencias del proyecto:

```bash
pip install -r requirements.txt
```

### Paso 4: Instalar nbstripout (Colaboración)

Para colaborar sin conflictos de versiones de Jupyter Notebooks, instala `nbstripout`. Esta herramienta elimina automáticamente metadatos innecesarios de los notebooks:

```bash
pip install nbstripout
```

Luego, configura Git para usar nbstripout de forma automática:

```bash
# En el directorio del proyecto
nbstripout --install --attributes .gitattributes
```

Este comando crea un archivo `.gitattributes` que automáticamente limpia los notebooks antes de hacer commit, evitando conflictos de merge innecesarios.

## 📊 Contenido del Análisis

El notebook `housing_predict.ipynb` contiene:

### 1. **Importación y Carga de Datos**
   - Importación de librerías necesarias (pandas, numpy, sklearn, matplotlib, seaborn)
   - Carga del dataset y exploración inicial

### 2. **Análisis Exploratorio de Datos (EDA)**
   - Distribución de variables numéricas
   - Visualización geográfica de precios
   - Matriz de correlación

### 3. **Limpieza y Preprocesamiento**
   - Imputación de valores faltantes
   - Eliminación de outliers y anomalías
   - Validación de datos

### 4. **Ingeniería de Características**
   - Cálculo de distancias a centros económicos (Los Ángeles, San Francisco)
   - Creación de ratios (dormitorios/habitaciones, población/hogar)
   - Encoding de variables categóricas

### 5. **Preparación para Modelado**
   - Separación en conjuntos de entrenamiento y prueba (80-20)
   - Escalado de características usando StandardScaler

### 6. **Modelado y Entrenamiento**
   - Entrenamiento de modelos Ridge (L2) y Lasso (L1)
   - Optimización de hiperparámetros mediante RidgeCV y LassoCV

### 7. **Evaluación y Análisis**
   - Cálculo de RMSE y MAE
   - Análisis de importancia de características
   - Diagnóstico de sobreajuste y underfitting

## 📈 Resultados Principales

Tras optimizar los hiperparámetros mediante validación cruzada de 5 particiones:

| Modelo | Alpha Óptimo | RMSE Test | MAE Test |
|--------|--------------|-----------|----------|
| Ridge  | 100.0        | $57,225.71 | $42,261.47 |
| Lasso  | 100.0        | $57,249.49 | $42,255.12 |

**Modelo Seleccionado:** Ridge (L2) - Presentó un rendimiento marginalmente superior en la minimización de errores grandes.

## 🔍 Conclusiones

- Los modelos regularizados proporcionan predicciones útiles con un error absoluto medio de aproximadamente **$42,260**
- La regularización L2 (Ridge) supera ligeramente a L1 (Lasso) en este conjunto de datos
- El análisis revela un **underfitting sistemático**, causado por:
  - El nivel de agregación de datos (precios promedio de bloques censales, no propiedades individuales)
  - La naturaleza no lineal de la relación entre ubicación geográfica y precios

## 🛠️ Tecnologías Utilizadas

- **Python 3.x**
- **pandas** - Manipulación de datos
- **numpy** - Operaciones numéricas
- **scikit-learn** - Modelado y machine learning
- **matplotlib** y **seaborn** - Visualización de datos
- **Jupyter Notebook** - Entorno interactivo

## 📝 Notas de Colaboración

Al trabajar en equipo:
1. Asegúrate de que `nbstripout` está instalado y configurado (ver Paso 4)
2. Los notebooks se limpiarán automáticamente antes de hacer commit
3. Esto evita conflictos de merge causados por metadatos de Jupyter

## 📧 Contacto

Para consultas o sugerencias sobre el proyecto, visita mi perfil en [Kaggle](https://www.kaggle.com/nicolasfleitas).

---