# Modelo Entidad-Relación - ANB Rising Stars Showcase

## Descripción General

Este modelo de datos está diseñado para soportar una plataforma de votación de videos de jugadores, donde usuarios pueden subir contenido y otros usuarios pueden votar por sus videos favoritos. El sistema genera rankings dinámicos filtrados por ubicación geográfica.

## Entidades Principales

### 1. Usuario
Representa cualquier persona registrada en la plataforma (jugador o votante).

| Atributo | Tipo | Restricciones | Descripción |
|----------|------|---------------|-------------|
| `usuario_id` | BIGINT/UUID | PK, NOT NULL | Identificador único del usuario |
| `email` | VARCHAR(255) | UNIQUE, NOT NULL | Email para autenticación (indexado) |
| `password_hash` | VARCHAR(255) | NOT NULL | Contraseña hasheada con salt único |
| `nombre` | VARCHAR(100) | NULL | Nombre del usuario |
| `apellidos` | VARCHAR(100) | NULL | Apellidos del usuario |
| `rol` | VARCHAR(20) | NOT NULL | Valores: 'jugador', 'votante', 'administrador' |
| `fecha_creacion` | TIMESTAMP | NOT NULL | Fecha de registro automática |

### 2. Jugador
Extiende Usuario con atributos específicos de participantes. Relación 1:1 con Usuario.

| Atributo | Tipo | Restricciones | Descripción |
|----------|------|---------------|-------------|
| `usuario_id` | BIGINT/UUID | PK, FK(Usuario), NOT NULL | Referencia al usuario base |
| `ciudad` | VARCHAR(100) | NOT NULL | Ciudad de residencia (indexado) |
| `pais` | VARCHAR(100) | NOT NULL | País de residencia |
| `fecha_registro` | TIMESTAMP | NOT NULL | Fecha de registro como jugador |

### 3. Video
Almacena los videos subidos por los jugadores con estado de procesamiento.

| Atributo | Tipo | Restricciones | Descripción |
|----------|------|---------------|-------------|
| `video_id` | BIGINT/UUID | PK, NOT NULL | Identificador único del video |
| `jugador_id` | BIGINT/UUID | FK(Jugador), NOT NULL | Propietario del video |
| `titulo` | VARCHAR(255) | NOT NULL | Título descriptivo |
| `archivo_original` | VARCHAR(255) | NOT NULL | URL del archivo original |
| `archivo_procesado` | VARCHAR(255) | NULL | URL del archivo procesado |
| `estado` | VARCHAR(20) | NOT NULL | 'cargado', 'procesando', 'procesado', 'error' |
| `fecha_subida` | TIMESTAMP | NOT NULL | Fecha/hora de subida |
| `fecha_procesamiento` | TIMESTAMP | NULL | Fecha/hora de finalización del procesamiento |

### 4. Voto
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
┌─────────────────┐         ┌─────────────────┐
│     USUARIO     │1    1   │    JUGADOR      │
│─────────────────│─────────│─────────────────│
│• usuario_id (PK)│         │• usuario_id(PK/FK)│
│• email (UK)     │         │• ciudad         │
│• password_hash  │         │• pais           │
│• nombre         │         │• fecha_registro │
│• apellidos      │         └─────────────────┘
│• rol            │                   │
│• fecha_creacion │                   │1
└─────────────────┘                   │
         │1                           │
         │                            │N
         │                            ▼
         │                 ┌─────────────────┐
         │                 │     VIDEO       │
         │                 │─────────────────│
         │                 │• video_id (PK)  │
         │                 │• jugador_id(FK) │
         │                 │• titulo         │
         │                 │• archivo_orig   │
         │                 │• archivo_proc   │
         │                 │• estado         │
         │                 │• fecha_subida   │
         │                 │• fecha_proceso  │
         │                 └─────────────────┘
         │                           │1
         │                           │
         │N                          │
         ▼                           │N
┌─────────────────┐                  │
│      VOTO       │                  │
│─────────────────│                  │
│• voto_id (PK)   │                  │
│• usuario_id(FK) │◄─────────────────┘
│• video_id (FK)  │
│• fecha_voto     │
└─────────────────┘

RESTRICCIONES:
- UNIQUE(usuario_id, video_id) en VOTO
- estado IN ('cargado', 'procesando', 'procesado', 'error')
- rol IN ('jugador', 'votante', 'administrador')


