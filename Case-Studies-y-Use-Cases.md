# Case Studies y Use Cases - PrevenIA

## Introducción a los Case Studies

En esta documentación veremos _Case Studies_: Casos en los que nuestro producto debería dar resultados adecuados.

En esta sección, veremos 6 casos de mutaciones somáticas --secuenciación extraída directamente del tissue, siendo el paciente ya diagnosticado con la enfermedad-- en pacientes con cáncer de mama.

Los datos para estos case studies fueron extraidos de [University of California Santa Cruz's Xena Browser](https://xenabrowser.net/datapages/?dataset=TCGA-BRCA.somaticmutation_wxs.tsv&host=https%3A%2F%2Fgdc.xenahubs.net&removeHub=http%3A%2F%2F127.0.0.1%3A7222), este dataset contiene datos de varios pacientes que fueron diagnosticados con cáncer de mama y cuyo genoma fué secuenciado.

Los primeros tres casos son de los pacientes con más mutaciones en este dataset y se espera que nuestros modelos los clasifiquen como pacientes con mutaciones patógenas con una alta confianza. Los otros tres son pacientes con solo una mutación y se espera que sean clasificados como mutaciones benignas.

## Pacientes con múltiples mutaciones

### 1.a) TCGA-AN-A046-01A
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


### 1.b) TCGA-AC-A23H-01A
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

### 1.c) TCGA-A1-A0SO-01A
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

### 2.a) TCGA-A1-A0SP-01A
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

### 2.b) TCGA-A1-A0SK-01A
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

### 2.c) TCGA-A1-A0SJ-01A
Mujer que nació en 1967 y que fue diagnosticada en 2006 cuando ella tenía 14383 días de vida o 39 años, paciente de raza no reportada con diagnóstico de carcinoma ductal infiltrante, sin otra especificación (SAI).

| Modelo | Resultado | Probabilidad de ser Patogénico | Confianza |
| :--- | :--- | :--- | :--- |
| **Qda Regularized (PCA)** | Benigno | 0.0% | Muy Alta |
| **Deep Mlp (PCA)** | Benigno | 0.0% | Muy Alta |
| **Adaboost (PCA)** | Benigno | 42.4% | Media |
| **Extra Trees (PCA)** | Benigno | 45.0% | Media |
| **Xgboost (PCA)** | Patogénico | 54.8% | Media |
| **Random Forest (PCA)** | Patogénico | 54.9% | Media |

Veredicto (4 de 6 modelos): Patogénico

## Gráfico de datos asociados a los pacientes

![Pacientes](samples.png)


## Conclusión

Podemos concluir que nuestras predicciones son concordantes con lo que esperamos en un 66% de los casos. 

Dado que nuestro training set fué entrenado solamente con mutaciones individuales es un poco complicado entender cómo se comportan las predicciones cuando la cantidad de SNVs(mutaciones) es mayor a uno. En el enfoque actual, se hizo un average de los embeddings de cada mutación que se pudo recopilar. Esperaríamos que con las mutaciones individuales se tenga una mejor precisión. Por lo que en los casos de una sola mutación tenemos más confianza que en los casos donde hay múltiples mutaciones contiguas. Esto sugiere que en el caso 2.b), la única mutación registrada no es patógena.

