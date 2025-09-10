# Sistema de Videos y Ranking

[![Ver el video corto en YouTube](https://img.youtube.com/vi/LyWnp02K7Fs/maxresdefault.jpg)](https://www.youtube.com/watch?v=LyWnp02K7Fs)

[![Video Demo](https://img.shields.io/badge/🎥_Video_Demo-YouTube-red?style=for-the-badge&logo=youtube)](https://youtu.be/eRjMitL2NRw)

> **🎬 [Ver Demo del Sistema en Acción](https://youtu.be/eRjMitL2NRw)** - Demostración completa del funcionamiento del sistema

[![Ver el video en YouTube](https://img.youtube.com/vi/eRjMitL2NRw/maxresdefault.jpg)](https://www.youtube.com/watch?v=eRjMitL2NRw)



Sistema distribuido para procesamiento de videos con arquitectura de microservicios, implementando patrones de mensajería asíncrona y observabilidad completa.

## 👥 Equipo de Desarrollo
 
- **Ricardo Andres Leyva Osorio** - r.leyva@uniandes.edu.co - Developer
- **Edda Camila Rodriguez Mojica** - ec.rodriguez@uniandes.edu.co - Developer
- **Cristian David Paredes Bravo** - c.paredesb@uniandes.edu.co - Developer
- **Andrea Carolina Cely Duarte** - a.celyd@uniandes.edu.co - Developer
- **Juan Carlos Martinez Muñoz** - jc.martinezm1@uniandes.edu.co - Developer

## Integración con sonar cloud
https://sonarcloud.io/organizations/tatoand97/projects

![Evidencia SonarCloud](Evidencia-sonar-cloud.png)



## 🏗️ Arquitectura del Sistema

### Vista General de la Arquitectura

```mermaid
graph TB
    subgraph "Frontend Layer"
        UI[Web UI/Client]
    end
    
    subgraph "API Gateway"
        NGINX[Nginx Reverse Proxy]
    end
    
    subgraph "Core Services"
        API[API Service]
    end
    
    subgraph "Message Broker"
        RMQ[RabbitMQ]
        RMQ_DLX[Dead Letter Exchange]
        RMQ_DLQ[Dead Letter Queue]
    end
    
    subgraph "Worker Services"
        WK1[EditVideo Worker]
        WK2[TrimVideo Worker]
        WK3[Watermarking Worker]
        WK4[AudioRemoval Worker]
        WK5[AdminCache Worker]
        WK6[StatesMachine Worker]
        WK7[GossipOpenClose Worker]
    end
    
    subgraph "Storage Layer"
        PG[(PostgreSQL)]
        MINIO[MinIO Object Storage]
        REDIS[(Redis Cache)]
    end
    
    subgraph "Observability Stack"
        PROM[Prometheus]
        GRAF[Grafana]
        LOKI[Loki]
        PROMTAIL[Promtail]
        JAEGER[Jaeger]
    end
    
    UI --> NGINX
    NGINX --> API
    NGINX --> GRAF
    NGINX --> JAEGER
    NGINX --> MINIO
    NGINX --> RMQ
    
    API --> RMQ
    API --> PG
    API --> REDIS
    API --> MINIO
    
    RMQ --> WK1
    RMQ --> WK2
    RMQ --> WK3
    RMQ --> WK4
    RMQ --> WK5
    RMQ --> WK6
    RMQ --> WK7
    
    RMQ_DLX --> RMQ_DLQ
    
    WK1 --> PG
    WK1 --> MINIO
    WK2 --> PG
    WK2 --> MINIO
    WK3 --> PG
    WK3 --> MINIO
    WK4 --> PG
    WK4 --> MINIO
    WK5 --> REDIS
    WK6 --> PG
    WK7 --> PG
    
    PROM --> RMQ
    PROM --> LOKI
    GRAF --> PROM
    GRAF --> LOKI
    PROMTAIL --> LOKI
    
    style API fill:#e1f5fe
    style WK1 fill:#f3e5f5
    style WK2 fill:#f3e5f5
    style WK3 fill:#f3e5f5
    style WK4 fill:#f3e5f5
    style WK5 fill:#f3e5f5
    style WK6 fill:#f3e5f5
    style WK7 fill:#f3e5f5
```

### Arquitectura de Microservicios

```mermaid
C4Context
    title Diagrama de Contexto - Sistema de Videos y Ranking
    
    Person(user, "Usuario", "Sube y procesa videos")
    System(videoSystem, "Sistema de Videos", "Procesa videos con múltiples operaciones")
    
    System_Ext(storage, "MinIO Storage", "Almacenamiento de objetos")
    System_Ext(database, "PostgreSQL", "Base de datos relacional")
    System_Ext(cache, "Redis", "Cache en memoria")
    System_Ext(monitoring, "Stack Observabilidad", "Prometheus, Grafana, Loki, Jaeger")
    
    Rel(user, videoSystem, "Usa")
    Rel(videoSystem, storage, "Almacena videos")
    Rel(videoSystem, database, "Persiste metadatos")
    Rel(videoSystem, cache, "Cache de datos")
    Rel(videoSystem, monitoring, "Métricas y logs")
```

### Diagrama de Componentes

```mermaid
graph LR
    subgraph "Video Processing Pipeline"
        A[Video Upload] --> B[Queue Message]
        B --> C{Worker Type}
        
        C -->|Edit| D[EditVideo Worker]
        C -->|Trim| E[TrimVideo Worker]
        C -->|Watermark| F[Watermarking Worker]
        C -->|Audio| G[AudioRemoval Worker]
        
        D --> H[Processed Video]
        E --> H
        F --> H
        G --> H
        
        H --> I[Update Database]
        H --> J[Store in MinIO]
    end
    
    subgraph "State Management"
        K[StatesMachine Worker] --> L[State Updates]
        L --> M[Database]
    end
    
    subgraph "Cache Management"
        N[AdminCache Worker] --> O[Redis Updates]
    end
    
    subgraph "Communication"
        P[GossipOpenClose Worker] --> Q[Service Discovery]
    end
```

## 🔄 Diagramas de Secuencia

### Procesamiento de Video

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant RabbitMQ
    participant Worker
    participant MinIO
    participant PostgreSQL
    participant Redis
    
    Client->>API: POST /upload-video
    API->>MinIO: Store raw video
    API->>PostgreSQL: Create video record
    API->>RabbitMQ: Publish processing message
    API->>Client: Return job ID
    
    RabbitMQ->>Worker: Consume message
    Worker->>MinIO: Download raw video
    Worker->>Worker: Process video
    Worker->>MinIO: Upload processed video
    Worker->>PostgreSQL: Update video status
    Worker->>Redis: Cache result
    Worker->>RabbitMQ: Ack message
    
    Note over Worker: If processing fails
    Worker->>RabbitMQ: Nack message
    RabbitMQ->>RabbitMQ: Retry or DLQ
```

### Manejo de Errores y Dead Letter Queue

```mermaid
sequenceDiagram
    participant RabbitMQ
    participant Worker
    participant DLX
    participant DLQ
    participant Monitor
    
    RabbitMQ->>Worker: Deliver message
    Worker->>Worker: Process fails
    Worker->>RabbitMQ: Nack message
    
    alt Retry attempts < Max
        RabbitMQ->>RabbitMQ: Requeue message
        RabbitMQ->>Worker: Redeliver message
    else Max retries reached
        RabbitMQ->>DLX: Route to Dead Letter Exchange
        DLX->>DLQ: Store in Dead Letter Queue
        DLQ->>Monitor: Alert failed message
    end
```

### Cache Management

```mermaid
sequenceDiagram
    participant API
    participant Redis
    participant AdminCache
    participant PostgreSQL
    
    API->>Redis: GET cached data
    alt Cache hit
        Redis->>API: Return cached data
    else Cache miss
        API->>PostgreSQL: Query database
        PostgreSQL->>API: Return data
        API->>Redis: Store in cache
    end
    
    Note over AdminCache: Background cache refresh
    AdminCache->>PostgreSQL: Query updated data
    AdminCache->>Redis: Update cache
```

## 🛠️ Tecnologías y Componentes

### Core Services
- **API Service**: Servicio principal REST API
- **Workers**: 7 workers especializados para diferentes tareas

### Message Broker
- **RabbitMQ**: Sistema de mensajería con dead letter queues
- **Exchanges**: `orders.dlx` para manejo de errores
- **Queues**: `orders` principal, `orders.dlq` para mensajes fallidos

### Storage
- **PostgreSQL**: Base de datos principal
- **MinIO**: Almacenamiento de objetos para videos
- **Redis**: Cache en memoria

### Observability
- **Prometheus**: Métricas y monitoreo
- **Grafana**: Dashboards y visualización
- **Loki**: Agregación de logs
- **Promtail**: Recolección de logs
- **Jaeger**: Distributed tracing

### Infrastructure
- **Nginx**: Reverse proxy y load balancer
- **Docker**: Containerización
- **Docker Compose**: Orquestación local

## 🚀 Workers Especializados

### 1. EditVideo Worker
- **Función**: Edición general de videos
- **Operaciones**: Cortes, filtros, efectos
- **Storage**: MinIO para videos, PostgreSQL para metadatos

### 2. TrimVideo Worker
- **Función**: Recorte de videos
- **Operaciones**: Corte por tiempo, segmentación
- **Optimización**: Procesamiento eficiente de segmentos

### 3. Watermarking Worker
- **Función**: Aplicación de marcas de agua
- **Operaciones**: Overlay de imágenes/texto
- **Configuración**: Posición, transparencia, tamaño

### 4. AudioRemoval Worker
- **Función**: Eliminación de audio
- **Operaciones**: Extracción de pistas de audio
- **Output**: Videos sin audio

### 5. AdminCache Worker
- **Función**: Gestión de cache administrativo
- **Operaciones**: Actualización de cache, limpieza
- **Target**: Redis cache management

### 6. StatesMachine Worker
- **Función**: Gestión de estados del sistema
- **Operaciones**: Transiciones de estado, validaciones
- **Persistence**: PostgreSQL

### 7. GossipOpenClose Worker
- **Función**: Comunicación entre servicios
- **Operaciones**: Service discovery, health checks
- **Protocol**: Gossip protocol implementation

## 🗄️ Estructura de Base de Datos

### Diagrama Entidad-Relación

```mermaid
erDiagram
    VIDEOS {
        uuid id PK
        varchar filename
        bigint size
        decimal duration
        varchar status
        varchar original_path
        varchar processed_path
        timestamp created_at
        timestamp updated_at
        uuid user_id FK
    }
    
    JOBS {
        uuid id PK
        uuid video_id FK
        varchar operation
        varchar status
        varchar worker_type
        integer attempts
        text error_message
        json parameters
        timestamp created_at
        timestamp started_at
        timestamp completed_at
    }
    
    USERS {
        uuid id PK
        varchar username
        varchar email
        varchar password_hash
        timestamp created_at
        timestamp last_login
    }
    
    VIDEO_RANKINGS {
        uuid id PK
        uuid video_id FK
        integer score
        integer views
        integer likes
        integer dislikes
        timestamp updated_at
    }
    
    PROCESSING_LOGS {
        uuid id PK
        uuid job_id FK
        varchar level
        text message
        json metadata
        timestamp created_at
    }
    
    SERVICE_STATES {
        uuid id PK
        varchar service_name
        varchar state
        json configuration
        timestamp updated_at
    }
    
    VIDEOS ||--o{ JOBS : "has"
    USERS ||--o{ VIDEOS : "owns"
    VIDEOS ||--|| VIDEO_RANKINGS : "ranked"
    JOBS ||--o{ PROCESSING_LOGS : "logs"
```

### Definiciones de Tablas

#### Videos
```sql
CREATE TABLE videos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    filename VARCHAR(255) NOT NULL,
    size BIGINT NOT NULL,
    duration DECIMAL(10,2),
    status VARCHAR(50) DEFAULT 'pending',
    original_path VARCHAR(500),
    processed_path VARCHAR(500),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    user_id UUID REFERENCES users(id)
);

CREATE INDEX idx_videos_status ON videos(status);
CREATE INDEX idx_videos_user_id ON videos(user_id);
CREATE INDEX idx_videos_created_at ON videos(created_at);
```

#### Jobs
```sql
CREATE TABLE jobs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    video_id UUID NOT NULL REFERENCES videos(id),
    operation VARCHAR(50) NOT NULL,
    status VARCHAR(50) DEFAULT 'pending',
    worker_type VARCHAR(50),
    attempts INTEGER DEFAULT 0,
    error_message TEXT,
    parameters JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    started_at TIMESTAMP,
    completed_at TIMESTAMP
);

CREATE INDEX idx_jobs_video_id ON jobs(video_id);
CREATE INDEX idx_jobs_status ON jobs(status);
CREATE INDEX idx_jobs_worker_type ON jobs(worker_type);
CREATE INDEX idx_jobs_created_at ON jobs(created_at);
```

#### Users
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR(100) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP
);

CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_email ON users(email);
```

#### Video Rankings
```sql
CREATE TABLE video_rankings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    video_id UUID UNIQUE NOT NULL REFERENCES videos(id),
    score INTEGER DEFAULT 0,
    views INTEGER DEFAULT 0,
    likes INTEGER DEFAULT 0,
    dislikes INTEGER DEFAULT 0,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_rankings_score ON video_rankings(score DESC);
CREATE INDEX idx_rankings_views ON video_rankings(views DESC);
```

#### Processing Logs
```sql
CREATE TABLE processing_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    job_id UUID NOT NULL REFERENCES jobs(id),
    level VARCHAR(20) NOT NULL,
    message TEXT NOT NULL,
    metadata JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_logs_job_id ON processing_logs(job_id);
CREATE INDEX idx_logs_level ON processing_logs(level);
CREATE INDEX idx_logs_created_at ON processing_logs(created_at);
```

#### Service States
```sql
CREATE TABLE service_states (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    service_name VARCHAR(100) UNIQUE NOT NULL,
    state VARCHAR(50) NOT NULL,
    configuration JSONB,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_states_service_name ON service_states(service_name);
```

### Enums y Constraints

```sql
-- Video status enum
ALTER TABLE videos ADD CONSTRAINT check_video_status 
    CHECK (status IN ('pending', 'processing', 'completed', 'failed', 'cancelled'));

-- Job status enum
ALTER TABLE jobs ADD CONSTRAINT check_job_status 
    CHECK (status IN ('pending', 'processing', 'completed', 'failed', 'retrying'));

-- Job operation enum
ALTER TABLE jobs ADD CONSTRAINT check_job_operation 
    CHECK (operation IN ('edit', 'trim', 'watermark', 'audio_removal'));

-- Worker type enum
ALTER TABLE jobs ADD CONSTRAINT check_worker_type 
    CHECK (worker_type IN ('editvideo', 'trimvideo', 'watermarking', 'audioremoval'));

-- Log level enum
ALTER TABLE processing_logs ADD CONSTRAINT check_log_level 
    CHECK (level IN ('DEBUG', 'INFO', 'WARN', 'ERROR', 'FATAL'));
```

### Triggers y Funciones

```sql
-- Update timestamp trigger
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER update_videos_updated_at BEFORE UPDATE ON videos
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_rankings_updated_at BEFORE UPDATE ON video_rankings
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_states_updated_at BEFORE UPDATE ON service_states
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

### Vistas Útiles

```sql
-- Vista de videos con información de jobs
CREATE VIEW video_processing_status AS
SELECT 
    v.id,
    v.filename,
    v.status as video_status,
    COUNT(j.id) as total_jobs,
    COUNT(CASE WHEN j.status = 'completed' THEN 1 END) as completed_jobs,
    COUNT(CASE WHEN j.status = 'failed' THEN 1 END) as failed_jobs,
    MAX(j.completed_at) as last_processed
FROM videos v
LEFT JOIN jobs j ON v.id = j.video_id
GROUP BY v.id, v.filename, v.status;

-- Vista de ranking de videos
CREATE VIEW top_videos AS
SELECT 
    v.id,
    v.filename,
    vr.score,
    vr.views,
    vr.likes,
    vr.dislikes,
    (vr.likes::float / NULLIF(vr.likes + vr.dislikes, 0)) as like_ratio
FROM videos v
JOIN video_rankings vr ON v.id = vr.video_id
WHERE v.status = 'completed'
ORDER BY vr.score DESC, vr.views DESC;
```

## 📋 API Documentation

### Swagger/OpenAPI Specification

```yaml
openapi: 3.0.3
info:
  title: Sistema de Videos y Ranking API
  version: "1.0.0"
  description: API para procesamiento distribuido de videos con arquitectura de microservicios
servers:
  - url: http://localhost:8080
    description: Desarrollo local
  - url: https://api.videorank.com
    description: Producción

paths:
  /health:
    get:
      summary: Health check del sistema
      tags: [Health]
      responses:
        '200':
          description: Sistema saludable
          content:
            application/json:
              schema:
                type: object
                properties:
                  status:
                    type: string
                    enum: [healthy, degraded, unhealthy]
                  services:
                    type: object
                    properties:
                      database: { type: string }
                      redis: { type: string }
                      rabbitmq: { type: string }
                      minio: { type: string }

  /metrics:
    get:
      summary: Métricas del sistema
      tags: [Health]
      responses:
        '200':
          description: Métricas en formato Prometheus
          content:
            text/plain:
              schema:
                type: string

  /users:
    post:
      summary: Crear nuevo usuario
      tags: [Users]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [username, email, password]
              properties:
                username: { type: string, minLength: 3 }
                email: { type: string, format: email }
                password: { type: string, minLength: 8 }
      responses:
        '201':
          description: Usuario creado exitosamente
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'

  /videos:
    post:
      summary: Subir video para procesamiento
      tags: [Videos]
      requestBody:
        required: true
        content:
          multipart/form-data:
            schema:
              type: object
              required: [file, operation]
              properties:
                file:
                  type: string
                  format: binary
                operation:
                  type: string
                  enum: [edit, trim, watermark, audio_removal]
                parameters:
                  type: object
      responses:
        '202':
          description: Video aceptado para procesamiento
          content:
            application/json:
              schema:
                type: object
                properties:
                  job_id: { type: string, format: uuid }
                  video_id: { type: string, format: uuid }
                  status: { type: string }
    get:
      summary: Listar videos
      tags: [Videos]
      parameters:
        - name: status
          in: query
          schema:
            type: string
            enum: [pending, processing, completed, failed, cancelled]
        - name: limit
          in: query
          schema: { type: integer, default: 20 }
        - name: offset
          in: query
          schema: { type: integer, default: 0 }
      responses:
        '200':
          description: Lista de videos
          content:
            application/json:
              schema:
                type: object
                properties:
                  videos:
                    type: array
                    items:
                      $ref: '#/components/schemas/Video'
                  total: { type: integer }

  /videos/{id}:
    get:
      summary: Obtener video por ID
      tags: [Videos]
      parameters:
        - name: id
          in: path
          required: true
          schema: { type: string, format: uuid }
      responses:
        '200':
          description: Detalles del video
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Video'
    delete:
      summary: Eliminar video
      tags: [Videos]
      parameters:
        - name: id
          in: path
          required: true
          schema: { type: string, format: uuid }
      responses:
        '204':
          description: Video eliminado exitosamente

  /videos/{id}/status:
    get:
      summary: Estado del procesamiento
      tags: [Videos]
      parameters:
        - name: id
          in: path
          required: true
          schema: { type: string, format: uuid }
      responses:
        '200':
          description: Estado actual del procesamiento
          content:
            application/json:
              schema:
                type: object
                properties:
                  video_id: { type: string, format: uuid }
                  status:
                    type: string
                    enum: [pending, processing, completed, failed, cancelled]
                  progress: { type: integer, minimum: 0, maximum: 100 }
                  message: { type: string }
                  current_operation: { type: string }

  /jobs:
    get:
      summary: Listar trabajos de procesamiento
      tags: [Jobs]
      parameters:
        - name: status
          in: query
          schema:
            type: string
            enum: [pending, processing, completed, failed, retrying]
        - name: worker_type
          in: query
          schema:
            type: string
            enum: [editvideo, trimvideo, watermarking, audioremoval]
      responses:
        '200':
          description: Lista de trabajos
          content:
            application/json:
              schema:
                type: object
                properties:
                  jobs:
                    type: array
                    items:
                      $ref: '#/components/schemas/Job'
                  total: { type: integer }

  /jobs/{id}/retry:
    post:
      summary: Reintentar trabajo fallido
      tags: [Jobs]
      parameters:
        - name: id
          in: path
          required: true
          schema: { type: string, format: uuid }
      responses:
        '202':
          description: Trabajo reencolado para reintento
          content:
            application/json:
              schema:
                type: object
                properties:
                  job_id: { type: string, format: uuid }
                  status: { type: string }
                  message: { type: string }

  /rankings:
    get:
      summary: Obtener ranking de videos
      tags: [Rankings]
      parameters:
        - name: limit
          in: query
          schema: { type: integer, default: 10 }
        - name: offset
          in: query
          schema: { type: integer, default: 0 }
      responses:
        '200':
          description: Ranking de videos
          content:
            application/json:
              schema:
                type: object
                properties:
                  rankings:
                    type: array
                    items:
                      $ref: '#/components/schemas/VideoRanking'
                  total: { type: integer }

  /rankings/{video_id}/vote:
    post:
      summary: Votar por un video
      tags: [Rankings]
      parameters:
        - name: video_id
          in: path
          required: true
          schema: { type: string, format: uuid }
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [vote_type]
              properties:
                vote_type:
                  type: string
                  enum: [like, dislike]
      responses:
        '200':
          description: Voto registrado exitosamente
          content:
            application/json:
              schema:
                type: object
                properties:
                  message: { type: string }
                  current_score: { type: integer }

components:
  schemas:
    User:
      type: object
      properties:
        id: { type: string, format: uuid }
        username: { type: string }
        email: { type: string, format: email }
        created_at: { type: string, format: date-time }
        last_login: { type: string, format: date-time }

    Video:
      type: object
      properties:
        id: { type: string, format: uuid }
        filename: { type: string }
        size: { type: integer, format: int64 }
        duration: { type: number, format: float }
        status:
          type: string
          enum: [pending, processing, completed, failed, cancelled]
        original_path: { type: string }
        processed_path: { type: string }
        created_at: { type: string, format: date-time }
        updated_at: { type: string, format: date-time }
        user_id: { type: string, format: uuid }
        download_url: { type: string, format: uri }

    Job:
      type: object
      properties:
        id: { type: string, format: uuid }
        video_id: { type: string, format: uuid }
        operation:
          type: string
          enum: [edit, trim, watermark, audio_removal]
        status:
          type: string
          enum: [pending, processing, completed, failed, retrying]
        worker_type:
          type: string
          enum: [editvideo, trimvideo, watermarking, audioremoval]
        attempts: { type: integer, minimum: 0 }
        error_message: { type: string }
        parameters: { type: object }
        created_at: { type: string, format: date-time }
        started_at: { type: string, format: date-time }
        completed_at: { type: string, format: date-time }

    VideoRanking:
      type: object
      properties:
        video_id: { type: string, format: uuid }
        filename: { type: string }
        score: { type: integer }
        views: { type: integer }
        likes: { type: integer }
        dislikes: { type: integer }
        rank: { type: integer }
        like_ratio: { type: number, format: float }
        updated_at: { type: string, format: date-time }

    Error:
      type: object
      properties:
        error: { type: string }
        message: { type: string }
        code: { type: integer }
        timestamp: { type: string, format: date-time }
```

### Endpoints Principales

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/videos` | Subir video para procesamiento |
| GET | `/videos` | Listar todos los videos |
| GET | `/videos/{id}` | Obtener detalles de un video |
| GET | `/videos/{id}/status` | Estado del procesamiento |
| GET | `/health` | Health check del sistema |
| GET | `/metrics` | Métricas para Prometheus |

### Códigos de Respuesta

- **200**: Operación exitosa
- **202**: Aceptado para procesamiento
- **400**: Error en la petición
- **404**: Recurso no encontrado
- **500**: Error interno del servidor
- **503**: Servicio no disponible

## 📊 Monitoreo y Observabilidad

### Métricas (Prometheus)
- **RabbitMQ**: Queue depth, message rates, consumer lag
- **Loki**: Log ingestion rates, query performance
- **System**: CPU, memory, disk usage
- **Application**: Processing times, error rates

### Logs (Loki + Promtail)
- **Centralized logging**: Todos los servicios
- **Log aggregation**: Promtail recolecta de containers
- **Query interface**: Grafana para búsqueda

### Tracing (Jaeger)
- **Distributed tracing**: Seguimiento de requests
- **Performance analysis**: Latencia entre servicios
- **Error tracking**: Identificación de fallos

### Dashboards (Grafana)
- **System overview**: Estado general del sistema
- **Worker performance**: Métricas por worker
- **Queue monitoring**: Estado de colas RabbitMQ
- **Error tracking**: Análisis de errores

## 🔧 Configuración y Despliegue

### Variables de Entorno
```bash
# Database
POSTGRES_USER=app_user
POSTGRES_PASSWORD=app_password
POSTGRES_DB=videorank
DATABASE_URL=postgres://app_user:app_password@postgres:5432/videorank

# MinIO
MINIO_ROOT_USER=minio
MINIO_ROOT_PASSWORD=minio12345
MINIO_ENDPOINT=minio:9000

# RabbitMQ
RABBITMQ_DEFAULT_USER=admin
RABBITMQ_DEFAULT_PASS=admin
RABBITMQ_URL=amqp://admin:admin@rabbitmq:5672/

# Workers
MAX_RETRIES=3
MAX_QUEUE_LENGTH=1000
```

### Puertos de Servicios
- **Nginx Proxy**: 8080-8084
- **PostgreSQL**: 5432
- **Redis**: 6379
- **RabbitMQ**: 5672 (AMQP), 15672 (UI)
- **MinIO**: 9000 (API), 9001 (Console)
- **Prometheus**: 9090
- **Grafana**: 3000
- **Loki**: 3100
- **Jaeger**: 16686 (UI), 4317/4318 (OTLP)

### Comandos de Despliegue
```bash
# Iniciar todos los servicios
docker-compose up -d

# Ver logs de servicios
docker-compose logs -f [service-name]

# Escalar workers
docker-compose up -d --scale editvideo-worker=3

# Detener servicios
docker-compose down
```

## 🔒 Seguridad y Resilencia

### Message Reliability
- **Dead Letter Queues**: Manejo de mensajes fallidos
- **Message TTL**: 60 segundos timeout
- **Retry Logic**: Máximo 3 reintentos
- **Acknowledgments**: Confirmación manual de procesamiento

### Data Persistence
- **Volume Mounting**: Datos persistentes en volumes
- **Backup Strategy**: Snapshots automáticos
- **Health Checks**: Monitoreo de servicios críticos

### Network Security
- **Internal Networks**: Comunicación entre containers
- **Reverse Proxy**: Nginx como punto de entrada único
- **Service Isolation**: Containers aislados

## 📈 Escalabilidad

### Horizontal Scaling
- **Worker Scaling**: Múltiples instancias por worker type
- **Load Balancing**: Nginx distribuye carga
- **Queue Distribution**: RabbitMQ maneja distribución

### Performance Optimization
- **Caching Strategy**: Redis para datos frecuentes
- **Async Processing**: Workers procesan en background
- **Resource Limits**: Containers con límites definidos

## 🧪 Testing

### Estructura de Tests
```
tests/
├── unit/
│   ├── application/
│   └── infrastructure/
└── mocks/
```

### Coverage Reports
- **Coverage files**: `coverage.out` por servicio
- **HTML Reports**: `coverage.html` disponible
- **CI Integration**: Tests automáticos en pipeline

## 📚 Documentación Adicional

- **API Documentation**: Swagger/OpenAPI specs
- **Worker Specifications**: Documentación detallada por worker
- **Deployment Guide**: Guía de despliegue en producción
- **Troubleshooting**: Guía de resolución de problemas
- **Performance Tuning**: Optimización de rendimiento

---
Video land VideoRank – Frontend
================================

Resumen
- React + Vite + TypeScript.
- Consumo de la API basada en la colección Postman incluida (auth, videos, rankings, ubicación).
- Se entrega como build estático servido por Nginx en el mismo `docker-compose` del backend (puerto 8081).

Variables de entorno
- `VITE_API_BASE_URL` (default `http://localhost:8080`)

Desarrollo local
1) Instalar dependencias: `npm install`
2) Ejecutar dev server: `npm run dev`
3) App: http://localhost:5173

Cómo levantar el Backend/API
- El frontend asume la API en `http://localhost:8080` (nginx → api).
- Desde la raíz del repo, levanta los servicios necesarios:

  1) Infra de soporte: `docker compose up -d postgres redis rabbitmq minio minio-buckets`
  2) Migraciones (one-off): `docker compose up --build migrate && docker compose rm -f migrate`
  3) API + Nginx: `docker compose up -d api nginx`

- Verificación: `curl http://localhost:8080/health` → `{ "status": "ok" }`

Build de producción
1) `npm run build` → genera `frontend/dist`
2) Con `docker-compose up -d nginx` la app queda servida en http://localhost:8081