### Representación Textual del Diagrama

```
Usuario (1) ──── (1) Jugador
   │                 │
   │                 │
   │ (1)         (1) │
   │                 │
   ▼                 ▼
Voto (N) ──── (N) Video
```

**Cardinalidades:**
- Usuario ↔ Jugador: 1:1 (Un usuario puede ser jugador)
- Jugador ↔ Video: 1:N (Un jugador puede tener múltiples videos)
- Usuario ↔ Voto: 1:N (Un usuario puede emitir múltiples votos)
- Video ↔ Voto: 1:N (Un video puede recibir múltiples votos)

### Descripción de Relaciones

1. **Usuario ↔ Jugador (1:1)**: Un jugador es un usuario con atributos adicionales
2. **Jugador ↔ Video (1:N)**: Un jugador puede subir múltiples videos
3. **Usuario ↔ Voto (1:N)**: Un usuario puede emitir múltiples votos
4. **Video ↔ Voto (1:N)**: Un video puede recibir múltiples votos

## Índices Recomendados

### Índices Simples
- `Usuario(email)` - Para autenticación
- `Jugador(ciudad)` - Para filtros de ranking por ubicación
- `Video(jugador_id)` - Para consultas de videos por jugador
- `Voto(video_id)` - Para agregación de votos

### Índices Compuestos
- `Voto(usuario_id, video_id)` - Soporta restricción de unicidad y verificación de votos existentes

## Consideraciones de Seguridad

### Gestión de Contraseñas
- **Algoritmos recomendados**: Argon2id, bcrypt, o scrypt
- **Salt único**: Generado aleatoriamente para cada usuario
- **Factor de trabajo**: Balanceado entre seguridad y rendimiento
- **Nunca almacenar**: Contraseñas en texto plano

### Protección de Datos
- Validación de entrada en todos los campos
- Sanitización de URLs de archivos
- Rate limiting para prevenir spam de votos
- Tokens JWT para gestión de sesiones

## Escalabilidad y Rendimiento

### Cálculo de Rankings
```sql
-- Ranking dinámico por jugador
SELECT 
    j.usuario_id,
    j.ciudad,
    j.pais,
    COUNT(v.voto_id) as total_votos
FROM Jugador j
LEFT JOIN Video vid ON j.usuario_id = vid.jugador_id
LEFT JOIN Voto v ON vid.video_id = v.video_id
GROUP BY j.usuario_id, j.ciudad, j.pais
ORDER BY total_votos DESC;
```

### Estrategias de Optimización
- **Vistas materializadas** para rankings pre-calculados
- **Réplicas de lectura** para consultas de ranking
- **CQRS** para separar operaciones de escritura y lectura
- **Colas de mensajes** para procesamiento asíncrono de videos

### Procesamiento Asíncrono
El campo `estado` en Video permite implementar un sistema de colas:
1. Video se sube con estado `'cargado'`
2. Worker procesa video (estado `'procesando'`)
3. Finaliza con estado `'procesado'` o `'error'`

## Consultas Principales

### Obtener ranking por ciudad
```sql
SELECT 
    u.nombre,
    u.apellidos,
    j.ciudad,
    COUNT(v.voto_id) as votos_totales
FROM Usuario u
JOIN Jugador j ON u.usuario_id = j.usuario_id
LEFT JOIN Video vid ON j.usuario_id = vid.jugador_id
LEFT JOIN Voto v ON vid.video_id = v.video_id
WHERE j.ciudad = ?
GROUP BY u.usuario_id, u.nombre, u.apellidos, j.ciudad
ORDER BY votos_totales DESC;
```

### Verificar voto existente
```sql
SELECT COUNT(*) 
FROM Voto 
WHERE usuario_id = ? AND video_id = ?;
```

### Videos pendientes de procesamiento
```sql
SELECT video_id, titulo, fecha_subida 
FROM Video 
WHERE estado = 'cargado' 
ORDER BY fecha_subida ASC;
```

### Obtener videos de un jugador con total de votos
```sql
SELECT 
    v.video_id,
    v.titulo,
    v.estado,
    v.fecha_subida,
    COUNT(vo.voto_id) as total_votos
FROM Video v
LEFT JOIN Voto vo ON v.video_id = vo.video_id
WHERE v.jugador_id = ?
GROUP BY v.video_id, v.titulo, v.estado, v.fecha_subida
ORDER BY total_votos DESC;
```

