# Documentación de Modelos - PrevenIA

## 1. Overview de los Modelos

PrevenIA implementa un pipeline completo de machine learning que combina embeddings del modelo generativo **Evo 2** con múltiples algoritmos de clasificación para predecir la patogenicidad de variantes en el gen BRCA2.

### Arquitectura General
- **Input**: Secuencias de ADN de variantes BRCA2
- **Embedding**: Modelo generativo Evo 2 via NVIDIA NIM
- **Clasificación**: Ensemble de 16 modelos de ML diferentes
- **Output**: Predicción de patogenicidad con score de confianza

### Pipeline de Procesamiento
1. Generación de embeddings con Evo 2
2. Preprocesamiento y normalización
3. Reducción dimensional (PCA)
4. Entrenamiento de múltiples modelos
5. Optimización de hiperparámetros
6. Creación de ensemble
7. Evaluación y validación

## 2. Modelo Base: Evo 2

### Integración con NVIDIA NIM
- **Acceso**: Via API de NVIDIA NIM con autenticación por token
- **Modelo**: Evo 2 - modelo generativo pre-entrenado para secuencias biológicas
- **Capacidad**: Generación de embeddings de alta dimensionalidad para secuencias de ADN

### Generación de Embeddings
- **Input**: Secuencias BRCA2 en formato FASTA
- **Proceso**: Tokenización y procesamiento via API de Evo 2
- **Output**: Embeddings vectoriales de alta dimensionalidad
- **Almacenamiento**: Archivos `.pt` (PyTorch) y `.npy` (NumPy)

### Archivos de Embeddings
- `brca2_embeddings_final.pt` - Embeddings finales procesados del dataset de entrenamiento
- `eg_high_embeddings.pt` - Embeddings para variantes de alto riesgo
- `eg_low_embeddings.pt` - Embeddings para variantes de bajo riesgo
- `brca2_labs.pt` - Labels correspondientes

### Embeddings de Pacientes TCGA (Testing)
- `high_0.pkl`, `high_1.pkl`, `high_2.pkl` - Embeddings de pacientes TCGA con múltiples mutaciones
- `low_0.pkl`, `low_1.pkl`, `low_2.pkl` - Embeddings de pacientes TCGA con una sola mutación
- `high.pkl`, `low.pkl` - Embeddings procesados para testing

No podemos subir los datos a github por el tamaño de los archivos

![im](resources.png)

## 3. Datos de Entrenamiento y Testing

### Dataset de Entrenamiento
- **Fuente**: Paper científico BRCA2 (2025)
- **Contenido**: Variantes BRCA2 con clasificación conocida
- **Formato**: Embeddings de Evo 2 + labels binarios
- **Archivos**: `final_embeddings.npy`, `labels.npy`

### Dataset de Testing (TCGA)
- **Fuente**: The Cancer Genome Atlas (TCGA-BRCA)
- **Descripción**: Datos reales de pacientes con cáncer de mama
- **Archivo**: `TCGA-BRCA.somaticmutation_wxs.tsv`
- **Uso**: Validación independiente en datos clínicos reales
- **Ventaja**: Dataset completamente separado del entrenamiento

### Split de Datos
```python
# Split estratificado 85/15
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.15, random_state=42, stratify=y
)
```

## 4. Preprocesamiento de Datos

### Normalización
- **Método**: StandardScaler de scikit-learn
- **Aplicación**: Normalización global en conjunto de entrenamiento
- **Persistencia**: Scaler guardado como `global_scaler.pk`

### Reducción Dimensional
- **Método**: PCA (Principal Component Analysis)
- **Varianza retenida**: 99% configurado
- **Aplicación**: Sobre datos ya normalizados
- **Persistencia**: Transformer guardado como `pca_transformer.pk`

### Representaciones Utilizadas
1. **Original**: Embeddings normalizados sin reducción
2. **PCA**: Embeddings con reducción dimensional

## 5. Modelos de Clasificación

### Algoritmos Implementados
```python
models = {
    'Random Forest': RandomForestClassifier(n_estimators=100),
    'Extra Trees': ExtraTreesClassifier(n_estimators=100),
    'SVM (RBF)': SVC(probability=True),
    'SVM (Linear)': SVC(kernel='linear'),
    'K-Nearest Neighbors': KNeighborsClassifier(n_neighbors=5),
    'Decision Tree': DecisionTreeClassifier(),
    'MLP Neural Network': MLPClassifier(hidden_layer_sizes=(512, 256, 128)),
    'Deep MLP': MLPClassifier(hidden_layer_sizes=(1024, 512, 256, 128)),
    'AdaBoost': AdaBoostClassifier(),
    'Gradient Boosting': GradientBoostingClassifier(),
    'Hist Gradient Boosting': HistGradientBoostingClassifier(),
    'Bagging': BaggingClassifier(),
    'LDA': LinearDiscriminantAnalysis(),
    'QDA': QuadraticDiscriminantAnalysis(reg_param=0.1),
    'LightGBM': LGBMClassifier(),
    'XGBoost': XGBClassifier(n_estimators=200)
}
```