Estructura de features principales
- Autenticación (login, registro, logout; token guardado en localStorage).
- Videos (listar mis videos, detalle, subir multipart, eliminar).
- Público (listar videos públicos, votar video).
- Rankings (paginado y filtro por ciudad).

Rutas
- `/` públicos + votar
- `/rankings` listados
- `/login`, `/register`
- `/profile` (protegida)
- `/videos` (protegida)
- `/upload` (protegida)
- `/videos/:id` (protegida)

Notas
- El backend define CORS abierto (`*`) en `docker-compose.yml`, por lo que el dev server funciona sin proxy adicional.
- Para el despliegue, sólo es necesario construir (`dist/`) y dejar que Nginx lo sirva en el puerto 8081.


# Modelo Entidad-Relación - ANB Rising Stars Showcase

## Descripción General

Este modelo de datos está diseñado para soportar una plataforma de votación de videos de jugadores, donde usuarios pueden subir contenido y otros usuarios pueden votar por sus videos favoritos. El sistema genera rankings dinámicos filtrados por ubicación geográfica y utiliza un sistema granular de roles y privilegios para control de acceso.

## Entidades Principales

### 1. Usuario
Representa cualquier persona registrada en la plataforma.

| Atributo | Tipo | Restricciones | Descripción |
|----------|------|---------------|-------------|
| `usuario_id` | BIGINT/UUID | PK, NOT NULL | Identificador único del usuario |
| `email` | VARCHAR(255) | UNIQUE, NOT NULL | Email para autenticación (indexado) |
| `password_hash` | VARCHAR(255) | NOT NULL | Contraseña hasheada con salt único |
| `nombre` | VARCHAR(100) | NULL | Nombre del usuario |
| `apellidos` | VARCHAR(100) | NULL | Apellidos del usuario |
| `fecha_creacion` | TIMESTAMP | NOT NULL | Fecha de registro automática |

