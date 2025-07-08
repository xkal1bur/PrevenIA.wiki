# Documentación General - PrevenIA

## 1. Introducción al Proyecto

### 1.1. Qué es PrevenIA y su propósito

**PrevenIA** es una plataforma web de software como servicio (SaaS) diseñada como una herramienta de apoyo a la decisión clínica para profesionales de la salud, especialmente genetistas y oncólogos. Su propósito principal es facilitar la detección temprana y la clasificación de variantes genéticas en el **gen BRCA2**, que está fuertemente asociado con un mayor riesgo de cánceres hereditarios, como el de mama, ovario, próstata y páncreas.

La plataforma integra herramientas bioinformáticas estándar con un pipeline de inteligencia artificial de última generación para analizar secuencias de ADN, generar representaciones numéricas complejas (embeddings) y predecir la patogenicidad de las variantes encontradas.

### 1.2. Objetivos del proyecto

*   **Empoderar a los profesionales médicos**: Proporcionar una herramienta intuitiva que centralice la gestión de pacientes y sus datos genéticos.
*   **Automatizar y acelerar el análisis**: Reducir el tiempo y la complejidad del análisis de secuencias de ADN mediante un flujo de trabajo automatizado.
*   **Aprovechar la IA avanzada**: Utilizar el modelo de lenguaje biológico **NVIDIA Evo 2** para convertir secuencias de ADN en *embeddings* de alta dimensión, capturando información biológica sutil.
*   **Mejorar la precisión predictiva**: Emplear un conjunto de modelos de machine learning (incluyendo XGBoost, Random Forest, y redes neuronales) para clasificar la patogenicidad de las variantes, ofreciendo un consenso robusto.
*   **Facilitar la interpretación**: Ofrecer una interfaz gráfica clara para la visualización de alineamientos de secuencias, comparación con genomas de referencia y resultados detallados de las predicciones de los modelos.

### 1.3. Alcance y limitaciones

*   **Alcance**: El sistema está actualmente enfocado en el análisis de variantes del gen **BRCA2**, utilizando el cromosoma 13 humano como referencia. Es capaz de procesar archivos de secuencia en formato FASTA, realizar alineamientos, generar embeddings y ejecutar predicciones de patogenicidad.
*   **Limitaciones**:
    *   **No es una herramienta de diagnóstico**: PrevenIA es una herramienta de apoyo a la decisión clínica. Los resultados son probabilísticos y deben ser interpretados por un profesional médico cualificado en el contexto clínico completo del paciente.
    *   **Especificidad del modelo**: Los modelos de IA han sido entrenados con datos específicos del gen BRCA2. Su rendimiento en otros genes no está validado.
    *   **Responsabilidad del usuario**: El profesional de la salud es el responsable final de las decisiones clínicas tomadas a partir de la información proporcionada por la plataforma.

### 1.4. Contexto de Negocio y Mercado (TAM, SAM, SOM)

*   **I. Mercado Total Abordable (TAM)**:
    *   **Población objetivo**: Personas con antecedentes familiares de cáncer, interés en pruebas genéticas y acceso a servicios de salud.
    *   **Estimación**: A nivel de América Latina, más de 5 millones de personas están en riesgo por herencia genética y podrían beneficiarse de pruebas predictivas.
    *   **Necesidad**: Detección temprana de mutaciones en genes como BRCA2 para permitir intervenciones médicas efectivas.

*   **II. Mercado Disponible (SAM)**:
    *   **Segmentos alcanzables**: Clínicas, hospitales, laboratorios genéticos, startups de diagnóstico y plataformas de medicina personalizada. Investigadores en genética y farmacogenómica.
    *   **Estimación**: Entre 100,000 y 200,000 usuarios potenciales en un entorno B2B y B2C científico/tecnológico.

*   **III. Mercado Obtenible (SOM)**:
    *   **Proyección (Año 1)**: Captar entre el 0.5% y el 1% del SAM (~500–2,000 usuarios activos), enfocándose en laboratorios y clínicas especializadas.
    *   **Estrategias de monetización**:
        *   **Licencia institucional**: Acceso por suscripción a la plataforma.
        *   **API como Servicio**: Modelo de pago por consulta para la interpretación de mutaciones.
        *   **Consultoría y soporte**: Apoyo en la integración del modelo en pipelines clínicos existentes.

