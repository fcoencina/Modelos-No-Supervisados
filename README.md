# IPD-440 Machine Learning - Tarea 1: Modelos No Supervisados

## 📋 Descripción del Proyecto

Este proyecto implementa un sistema de clustering no supervisado para la agrupación y clasificación de sonidos de aves, específicamente orientado a la identificación de llamados del ave Capuchino en entornos ruidosos de bosque.

### 🎯 Objetivo

Comparar modelos de aprendizaje no supervisado para la agrupación de sonidos utilizando características espectrales del audio y técnicas de reducción de dimensionalidad.

## 📁 Estructura del Dataset

```
dataset/
├── Audios/                    # Clips individuales (una clase por archivo)
│   ├── 01.wav
│   ├── 02.wav
│   └── ...
└── Forest_Recordings/         # Clips con múltiples clases mezcladas
    ├── recording_01.mp3
    ├── recording_02.mp3
    └── ...
```

**Fuente**: [Kaggle Dataset - IPD440 T1 ML 2025](https://www.kaggle.com/datasets/isidoraubilla/ipd440-t1-ml-2025)

## 🔬 Metodología

### 1. Extracción de Características Espectrales (22 features)

- **MFCCs (Mel-Frequency Cepstral Coefficients)**: 13 coeficientes + estadísticas
- **Características Espectrales**:
  - Centroide Espectral (media y varianza)
  - Rolloff Espectral (media y varianza)
  - Flatness Espectral (media y varianza)
  - Zero Crossing Rate (media y varianza)
- **Características Temporales**: RMS Energy, Tempo
- **Características de Crominancia**: 12 coeficientes cromáticos

### 2. Reducción de Dimensionalidad

#### Filtro por Correlación
- Análisis de matriz de correlación
- Eliminación de features con correlación > 70%
- Reducción de 22 → ~17 características

#### UMAP (Uniform Manifold Approximation and Projection)
- Reducción no lineal de ~17 → 10 dimensiones
- Preservación de estructura local y global
- Parámetros: `n_components=10, random_state=42`

### 3. Modelos de Clustering Evaluados

1. **K-Means**
   - Algoritmo centroidal
   - Clusters esféricos
   - Evaluado con k=3 a k=12

2. **DBSCAN**
   - Clustering basado en densidad
   - Detección automática de outliers
   - Parámetros optimizados: eps y min_samples

3. **Gaussian Mixture Models (GMM)**
   - Clustering probabilístico
   - Asume distribuciones gaussianas
   - Selección automática de componentes

### 4. Métricas de Evaluación

- **Silhouette Score**: Cohesión y separación de clusters
- **Calinski-Harabasz Index**: Ratio de dispersión inter/intra-cluster
- **Davies-Bouldin Index**: Similitud promedio entre clusters

## 📊 Resultados Principales

### Comparación de Modelos(detallado en notebook)

### Modelo Seleccionado: K-Means

**Justificación**: (detallado en notebook)

## 🌲 Aplicación a Forest Recordings

### Procesamiento
1. **Segmentación**: Audios divididos en ventanas de 3 segundos
2. **Extracción**: Mismas 22 características espectrales por segmento
3. **Transformación**: Aplicación del pipeline entrenado (filtro + UMAP)
4. **Clasificación**: Predicción de cluster para cada segmento
5. **Agregación**: Conteo de segmentos por cluster por audio

### Resultados de Clasificación

El modelo procesó exitosamente todos los archivos de Forest Recordings, generando:

- **forest_recordings_clusters.csv**: Conteo de clusters por archivo
- **forest_recordings_most_diverse.csv**: Los 5 audios con mayor diversidad de clusters

## 📈 Visualizaciones

El proyecto incluye:

- **Análisis Exploratorio**: Distribución de clases, características de audio
- **Matriz de Correlación**: Heatmap de correlaciones entre features
- **Proyecciones UMAP**: Visualización en 2D y 3D del espacio reducido
- **Clusters Finales**: Scatter plots de los clusters identificados
- **Distribuciones**: Histogramas de conteos por cluster en Forest Recordings

## 🔍 Limitaciones y Mejoras Futuras

### Limitaciones Actuales
- Falta de etiquetas ground-truth para validación
- Segmentación fija de 3 segundos puede perder contexto
- Dependencia de hiperparámetros de UMAP

### Mejoras Propuestas
- Implementar validación cruzada temporal
- Explorar segmentación adaptativa basada en energía
- Incorporar features de contexto temporal
- Evaluar otros algoritmos de reducción de dimensionalidad (t-SNE, PCA)

## 👥 Información del Curso

- **Curso**: IPD-440 Machine Learning
- **Profesor**: Nicolás Torres
- **Ayudante**: Isidora Ubilla
- **Fecha**: Agosto 2025

## 📝 Archivos del Proyecto

- `main.ipynb`: Notebook principal con todo el análisis
- `audio_features.csv`: Este archivo de documentación
- `forest_recordings_clusters.csv`: Resultados de clasificación
- `forest_recordings_most_diverse.csv`: Audios más diversos
- `README.md`: Este archivo de documentación

---

**Nota**: Este proyecto forma parte de la Tarea 1 del curso IPD-440 Machine Learning, enfocado en técnicas de aprendizaje no supervisado para clasificación de sonidos naturales.