### 2. Jugador
Extiende Usuario con atributos específicos de participantes. Relación 1:1 con Usuario.

| Atributo | Tipo | Restricciones | Descripción |
|----------|------|---------------|-------------|
| `usuario_id` | BIGINT/UUID | PK, FK(Usuario), NOT NULL | Referencia al usuario base |
| `ciudad_id` | INTEGER | FK(Ciudad), NOT NULL | Ciudad de residencia normalizada |
| `fecha_registro` | TIMESTAMP | NOT NULL | Fecha de registro como jugador |

### 3. Pais
Tabla normalizada de países disponibles en la plataforma.

| Atributo | Tipo | Restricciones | Descripción |
|----------|------|---------------|-------------|
| `pais_id` | INTEGER | PK, AUTO_INCREMENT | Identificador único del país |
| `nombre` | VARCHAR(100) | UNIQUE, NOT NULL | Nombre del país |
| `codigo_iso` | CHAR(3) | NULL | Código ISO 3166-1 alpha-3 |

### 4. Ciudad
Tabla normalizada de ciudades vinculadas a países.

| Atributo | Tipo | Restricciones | Descripción |
|----------|------|---------------|-------------|
| `ciudad_id` | INTEGER | PK, AUTO_INCREMENT | Identificador único de la ciudad |
| `pais_id` | INTEGER | FK(Pais), NOT NULL | País al que pertenece la ciudad |
| `nombre` | VARCHAR(100) | NOT NULL | Nombre de la ciudad (indexado) |

