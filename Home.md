Welcome to the Sistema-de-Videos-y-Ranking wiki!

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelo Entidad-Relación - ANB Rising Stars Showcase</h1>
<h2>Descripción General</h2>
<p>Este modelo de datos está diseñado para soportar una plataforma de votación de videos de jugadores, donde usuarios pueden subir contenido y otros usuarios pueden votar por sus videos favoritos. El sistema genera rankings dinámicos filtrados por ubicación geográfica.</p>
<h2>Entidades Principales</h2>
<h3>1. Usuario</h3>
<p>Representa cualquier persona registrada en la plataforma (jugador o votante).</p>

Atributo | Tipo | Restricciones | Descripción
-- | -- | -- | --
usuario_id | BIGINT/UUID | PK, NOT NULL | Identificador único del usuario
email | VARCHAR(255) | UNIQUE, NOT NULL | Email para autenticación (indexado)
password_hash | VARCHAR(255) | NOT NULL | Contraseña hasheada con salt único
nombre | VARCHAR(100) | NULL | Nombre del usuario
apellidos | VARCHAR(100) | NULL | Apellidos del usuario
rol | VARCHAR(20) | NOT NULL | Valores: 'jugador', 'votante', 'administrador'
fecha_creacion | TIMESTAMP | NOT NULL | Fecha de registro automática


<p><strong>Restricción de unicidad:</strong></p>
<pre><code class="language-sql">CONSTRAINT unique_voto_usuario_video UNIQUE (usuario_id, video_id)
</code></pre>
<h2>Relaciones</h2>
<h3>Diagrama Entidad-Relación</h3>
<p><img src="https://mermaid.ink/img/pako:eNqVVE1v2zAM_SuEgF5aG_nK-yk4QNt0W7AhHdqdCh-YRLZZyJJH0Wmy_vtJdmw7bpqhvdj4eXyPj5SuQLkqQQBN7z7ZQqOBGkpX9U2Hrxp80GAqLWtoG5XVoECBhkKBtl5p2TYd1HLlQJdQdFKJvADLPCq3Mg2UtdBWTQeSLLUbB2j3HFadbR3Un1tp20abuupA-zbxLaxy0KpBm8apQpd9CzrppJJNp9Cq6aV0-ksBWfcqTiUq0IhXtW_oZnT_Xqt99_m9Va_7_i7Z8QZY8JJqmVoU8HlOwLhJa6nKvGyTjFJYoaRVZnVOI2bKYiwkGVJWoZPnbA1Oa10WGFM7YylO-8C-VFpkS7oqFNqLVNkWDv0-KvUtf29vg3C0zlJDKiRKlaDnwDLkKZdRNFbDQP4-C5gJmYDNQKdgUnDZSGOhiDRrXU3rX_Lm81e6r4qFYEcM09Sk4OJMjrKNYzAhxzIGMQ3zS9kQSb9lNobJNDpC6Srl1Io4-wHEU5hzjOVPGAekJGLlJnLm3z_hJ5-K2BxnKDPCXNAEWI8xWo6WYw8vvB9gGwf4Ykf46id497OAn38VcJNOQb79KuBNX_w_1v8BuoSCMg?type=png" alt="Diagrama ER - ANB Rising Stars Showcase"></p>
<h3>Representación Textual del Diagrama</h3>
<pre><code>Usuario (1) ──── (1) Jugador
   │                 │
   │                 │
   │ (1)         (1) │
   │                 │
   ▼                 ▼
