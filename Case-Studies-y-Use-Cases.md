# Case Studies - PrevenIA

## Introducción

En esta documentación veremos _Case Studies_: Casos en los que nuestro producto debería dar resultados adecuados.

En esta sección, veremos 6 casos de mutaciones somáticas --secuenciación extraída directamente del tissue, siendo el paciente ya diagnosticado con la enfermedad-- en pacientes con cáncer de mama.

Los datos para estos case studies fueron extraidos de [University of California Santa Cruz's Xena Browser](https://xenabrowser.net/datapages/?dataset=TCGA-BRCA.somaticmutation_wxs.tsv&host=https%3A%2F%2Fgdc.xenahubs.net&removeHub=http%3A%2F%2F127.0.0.1%3A7222), este dataset contiene datos de varios pacientes que fueron diagnosticados con cáncer de mama y cuyo genoma fué secuenciado.

Los primeros tres casos son de los pacientes con más mutaciones en este dataset y se espera que nuestros modelos los clasifiquen como pacientes con mutaciones patógenas con una alta confianza. Los otros tres son pacientes con solo una mutación y se espera que sean clasificados como mutaciones benignas.

Primero presentaremos los resultados obtenidos por los modelos para los 6 pacientes y luego abordaremos dos casos de uso, cada uno centrándose en los pacientes con high number of mutations y low number of mutations respectivamente.

## Pacientes con múltiples mutaciones

### T1) TCGA-AN-A046-01A
Esta es una mujer que nació en 1942 y que fué diagnosticada el 2010 cuando ella tenía 25158 días de vida o 69 años, paciente de raza blanca con diagnóstico de carcinoma ductal infiltrante, sin otra especificación (SAI).

| Modelo | Resultado | Probabilidad de ser Patogénico | Confianza |
| :--- | :--- | :--- | :--- |
| **Xgboost (PCA)** | Patogénico | 91.1% | Muy Alta |
| **Random Forest (PCA)** | Patogénico | 69.8% | Media-Alta |
| **Adaboost (PCA)** | Patogénico | 58.2% | Media |
| **Extra Trees (PCA)** | Patogénico | 57.3% | Media |
| **Deep Mlp (PCA)** | Benigno | 12.5% | Muy Alta |
| **Qda Regularized (PCA)**| Benigno | 0.0% | Muy Alta |


Veredicto Mayoritario (4 de 6 modelos): Patogénico


### T2) TCGA-AC-A23H-01A
Mujer que nació en 1919 y que fue diagnosticada en 2009 cuando ella tenía 32872 días de vida o 90 años, paciente de raza blanca con diagnóstico de carcinoma ductal infiltrante, sin otra especificación (SAI).

| Modelo | Resultado | Probabilidad de ser Patogénico | Confianza |
| :--- | :--- | :--- | :--- |
| **Qda Regularized (PCA)** | Benigno | 0.0% | Muy Alta |
| **Deep Mlp (PCA)** | Benigno | 0.1% | Muy Alta |
| **Xgboost (PCA)** | Benigno | 0.5% | Muy Alta |
| **Extra Trees (PCA)** | Benigno | 13.0% | Muy Alta |
| **Random Forest (PCA)** | Benigno | 13.0% | Muy Alta |
| **Adaboost (PCA)** | Benigno | 36.6% | Media-Alta |

Veredicto  (6 de 6 modelos): Benigno

### T3) TCGA-A1-A0SO-01A
Mujer que nació en 1940 y que fue diagnosticada en 2007 cuando ella tenía 24826 días de vida o 68 años, paciente de raza blanca con diagnóstico de carcinoma ductal infiltrante, sin otra especificación (SAI).

| Modelo                  | Resultado   | Probabilidad de ser Patogénico | Confianza  |
| :---------------------- | :---------- | :----------------------------- | :--------- |
| **Qda Regularized (PCA)** | Patogénico  | 100.0%                         | Muy Alta   |
| **Deep Mlp (PCA)** | Patogénico  | 99.7%                          | Muy Alta   |
| **Xgboost (PCA)** | Patogénico  | 99.3%                          | Muy Alta   |
| **Random Forest (PCA)** | Patogénico  | 69.2%                          | Media-Alta |
| **Adaboost (PCA)** | Patogénico  | 69.1%                          | Media-Alta |
| **Extra Trees (PCA)** | Patogénico  | 65.0%                          | Media-Alta |


Veredicto  (6 de 6 modelos): Patogénico


## Pacientes con una sola mutación

### T4) TCGA-A1-A0SP-01A
Mujer que nació en 1967 y que fue diagnosticada en 2007 cuando ella tenía 14954 días de vida o 41 años, paciente de raza negra o afroamericana con diagnóstico de carcinoma ductal infiltrante, sin otra especificación (SAI).

Veredicto  (5 de 6 modelos): Patogénico

| Modelo | Resultado | Probabilidad de ser Patogénico | Confianza |
| :--- | :--- | :--- | :--- |
| **Deep Mlp (PCA)** | Patogénico | 99.6% | Muy Alta |
| **Xgboost (PCA)** | Patogénico | 98.2% | Muy Alta |
| **Random Forest (PCA)** | Patogénico | 68.6% | Media-Alta |
| **Extra Trees (PCA)** | Patogénico | 62.0% | Media-Alta |
| **Adaboost (PCA)** | Patogénico | 57.2% | Media |
| **Qda Regularized (PCA)** | Benigno | 12.8% | Muy Alta |

### T5) TCGA-A1-A0SK-01A
Mujer que nació en 1953 y que fue diagnosticada en 2007 cuando ella tenía 20048 días de vida o 55 años, paciente de raza asiática con diagnóstico de carcinoma neuroendocrino de células grandes. Falleció en el año 2009.

| Modelo | Resultado | Probabilidad de ser Patogénico | Confianza |
| :--- | :--- | :--- | :--- |
| **Qda Regularized (PCA)** | Benigno | 0.0% | Muy Alta |
| **Deep Mlp (PCA)** | Benigno | 0.1% | Muy Alta |
| **Xgboost (PCA)** | Benigno | 26.4% | Alta |
| **Extra Trees (PCA)** | Benigno | 37.1% | Media-Alta |
| **Adaboost (PCA)** | Benigno | 41.1% | Media |
| **Random Forest (PCA)** | Benigno | 46.1% | Media |

Veredicto  (6 de 6 modelos): Benigno

### T6) TCGA-A1-A0SJ-01A
Mujer que nació en 1967 y que fue diagnosticada en 2006 cuando ella tenía 14383 días de vida o 39 años, paciente de raza no reportada con diagnóstico de carcinoma ductal infiltrante, sin otra especificación (SAI).

| Modelo | Resultado | Probabilidad de ser Patogénico | Confianza |
| :--- | :--- | :--- | :--- |
| **Qda Regularized (PCA)** | Benigno | 0.0% | Muy Alta |
| **Deep Mlp (PCA)** | Benigno | 0.0% | Muy Alta |
| **Adaboost (PCA)** | Benigno | 42.4% | Media |
| **Extra Trees (PCA)** | Benigno | 45.0% | Media |
| **Xgboost (PCA)** | Patogénico | 54.8% | Media |
| **Random Forest (PCA)** | Patogénico | 54.9% | Media |

Veredicto (4 de 6 modelos): Benigno

## Gráfico de datos asociados a los pacientes

En este gráfico, podemos observar los datos externos que se pudieron recolectar asociados a los pacientes que fueron seleccionados
![Pacientes](samples.png)


## Case Study 1: Análisis de pacientes con múltiples mutaciones

Primero, es importante notar que los datos externos asociados al paciente no tienen influencia en nuestra predicción final.

Nuestros modelos lograron la predicción esperada en dos de los tres casos. El fallo puede deberse a la forma de procesamiento de las secuencias múltiples. Los embeddings generados por Evo2 tienen dimensiones (1, window_size, 8192), las ventanas que nosotros enviamos tienen 129 base pairs de longitud, el tensor se promedia en la dimensión 1 de tal forma que el tamaño final en esta etapa es (8192,); se envian 4 secuencias de 129 bp por cada mutación que existe y estas se concatenan para tener un vector final de (32768,), estos son los vectores con los que entrenamos a nuestros modelos de ML. 

El dilema en esta sección es que los pacientes que analizamos tienen secciones continuas que son mutadas. Y para lidiar con eso se tuvo que promediar los vectores de (32768,) quizá asi perdiendo un poco de informatividad en el vector final que se procesará por los modelos.

## Case Study 2: Análisis de pacientes con una única mutación

Nuestros modelos, al ser entrenados con single mutations son mejores al detectar este tipo de casos. Aunque el promedio de la desviación estándar en el segundo grupo sea mayor (indicando una menor concordancia entre modelos). Notamos que en el segundo grupo, en todos los T, los resultados estan más seguido por encima/debajo del threshold de 50 (lo que determina la clasificación). esto es concordante en todos menos en el T4 que tiene un modelo prediciendo 12.8.

T1: [91.1, 69.8, 58.2, 57.3, 12.5, 0.0], std=31.85

T2: [0.0, 0.1, 0.5, 13.0, 13.0, 36.6], std=12.99

T3: [100.0, 99.7, 99.3, 69.2, 69.1, 65.0], std=16.01

mean_std = 20.28


T4: [99.6, 98.2, 68.6, 62.0, 57.2, 12.8], std=29.14

T5: [0.0, 0.1, 26.4, 37.1, 41.1, 46.1], std=18.70

T6: [0.0, 0.0, 42.4, 45.0, 54.8, 54.9], std=23.68

mean_std = 23.84



## Conclusión


Podemos concluir que nuestras predicciones son concordantes con lo que esperamos en un 66% de los casos. 

Dado que nuestro training set fué entrenado solamente con mutaciones individuales es un poco complicado entender cómo se comportan las predicciones cuando la cantidad de SNVs(mutaciones) es mayor a uno. En el enfoque actual, se hizo un average de los embeddings de cada mutación que se pudo recopilar. Esperaríamos que con las mutaciones individuales se tenga una mejor precisión. Por lo que en los casos de una sola mutación tenemos más confianza que en los casos donde hay múltiples mutaciones contiguas. Esto sugiere que en el caso T5, la única mutación registrada no es patógena.