### 5. Rol
Define los tipos de usuarios en el sistema.

| Atributo | Tipo | Restricciones | Descripción |
|----------|------|---------------|-------------|
| `rol_id` | INTEGER | PK, AUTO_INCREMENT | Identificador único del rol |
| `nombre` | VARCHAR(50) | UNIQUE, NOT NULL | Nombre del rol (ej: 'jugador', 'admin') |
| `descripcion` | VARCHAR(255) | NULL | Descripción del propósito del rol |

### 6. Privilegio
Representa permisos granulares del sistema.

| Atributo | Tipo | Restricciones | Descripción |
|----------|------|---------------|-------------|
| `privilegio_id` | INTEGER | PK, AUTO_INCREMENT | Identificador único del privilegio |
| `nombre` | VARCHAR(50) | UNIQUE, NOT NULL | Nombre del privilegio |
| `descripcion` | VARCHAR(255) | NULL | Descripción del privilegio |

### 7. Rol_Privilegio
Tabla de asociación muchos-a-muchos entre roles y privilegios.

| Atributo | Tipo | Restricciones | Descripción |
|----------|------|---------------|-------------|
| `rol_id` | INTEGER | PK, FK(Rol), NOT NULL | Referencia al rol |
| `privilegio_id` | INTEGER | PK, FK(Privilegio), NOT NULL | Referencia al privilegio |
| `fecha_asignacion` | TIMESTAMP | NOT NULL | Fecha de asignación del privilegio al rol |

### 8. Usuario_Rol
Tabla de asociación muchos-a-muchos entre usuarios y roles.

| Atributo | Tipo | Restricciones | Descripción |
|----------|------|---------------|-------------|
| `usuario_id` | BIGINT/UUID | PK, FK(Usuario), NOT NULL | Referencia al usuario |
| `rol_id` | INTEGER | PK, FK(Rol), NOT NULL | Referencia al rol |
| `fecha_asignacion` | TIMESTAMP | NOT NULL | Fecha de asignación del rol al usuario |

### 9. Estado_Video
Tabla normalizada de estados de procesamiento de videos.

| Atributo | Tipo | Restricciones | Descripción |
|----------|------|---------------|-------------|
| `estado_id` | INTEGER | PK, AUTO_INCREMENT | Identificador único del estado |
| `nombre` | VARCHAR(30) | UNIQUE, NOT NULL | Nombre del estado |
| `descripcion` | VARCHAR(255) | NULL | Descripción del estado |

### 10. Video
Almacena los videos subidos por los jugadores con estado normalizado.

| Atributo | Tipo | Restricciones | Descripción |
|----------|------|---------------|-------------|
| `video_id` | BIGINT/UUID | PK, NOT NULL | Identificador único del video |
| `jugador_id` | BIGINT/UUID | FK(Jugador), NOT NULL | Propietario del video |
| `titulo` | VARCHAR(255) | NOT NULL | Título descriptivo |
| `archivo_original` | VARCHAR(255) | NOT NULL | URL del archivo original |
| `archivo_procesado` | VARCHAR(255) | NULL | URL del archivo procesado |
| `estado_id` | INTEGER | FK(Estado_Video), NOT NULL | Estado de procesamiento |
| `fecha_subida` | TIMESTAMP | NOT NULL | Fecha/hora de subida |
| `fecha_procesamiento` | TIMESTAMP | NULL | Fecha/hora de finalización del procesamiento |

### 11. Voto
Registra los votos emitidos por usuarios sobre videos específicos.

| Atributo | Tipo | Restricciones | Descripción |
|----------|------|---------------|-------------|
| `voto_id` | BIGINT/UUID | PK, NOT NULL | Identificador único del voto |
| `usuario_id` | BIGINT/UUID | FK(Usuario), NOT NULL | Usuario que emite el voto |
| `video_id` | BIGINT/UUID | FK(Video), NOT NULL | Video votado |
| `fecha_voto` | TIMESTAMP | NOT NULL | Fecha/hora del voto |

**Restricción de unicidad:**
```sql
CONSTRAINT unique_voto_usuario_video UNIQUE (usuario_id, video_id)
```

## Relaciones

### Diagrama Entidad-Relación

```mermaid
erDiagram
    Usuario ||--|| Jugador : "extiende"
    Usuario ||--o{ Usuario_Rol : "tiene"
    Usuario ||--o{ Voto : "emite"
    
    Pais ||--o{ Ciudad : "contiene"
    Ciudad ||--o{ Jugador : "reside_en"
    
    Rol ||--o{ Usuario_Rol : "asignado_a"
    Rol ||--o{ Rol_Privilegio : "tiene"
    Privilegio ||--o{ Rol_Privilegio : "otorgado_por"
    
    Jugador ||--o{ Video : "sube"
    Estado_Video ||--o{ Video : "define_estado"
    Video ||--o{ Voto : "recibe"
    
    Usuario {
        bigint usuario_id PK
        varchar email UK "UNIQUE"
        varchar password_hash
        varchar nombre
        varchar apellidos
        timestamp fecha_creacion
    }
    
    Jugador {
        bigint usuario_id PK,FK
        int ciudad_id FK
        timestamp fecha_registro
    }
    
    Pais {
        int pais_id PK
        varchar nombre UK
        char codigo_iso
    }
    
    Ciudad {
        int ciudad_id PK
        int pais_id FK
        varchar nombre
    }
    
    Rol {
        int rol_id PK
        varchar nombre UK
        varchar descripcion
    }
    
    Privilegio {
        int privilegio_id PK
        varchar nombre UK
        varchar descripcion
    }
    
    Rol_Privilegio {
        int rol_id PK,FK
        int privilegio_id PK,FK
        timestamp fecha_asignacion
    }
    
    Usuario_Rol {
        bigint usuario_id PK,FK
        int rol_id PK,FK
        timestamp fecha_asignacion
    }
    
    Estado_Video {
        int estado_id PK
        varchar nombre UK
        varchar descripcion
    }
    
    Video {
        bigint video_id PK
        bigint jugador_id FK
        varchar titulo
        varchar archivo_original
        varchar archivo_procesado
        int estado_id FK
        timestamp fecha_subida
        timestamp fecha_procesamiento
    }
    
    Voto {
        bigint voto_id PK
        bigint usuario_id FK
        bigint video_id FK
        timestamp fecha_voto
    }
```

