# Documentación de Software 

## 1. Arquitectura del Sistema

### Visión general de la arquitectura

PrevenIA es una aplicación web full-stack diseñada para ayudar a los profesionales de la salud en el análisis de secuencias genéticas y la predicción de patogenicidad de variantes. La arquitectura sigue un modelo de tres capas desacoplado, facilitado por Docker para el desarrollo local y diseñado para un despliegue en la nube de AWS.

- **Frontend (Interfaz de Usuario):** Una Single Page Application (SPA) construida con React y Vite, responsable de toda la interacción con el usuario.
- **Backend (API y Servicios):** Una API RESTful desarrollada con FastAPI (Python), que maneja la lógica de negocio, la autenticación, la interacción con la base de datos y la orquestación de servicios de análisis.
- **Base de Datos y Servicios de ML/IA:** Un conjunto de servicios de persistencia y computación que incluyen una base de datos PostgreSQL, almacenamiento de objetos en AWS S3 y la integración con modelos de Machine Learning y APIs externas para el análisis genético.

### Frontend (interfaz de usuario)

La interfaz de usuario es una aplicación moderna y reactiva.

- **Tecnologías Clave:** React, TypeScript, Vite, Axios, React Router, Recharts.
- **Responsabilidades:**
    - Presentar una interfaz de inicio de sesión segura (`pages/Login`).
    - Proveer un dashboard principal para el doctor con estadísticas y calendario (`pages/Home`).
    - Gestionar el listado y registro de pacientes (`pages/Pacientes`).
    - Ofrecer un perfil detallado por paciente para la gestión de archivos, visualización de secuencias de ADN y ejecución de análisis (`pages/Perfil`).
    - Visualizar secuencias genéticas de forma comparativa con un componente especializado (`components/DNAViewer`).
    - Orquestar y mostrar los resultados de las predicciones de ML (`components/PredictionsPanel`).
- **Autenticación:** Utiliza un token JWT almacenado en `localStorage` que se envía en las cabeceras de las peticiones a endpoints protegidos.

### Backend (API y servicios)

El backend es el núcleo del sistema, exponiendo una API robusta y realizando las tareas de procesamiento pesado.

- **Tecnologías Clave:** Python 3.10, FastAPI, Uvicorn, SQLAlchemy, Pydantic, Boto3, Scikit-learn, LightGBM, XGBoost.
- **Responsabilidades:**
    - **Gestión de Usuarios:** Registro y autenticación de doctores mediante JWT (`app/auth.py`).
    - **API CRUD:** Endpoints para crear, leer, actualizar y eliminar datos de doctores, pacientes y notas (`app/main.py`, `app/crud.py`).
    - **Gestión de Archivos:** Sube, descarga y elimina archivos de pacientes (FASTA, PKL, etc.) de forma segura en un bucket de AWS S3 (`app/main.py`).
    - **Procesamiento de Secuencias:**
        - Utiliza el toolkit **BLAST+** (`makeblastdb`, `blastn`) para alinear secuencias de pacientes contra una base de datos de referencia del cromosoma 13 (`app/main.py`).
        - Se integra con la API externa **NVIDIA NIM** para generar embeddings de secuencias genéticas (`app/main.py`, `app/process_sequence.py`).
    - **Inferencia de Machine Learning:** Carga modelos pre-entrenados (formato `.pk`) y realiza predicciones sobre la patogenicidad de variantes genéticas a partir de los embeddings (`app/ml_inference.py`).

### Base de datos y servicios de ML/IA

- **Base de Datos (PostgreSQL):**
    - **Local:** Se ejecuta en un contenedor Docker (`postgres:15`).
    - **Cloud:** La infraestructura está definida en AWS CDK para provisionar una base de datos **AWS Aurora PostgreSQL** (`aws-cloud/lib/services/aurora-construct.ts`).
    - **Modelos de Datos:** `Doctor`, `Paciente`, `Note`, `Appointment` definidos en `app/models.py`.
    - **Conexión:** El backend prioriza la conexión a Aurora (usando credenciales de AWS Secrets Manager) y hace un fallback a una URL de base de datos local si no está disponible (`app/database.py`).