## 2. Contexto Médico y Científico

### 2.1. Gen BRCA2 y su importancia clínica

El gen **BRCA2 (BReast CAncer gene 2)**, localizado en el cromosoma 13, es un gen supresor de tumores. Juega un papel crucial en la reparación del daño del ADN. Las mutaciones hereditarias en este gen impiden que cumpla su función correctamente, lo que aumenta significativamente el riesgo de desarrollar varios tipos de cáncer a lo largo de la vida, principalmente cáncer de mama (en mujeres y hombres) y de ovario.

### 2.2. Secuenciación de ADN y análisis de variantes

El análisis comienza con la secuencia de ADN de un paciente, generalmente obtenida a través de técnicas de secuenciación de nueva generación (NGS). Esta secuencia se proporciona a PrevenIA en formato **FASTA**, un estándar de texto para representar información biológica. El sistema compara la secuencia del paciente con una secuencia de referencia humana para identificar **variantes**: diferencias en los nucleótidos (A, T, C, G).

### 2.3. Clasificación de patogenicidad

El desafío clínico fundamental es determinar el significado de cada variante. PrevenIA aborda este problema clasificando las variantes en dos categorías principales, según las directrices del American College of Medical Genetics and Genomics (ACMG):
*   **Patogénica**: La variante está directamente relacionada con un mayor riesgo de enfermedad.
*   **Benigna**: La variante es una variación natural y no se considera que aumente el riesgo de enfermedad.

Esta clasificación es la que realizan los modelos de inteligencia artificial de la plataforma.

## 3. Metodología

### 3.1. Flujo de trabajo general

El proceso de análisis en PrevenIA sigue un flujo de trabajo estructurado:

1.  **Gestión de Pacientes**: El médico se registra, inicia sesión y crea un perfil para su paciente.
2.  **Carga de Datos**: Se carga la secuencia de ADN del paciente en formato FASTA. Opcionalmente, se pueden cargar archivos de embedding (`.pkl`) pre-generados.
3.  **Alineamiento (Opcional pero recomendado)**: La plataforma utiliza **BLASTn** para alinear la secuencia del paciente contra el genoma de referencia de `cr13`. Esto genera una secuencia alineada y divide los datos en 1000 fragmentos para una visualización y procesamiento eficientes.
4.  **Visualización y Extracción**: El componente **DNAViewer** permite una comparación visual detallada entre la secuencia del paciente y la de referencia. El médico puede identificar *mismatches* (diferencias) y exportar estas regiones de interés como un nuevo archivo FASTA.
5.  **Generación de Embeddings**: Utilizando el archivo FASTA de mismatches, el sistema se conecta a la **API de NVIDIA NIM (modelo Evo 2 40B)** para generar un vector de embedding de 32,768 características. Este embedding representa la información biológica de las variantes en un formato numérico que la IA puede procesar. El resultado se guarda como un archivo `.pkl`.
6.  **Predicción de Patogenicidad**: El médico selecciona el archivo `.pkl` generado. La plataforma utiliza este embedding como entrada para un conjunto de modelos de Machine Learning previamente entrenados.
7.  **Entrega de Resultados**: La interfaz muestra las predicciones de cada modelo, su nivel de confianza, la probabilidad de patogenicidad y un consenso general, junto con recomendaciones contextuales.

### 3.2. Tecnologías utilizadas

*   **Backend**: Python, FastAPI, SQLAlchemy, PostgreSQL (local) / AWS Aurora (producción).
*   **Frontend**: React, TypeScript, Vite, Axios, Recharts para gráficos y una interfaz de usuario interactiva.
*   **Infraestructura**: Docker para desarrollo y orquestación local. AWS y CDK para el despliegue en la nube (S3 para almacenamiento, Aurora para base de datos).
*   **Bioinformática**: BLAST+ toolkit para el alineamiento de secuencias.
*   **Inteligencia Artificial**:
    *   **NVIDIA NIM (Evo 2 40B)**: Para la generación de embeddings a partir de secuencias de ADN.
    *   **Modelos de Clasificación**: `scikit-learn`, `XGBoost`, `LightGBM` (incluyendo RandomForest, SVM, MLP, Gradient Boosting, etc.).