### Descripción de Relaciones

1. **Usuario ↔ Jugador (1:1)**: Un jugador es un usuario con atributos adicionales
2. **Usuario ↔ Usuario_Rol (1:N)**: Un usuario puede tener múltiples roles
3. **Usuario ↔ Voto (1:N)**: Un usuario puede emitir múltiples votos
4. **Pais ↔ Ciudad (1:N)**: Un país contiene múltiples ciudades
5. **Ciudad ↔ Jugador (1:N)**: Una ciudad puede tener múltiples jugadores
6. **Rol ↔ Usuario_Rol (1:N)**: Un rol puede ser asignado a múltiples usuarios
7. **Rol ↔ Rol_Privilegio (1:N)**: Un rol puede tener múltiples privilegios
8. **Privilegio ↔ Rol_Privilegio (1:N)**: Un privilegio puede ser asignado a múltiples roles
9. **Jugador ↔ Video (1:N)**: Un jugador puede subir múltiples videos
10. **Estado_Video ↔ Video (1:N)**: Un estado puede aplicarse a múltiples videos
11. **Video ↔ Voto (1:N)**: Un video puede recibir múltiples votos

## Índices Recomendados

### Índices Simples
- `Usuario(email)` - Para autenticación
- `Ciudad(nombre)` - Para búsquedas de ciudades
- `Pais(nombre)` - Para búsquedas de países
- `Pais(codigo_iso)` - Para búsquedas por código ISO
- `Video(jugador_id)` - Para consultas de videos por jugador
- `Video(estado_id)` - Para filtros por estado
- `Voto(video_id)` - Para agregación de votos
- `Rol(nombre)` - Para búsquedas de roles
- `Privilegio(nombre)` - Para verificación de permisos

### Índices Compuestos
- `Voto(usuario_id, video_id)` - Soporta restricción de unicidad
- `Usuario_Rol(usuario_id, rol_id)` - Para verificación de roles de usuario
- `Rol_Privilegio(rol_id, privilegio_id)` - Para verificación de privilegios
- `Ciudad(pais_id, nombre)` - Para búsquedas combinadas
- `Video(jugador_id, estado_id)` - Para filtros combinados

## Estados y Privilegios Predefinidos

### Estados de Video
```sql
INSERT INTO Estado_Video (nombre, descripcion) VALUES
('cargado', 'Video subido, pendiente de procesamiento'),
('procesando', 'Video en proceso de transcodificación'),
('procesado', 'Video procesado y listo para visualización'),
('error', 'Error durante el procesamiento del video'),
('rechazado', 'Video rechazado por moderación');
```

### Roles del Sistema
```sql
INSERT INTO Rol (nombre, descripcion) VALUES
('jugador', 'Usuario que puede subir videos y participar'),
('votante', 'Usuario que puede votar por videos'),
('moderador', 'Usuario con permisos de moderación de contenido'),
('administrador', 'Usuario con acceso completo al sistema');
```

### Privilegios del Sistema
```sql
INSERT INTO Privilegio (nombre, descripcion) VALUES
('subir_video', 'Permite subir videos a la plataforma'),
('votar', 'Permite votar por videos'),
('ver_estadisticas', 'Permite ver estadísticas de la plataforma'),
('moderar_contenido', 'Permite moderar y rechazar contenido'),
('gestionar_usuarios', 'Permite administrar usuarios del sistema'),
('gestionar_roles', 'Permite asignar y quitar roles'),
('ver_auditoria', 'Permite acceder a logs de auditoría');
```

### Asignación de Privilegios a Roles
```sql
-- Privilegios para Jugador
INSERT INTO Rol_Privilegio (rol_id, privilegio_id, fecha_asignacion) 
SELECT r.rol_id, p.privilegio_id, NOW()
FROM Rol r, Privilegio p 
WHERE r.nombre = 'jugador' 
AND p.nombre IN ('subir_video', 'votar');

-- Privilegios para Votante
INSERT INTO Rol_Privilegio (rol_id, privilegio_id, fecha_asignacion)
SELECT r.rol_id, p.privilegio_id, NOW()
FROM Rol r, Privilegio p
WHERE r.nombre = 'votante'
AND p.nombre = 'votar';

-- Privilegios para Moderador
INSERT INTO Rol_Privilegio (rol_id, privilegio_id, fecha_asignacion)
SELECT r.rol_id, p.privilegio_id, NOW()
FROM Rol r, Privilegio p
WHERE r.nombre = 'moderador'
AND p.nombre IN ('votar', 'ver_estadisticas', 'moderar_contenido');

-- Privilegios para Administrador (todos)
INSERT INTO Rol_Privilegio (rol_id, privilegio_id, fecha_asignacion)
SELECT r.rol_id, p.privilegio_id, NOW()
FROM Rol r, Privilegio p
WHERE r.nombre = 'administrador';
```

## Scripts de Creación de Tablas

### Tablas de Geografía
```sql
CREATE TABLE Pais (
    pais_id INTEGER AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) UNIQUE NOT NULL,
    codigo_iso CHAR(3),
    
    INDEX idx_pais_nombre (nombre),
    INDEX idx_pais_codigo_iso (codigo_iso)
);

CREATE TABLE Ciudad (
    ciudad_id INTEGER AUTO_INCREMENT PRIMARY KEY,
    pais_id INTEGER NOT NULL,
    nombre VARCHAR(100) NOT NULL,
    
    FOREIGN KEY (pais_id) REFERENCES Pais(pais_id) ON DELETE RESTRICT,
    INDEX idx_ciudad_nombre (nombre),
    INDEX idx_ciudad_pais (pais_id, nombre)
);
```

### Tablas de Roles y Privilegios
```sql
CREATE TABLE Rol (
    rol_id INTEGER AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) UNIQUE NOT NULL,
    descripcion VARCHAR(255),
    
    INDEX idx_rol_nombre (nombre)
);

CREATE TABLE Privilegio (
    privilegio_id INTEGER AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) UNIQUE NOT NULL,
    descripcion VARCHAR(255),
    
    INDEX idx_privilegio_nombre (nombre)
);

CREATE TABLE Rol_Privilegio (
    rol_id INTEGER NOT NULL,
    privilegio_id INTEGER NOT NULL,
    fecha_asignacion TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    
    PRIMARY KEY (rol_id, privilegio_id),
    FOREIGN KEY (rol_id) REFERENCES Rol(rol_id) ON DELETE CASCADE,
    FOREIGN KEY (privilegio_id) REFERENCES Privilegio(privilegio_id) ON DELETE CASCADE
);

CREATE TABLE Usuario_Rol (
    usuario_id BIGINT NOT NULL,
    rol_id INTEGER NOT NULL,
    fecha_asignacion TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    
    PRIMARY KEY (usuario_id, rol_id),
    FOREIGN KEY (usuario_id) REFERENCES Usuario(usuario_id) ON DELETE CASCADE,
    FOREIGN KEY (rol_id) REFERENCES Rol(rol_id) ON DELETE CASCADE,
    INDEX idx_usuario_rol_usuario (usuario_id),
    INDEX idx_usuario_rol_rol (rol_id)
);
```

### Tabla de Estados
```sql
CREATE TABLE Estado_Video (
    estado_id INTEGER AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(30) UNIQUE NOT NULL,
    descripcion VARCHAR(255),
    
    INDEX idx_estado_nombre (nombre)
);
```

### Tablas Principales Actualizadas
```sql
CREATE TABLE Usuario (
    usuario_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    nombre VARCHAR(100),
    apellidos VARCHAR(100),
    fecha_creacion TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    
    INDEX idx_usuario_email (email)
);

CREATE TABLE Jugador (
    usuario_id BIGINT PRIMARY KEY,
    ciudad_id INTEGER NOT NULL,
    fecha_registro TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    
    FOREIGN KEY (usuario_id) REFERENCES Usuario(usuario_id) ON DELETE CASCADE,
    FOREIGN KEY (ciudad_id) REFERENCES Ciudad(ciudad_id) ON DELETE RESTRICT,
    INDEX idx_jugador_ciudad (ciudad_id)
);

CREATE TABLE Video (
    video_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    jugador_id BIGINT NOT NULL,
    titulo VARCHAR(255) NOT NULL,
    archivo_original VARCHAR(255) NOT NULL,
    archivo_procesado VARCHAR(255),
    estado_id INTEGER NOT NULL,
    fecha_subida TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    fecha_procesamiento TIMESTAMP,
    
    FOREIGN KEY (jugador_id) REFERENCES Jugador(usuario_id) ON DELETE CASCADE,
    FOREIGN KEY (estado_id) REFERENCES Estado_Video(estado_id) ON DELETE RESTRICT,
    INDEX idx_video_jugador (jugador_id),
    INDEX idx_video_estado (estado_id),
    INDEX idx_video_fecha_subida (fecha_subida)
);

CREATE TABLE Voto (
    voto_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    usuario_id BIGINT NOT NULL,
    video_id BIGINT NOT NULL,
    fecha_voto TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    
    FOREIGN KEY (usuario_id) REFERENCES Usuario(usuario_id) ON DELETE CASCADE,
    FOREIGN KEY (video_id) REFERENCES Video(video_id) ON DELETE CASCADE,
    
    UNIQUE KEY unique_voto_usuario_video (usuario_id, video_id),
    INDEX idx_voto_usuario (usuario_id),
    INDEX idx_voto_video (video_id),
    INDEX idx_voto_fecha (fecha_voto)
);
```