### Ranking global de jugadores
```sql
SELECT 
    u.usuario_id,
    u.nombre,
    u.apellidos,
    j.ciudad,
    j.pais,
    COUNT(DISTINCT v.video_id) as total_videos,
    COUNT(vo.voto_id) as total_votos,
    ROUND(COUNT(vo.voto_id) / NULLIF(COUNT(DISTINCT v.video_id), 0), 2) as promedio_votos_por_video
FROM Usuario u
JOIN Jugador j ON u.usuario_id = j.usuario_id
LEFT JOIN Video v ON j.usuario_id = v.jugador_id
LEFT JOIN Voto vo ON v.video_id = vo.video_id
WHERE v.estado = 'procesado'
GROUP BY u.usuario_id, u.nombre, u.apellidos, j.ciudad, j.pais
HAVING COUNT(DISTINCT v.video_id) > 0
ORDER BY total_votos DESC, promedio_votos_por_video DESC;
```

## Scripts de Creación de Tablas

### Tabla Usuario
```sql
CREATE TABLE Usuario (
    usuario_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    nombre VARCHAR(100),
    apellidos VARCHAR(100),
    rol VARCHAR(20) NOT NULL CHECK (rol IN ('jugador', 'votante', 'administrador')),
    fecha_creacion TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    
    INDEX idx_usuario_email (email),
    INDEX idx_usuario_rol (rol)
);
```

### Tabla Jugador
```sql
CREATE TABLE Jugador (
    usuario_id BIGINT PRIMARY KEY,
    ciudad VARCHAR(100) NOT NULL,
    pais VARCHAR(100) NOT NULL,
    fecha_registro TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    
    FOREIGN KEY (usuario_id) REFERENCES Usuario(usuario_id) ON DELETE CASCADE,
    INDEX idx_jugador_ciudad (ciudad),
    INDEX idx_jugador_pais (pais),
    INDEX idx_jugador_ubicacion (pais, ciudad)
);
```

### Tabla Video
```sql
CREATE TABLE Video (
    video_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    jugador_id BIGINT NOT NULL,
    titulo VARCHAR(255) NOT NULL,
    archivo_original VARCHAR(255) NOT NULL,
    archivo_procesado VARCHAR(255),
    estado VARCHAR(20) NOT NULL DEFAULT 'cargado' CHECK (estado IN ('cargado', 'procesando', 'procesado', 'error')),
    fecha_subida TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    fecha_procesamiento TIMESTAMP,
    
    FOREIGN KEY (jugador_id) REFERENCES Jugador(usuario_id) ON DELETE CASCADE,
    INDEX idx_video_jugador (jugador_id),
    INDEX idx_video_estado (estado),
    INDEX idx_video_fecha_subida (fecha_subida)
);
```

### Tabla Voto
```sql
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

## Vista Materializada para Rankings

```sql
CREATE VIEW vista_ranking_jugadores AS
SELECT 
    j.usuario_id,
    u.nombre,
    u.apellidos,
    j.ciudad,
    j.pais,
    COUNT(DISTINCT v.video_id) as total_videos,
    COUNT(vo.voto_id) as total_votos,
    COALESCE(COUNT(vo.voto_id) / NULLIF(COUNT(DISTINCT v.video_id), 0), 0) as promedio_votos_por_video,
    MAX(vo.fecha_voto) as ultimo_voto_recibido
FROM Jugador j
JOIN Usuario u ON j.usuario_id = u.usuario_id
LEFT JOIN Video v ON j.usuario_id = v.jugador_id AND v.estado = 'procesado'
LEFT JOIN Voto vo ON v.video_id = vo.video_id
GROUP BY j.usuario_id, u.nombre, u.apellidos, j.ciudad, j.pais
ORDER BY total_votos DESC, promedio_votos_por_video DESC;
```

## Procedimientos Almacenados

### Registrar Voto
```sql
DELIMITER //
CREATE PROCEDURE RegistrarVoto(
    IN p_usuario_id BIGINT,
    IN p_video_id BIGINT,
    OUT p_resultado VARCHAR(100)
)
BEGIN
    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        SET p_resultado = 'ERROR: No se pudo registrar el voto';
    END;
    
    START TRANSACTION;
    
    -- Verificar que el video existe y está procesado
    IF NOT EXISTS (
        SELECT 1 FROM Video 
        WHERE video_id = p_video_id AND estado = 'procesado'
    ) THEN
        SET p_resultado = 'ERROR: Video no encontrado o no procesado';
        ROLLBACK;
    ELSE
        INSERT INTO Voto (usuario_id, video_id) 
        VALUES (p_usuario_id, p_video_id);
        
        SET p_resultado = 'Voto registrado exitosamente';
        COMMIT;
    END IF;