*   **Validación y Confiabilidad**: El sistema fue entrenado y validado (`model_training.py`) utilizando un riguroso pipeline que incluye división de datos estratificada, normalización (StandardScaler), reducción de dimensionalidad (PCA), búsqueda de hiperparámetros (GridSearchCV) y validación cruzada, utilizando métricas como **PR AUC** (Precision-Recall Area Under Curve) y F1-Score, adecuadas para datasets desbalanceados.

## 4. Usuarios y Casos de Uso

### 4.1. Perfil de usuarios objetivo

*   Genetistas y consejeros genéticos.
*   Oncólogos y médicos especialistas.
*   Investigadores clínicos en los campos de la genómica y el cáncer.
*   Laboratorios de diagnóstico genético.

### 4.2. Casos de uso principales

*   **Análisis predictivo de riesgo**: Evaluar el riesgo genético de un paciente a partir de su secuencia BRCA2.
*   **Segunda opinión digital**: Validar o complementar los hallazgos de otros métodos de análisis de variantes.
*   **Herramienta educativa y de investigación**: Explorar la relación entre variantes genéticas y predicciones de modelos de IA.
*   **Gestión de datos genómicos**: Almacenar y gestionar de forma segura los archivos de secuencia y los resultados de análisis de múltiples pacientes.

### 4.3. Flujos de trabajo del usuario

1.  **Registro y Gestión**:
    *   El doctor inicia sesión en la plataforma.
    *   Accede al *Dashboard* para ver estadísticas generales.
    *   Navega a la sección "Pacientes" para añadir un nuevo paciente o seleccionar uno existente.

2.  **Análisis de un Paciente Nuevo**:
    *   En el perfil del paciente, el doctor sube el archivo FASTA con la secuencia del gen BRCA2.
    *   Utiliza la herramienta "Alineamiento" para procesar la secuencia con BLAST. El sistema crea 1000 fragmentos alineados.
    *   Abre el **DNAViewer**, que carga automáticamente los fragmentos. El doctor navega por la secuencia, identifica diferencias y exporta los *mismatches*.
    *   Utiliza la herramienta "Evo 2 Embeddings" con el archivo de *mismatches* para generar el embedding `.pkl`.
    *   Abre el modal "Predicciones ML", selecciona el archivo `.pkl` y ejecuta el análisis.
    *   Revisa el panel de resultados, que incluye el consenso de los modelos, probabilidades y niveles de confianza.

## 5. Consideraciones Éticas y Regulatorias

### 5.1. Marco Legal y Regulatorio en Perú

PrevenIA opera respetando el marco normativo peruano, que incluye:
*   **Ley N° 29733 de Protección de Datos Personales** y su reglamento (D.S. 016-2024-JUS), que clasifican los datos genéticos como sensibles y exigen un alto nivel de protección.
*   La **Directiva Administrativa del MINSA** sobre el tratamiento de datos de salud, que establece protocolos de confidencialidad y anonimización.
*   Las regulaciones de la **DIGEMID** sobre dispositivos médicos, que podrían aplicarse al software de diagnóstico.
*   La **Ley N° 31814**, que promueve el uso responsable de la inteligencia artificial.

### 5.2. Principios Éticos y Supervisión

El proyecto se adhiere a los cuatro principios éticos de la investigación biomédica:
*   **Respeto a la autonomía**: Se asume que el profesional de la salud ha obtenido el consentimiento informado del paciente.
*   **Beneficencia**: El objetivo es que los beneficios de la detección temprana superen los riesgos.
*   **No maleficencia**: Se busca minimizar el daño potencial de falsos positivos/negativos mediante un sistema de consenso y la presentación de niveles de confianza.
*   **Justicia**: Se promueve un acceso equitativo a la tecnología.

El proyecto está diseñado para ser evaluado por un **Comité Institucional de Ética en Investigación (CIEI)**.

### 5.3. Derechos de los Titulares de Datos (Derechos ARCO)

Los pacientes, como titulares de sus datos genéticos, conservan sus derechos de **Acceso, Rectificación, Cancelación y Oposición (ARCO)**. La plataforma debe facilitar el ejercicio de estos derechos a través del profesional de la salud responsable.

### 5.4. Origen y Uso Ético de los Datos de Entrenamiento (TCGA)