## Consultas Principales Actualizadas

### Verificar privilegios de usuario
```sql
SELECT COUNT(*) as tiene_privilegio
FROM Usuario_Rol ur
JOIN Rol_Privilegio rp ON ur.rol_id = rp.rol_id
JOIN Privilegio p ON rp.privilegio_id = p.privilegio_id
WHERE ur.usuario_id = ? 
AND p.nombre = ?;
```

### Ranking por país y ciudad
```sql
SELECT 
    u.nombre,
    u.apellidos,
    c.nombre as ciudad,
    p.nombre as pais,
    COUNT(v.voto_id) as total_votos
FROM Usuario u
JOIN Jugador j ON u.usuario_id = j.usuario_id
JOIN Ciudad c ON j.ciudad_id = c.ciudad_id
JOIN Pais p ON c.pais_id = p.pais_id
LEFT JOIN Video vid ON j.usuario_id = vid.jugador_id
LEFT JOIN Estado_Video ev ON vid.estado_id = ev.estado_id AND ev.nombre = 'procesado'
LEFT JOIN Voto v ON vid.video_id = v.video_id
WHERE p.nombre = ? AND c.nombre = ?
GROUP BY u.usuario_id, u.nombre, u.apellidos, c.nombre, p.nombre
ORDER BY total_votos DESC;
```

### Videos pendientes por estado
```sql
SELECT 
    v.video_id,
    v.titulo,
    v.fecha_subida,
    ev.nombre as estado,
    u.email as jugador_email
FROM Video v
JOIN Estado_Video ev ON v.estado_id = ev.estado_id
JOIN Jugador j ON v.jugador_id = j.usuario_id
JOIN Usuario u ON j.usuario_id = u.usuario_id
WHERE ev.nombre = ?
ORDER BY v.fecha_subida ASC;
```

### Usuarios con múltiples roles
```sql
SELECT 
    u.usuario_id,
    u.email,
    u.nombre,
    u.apellidos,
    GROUP_CONCAT(r.nombre ORDER BY r.nombre) as roles
FROM Usuario u
JOIN Usuario_Rol ur ON u.usuario_id = ur.usuario_id
JOIN Rol r ON ur.rol_id = r.rol_id
GROUP BY u.usuario_id, u.email, u.nombre, u.apellidos
HAVING COUNT(ur.rol_id) > 1;
```

## Funciones de Control de Acceso

### Función para verificar privilegio
```sql
DELIMITER //
CREATE FUNCTION UsuarioTienePrivilegio(
    p_usuario_id BIGINT,
    p_privilegio_nombre VARCHAR(50)
) RETURNS BOOLEAN
READS SQL DATA
DETERMINISTIC
BEGIN
    DECLARE v_count INTEGER DEFAULT 0;
    
    SELECT COUNT(*)
    INTO v_count
    FROM Usuario_Rol ur
    JOIN Rol_Privilegio rp ON ur.rol_id = rp.rol_id
    JOIN Privilegio p ON rp.privilegio_id = p.privilegio_id
    WHERE ur.usuario_id = p_usuario_id 
    AND p.nombre = p_privilegio_nombre;
    
    RETURN v_count > 0;
END //
DELIMITER ;
```

### Procedimiento para asignar rol
```sql
DELIMITER //
CREATE PROCEDURE AsignarRolUsuario(
    IN p_usuario_id BIGINT,
    IN p_rol_nombre VARCHAR(50),
    OUT p_resultado VARCHAR(100)
)
BEGIN
    DECLARE v_rol_id INTEGER;
    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        SET p_resultado = 'ERROR: No se pudo asignar el rol';
    END;
    
    START TRANSACTION;
    
    -- Obtener ID del rol
    SELECT rol_id INTO v_rol_id
    FROM Rol
    WHERE nombre = p_rol_nombre;
    
    IF v_rol_id IS NULL THEN
        SET p_resultado = 'ERROR: Rol no encontrado';
        ROLLBACK;
    ELSE
        INSERT INTO Usuario_Rol (usuario_id, rol_id)
        VALUES (p_usuario_id, v_rol_id)
        ON DUPLICATE KEY UPDATE fecha_asignacion = NOW();
        
        SET p_resultado = 'Rol asignado exitosamente';
        COMMIT;
    END IF;
END //
DELIMITER ;
```

## Vistas Materializadas

### Vista de jugadores completa
```sql
CREATE VIEW vista_jugadores_completa AS
SELECT 
    j.usuario_id,
    u.email,
    u.nombre,
    u.apellidos,
    c.nombre as ciudad,
    p.nombre as pais,
    p.codigo_iso,
    j.fecha_registro,
    COUNT(DISTINCT v.video_id) as total_videos,
    COUNT(DISTINCT vo.voto_id) as total_votos_recibidos,
    GROUP_CONCAT(DISTINCT r.nombre ORDER BY r.nombre) as roles
FROM Jugador j
JOIN Usuario u ON j.usuario_id = u.usuario_id
JOIN Ciudad c ON j.ciudad_id = c.ciudad_id
JOIN Pais p ON c.pais_id = p.pais_id
LEFT JOIN Video v ON j.usuario_id = v.jugador_id
LEFT JOIN Estado_Video ev ON v.estado_id = ev.estado_id AND ev.nombre = 'procesado'
LEFT JOIN Voto vo ON v.video_id = vo.video_id
LEFT JOIN Usuario_Rol ur ON u.usuario_id = ur.usuario_id
LEFT JOIN Rol r ON ur.rol_id = r.rol_id
GROUP BY j.usuario_id, u.email, u.nombre, u.apellidos, 
         c.nombre, p.nombre, p.codigo_iso, j.fecha_registro;
```

### Vista de estadísticas por país
```sql
CREATE VIEW vista_estadisticas_pais AS
SELECT 
    p.pais_id,
    p.nombre as pais,
    p.codigo_iso,
    COUNT(DISTINCT c.ciudad_id) as total_ciudades,
    COUNT(DISTINCT j.usuario_id) as total_jugadores,
    COUNT(DISTINCT v.video_id) as total_videos,
    COUNT(DISTINCT vo.voto_id) as total_votos
FROM Pais p
LEFT JOIN Ciudad c ON p.pais_id = c.pais_id
LEFT JOIN Jugador j ON c.ciudad_id = j.ciudad_id
LEFT JOIN Video v ON j.usuario_id = v.jugador_id
LEFT JOIN Estado_Video ev ON v.estado_id = ev.estado_id AND ev.nombre = 'procesado'
LEFT JOIN Voto vo ON v.video_id = vo.video_id
GROUP BY p.pais_id, p.nombre, p.codigo_iso
ORDER BY total_votos DESC;
```

## Triggers de Auditoría

### Trigger para auditar cambios de roles
```sql
CREATE TABLE auditoria_roles (
    auditoria_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    accion VARCHAR(10) NOT NULL,
    usuario_id BIGINT,
    rol_id INTEGER,
    usuario_quien_cambio BIGINT,
    fecha_cambio TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_auditoria_usuario (usuario_id),
    INDEX idx_auditoria_fecha (fecha_cambio)
);

DELIMITER //
CREATE TRIGGER tr_auditoria_usuario_rol_insert
    AFTER INSERT ON Usuario_Rol
    FOR EACH ROW
BEGIN
    INSERT INTO auditoria_roles (accion, usuario_id, rol_id, usuario_quien_cambio)
    VALUES ('INSERT', NEW.usuario_id, NEW.rol_id, @usuario_actual);
END //

CREATE TRIGGER tr_auditoria_usuario_rol_delete
    AFTER DELETE ON Usuario_Rol
    FOR EACH ROW
BEGIN
    INSERT INTO auditoria_roles (accion, usuario_id, rol_id, usuario_quien_cambio)
    VALUES ('DELETE', OLD.usuario_id, OLD.rol_id, @usuario_actual);
END //
DELIMITER ;
```

### Trigger para auditar cambios de estado de video
```sql
CREATE TABLE auditoria_videos (
    auditoria_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    accion VARCHAR(20) NOT NULL,
    video_id BIGINT,
    estado_anterior INTEGER,
    estado_nuevo INTEGER,
    usuario_quien_cambio BIGINT,
    fecha_cambio TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_auditoria_video (video_id),
    INDEX idx_auditoria_video_fecha (fecha_cambio)
);

DELIMITER //
CREATE TRIGGER tr_auditoria_video_estado
    AFTER UPDATE ON Video
    FOR EACH ROW
BEGIN
    IF OLD.estado_id != NEW.estado_id THEN
        INSERT INTO auditoria_videos (
            accion, video_id, estado_anterior, estado_nuevo, usuario_quien_cambio
        )
        VALUES (
            'CAMBIO_ESTADO', NEW.video_id, OLD.estado_id, NEW.estado_id, @usuario_actual
        );
    END IF;
END //
DELIMITER ;
```

## Procedimientos Almacenados Avanzados