- **Almacenamiento de Archivos (AWS S3):**
    - Un bucket de S3, provisionado por el stack de CDK, se utiliza para almacenar:
        - Fotos de perfil de los pacientes.
        - Archivos FASTA subidos por los doctores.
        - Secuencias procesadas y divididas en fragmentos (`patient_chunks/`, `aligned_chunks/`).
        - Archivos de embedding (`.pkl`) generados.
        - Reportes de resultados de BLAST.
    - El bucket está configurado para ser privado (`blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL`).

- **Modelos de Machine Learning:**
    - **Entrenamiento:** El script `app/models/model_training.py` define el pipeline completo para entrenar y evaluar múltiples modelos de clasificación (Random Forest, SVM, XGBoost, etc.) sobre los embeddings. Guarda los 6 mejores modelos en formato `.pk`.
    - **Inferencia:** El servicio `app/ml_inference.py` carga estos modelos `.pk` al iniciar la aplicación para realizar predicciones en tiempo real.

## 2. Requisitos del Sistema

### Requisitos de hardware

- **Desarrollo:** Un ordenador estándar con al menos 8GB de RAM y 20GB de espacio en disco.
- **Producción (AWS):** Los recursos son definidos por el stack de CDK:
    - **Base de Datos Aurora:** Instancia `db.t3.medium`.
    - **Backend/Frontend (Futuro):** Desplegable en servicios como AWS ECS o App Runner.

### Requisitos de software

- **Sistema Operativo:** Linux, macOS o Windows (con WSL2).
- **Herramientas de Desarrollo:**
    - Docker y Docker Compose.
    - Python 3.10.
    - Node.js >= 20.x y `npm`.
    - AWS CLI (configurado con credenciales).
    - AWS CDK Toolkit.
- **Dependencias del Sistema:**
    - **BLAST+ Toolkit:** Los ejecutables `makeblastdb` y `blastn` deben estar instalados y disponibles en el `PATH` del sistema donde se ejecuta el backend.

### Requisitos de red

- Acceso a internet para descargar dependencias y para las llamadas a la API de NVIDIA NIM.
- Puertos abiertos para desarrollo local: `3000` (Frontend), `8000` (Backend), `5432` (PostgreSQL).

## 3. Instalación y Configuración

### Instalación local (desarrollo)

1.  **Clonar el repositorio:**
    ```bash
    git clone <url-del-repositorio>
    cd xkal1bur-prevenia
    ```

2.  **Configurar Variables de Entorno:**
    Crea un archivo `.env` dentro de la carpeta `backend/` y rellena las siguientes variables:

    ```ini
    # --- Configuración de la Base de Datos (para docker-compose) ---
    DATABASE_URL=postgresql://postgres:1234@db:5432/prevenia

    # --- Credenciales de AWS (para acceso a S3 y Aurora) ---
    AWS_REGION=us-east-1
    S3_BUCKET_NAME=prevenia-bucket-339712906940-1750164681373 # Reemplazar con tu bucket
    AWS_ACCESS_KEY_ID=TU_ACCESS_KEY
    AWS_SECRET_ACCESS_KEY=TU_SECRET_KEY
    AWS_SESSION_TOKEN=TU_SESSION_TOKEN # Opcional, si usas credenciales temporales

    # --- Configuración de Aurora (Opcional, si se usa Aurora) ---
    AURORA_SECRET_ARN=ARN_DEL_SECRETO_EN_SECRETS_MANAGER
    AURORA_HOST=ENDPOINT_DEL_CLUSTER_AURORA
    AURORA_PORT=5432

    # --- API Key de NVIDIA ---
    NVIDIA_NIM_KEY=TU_API_KEY_DE_NVIDIA
    ```