Los modelos de IA de PrevenIA fueron entrenados utilizando datos genómicos públicos de **The Cancer Genome Atlas (TCGA)**. Este uso cumple con las políticas de acceso de TCGA, que permiten la investigación científica respetando la confidencialidad del paciente y prohibiendo intentos de re-identificación.

### 5.5. Gestión de Sesgos en el Algoritmo

Reconocemos que los datasets como el de TCGA pueden tener sesgos demográficos (p. ej., sobrerrepresentación de ciertas etnias). Para mitigar esto:
*   El modelo se basa exclusivamente en características genéticas (la secuencia de ADN), no en variables demográficas.
*   Se planea incorporar datos de poblaciones más diversas en futuras versiones para mejorar la generalización.
*   Se monitoreará continuamente el rendimiento del sistema para detectar y corregir disparidades.

### 5.6. Transparencia y Explicabilidad del Modelo

Para asegurar la transparencia:
*   El pipeline de entrenamiento está completamente documentado (`backend/app/models/model_training.py`).
*   La plataforma no presenta un único resultado "caja negra", sino que muestra las predicciones individuales de múltiples modelos, sus probabilidades y un consenso.
*   Esto permite al usuario entender el grado de acuerdo entre los diferentes enfoques algorítmicos.

### 5.7. Prevención de Interpretaciones Erróneas

El sistema está diseñado para prevenir la sobre-confianza en sus resultados:
*   **Es una herramienta de apoyo, no de diagnóstico**: Este mensaje se reitera en la documentación y se sugiere en la interfaz.
*   **Resultados probabilísticos**: La plataforma muestra probabilidades y niveles de confianza ("Alta", "Media", etc.), dejando claro que los resultados no son deterministas.
*   **Contexto clínico es clave**: Se espera que los usuarios integren los resultados de PrevenIA con otros datos clínicos, de laboratorio y familiares para tomar una decisión informada.

## 6. Glosario y Referencias

### 6.1. Glosario de Términos

*   **BRCA2**: Gen supresor de tumores en el cromosoma 13, asociado a cánceres hereditarios.
*   **Embedding**: Representación numérica densa y de alta dimensión de datos complejos (como una secuencia de ADN), utilizada por modelos de IA.
*   **Evo 2**: Modelo de lenguaje grande (LLM) de NVIDIA, especializado en biología, utilizado para generar embeddings de secuencias genéticas.
*   **FASTA**: Formato de archivo de texto para representar secuencias de nucleótidos o aminoácidos.
*   **Patogénica**: Variante genética que se sabe que causa o contribuye a una enfermedad.
*   **Benigna**: Variante genética que no está asociada con enfermedades.
*   **BLAST**: (Basic Local Alignment Search Tool) Algoritmo para comparar y alinear secuencias biológicas.
*   **TCGA**: (The Cancer Genome Atlas) Base de datos pública de datos genómicos y clínicos de pacientes con cáncer, utilizada para investigación.

### 6.2. Referencias

*   [Ley N° 29733 - Ley de Protección de Datos Personales (Perú)](https://cdn.www.gob.pe/uploads/document/file/272360/Ley%20N%C2%BA%2029733.pdf.pdf?v=1618338779)
*   [Decreto Supremo 016-2024-JUS - Reglamento de la Ley N° 29733](https://cdn.www.gob.pe/uploads/document/file/7568330/6426760-decreto-supremo-n-016-2024-jus-reglamento-de-la-ley-n-29733-ley-de-proteccion-de-datos-personales-publicado-nov-2024.pdf?v=1738386453)
*   [Ley N° 31814 - Ley que promueve el uso de la Inteligencia Artificial en favor del desarrollo económico y social del país](https://busquedas.elperuano.pe/normaslegales/ley-que-promueve-el-uso-de-la-inteligencia-artificial-en-ley-n-31814-2195536-1/)
*   [Normativas de Comités de Ética en Investigación (PRISMA)](https://www.prisma.org.pe/comite-de-etica/)
*   [Instituto Nacional de Salud (INS) - Comités de Ética](https://iep.org.pe/comite-de-etica/)

### 6.3. Recursos y Contacto

*   **Para soporte técnico o consultas sobre el proyecto, por favor contactar a:**
    *   *[Placeholder para correo electrónico de contacto]*
    *   *[Placeholder para enlace a la página web del proyecto o del laboratorio]*