# Deploy - PrevenIA

La arquitectura de prevenia se divide en tres partes

## Frontend

El frontend utiliza react con algunas dependencias. El despliegue se puede hacer standalone o en conjunto con el backend mediante el docker compose. 

En ambos casos se puede usar el node package manager (npm), pero es recomendable usar *bun* que destaca por encima del primero por su velocidad.

```bash
bun/npm install && bun/npm run build
```

## Backend

Primero instalamos los requerimientos. Se recomienda usar uv para la instalación más rápida de estos.

```bash
uv venv && source .venv/bin/activate && uv pip install -r requirements
```

El backend esta desarrollado en fastapi, desplegarlo es tan simple como correr el siguiente comando.

```bash
uvicorn main:app --host 0.0.0.0 --port 80
```

El backend en startup se asegurará de tener los modelos para las predicciones cargados, también la base de datos para queries de blastn, sino creará una; también, cargará a memoria el cromosoma 13 para hacer los alineamientos y demás operaciones así que puede tardar un poco.

Este proceso se realiza igual en el Dockerfile

## Cloud

El despliegue cloud se realiza de manera automática mediante aws-cdk. Configura tus credenciales, localización y demás para usar aws-cli. Después, ejecuta bootstrap con tu account id que se puede obtener del siguiente comando.

```bash
aws sts get-caller-identity --query Account --output text
```

Boostrap usando el template registrado en el repositorio si tienes problemas de roles

```bash
cdk bootstrap -r "arn:aws:iam::<your-aws-account-id>:role/<your-existing-role>" --profile "<your-profile-name>" --template /path/to/aws-academy-template.yaml
```

Ahora solo queda hacer deploy

```bash
cdk deploy
```

Esto se encargará de generar los servicios de s3 y aurora. Copia del output de este comando los valores necesarios que tendrás que poner en el .env del backend


**Evo 2**: Ve a nvidia-nim, crea una cuenta y genera un token que tendrás que usar para generar los embeddings de evo 2 que serán luego procesados por nuestros modelos para dar la predicción final.

### Env

el .env debe ir en la carpeta /backend
```bash
S3_BUCKET_NAME=<nombre del bucket del output>
AWS_REGION=us-east-1
AURORA_SECRET_ARN=<tu secreto>
AURORA_HOST=<el host de aurora>
AURORA_PORT=5432
NVIDIA_NIM_KEY=<key de nvidia nim para ejecutar los embeddings de evo2>

DATABASE_URL_LOCAL=<database local por si no funciona aurora>

AWS_ACCESS_KEY_ID=<info de la cuenta>
AWS_SECRET_ACCESS_KEY=<info de la cuenta>
AWS_SESSION_TOKEN=<info de la cuenta>
```

## Docker

Todo esto se puede hacer orquestado por docker-compose.

```bash
docker-compose up --build
```