### Estrategia de Modelos Múltiples
El sistema entrena 16 algoritmos diferentes en dos representaciones (Original y PCA), resultando en 32 combinaciones modelo-representación. Los mejores modelos se seleccionan automáticamente basándose en su rendimiento en PR AUC.

## 6. Optimización de Hiperparámetros

### Método
- **Algoritmo**: GridSearchCV de scikit-learn
- **Métrica objetivo**: Average Precision (PR AUC)
- **Validación cruzada**: 3-fold CV
- **Paralelización**: n_jobs=-1 (todos los cores disponibles)

### Ejemplo de Grid para Random Forest
```python
'Random Forest': {
    'n_estimators': [100, 200, 500],
    'max_depth': [None, 10, 20, 50],
    'min_samples_split': [2, 5, 10]
}
```

### Proceso de Optimización
1. Para cada modelo y representación dimensional
2. GridSearchCV busca mejores hiperparámetros
3. Modelo se entrena con mejores parámetros encontrados
4. Evaluación en conjunto de test

## 7. Modelo Ensemble

### Estrategia de Ensemble
- **Método**: Soft Voting Classifier
- **Selección**: Top 5 modelos por PR AUC en test
- **Combinación**: Promedio ponderado de probabilidades
- **Ventaja**: Reduce overfitting y mejora generalización

### Creación del Ensemble
```python
# Seleccionar top 5 modelos
top_5_models = sorted_models[:5]

# Crear ensemble con soft voting
voting_soft = VotingClassifier(estimators=estimators, voting='soft')
```

## 8. Métricas de Evaluación

### Métricas Principales
- **PR AUC** (Precision-Recall Area Under Curve) - Métrica principal
- **ROC AUC** (Receiver Operating Characteristic)
- **F1-Score** - Balance entre precisión y recall
- **Precision** - Fracción de predicciones positivas correctas
- **Recall** - Fracción de casos positivos identificados

### Validación Cruzada
- **Método**: 3-fold cross-validation
- **Métrica**: PR AUC
- **Propósito**: Evaluar estabilidad del modelo

### Evaluación en Datos TCGA
- **Dataset independiente**: TCGA-BRCA mutations
- **Casos reales**: 6 pacientes con diferentes perfiles mutacionales
- **Archivos de embeddings**: `high_0.pkl`, `high_1.pkl`, `high_2.pkl` (múltiples mutaciones) y `low_0.pkl`, `low_1.pkl`, `low_2.pkl` (una mutación)
- **Validación clínica**: Comparación con expectativas clínicas basadas en número de mutaciones

## 9. Persistencia y Deployment

### Archivos de Modelos Guardados
- **Top 6 modelos**: Formato `rank-representation-model_name.pk`
- **Scaler global**: `global_scaler.pk`
- **PCA transformer**: `pca_transformer.pk`
- **Metadatos**: `ml_results.json`

### Formato de Guardado
```python
# Ejemplo: 1-original-random_forest.pk
# Rank 1, representación original, modelo Random Forest
with open(model_file, 'wb') as f:
    pickle.dump(trained_model, f)
```

### Pipeline de Inferencia
1. Cargar secuencia de entrada
2. Generar embedding con Evo 2
3. Aplicar normalización (global_scaler)
4. Aplicar reducción dimensional si necesario (PCA)
5. Ejecutar predicción con modelo(s) seleccionado(s)
6. Retornar probabilidad de patogenicidad

## 10. Resultados y Visualizaciones

### Métricas de Rendimiento
- **Comparación de modelos**: Test PR AUC por algoritmo
- **Train vs Test**: Detección de overfitting
- **Cross-validation**: Estabilidad y variabilidad
- **Métricas múltiples**: F1, Precision, Recall, PR AUC

### Visualizaciones Generadas
- `ml_results_comparison.png` - Dashboard con 4 gráficos:
  1. Test PR AUC por modelo
  2. Train vs Test PR AUC (scatter plot)
  3. Métricas múltiples (top 10 modelos)
  4. CV AUC con barras de error

### Análisis de Resultados
- **Ranking automático**: Por PR AUC en test
- **Identificación de overfitting**: Comparación train/test
- **Estabilidad**: Análisis de CV scores
- **Selección de mejores modelos**: Para ensemble final 
