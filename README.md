# ETL Medallion Project

Este proyecto implementa una arquitectura ETL (Extract, Transform, Load) basada en el patrón Medallion, utilizando contenedores Docker para la orquestación y procesamiento de datos industriales. El flujo de datos se divide en tres capas principales: Bronze, Silver y Gold, cada una con su propio propósito y procesamiento.

## Estructura del Proyecto

```
ETL/
├── docker-compose.yml
├── dockerfile
├── requirements.txt
├── bronze/
│   └── data/
├── capa_bronze/
│   ├── config.py
│   ├── dockerfile
│   ├── extract.py
│   ├── main.py
│   ├── storage.py
│   └── __pycache__/
├── capa_silver/
│   ├── config.py
│   ├── consolidar.py
│   ├── dockerfile
│   ├── limpieza.py
│   ├── loader.py
│   ├── main.py
│   └── silver/
│       └── data/
└── data/
    ├── bronze/
    │   └── *.parquet
    └── silver/
        └── silver_data.parquet
```

## Descripción de Carpetas y Archivos

### 1. `capa_bronze/`
**Funcionalidad:**
- Implementa la extracción de datos desde fuentes externas (por ejemplo, PI Web API) y los almacena en la base de datos de la capa Bronze.
- Contiene scripts para configuración (`config.py`), extracción (`extract.py`), almacenamiento (`storage.py`) y el punto de entrada (`main.py`).
- El `dockerfile` permite construir la imagen de este servicio para su ejecución en Docker.

**Implementación:**
- Los datos extraídos se guardan en formato Parquet en la carpeta `data/bronze/`.
- El proceso es orquestado por el servicio `etl_bronze` definido en `docker-compose.yml`.

### 2. `capa_silver/`
**Funcionalidad:**
- Realiza la transformación y limpieza de los datos provenientes de la capa Bronze.
- Incluye scripts para configuración (`config.py`), limpieza (`limpieza.py`), consolidación (`consolidar.py`), carga (`loader.py`) y el punto de entrada (`main.py`).
- El `dockerfile` permite construir la imagen de este servicio para su ejecución en Docker.

**Implementación:**
- Los datos transformados se almacenan en la carpeta `data/silver/` y pueden ser cargados en la base de datos Silver.
- El proceso es orquestado por el servicio `etl_silver` definido en `docker-compose.yml`.

### 3. `data/`
**Funcionalidad:**
- Almacena los archivos de datos en formato Parquet generados por las capas Bronze y Silver.
- `bronze/`: contiene los datos extraídos y sin procesar.
- `silver/`: contiene los datos transformados y listos para análisis o carga en bases de datos.

### 4. `docker-compose.yml`
**Funcionalidad:**
- Orquesta la ejecución de los servicios ETL y las bases de datos Silver y Gold mediante contenedores Docker.
- Define los volúmenes para persistencia de datos y las variables de entorno necesarias.

### 5. `dockerfile`
**Funcionalidad:**
- Define la imagen base y los pasos para instalar dependencias y copiar el código de la capa Silver.
- Permite construir el entorno de ejecución para los servicios ETL.

### 6. `requirements.txt`
**Funcionalidad:**
- Lista las dependencias de Python necesarias para ejecutar los scripts de extracción, transformación y carga.

## Flujo de Datos
1. **Extracción (Bronze):**
   - El servicio `etl_bronze` extrae datos de fuentes externas y los almacena en `data/bronze/`.
2. **Transformación (Silver):**
   - El servicio `etl_silver` toma los datos de Bronze, los limpia y transforma, y los almacena en `data/silver/` o en la base de datos Silver.
3. **Carga (Gold):**
   - Los datos finales pueden ser cargados en la base de datos Gold para su uso en modelos de machine learning.

## Implementación con Docker
- Cada capa se ejecuta como un contenedor independiente, facilitando la escalabilidad y el mantenimiento.
- El uso de volúmenes garantiza la persistencia de los datos entre ejecuciones.
- Las bases de datos Silver y Gold se implementan como contenedores PostgreSQL.

## Cómo ejecutar el proyecto
1. Instala Docker y Docker Compose.
2. Configura las variables de entorno en el archivo `.env`.
3. Ejecuta:
   ```bash
   docker-compose up --build
   ```
4. Los datos procesados estarán disponibles en la carpeta `data/` y en las bases de datos Silver y Gold.

## Notas adicionales
- El proyecto está diseñado para ser orquestado por Airflow, permitiendo el reentrenamiento automático de modelos de machine learning.
- Los scripts pueden ser adaptados para diferentes fuentes de datos y procesos de transformación según las necesidades del usuario.

---

**Autor:**
- jelch

**Licencia:**
- MIT
# ETL_Docker