3.  **Instalar BLAST+:**
    Asegúrate de que el toolkit BLAST+ esté instalado en tu sistema y sea accesible desde la terminal.
    - *En Ubuntu/Debian:* `sudo apt-get install ncbi-blast+`
    - *En macOS (con Homebrew):* `brew install blast`

4.  **Construir y ejecutar los contenedores:**
    Desde la raíz del proyecto (`xkal1bur-prevenia/`):
    ```bash
    docker-compose up --build
    ```
    Esto levantará el frontend en `http://localhost:3000` y el backend en `http://localhost:8000`.

### Configuración de base de datos

- **Local:** La configuración por defecto en `docker-compose.yml` levanta un contenedor PostgreSQL y conecta el backend a él. La base de datos se llamará `prevenia` con usuario `postgres` y contraseña `1234`.
- **Cloud (Aurora):** Para usar Aurora, debes desplegar primero el stack de CDK. El backend (`app/database.py`) intentará automáticamente conectarse a Aurora si las variables `AWS_REGION` y `AURORA_SECRET_ARN` están definidas en el `.env`.

### Configuración de modelos de ML

- **Modelos pre-entrenados:** Los modelos (`.pk`), el transformador PCA y el escalador se encuentran en `backend/app/models/ml_results/models/` y son cargados automáticamente por el backend al iniciar.
- **Re-entrenamiento:** Para volver a entrenar los modelos:
    1.  Asegúrate de tener los archivos `final_embeddings.npy` y `labels.npy` en `backend/app/models/`.
    2.  Ejecuta el script `model_training.py` desde dentro de la carpeta `backend/app/models/`.
    3.  Esto generará nuevos modelos en la carpeta `ml_results/models/`.

### Servicios externos

- **AWS (S3 y Aurora):**
    1.  Navega a la carpeta `aws-cloud/`.
    2.  Instala las dependencias: `npm install`.
    3.  Despliega el stack de CDK: `cdk deploy`. **Nota:** El stack está configurado para usar un rol de IAM llamado `LabRole`. Puede que necesites ajustar esto en `aws-cloud/lib/aws-cloud-stack.ts`.
    4.  Una vez desplegado, obtén el nombre del bucket S3, el endpoint de Aurora y el ARN del secreto para configurar el archivo `.env` del backend.
- **NVIDIA NIM:**
    1.  Obtén una API Key desde el portal de desarrolladores de NVIDIA.
    2.  Añade la clave a la variable `NVIDIA_NIM_KEY` en el archivo `.env` del backend.

## 4. Uso de la Aplicación

### Interfaz de usuario

- **Login:** Accede a la aplicación usando las credenciales de un doctor registrado.
- **Home:** El dashboard principal muestra estadísticas clave sobre los pacientes: total, nuevos, actividad, distribución por edades y uso del almacenamiento en S3. También incluye un calendario de citas.
- **Pacientes:** Muestra una cuadrícula con todos los pacientes del doctor. Desde aquí se puede registrar un nuevo paciente a través de un modal.
- **Perfil del Paciente:** Al hacer clic en un paciente, se accede a su perfil detallado. Esta es la pantalla central para la gestión y análisis.

### Carga y procesamiento de datos

1.  **Subir Archivos:** En el perfil del paciente, utiliza el panel "Subir Archivos" para cargar secuencias (`.fasta`, `.fa`, `.fna`) o archivos de embeddings pre-calculados (`.pkl`).
2.  **Alinear Secuencia:** Utiliza la herramienta "Alineamiento" para procesar un archivo FASTA subido. Esto ejecuta `blastn` en el backend, alinea la secuencia contra `cr13`, y guarda el resultado dividido en 1000 fragmentos en S3 (`aligned_chunks/`).
3.  **Generar Embeddings:** Utiliza la herramienta "Evo 2 Embeddings" sobre un archivo FASTA (idealmente uno de `mismatches` generado por el `DNAViewer`) para llamar a la API de NVIDIA NIM y generar un archivo `.pkl` con el embedding.
4.  **Visualizar Secuencias:** Haz clic en "Cargar y Visualizar Secuencias" para cargar los fragmentos alineados en el `DNAViewer`, que permite la comparación interactiva entre la secuencia del paciente y la de referencia.