### Procedimiento para cambiar estado de video con validación
```sql
DELIMITER //
CREATE PROCEDURE CambiarEstadoVideo(
    IN p_video_id BIGINT,
    IN p_nuevo_estado VARCHAR(30),
    IN p_usuario_id BIGINT,
    OUT p_resultado VARCHAR(100)
)
BEGIN
    DECLARE v_estado_id INTEGER;
    DECLARE v_puede_moderar BOOLEAN DEFAULT FALSE;
    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        SET p_resultado = 'ERROR: No se pudo cambiar el estado del video';
    END;
    
    START TRANSACTION;
    
    -- Verificar si el usuario tiene privilegios de moderación
    SELECT UsuarioTienePrivilegio(p_usuario_id, 'moderar_contenido') 
    INTO v_puede_moderar;
    
    IF NOT v_puede_moderar THEN
        SET p_resultado = 'ERROR: Usuario sin privilegios de moderación';
        ROLLBACK;
    ELSE
        -- Obtener ID del estado
        SELECT estado_id INTO v_estado_id
        FROM Estado_Video
        WHERE nombre = p_nuevo_estado;
        
        IF v_estado_id IS NULL THEN
            SET p_resultado = 'ERROR: Estado no válido';
            ROLLBACK;
        ELSE
            -- Establecer variable para el trigger
            SET @usuario_actual = p_usuario_id;
            
            UPDATE Video 
            SET estado_id = v_estado_id,
                fecha_procesamiento = CASE 
                    WHEN p_nuevo_estado IN ('procesado', 'error', 'rechazado') 
                    THEN NOW() 
                    ELSE fecha_procesamiento 
                END
            WHERE video_id = p_video_id;
            
            SET p_resultado = CONCAT('Estado cambiado a: ', p_nuevo_estado);
            COMMIT;
        END IF;
    END IF;
END //
DELIMITER ;
```

### Procedimiento para obtener ranking con filtros avanzados
```sql
DELIMITER //
CREATE PROCEDURE ObtenerRankingAvanzado(
    IN p_pais VARCHAR(100),
    IN p_ciudad VARCHAR(100),
    IN p_fecha_desde DATE,
    IN p_fecha_hasta DATE,
    IN p_limite INTEGER,
    IN p_offset INTEGER
)
BEGIN
    SELECT 
        j.usuario_id,
        u.nombre,
        u.apellidos,
        c.nombre as ciudad,
        p.nombre as pais,
        COUNT(DISTINCT v.video_id) as total_videos,
        COUNT(DISTINCT vo.voto_id) as total_votos,
        ROUND(COUNT(DISTINCT vo.voto_id) / NULLIF(COUNT(DISTINCT v.video_id), 0), 2) as promedio_votos,
        MAX(vo.fecha_voto) as ultimo_voto,
        MIN(v.fecha_subida) as primer_video
    FROM Usuario u
    JOIN Jugador j ON u.usuario_id = j.usuario_id
    JOIN Ciudad c ON j.ciudad_id = c.ciudad_id
    JOIN Pais p ON c.pais_id = p.pais_id
    LEFT JOIN Video v ON j.usuario_id = v.jugador_id
    LEFT JOIN Estado_Video ev ON v.estado_id = ev.estado_id AND ev.nombre = 'procesado'
    LEFT JOIN Voto vo ON v.video_id = vo.video_id
    WHERE 
        (p_pais IS NULL OR p.nombre = p_pais)
        AND (p_ciudad IS NULL OR c.nombre = p_ciudad)
        AND (p_fecha_desde IS NULL OR v.fecha_subida >= p_fecha_desde)
        AND (p_fecha_hasta IS NULL OR v.fecha_subida <= p_fecha_hasta)
    GROUP BY j.usuario_id, u.nombre, u.apellidos, c.nombre, p.nombre
    HAVING COUNT(DISTINCT v.video_id) > 0
    ORDER BY total_votos DESC, promedio_votos DESC
    LIMIT p_limite OFFSET p_offset;
END //
DELIMITER ;
```

## Consideraciones de Seguridad Avanzadas

### Políticas de Seguridad por Roles
```sql
-- Crear tabla para políticas de seguridad
CREATE TABLE politica_seguridad (
    politica_id INTEGER AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) UNIQUE NOT NULL,
    descripcion TEXT,
    regla_sql TEXT NOT NULL,
    activa BOOLEAN DEFAULT TRUE,
    fecha_creacion TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Ejemplos de políticas
INSERT INTO politica_seguridad (nombre, descripcion, regla_sql) VALUES
('solo_propios_videos', 'Los jugadores solo pueden ver/editar sus propios videos', 
 'video.jugador_id = @usuario_actual_id'),
('moderadores_todos_videos', 'Los moderadores pueden ver todos los videos', 
 'EXISTS(SELECT 1 FROM Usuario_Rol ur JOIN Rol r ON ur.rol_id = r.rol_id WHERE ur.usuario_id = @usuario_actual_id AND r.nombre = "moderador")'),
('votos_solo_procesados', 'Solo se puede votar por videos procesados',
 'EXISTS(SELECT 1 FROM Estado_Video ev WHERE video.estado_id = ev.estado_id AND ev.nombre = "procesado")');
```

### Función para validar acceso a video
```sql
DELIMITER //
CREATE FUNCTION PuedeAccederVideo(
    p_usuario_id BIGINT,
    p_video_id BIGINT,
    p_accion VARCHAR(20)
) RETURNS BOOLEAN
READS SQL DATA
DETERMINISTIC
BEGIN
    DECLARE v_es_propietario BOOLEAN DEFAULT FALSE;
    DECLARE v_es_moderador BOOLEAN DEFAULT FALSE;
    DECLARE v_resultado BOOLEAN DEFAULT FALSE;
    
    -- Verificar si es propietario del video
    SELECT EXISTS(
        SELECT 1 FROM Video v 
        JOIN Jugador j ON v.jugador_id = j.usuario_id
        WHERE v.video_id = p_video_id AND j.usuario_id = p_usuario_id
    ) INTO v_es_propietario;
    
    -- Verificar si es moderador
    SELECT UsuarioTienePrivilegio(p_usuario_id, 'moderar_contenido')
    INTO v_es_moderador;
    
    CASE p_accion
        WHEN 'ver' THEN 
            SET v_resultado = TRUE; -- Todos pueden ver videos procesados
        WHEN 'editar' THEN
            SET v_resultado = v_es_propietario OR v_es_moderador;
        WHEN 'eliminar' THEN
            SET v_resultado = v_es_propietario OR v_es_moderador;
        WHEN 'moderar' THEN
            SET v_resultado = v_es_moderador;
        ELSE
            SET v_resultado = FALSE;
    END CASE;
    
    RETURN v_resultado;
END //
DELIMITER ;
```

## Datos de Prueba

### Países y ciudades de ejemplo
```sql
-- Insertar países
INSERT INTO Pais (nombre, codigo_iso) VALUES
('Colombia', 'COL'),
('México', 'MEX'),
('Argentina', 'ARG'),
('España', 'ESP'),
('Estados Unidos', 'USA');

-- Insertar ciudades de Colombia
INSERT INTO Ciudad (pais_id, nombre) 
SELECT p.pais_id, c.nombre
FROM Pais p
CROSS JOIN (
    SELECT 'Bogotá' as nombre UNION ALL
    SELECT 'Medellín' UNION ALL
    SELECT 'Cali' UNION ALL
    SELECT 'Barranquilla' UNION ALL
    SELECT 'Cartagena'
) c
WHERE p.codigo_iso = 'COL';

-- Insertar ciudades de México
INSERT INTO Ciudad (pais_id, nombre)
SELECT p.pais_id, c.nombre
FROM Pais p
CROSS JOIN (
    SELECT 'Ciudad de México' as nombre UNION ALL
    SELECT 'Guadalajara' UNION ALL
    SELECT 'Monterrey' UNION ALL
    SELECT 'Puebla' UNION ALL
    SELECT 'Tijuana'
) c
WHERE p.codigo_iso = 'MEX';
```

### Usuarios y roles de prueba
```sql
-- Crear usuarios de ejemplo
INSERT INTO Usuario (email, password_hash, nombre, apellidos) VALUES
('admin@anb.com', '$2b$12$hash_admin', 'Super', 'Admin'),
('moderador@anb.com', '$2b$12$hash_mod', 'Juan', 'Moderador'),
('jugador1@anb.com', '$2b$12$hash_j1', 'Carlos', 'Gamer'),
('jugador2@anb.com', '$2b$12$hash_j2', 'Ana', 'Player'),
('votante1@anb.com', '$2b$12$hash_v1', 'Luis', 'Votante');

-- Asignar roles
INSERT INTO Usuario_Rol (usuario_id, rol_id)
SELECT u.usuario_id, r.rol_id
FROM Usuario u, Rol r
WHERE u.email = 'admin@anb.com' AND r.nombre = 'administrador';

INSERT INTO Usuario_Rol (usuario_id, rol_id)
SELECT u.usuario_id, r.rol_id
FROM Usuario u, Rol r
WHERE u.email = 'moderador@anb.com' AND r.nombre = 'moderador';

INSERT INTO Usuario_Rol (usuario_id, rol_id)
SELECT u.usuario_id, r.rol_id
FROM Usuario u, Rol r
WHERE u.email LIKE 'jugador%' AND r.nombre = 'jugador';

-- Crear jugadores
INSERT INTO Jugador (usuario_id, ciudad_id)
SELECT u.usuario_id, c.ciudad_id
FROM Usuario u, Ciudad c, Pais p
WHERE u.email = 'jugador1@anb.com' 
AND c.nombre = 'Bogotá' 
AND c.pais_id = p.pais_id 
AND p.codigo_iso = 'COL';

INSERT INTO Jugador (usuario_id, ciudad_id)
SELECT u.usuario_id, c.ciudad_id
FROM Usuario u, Ciudad c, Pais p
WHERE u.email = 'jugador2@anb.com' 
AND c.nombre = 'Medellín' 
AND c.pais_id = p.pais_id 
AND p.codigo_iso = 'COL';
```