END //
DELIMITER ;
```

### Obtener Ranking por Ciudad
```sql
DELIMITER //
CREATE PROCEDURE ObtenerRankingPorCiudad(
    IN p_ciudad VARCHAR(100),
    IN p_limite INT DEFAULT 50
)
BEGIN
    SELECT 
        j.usuario_id,
        u.nombre,
        u.apellidos,
        j.ciudad,
        total_votos,
        total_videos,
        promedio_votos_por_video
    FROM vista_ranking_jugadores v
    JOIN Jugador j ON v.usuario_id = j.usuario_id
    JOIN Usuario u ON j.usuario_id = u.usuario_id
    WHERE j.ciudad = p_ciudad
    ORDER BY total_votos DESC, promedio_votos_por_video DESC
    LIMIT p_limite;
END //
DELIMITER ;
```

## Triggers para Auditoría

### Trigger para Auditar Votos
```sql
CREATE TABLE auditoria_votos (
    auditoria_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    accion VARCHAR(10) NOT NULL,
    voto_id BIGINT,
    usuario_id BIGINT,
    video_id BIGINT,
    fecha_accion TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

DELIMITER //
CREATE TRIGGER tr_auditoria_votos_insert
    AFTER INSERT ON Voto
    FOR EACH ROW
BEGIN
    INSERT INTO auditoria_votos (accion, voto_id, usuario_id, video_id)
    VALUES ('INSERT', NEW.voto_id, NEW.usuario_id, NEW.video_id);
END //

CREATE TRIGGER tr_auditoria_votos_delete
    AFTER DELETE ON Voto
    FOR EACH ROW
BEGIN
    INSERT INTO auditoria_votos (accion, voto_id, usuario_id, video_id)
    VALUES ('DELETE', OLD.voto_id, OLD.usuario_id, OLD.video_id);
END //
DELIMITER ;
```

## Notas de Implementación

### Base de Datos Recomendada
- **PostgreSQL 13+** o **MySQL 8.0+** con garantías ACID
- Configurar `innodb_lock_wait_timeout` apropiadamente
- Habilitar `slow_query_log` para monitoreo de rendimiento

### Almacenamiento de Archivos
- **Amazon S3** o **Google Cloud Storage** con permisos restrictivos  
- Implementar firma de URLs para acceso temporal
- Configurar CORS para subida directa desde frontend

### Monitoreo y Alertas
- Logs de estado de procesamiento de videos
- Alertas por fallos en procesamiento (`estado = 'error'`)
- Métricas de votos por minuto/hora
- Monitor de crecimiento de base de datos

### Backup y Recuperación
- Backup incremental diario de base de datos
- Backup completo semanal
- Replicación en tiempo real para alta disponibilidad
- Plan de recuperación ante desastres (RTO < 4 horas)

### Configuraciones de Seguridad
```sql
-- Configurar timeouts
SET SESSION wait_timeout = 300;
SET SESSION interactive_timeout = 300;

-- Configurar límites de conexión
SET GLOBAL max_connections = 200;
SET GLOBAL max_user_connections = 50;
```

### Variables de Entorno Requeridas
```bash
# Base de datos
DB_HOST=localhost
DB_PORT=3306
DB_NAME=anb_rising_stars
DB_USER=app_user
DB_PASSWORD=secure_password

# Almacenamiento
S3_BUCKET=anb-videos-bucket
S3_REGION=us-east-1
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key

# Seguridad
JWT_SECRET=your_jwt_secret_key
BCRYPT_ROUNDS=12
RATE_LIMIT_REQUESTS=100
RATE_LIMIT_WINDOW=3600
```

---

**Versión:** 1.0  
**Fecha:** Agosto 2025  
**Autor:** Equipo de Desarrollo ANB Rising Stars  
**Licencia:** Uso interno - Confidencial