### Análisis y resultados

1.  En el perfil del paciente, abre el modal de "Predicciones ML".
2.  Selecciona un archivo de embedding (`.pkl`) de la lista de archivos disponibles del paciente.
3.  Haz clic en "Generar Predicciones".
4.  El backend cargará el embedding desde S3, lo pasará a los modelos de ML cargados y devolverá un JSON con las predicciones.
5.  El `PredictionsPanel` mostrará estos resultados de forma estructurada.

## 5. API Reference

La API está disponible en `http://localhost:8000`. Todos los endpoints (excepto login/register) requieren un token `Bearer` en la cabecera `Authorization`.

### Autenticación
- `POST /register/doctor`: Registra un nuevo doctor.
- `POST /login/doctor`: Autentica a un doctor y devuelve un `access_token`.

### Endpoints de gestión
- `GET /doctors/me`: Devuelve el perfil del doctor autenticado.
- `POST /register/paciente`: Registra un nuevo paciente (multipart/form-data).
- `GET /pacientes/doctor/{doctor_id}`: Lista todos los pacientes de un doctor.
- `GET /pacientes/dni/{dni}`: Obtiene un paciente por su DNI.
- `GET /pacientes/{dni}/notes`: Obtiene las notas de un paciente.
- `POST /pacientes/{dni}/notes`: Crea una nueva nota para un paciente.
- `GET /pacientes/{dni}/files`: Lista los archivos y carpetas en S3 para un paciente.
- `GET /pacientes/{dni}/files/{filename}`: Descarga un archivo.
- `DELETE /pacientes/{dni}/files/{filename}`: Elimina un archivo.
- `DELETE /pacientes/{dni}/folders/{folder_name}`: Elimina una carpeta y su contenido.
- `GET /pacientes/stats/monthly_new`: Devuelve estadísticas de nuevos pacientes por mes.
- `GET /pacientes/stats/active_inactive`: Devuelve estadísticas de pacientes activos/inactivos.
- `GET /calendario/dia/{fecha}`: Devuelve las citas de un doctor para una fecha específica.
- `POST /calendario/evento`: Crea una nueva cita.
- `DELETE /calendario/{appointment_id}`: Elimina una cita.

### Endpoints de análisis
- `POST /pacientes/{dni}/upload_fasta`: Sube un archivo FASTA a S3.
- `POST /pacientes/{dni}/upload_file`: Sube un archivo genérico (como `.pkl`) a S3.
- `POST /pacientes/{dni}/align_with_cr13`: Inicia el proceso de alineamiento con BLAST.
- `POST /pacientes/{dni}/process_embedding`: Inicia la generación de embeddings con NVIDIA NIM.
- `POST /predictions/{dni}`: Genera predicciones de ML usando un archivo de embedding específico (enviado como form-data).

## 6. Testing y Quality Assurance

### Testing automatizado

- **Infraestructura (AWS CDK):** El proyecto incluye una estructura básica para tests unitarios del stack de CDK en `aws-cloud/test/aws-cloud.test.ts` usando `ts-jest`.
- **Recomendaciones:**
    - **Backend:** Implementar tests unitarios y de integración con `pytest`.
    - **Frontend:** Implementar tests unitarios y de componentes con `jest` y `React Testing Library`.

### Testing manual