## Monitoreo y Alertas

### Vista para monitoreo del sistema
```sql
CREATE VIEW vista_monitoreo_sistema AS
SELECT 
    'usuarios_total' as metrica,
    COUNT(*) as valor,
    'Número total de usuarios registrados' as descripcion
FROM Usuario
UNION ALL
SELECT 
    'jugadores_activos' as metrica,
    COUNT(*) as valor,
    'Jugadores que han subido videos en los últimos 30 días' as descripcion
FROM Jugador j
JOIN Video v ON j.usuario_id = v.jugador_id
WHERE v.fecha_subida >= DATE_SUB(NOW(), INTERVAL 30 DAY)
UNION ALL
SELECT 
    'videos_procesando' as metrica,
    COUNT(*) as valor,
    'Videos actualmente en procesamiento' as descripcion
FROM Video v
JOIN Estado_Video ev ON v.estado_id = ev.estado_id
WHERE ev.nombre = 'procesando'
UNION ALL
SELECT 
    'videos_error' as metrica,
    COUNT(*) as valor,
    'Videos con error de procesamiento' as descripcion
FROM Video v
JOIN Estado_Video ev ON v.estado_id = ev.estado_id
WHERE ev.nombre = 'error'
UNION ALL
SELECT 
    'votos_hoy' as metrica,
    COUNT(*) as valor,
    'Votos emitidos hoy' as descripcion
FROM Voto
WHERE DATE(fecha_voto) = CURDATE();
```

### Procedimiento para generar reportes
```sql
DELIMITER //
CREATE PROCEDURE GenerarReporteActividad(
    IN p_fecha_inicio DATE,
    IN p_fecha_fin DATE
)
BEGIN
    -- Actividad de usuarios por día
    SELECT 
        DATE(fecha_voto) as fecha,
        COUNT(DISTINCT usuario_id) as usuarios_activos,
        COUNT(*) as total_votos
    FROM Voto
    WHERE fecha_voto BETWEEN p_fecha_inicio AND DATE_ADD(p_fecha_fin, INTERVAL 1 DAY)
    GROUP BY DATE(fecha_voto)
    ORDER BY fecha;
    
    -- Videos subidos por país
    SELECT 
        p.nombre as pais,
        COUNT(*) as videos_subidos,
        COUNT(DISTINCT j.usuario_id) as jugadores_activos
    FROM Video v
    JOIN Jugador j ON v.jugador_id = j.usuario_id
    JOIN Ciudad c ON j.ciudad_id = c.ciudad_id
    JOIN Pais p ON c.pais_id = p.pais_id
    WHERE v.fecha_subida BETWEEN p_fecha_inicio AND DATE_ADD(p_fecha_fin, INTERVAL 1 DAY)
    GROUP BY p.pais_id, p.nombre
    ORDER BY videos_subidos DESC;
    
    -- Top 10 videos más votados
    SELECT 
        v.titulo,
        u.nombre as jugador,
        c.nombre as ciudad,
        p.nombre as pais,
        COUNT(vo.voto_id) as total_votos
    FROM Video v
    JOIN Jugador j ON v.jugador_id = j.usuario_id
    JOIN Usuario u ON j.usuario_id = u.usuario_id
    JOIN Ciudad c ON j.ciudad_id = c.ciudad_id
    JOIN Pais p ON c.pais_id = p.pais_id
    LEFT JOIN Voto vo ON v.video_id = vo.video_id
    WHERE v.fecha_subida BETWEEN p_fecha_inicio AND DATE_ADD(p_fecha_fin, INTERVAL 1 DAY)
    GROUP BY v.video_id, v.titulo, u.nombre, c.nombre, p.nombre
    ORDER BY total_votos DESC
    LIMIT 10;
END //
DELIMITER ;
```

## Configuración de Rendimiento

### Configuraciones MySQL recomendadas
```sql
-- Variables de configuración para rendimiento
SET GLOBAL innodb_buffer_pool_size = '2G';
SET GLOBAL innodb_log_file_size = '256M';
SET GLOBAL innodb_flush_log_at_trx_commit = 1;
SET GLOBAL query_cache_size = '128M';
SET GLOBAL max_connections = 300;
SET GLOBAL thread_cache_size = 50;

-- Configuración para consultas complejas
SET GLOBAL tmp_table_size = '256M';
SET GLOBAL max_heap_table_size = '256M';
SET GLOBAL sort_buffer_size = '4M';
SET GLOBAL join_buffer_size = '4M';
```

### Índices adicionales para optimización
```sql
-- Índices compuestos para consultas frecuentes
CREATE INDEX idx_video_jugador_estado_fecha 
ON Video(jugador_id, estado_id, fecha_subida);

CREATE INDEX idx_voto_fecha_usuario 
ON Voto(fecha_voto, usuario_id);

CREATE INDEX idx_usuario_rol_fecha 
ON Usuario_Rol(fecha_asignacion, usuario_id);

-- Índices para auditoría
CREATE INDEX idx_auditoria_roles_usuario_fecha 
ON auditoria_roles(usuario_id, fecha_cambio);

CREATE INDEX idx_auditoria_videos_video_fecha 
ON auditoria_videos(video_id, fecha_cambio);
```

## Respaldo y Recuperación

### Script de respaldo completo
```bash
#!/bin/bash
# backup_anb_database.sh

BACKUP_DIR="/var/backups/anb"
DATE=$(date +%Y%m%d_%H%M%S)
DB_NAME="anb_rising_stars"
DB_USER="backup_user"
DB_PASS="backup_password"

# Crear directorio de respaldo
mkdir -p $BACKUP_DIR

# Respaldo completo de estructura y datos
mysqldump -u$DB_USER -p$DB_PASS \
  --single-transaction \
  --routines \
  --triggers \
  --events \
  --hex-blob \
  $DB_NAME > $BACKUP_DIR/full_backup_$DATE.sql

# Comprimir respaldo
gzip $BACKUP_DIR/full_backup_$DATE.sql

# Respaldo solo de datos críticos (para respaldos frecuentes)
mysqldump -u$DB_USER -p$DB_PASS \
  --single-transaction \
  --no-create-info \
  --where="fecha_creacion >= DATE_SUB(NOW(), INTERVAL 1 DAY)" \
  $DB_NAME Usuario Voto > $BACKUP_DIR/incremental_$DATE.sql

# Limpiar respaldos antiguos (mantener 30 días)
find $BACKUP_DIR -name "*.sql.gz" -mtime +30 -delete
```

### Plan de recuperación
```sql
-- Procedimiento para restauración de emergencia
DELIMITER //
CREATE PROCEDURE RestaurarDatos(
    IN p_fecha_restauracion DATETIME,
    OUT p_resultado TEXT
)
BEGIN
    DECLARE v_tablas_afectadas INTEGER DEFAULT 0;
    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        SET p_resultado = 'ERROR: Falló la restauración de datos';
    END;
    
    START TRANSACTION;
    
    -- Deshabilitar verificaciones temporalmente
    SET FOREIGN_KEY_CHECKS = 0;
    SET UNIQUE_CHECKS = 0;
    
    -- Ejemplo de restauración de votos
    DELETE FROM Voto WHERE fecha_voto > p_fecha_restauracion;
    SELECT ROW_COUNT() INTO v_tablas_afectadas;
    
    -- Restaurar desde tabla de auditoría si existe
    -- INSERT INTO Voto (SELECT campos FROM auditoria_votos WHERE...)
    
    -- Reactivar verificaciones
    SET FOREIGN_KEY_CHECKS = 1;
    SET UNIQUE_CHECKS = 1;
    
    SET p_resultado = CONCAT('Restauración completada. Filas afectadas: ', v_tablas_afectadas);
    COMMIT;
END //
DELIMITER ;
```

## Notas de Implementación Final

### Configuración de Entorno
```bash
# Variables de entorno actualizadas
DB_HOST=localhost
DB_PORT=3306
DB_NAME=anb_rising_stars
DB_USER=app_user
DB_PASSWORD=secure_password
DB_CHARSET=utf8mb4
DB_COLLATION=utf8mb4_unicode_ci

# Redis para caché de sesiones y rankings
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=redis_secure_password

# Configuración de roles por defecto
DEFAULT_USER_ROLE=votante
DEFAULT_PLAYER_ROLE=jugador

# Límites de la aplicación
MAX_VIDEOS_PER_USER=50
MAX_VOTES_PER_DAY=100
VIDEO_MAX_SIZE_MB=500
VIDEO_ALLOWED_FORMATS=mp4,avi,mov,wmv

# Configuración de procesamiento
VIDEO_QUEUE_NAME=video_processing
VIDEO_WORKER_THREADS=4
VIDEO_TIMEOUT_SECONDS=3600
```

### Lista de verificación para implementación
- ✅ **Base de datos**: Crear todas las tablas con índices
- ✅ **Datos maestros**: Insertar países, ciudades, roles y privilegios
- ✅ **Procedimientos**: Implementar funciones de negocio
- ✅ **Triggers**: Configurar auditoría automática
- ✅ **Vistas**: Crear vistas materializadas para rendimiento
- ✅ **Usuarios**: Configurar usuarios de base de datos con permisos mínimos
- ✅ **Respaldos**: Configurar tareas automáticas de respaldo
- ✅ **Monitoreo**: Implementar alertas y métricas
- ✅ **Seguridad**: Validar cifrado y políticas de acceso
- ✅ **Documentación**: Mantener documentación actualizada

---

**Versión:** 1.0  
**Fecha:** Agosto 2025  
**Autor:** Equipo de Desarrollo ANB Rising Stars  