Voto (N) ──── (N) Video
</code></pre>
<p><strong>Cardinalidades:</strong></p>
<ul>
<li>Usuario ↔ Jugador: 1:1 (Un usuario puede ser jugador)</li>
<li>Jugador ↔ Video: 1:N (Un jugador puede tener múltiples videos)</li>
<li>Usuario ↔ Voto: 1:N (Un usuario puede emitir múltiples votos)</li>
<li>Video ↔ Voto: 1:N (Un video puede recibir múltiples votos)</li>
</ul>
<h3>Descripción de Relaciones</h3>
<ol>
<li><strong>Usuario ↔ Jugador (1:1)</strong>: Un jugador es un usuario con atributos adicionales</li>
<li><strong>Jugador ↔ Video (1:N)</strong>: Un jugador puede subir múltiples videos</li>
<li><strong>Usuario ↔ Voto (1:N)</strong>: Un usuario puede emitir múltiples votos</li>
<li><strong>Video ↔ Voto (1:N)</strong>: Un video puede recibir múltiples votos</li>
</ol>
<h2>Índices Recomendados</h2>
<h3>Índices Simples</h3>
<ul>
<li><code>Usuario(email)</code> - Para autenticación</li>
<li><code>Jugador(ciudad)</code> - Para filtros de ranking por ubicación</li>
<li><code>Video(jugador_id)</code> - Para consultas de videos por jugador</li>
<li><code>Voto(video_id)</code> - Para agregación de votos</li>
</ul>
<h3>Índices Compuestos</h3>
<ul>
<li><code>Voto(usuario_id, video_id)</code> - Soporta restricción de unicidad y verificación de votos existentes</li>
</ul>
<h2>Consideraciones de Seguridad</h2>
<h3>Gestión de Contraseñas</h3>
<ul>
<li><strong>Algoritmos recomendados</strong>: Argon2id, bcrypt, o scrypt</li>
<li><strong>Salt único</strong>: Generado aleatoriamente para cada usuario</li>
<li><strong>Factor de trabajo</strong>: Balanceado entre seguridad y rendimiento</li>
<li><strong>Nunca almacenar</strong>: Contraseñas en texto plano</li>
</ul>
<h3>Protección de Datos</h3>
<ul>
<li>Validación de entrada en todos los campos</li>
<li>Sanitización de URLs de archivos</li>
<li>Rate limiting para prevenir spam de votos</li>
<li>Tokens JWT para gestión de sesiones</li>
</ul>
<h2>Escalabilidad y Rendimiento</h2>
<h3>Cálculo de Rankings</h3>
<pre><code class="language-sql">-- Ranking dinámico por jugador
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
</code></pre>
<h3>Estrategias de Optimización</h3>
<ul>
<li><strong>Vistas materializadas</strong> para rankings pre-calculados</li>
<li><strong>Réplicas de lectura</strong> para consultas de ranking</li>
<li><strong>CQRS</strong> para separar operaciones de escritura y lectura</li>
<li><strong>Colas de mensajes</strong> para procesamiento asíncrono de videos</li>
</ul>
<h3>Procesamiento Asíncrono</h3>
<p>El campo <code>estado</code> en Video permite implementar un sistema de colas:</p>
<ol>
<li>Video se sube con estado <code>'cargado'</code></li>
<li>Worker procesa video (estado <code>'procesando'</code>)</li>
<li>Finaliza con estado <code>'procesado'</code> o <code>'error'</code></li>
</ol>
<h2>Consultas Principales</h2>
<h3>Obtener ranking por ciudad</h3>
<pre><code class="language-sql">SELECT 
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
</code></pre>
<h3>Verificar voto existente</h3>
<pre><code class="language-sql">SELECT COUNT(*) 
FROM Voto 
WHERE usuario_id = ? AND video_id = ?;
</code></pre>
<h3>Videos pendientes de procesamiento</h3>
<pre><code class="language-sql">SELECT video_id, titulo, fecha_subida 
FROM Video 
WHERE estado = 'cargado' 
ORDER BY fecha_subida ASC;
</code></pre>
<h2>Notas de Implementación</h2>
<ul>
<li><strong>Base de datos recomendada</strong>: PostgreSQL o MySQL con garantías ACID</li>
<li><strong>Almacenamiento de archivos</strong>: S3 o similar con permisos restrictivos</li>
<li><strong>Monitoreo</strong>: Logs de estado de procesamiento de videos</li>
<li><strong>Backup</strong>: Estrategia de respaldo para datos críticos de votación</li>
</ul></body></html><!--EndFragment-->
</body>
</html>