Se recomienda seguir los flujos de usuario clave:
1.  Registro y login de doctor.
2.  Creación de un nuevo paciente y navegación a su perfil.
3.  Subida de un archivo FASTA.
4.  Ejecución del alineamiento.
5.  Carga de la secuencia en el `DNAViewer`.
6.  Exportación de mismatches desde el `DNAViewer`.
7.  Generación de embeddings a partir del archivo de mismatches.
8.  Generación de predicciones de ML a partir del embedding `.pkl` creado.
9.  Verificación de la correcta visualización de todos los datos en el frontend.

### CI/CD

El stack de CDK en `aws-cloud/` está preparado para un despliegue a través de un pipeline de CI/CD, ya que define un `deployRoleArn`. Sin embargo, el proyecto no incluye un archivo de configuración de pipeline (p. ej., `.github/workflows/`).

## 7. Troubleshooting

### Problemas comunes

- **Error de conexión Frontend -> Backend:**
    - Asegúrate de que los contenedores Docker estén en ejecución (`docker-compose ps`).
    - Verifica que el backend esté corriendo en el puerto 8000.
    - Revisa la configuración del proxy en `frontend/vite.config.ts`.

- **Errores de BLAST en el backend:**
    - **Causa:** El toolkit `BLAST+` no está instalado o no está en el `PATH` del sistema.
    - **Solución:** Instala `BLAST+` y asegúrate de que los comandos `makeblastdb` y `blastn` se puedan ejecutar desde cualquier terminal.

- **Errores de la API de NVIDIA NIM (401/500):**
    - **Causa:** La variable de entorno `NVIDIA_NIM_KEY` no está configurada o es incorrecta.
    - **Solución:** Verifica la API key en tu archivo `.env`.

- **Errores de acceso a S3 (403 Forbidden):**
    - **Causa:** Las credenciales de AWS en `.env` son incorrectas o no tienen los permisos necesarios para el bucket S3.
    - **Solución:** Verifica las credenciales y las políticas de IAM asociadas.

- **La base de datos no se inicia:**
    - **Causa:** Puede haber un conflicto de puertos si ya tienes un servicio corriendo en el puerto 5432.
    - **Solución:** Detén el servicio en conflicto o cambia el puerto en `docker-compose.yml`.

### Logs y monitoreo

- **Local:** Utiliza `docker-compose logs -f <service_name>` (p. ej., `backend`, `frontend`) para ver los logs en tiempo real.
- **Cloud:** Utiliza **AWS CloudWatch** para monitorear los logs y métricas de los servicios desplegados (Aurora, S3, etc.).

## 8. Seguridad

### Autenticación y autorización

- **Autenticación:** Se implementa un sistema basado en tokens JWT. Al hacer login, el backend genera un token (`python-jose`) que el frontend almacena y envía con cada petición a rutas protegidas.
- **Autorización:** Las rutas de la API están protegidas con `Depends(auth.get_current_doctor)`. El backend verifica que un doctor solo pueda acceder o modificar los datos de *sus propios* pacientes.

### Protección de datos

- **Contraseñas:** Las contraseñas de los doctores se hashean antes de guardarse en la base de datos utilizando `passlib[bcrypt]` (`app/auth.py`).
- **Datos en Tránsito:** Se recomienda configurar un proxy inverso (como Nginx) con SSL/TLS en producción.
- **Datos en Reposo:**
    - La información de la base de datos está protegida por las credenciales de acceso.
    - Los archivos en S3 están en un bucket privado por defecto. El acceso se gestiona a través de las credenciales de AWS del backend.

### Seguridad de la aplicación

- **Gestión de Secretos:** Todas las claves y credenciales se gestionan a través de variables de entorno (cargadas desde un archivo `.env` que no debe ser subido al control de versiones).
- **CORS:** El backend utiliza `CORSMiddleware` para restringir las peticiones a orígenes permitidos.
- **Validación de Entradas:** FastAPI, junto con Pydantic (`app/schemas.py`), valida automáticamente los tipos de datos y formatos de las peticiones entrantes.