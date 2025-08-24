Welcome to the Sistema-de-Videos-y-Ranking wiki!
<html>
<body>
<!--StartFragment--><h1 data-start="0" data-end="64">Modelo de datos para la plataforma “ANB&nbsp;Rising&nbsp;Stars&nbsp;Showcase”</h1>
<h2 data-start="66" data-end="90">Entidades principales</h2>
<h3 data-start="92" data-end="106">1. Usuario</h3>
<p data-start="107" data-end="686">Representa a cualquier persona registrada en la plataforma (puede ser un jugador o un usuario del público). Para la seguridad de las credenciales se utilizarán algoritmos de <em data-start="281" data-end="290">hashing</em> con <strong data-start="295" data-end="304">salts</strong> únicos para cada contraseña. El OWASP Password‑Storage&nbsp;Cheat&nbsp;Sheet recomienda generar un salt aleatorio y único por usuario para que un atacante tenga que crackear cada contraseña de forma individual y para evitar ataques por tablas arcoíris<span class="" data-state="closed"><span class="ms-1 inline-flex max-w-full items-center relative top-[-0.094rem] animate-[show_150ms_ease-in]" data-testid="webpage-citation-pill"><a href="https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#:~:text=Salting%C2%B6" target="_blank" rel="noopener" alt="https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#:~:text=Salting%C2%B6" class="flex h-4.5 overflow-hidden rounded-xl px-2 text-[9px] font-medium text-token-text-secondary! bg-[#F4F4F4]! dark:bg-[#303030]! transition-colors duration-150 ease-in-out"><span class="relative start-0 bottom-0 flex h-full w-full items-center"><span class="flex h-4 w-full items-center justify-between overflow-hidden"><span class="max-w-full grow truncate overflow-hidden text-center">cheatsheetseries.owasp.org</span></span></span></a></span></span>. Algunos algoritmos como Argon2id o bcrypt ya incorporan el salt<span class="" data-state="closed"><span class="ms-1 inline-flex max-w-full items-center relative top-[-0.094rem] animate-[show_150ms_ease-in]" data-testid="webpage-citation-pill"><a href="https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#:~:text=Modern%20hashing%20algorithms%20such%20as,are%20required%20when%20using%20them" target="_blank" rel="noopener" alt="https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#:~:text=Modern%20hashing%20algorithms%20such%20as,are%20required%20when%20using%20them" class="flex h-4.5 overflow-hidden rounded-xl px-2 text-[9px] font-medium text-token-text-secondary! bg-[#F4F4F4]! dark:bg-[#303030]! transition-colors duration-150 ease-in-out"><span class="relative start-0 bottom-0 flex h-full w-full items-center"><span class="flex h-4 w-full items-center justify-between overflow-hidden"><span class="max-w-full grow truncate overflow-hidden text-center">cheatsheetseries.owasp.org</span></span></span></a></span></span>.</p>
<div class="_tableContainer_sk2ct_1"><div tabindex="-1" class="_tableWrapper_sk2ct_13 group flex w-fit flex-col-reverse">
Atributo | Tipo sugerido | Restricciones y comentarios
-- | -- | --
usuario_id | BIGINT o UUID | Clave primaria (PK), no nulo. Identificador único de cada usuario.
email | VARCHAR(255) | Único (UNIQUE), no nulo. Se usa para el inicio de sesión; conviene indexarlo para búsquedas.
password_hash | VARCHAR(255) | No nulo. Almacena la contraseña hasheada y salada siguiendo las recomendaciones de OWASPcheatsheetseries.owasp.org.
nombre | VARCHAR(100) | Opcional.
apellidos | VARCHAR(100) | Opcional.
rol | VARCHAR(20) | No nulo. Puede tomar valores como jugador, votante o administrador. Permite discriminar funcionalidades.
fecha_creacion | TIMESTAMP | No nulo. Se fija automáticamente al crear el usuario.

</div></div>
<p data-start="4206" data-end="4234"><strong data-start="4206" data-end="4234">Restricción de unicidad:</strong></p>
<pre class="overflow-visible!" data-start="4236" data-end="4313"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-sql"><span><span><span class="hljs-keyword">CONSTRAINT</span></span><span> unique_voto_usuario_video </span><span><span class="hljs-keyword">UNIQUE</span></span><span> (usuario_id, video_id)
</span></span></code></div></div></pre>
<p data-start="4315" data-end="4525">Esta restricción asegura que un usuario sólo pueda votar una vez por un video y, junto con el uso de claves foráneas, mantiene la integridad referencial en la base de datos<span class="" data-state="closed"><span class="ms-1 inline-flex max-w-full items-center relative top-[-0.094rem] animate-[show_150ms_ease-in]" data-testid="webpage-citation-pill"><a href="https://medium.com/@bugfreeai/system-design-deep-dive-designing-a-voting-system-bff917dbdcd2#:~:text=,for%20tally%20queries" target="_blank" rel="noopener" alt="https://medium.com/@bugfreeai/system-design-deep-dive-designing-a-voting-system-bff917dbdcd2#:~:text=,for%20tally%20queries" class="flex h-4.5 overflow-hidden rounded-xl px-2 text-[9px] font-medium text-token-text-secondary! bg-[#F4F4F4]! dark:bg-[#303030]! transition-colors duration-150 ease-in-out"><span class="relative start-0 bottom-0 flex h-full w-full items-center"><span class="flex h-4 w-full items-center justify-between overflow-hidden"><span class="max-w-full grow truncate overflow-hidden text-center">medium.com</span></span></span></a></span></span>.</p>
<h2 data-start="4527" data-end="4556">Relaciones entre entidades</h2>
<ol data-start="4558" data-end="5210">
<li data-start="4558" data-end="4756">
<p data-start="4561" data-end="4756"><strong data-start="4561" data-end="4582">Usuario ↔ Jugador</strong> (1:1): un jugador es un usuario con atributos adicionales de ciudad y país. Se implementa como una tabla <code data-start="4688" data-end="4697">Jugador</code> cuya clave primaria es a la vez clave foránea a <code data-start="4746" data-end="4755">Usuario</code>.</p>
</li>
<li data-start="4757" data-end="4918">
<p data-start="4760" data-end="4918"><strong data-start="4760" data-end="4779">Jugador ↔ Video</strong> (1:N): un jugador puede subir múltiples videos; cada video pertenece a un único jugador. <code data-start="4869" data-end="4887">Video.jugador_id</code> es FK a <code data-start="4896" data-end="4917">Jugador(usuario_id)</code>.</p>
</li>
<li data-start="4919" data-end="5068">
<p data-start="4922" data-end="5068"><strong data-start="4922" data-end="4940">Usuario ↔ Voto</strong> (1:N): un usuario puede emitir muchos votos; cada voto pertenece a un usuario. <code data-start="5020" data-end="5037">Voto.usuario_id</code> es FK a <code data-start="5046" data-end="5067">Usuario(usuario_id)</code>.</p>
</li>
<li data-start="5069" data-end="5210">
<p data-start="5072" data-end="5210"><strong data-start="5072" data-end="5088">Video ↔ Voto</strong> (1:N): un video puede recibir muchos votos; cada voto apunta a un único video. <code data-start="5168" data-end="5183">Voto.video_id</code> es FK a <code data-start="5192" data-end="5209">Video(video_id)</code>.</p>
</li>
</ol>
<h2 data-start="5212" data-end="5253">Representación textual del diagrama ER</h2>
<pre class="overflow-visible!" data-start="5255" data-end="5723"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Usuario (usuario_id PK, email U NN, password_hash NN, nombre, apellidos, rol NN, fecha_creacion NN)
    </span><span><span class="hljs-number">1</span></span><span> ──</span><span><span class="hljs-number">1</span></span><span>  Jugador (usuario_id PK/FK, ciudad NN, pais NN, fecha_registro NN)
          </span><span><span class="hljs-number">1</span></span><span> ──∞  </span><span><span class="hljs-selector-tag">Video</span></span><span> (video_id PK, jugador_id FK, titulo NN, archivo_original NN, archivo_procesado, estado NN, fecha_subida NN, fecha_procesamiento)
Usuario
    </span><span><span class="hljs-number">1</span></span><span> ──∞  Voto (voto_id PK, usuario_id FK, video_id FK, fecha_voto NN, UNIQUE(usuario_id, video_id))
</span><span><span class="hljs-selector-tag">Video</span></span><span>
    </span><span><span class="hljs-number">1</span></span><span> ──∞  Voto
</span></span></code></div></div></pre>
<h3 data-start="5725" data-end="5748">Diagrama ER gráfico</h3>
<p data-start="5750" data-end="6039">Se adjunta un diagrama gráfico (<code data-start="5782" data-end="5798">er_diagram.png</code>) en el que cada entidad muestra sus atributos, indicando las claves primarias (PK), claves foráneas (FK), campos únicos [U] y campos no nulos [NN]. Las flechas indican las cardinalidades. Un ejemplo del diagrama se encuentra a continuación:</p>
<p data-start="6042" data-end="6095"></p>
<h2 data-start="6098" data-end="6161">Consideraciones adicionales para escalabilidad y rendimiento</h2>
<ol data-start="6163" data-end="8936">
<li data-start="6163" data-end="6558">
<p data-start="6166" data-end="6558"><strong data-start="6166" data-end="6188">Integridad y ACID:</strong> Para evitar votos duplicados y garantizar la consistencia durante altas cargas de escritura, es recomendable usar una base de datos relacional con garantías ACID. La guía de diseño de sistemas de votación de bugfree.ai recomienda utilizar sistemas como PostgreSQL o MySQL en niveles de aislamiento fuertes para la ruta de escritura<span class="" data-state="closed"><span class="ms-1 inline-flex max-w-full items-center relative top-[-0.094rem] animate-[show_150ms_ease-in]" data-testid="webpage-citation-pill"><a href="https://medium.com/@bugfreeai/system-design-deep-dive-designing-a-voting-system-bff917dbdcd2#:~:text=,for%20tally%20queries" target="_blank" rel="noopener" alt="https://medium.com/@bugfreeai/system-design-deep-dive-designing-a-voting-system-bff917dbdcd2#:~:text=,for%20tally%20queries" class="flex h-4.5 overflow-hidden rounded-xl px-2 text-[9px] font-medium text-token-text-secondary! bg-[#F4F4F4]! dark:bg-[#303030]! transition-colors duration-150 ease-in-out"><span class="relative start-0 bottom-0 flex h-full w-full items-center"><span class="flex h-4 w-full items-center justify-between overflow-hidden"><span class="max-w-full grow truncate overflow-hidden text-center">medium.com</span></span></span></a></span></span>.</p>
</li>
<li data-start="6560" data-end="6968">
<p data-start="6563" data-end="6968"><strong data-start="6563" data-end="6590">Hashing de contraseñas:</strong> Las contraseñas nunca deben almacenarse en texto claro. Según OWASP, cada contraseña debe combinarse con un salt único y luego ser hasheada con un algoritmo robusto como Argon2id o bcrypt<span class="" data-state="closed"><span class="ms-1 inline-flex max-w-full items-center relative top-[-0.094rem] animate-[show_150ms_ease-in]" data-testid="webpage-citation-pill"><a href="https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#:~:text=Salting%C2%B6" target="_blank" rel="noopener" alt="https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#:~:text=Salting%C2%B6" class="flex h-4.5 overflow-hidden rounded-xl px-2 text-[9px] font-medium text-token-text-secondary! bg-[#F4F4F4]! dark:bg-[#303030]! transition-colors duration-150 ease-in-out"><span class="relative start-0 bottom-0 flex h-full w-full items-center"><span class="flex h-4 w-full items-center justify-between overflow-hidden"><span class="max-w-full grow truncate overflow-hidden text-center">cheatsheetseries.owasp.org</span></span></span></a></span></span>. Se aconseja también utilizar factores de trabajo (<code data-start="6867" data-end="6880">work factor</code>) adecuados para balancear seguridad y rendimiento<span class="" data-state="closed"><span class="ms-1 inline-flex max-w-full items-center relative top-[-0.094rem] animate-[show_150ms_ease-in]" data-testid="webpage-citation-pill"><a href="https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#:~:text=The%20work%20factor%20is%20the,to%20crack%20the%20password%20hash" target="_blank" rel="noopener" alt="https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#:~:text=The%20work%20factor%20is%20the,to%20crack%20the%20password%20hash" class="flex h-4.5 overflow-hidden rounded-xl px-2 text-[9px] font-medium text-token-text-secondary! bg-[#F4F4F4]! dark:bg-[#303030]! transition-colors duration-150 ease-in-out"><span class="relative start-0 bottom-0 flex h-full w-full items-center"><span class="flex h-4 w-full items-center justify-between overflow-hidden"><span class="max-w-full grow truncate overflow-hidden text-center">cheatsheetseries.owasp.org</span></span></span></a></span></span>.</p>
</li>
<li data-start="6970" data-end="7343">
<p data-start="6973" data-end="6985"><strong data-start="6973" data-end="6985">Índices:</strong></p>
<ul data-start="6989" data-end="7343">
<li data-start="6989" data-end="7083">
<p data-start="6991" data-end="7083"><code data-start="6991" data-end="7006">Usuario.email</code> y <code data-start="7009" data-end="7025">Jugador.ciudad</code> deberían indexarse para búsquedas y filtrado de rankings.</p>
</li>
<li data-start="7087" data-end="7204">
<p data-start="7089" data-end="7204">Crear índices en <code data-start="7106" data-end="7124">Video.jugador_id</code> y <code data-start="7127" data-end="7142">Voto.video_id</code> para acelerar las consultas de agregación de votos por video.</p>
</li>
<li data-start="7208" data-end="7343">
<p data-start="7210" data-end="7343">Un índice compuesto en <code data-start="7233" data-end="7261">Voto(usuario_id, video_id)</code> soporta la restricción de unicidad y acelera la verificación de votos existentes.</p>
</li>
</ul>
</li>
<li data-start="7345" data-end="7798">
<p data-start="7348" data-end="7798"><strong data-start="7348" data-end="7372">Cálculo de rankings:</strong> El ranking de jugadores puede calcularse dinámicamente sumando los votos de todos sus videos (<code data-start="7467" data-end="7472">SUM</code> de los registros en <code data-start="7493" data-end="7499">Voto</code> agrupados por <code data-start="7514" data-end="7532">Video.jugador_id</code>). Para mejorar el rendimiento en plataformas de alto tráfico, se puede emplear una vista materializada o una tabla de agregados que se actualice mediante tareas asíncronas. Esto evita recalcular todo el ranking con cada consulta y soporta filtros por ciudad y país.</p>
</li>
<li data-start="7800" data-end="8130">
<p data-start="7803" data-end="8130"><strong data-start="7803" data-end="7831">Procesamiento de videos:</strong> Debido a que la transcodificación de videos es costosa, el estado (<code data-start="7899" data-end="7907">estado</code>) y las fechas de subida/procesamiento permiten gestionar colas de trabajo. Un servicio de colas puede monitorizar videos en estado <code data-start="8039" data-end="8048">cargado</code>, procesarlos y actualizar <code data-start="8075" data-end="8094">archivo_procesado</code> y <code data-start="8097" data-end="8105">estado</code> a <code data-start="8108" data-end="8119">procesado</code> o <code data-start="8122" data-end="8129">error</code>.</p>
</li>
<li data-start="8132" data-end="8655">
<p data-start="8135" data-end="8655"><strong data-start="8135" data-end="8164">Escalabilidad horizontal:</strong> Para soportar picos de tráfico, conviene separar las rutas de escritura (votación) y lectura (ranking) utilizando patrones de <strong data-start="8291" data-end="8342">Command–Query Responsibility Segregation (CQRS)</strong> y colas de mensajes. La guía de bugfree.ai señala que el uso de colas y particionado lógico permite serializar las escrituras y mantener la consistencia en sistemas de votación<span class="" data-state="closed"><span class="ms-1 inline-flex max-w-full items-center relative top-[-0.094rem] animate-[show_150ms_ease-in]" data-testid="webpage-citation-pill"><a href="https://medium.com/@bugfreeai/system-design-deep-dive-designing-a-voting-system-bff917dbdcd2#:~:text=2" target="_blank" rel="noopener" alt="https://medium.com/@bugfreeai/system-design-deep-dive-designing-a-voting-system-bff917dbdcd2#:~:text=2" class="flex h-4.5 overflow-hidden rounded-xl px-2 text-[9px] font-medium text-token-text-secondary! bg-[#F4F4F4]! dark:bg-[#303030]! transition-colors duration-150 ease-in-out"><span class="relative start-0 bottom-0 flex h-full w-full items-center"><span class="flex h-4 w-full items-center justify-between overflow-hidden"><span class="max-w-full grow truncate overflow-hidden text-center">medium.com</span></span></span></a></span></span>. Además, emplear réplicas de lectura para el ranking reduce la carga en la base de datos primaria.</p>
</li>
<li data-start="8657" data-end="8936">
<p data-start="8660" data-end="8936"><strong data-start="8660" data-end="8690">Seguridad y autenticación:</strong> Considerar mecanismos como tokens JWT para sesiones, así como medidas anti‑abuso (rate limiting, listas de control de acceso). Asegurar el almacenamiento de archivos en sistemas con control de acceso (p.ej., Amazon&nbsp;S3 con permisos restringidos).</p>
</li>
</ol>
<p data-start="8938" data-end="9247" data-is-only-node="">Con este modelo se garantiza la normalización de los datos, se reduce la redundancia y se facilita la escalabilidad. El diseño permite consultas eficientes para obtener los votos por video y para generar rankings por jugador y ciudad, cumpliendo con los requisitos funcionales y de seguridad de la plataforma.</p><!--EndFragment-->
</body>
</html>Modelo de datos para la plataforma “ANB Rising Stars Showcase”
Entidades principales
1. Usuario

Representa a cualquier persona registrada en la plataforma (puede ser un jugador o un usuario del público). Para la seguridad de las credenciales se utilizarán algoritmos de hashing con salts únicos para cada contraseña. El OWASP Password‑Storage Cheat Sheet recomienda generar un salt aleatorio y único por usuario para que un atacante tenga que crackear cada contraseña de forma individual y para evitar ataques por tablas arcoíris
[cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#:~:text=Salting%C2%B6)
. Algunos algoritmos como Argon2id o bcrypt ya incorporan el salt
[cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#:~:text=Modern%20hashing%20algorithms%20such%20as,are%20required%20when%20using%20them)
.

Atributo	Tipo sugerido	Restricciones y comentarios
usuario_id	BIGINT o UUID	Clave primaria (PK), no nulo. Identificador único de cada usuario.
email	VARCHAR(255)	Único (UNIQUE), no nulo. Se usa para el inicio de sesión; conviene indexarlo para búsquedas.
password_hash	VARCHAR(255)	No nulo. Almacena la contraseña hasheada y salada siguiendo las recomendaciones de OWASP
[cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#:~:text=Salting%C2%B6)
.
nombre	VARCHAR(100)	Opcional.
apellidos	VARCHAR(100)	Opcional.
rol	VARCHAR(20)	No nulo. Puede tomar valores como jugador, votante o administrador. Permite discriminar funcionalidades.
fecha_creacion	TIMESTAMP	No nulo. Se fija automáticamente al crear el usuario.
2. Jugador

Extiende a Usuario con atributos propios de los participantes. Se modela con una relación uno‑a‑uno a Usuario. Para generar rankings filtrables por ciudad es preferible almacenar la localidad de manera normalizada; pueden existir tablas adicionales de Ciudad y Pais (no incluidas en esta tabla para simplificar).

Atributo	Tipo sugerido	Restricciones y comentarios
usuario_id	BIGINT o UUID	Clave primaria y clave foránea a Usuario(usuario_id), no nulo.
ciudad	VARCHAR(100)	No nulo. Ciudad de residencia del jugador.
pais	VARCHAR(100)	No nulo. País de residencia del jugador.
fecha_registro	TIMESTAMP	No nulo. Fecha y hora de registro como jugador.
3. Video

Almacena los videos subidos por los jugadores. Cada video está asociado a un único jugador. El sistema procesa los videos de manera asíncrona y es necesario almacenar tanto el estado de procesamiento como las URLs del archivo original y del procesado.

Atributo	Tipo sugerido	Restricciones y comentarios
video_id	BIGINT o UUID	PK, no nulo.
jugador_id	BIGINT o UUID	FK a Jugador(usuario_id), no nulo. Cardinalidad uno‑a‑muchos (un jugador tiene muchos videos).
titulo	VARCHAR(255)	No nulo. Título descriptivo del video.
archivo_original	VARCHAR(255)	No nulo. Ruta o URL del archivo subido inicialmente.
archivo_procesado	VARCHAR(255)	Nullable. URL del archivo transcodificado o optimizado.
estado	VARCHAR(20)	No nulo. Enum con valores como cargado, procesando, procesado, error. Permite monitorear el flujo asíncrono.
fecha_subida	TIMESTAMP	No nulo. Fecha/hora de subida.
fecha_procesamiento	TIMESTAMP	Nullable. Fecha/hora de finalización del procesamiento.
4. Voto

Registra los votos que los usuarios emiten sobre los videos. Para garantizar que un usuario vote como máximo una vez por video, se necesita una restricción de unicidad compuesta. En un diseño de referencia para sistemas de votación, bugfree.ai sugiere aplicar una restricción UNIQUE sobre (voter_id) en la tabla de votos y usar claves foráneas para mantener la integridad referencial
[medium.com](https://medium.com/@bugfreeai/system-design-deep-dive-designing-a-voting-system-bff917dbdcd2#:~:text=,for%20tally%20queries)
.

Atributo	Tipo sugerido	Restricciones y comentarios
voto_id	BIGINT o UUID	PK, no nulo.
usuario_id	BIGINT o UUID	FK a Usuario(usuario_id), no nulo. Usuario que emite el voto.
video_id	BIGINT o UUID	FK a Video(video_id), no nulo. Video sobre el que se vota.
fecha_voto	TIMESTAMP	No nulo. Fecha y hora del voto.

Restricción de unicidad:

CONSTRAINT unique_voto_usuario_video UNIQUE (usuario_id, video_id)


Esta restricción asegura que un usuario sólo pueda votar una vez por un video y, junto con el uso de claves foráneas, mantiene la integridad referencial en la base de datos
[medium.com](https://medium.com/@bugfreeai/system-design-deep-dive-designing-a-voting-system-bff917dbdcd2#:~:text=,for%20tally%20queries)
.

Relaciones entre entidades

Usuario ↔ Jugador (1:1): un jugador es un usuario con atributos adicionales de ciudad y país. Se implementa como una tabla Jugador cuya clave primaria es a la vez clave foránea a Usuario.

Jugador ↔ Video (1:N): un jugador puede subir múltiples videos; cada video pertenece a un único jugador. Video.jugador_id es FK a Jugador(usuario_id).

Usuario ↔ Voto (1:N): un usuario puede emitir muchos votos; cada voto pertenece a un usuario. Voto.usuario_id es FK a Usuario(usuario_id).

Video ↔ Voto (1:N): un video puede recibir muchos votos; cada voto apunta a un único video. Voto.video_id es FK a Video(video_id).

Representación textual del diagrama ER
Usuario (usuario_id PK, email U NN, password_hash NN, nombre, apellidos, rol NN, fecha_creacion NN)
    1 ──1  Jugador (usuario_id PK/FK, ciudad NN, pais NN, fecha_registro NN)
          1 ──∞  Video (video_id PK, jugador_id FK, titulo NN, archivo_original NN, archivo_procesado, estado NN, fecha_subida NN, fecha_procesamiento)
Usuario
    1 ──∞  Voto (voto_id PK, usuario_id FK, video_id FK, fecha_voto NN, UNIQUE(usuario_id, video_id))
Video
    1 ──∞  Voto

Diagrama ER gráfico

Se adjunta un diagrama gráfico (er_diagram.png) en el que cada entidad muestra sus atributos, indicando las claves primarias (PK), claves foráneas (FK), campos únicos [U] y campos no nulos [NN]. Las flechas indican las cardinalidades. Un ejemplo del diagrama se encuentra a continuación:

Consideraciones adicionales para escalabilidad y rendimiento

Integridad y ACID: Para evitar votos duplicados y garantizar la consistencia durante altas cargas de escritura, es recomendable usar una base de datos relacional con garantías ACID. La guía de diseño de sistemas de votación de bugfree.ai recomienda utilizar sistemas como PostgreSQL o MySQL en niveles de aislamiento fuertes para la ruta de escritura
[medium.com](https://medium.com/@bugfreeai/system-design-deep-dive-designing-a-voting-system-bff917dbdcd2#:~:text=,for%20tally%20queries)
.

Hashing de contraseñas: Las contraseñas nunca deben almacenarse en texto claro. Según OWASP, cada contraseña debe combinarse con un salt único y luego ser hasheada con un algoritmo robusto como Argon2id o bcrypt
[cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#:~:text=Salting%C2%B6)
. Se aconseja también utilizar factores de trabajo (work factor) adecuados para balancear seguridad y rendimiento
[cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#:~:text=The%20work%20factor%20is%20the,to%20crack%20the%20password%20hash)
.

Índices:

Usuario.email y Jugador.ciudad deberían indexarse para búsquedas y filtrado de rankings.

Crear índices en Video.jugador_id y Voto.video_id para acelerar las consultas de agregación de votos por video.

Un índice compuesto en Voto(usuario_id, video_id) soporta la restricción de unicidad y acelera la verificación de votos existentes.

Cálculo de rankings: El ranking de jugadores puede calcularse dinámicamente sumando los votos de todos sus videos (SUM de los registros en Voto agrupados por Video.jugador_id). Para mejorar el rendimiento en plataformas de alto tráfico, se puede emplear una vista materializada o una tabla de agregados que se actualice mediante tareas asíncronas. Esto evita recalcular todo el ranking con cada consulta y soporta filtros por ciudad y país.

Procesamiento de videos: Debido a que la transcodificación de videos es costosa, el estado (estado) y las fechas de subida/procesamiento permiten gestionar colas de trabajo. Un servicio de colas puede monitorizar videos en estado cargado, procesarlos y actualizar archivo_procesado y estado a procesado o error.

Escalabilidad horizontal: Para soportar picos de tráfico, conviene separar las rutas de escritura (votación) y lectura (ranking) utilizando patrones de Command–Query Responsibility Segregation (CQRS) y colas de mensajes. La guía de bugfree.ai señala que el uso de colas y particionado lógico permite serializar las escrituras y mantener la consistencia en sistemas de votación
[medium.com](https://medium.com/@bugfreeai/system-design-deep-dive-designing-a-voting-system-bff917dbdcd2#:~:text=2)
. Además, emplear réplicas de lectura para el ranking reduce la carga en la base de datos primaria.

Seguridad y autenticación: Considerar mecanismos como tokens JWT para sesiones, así como medidas anti‑abuso (rate limiting, listas de control de acceso). Asegurar el almacenamiento de archivos en sistemas con control de acceso (p.ej., Amazon S3 con permisos restringidos).

Con este modelo se garantiza la normalización de los datos, se reduce la redundancia y se facilita la escalabilidad. El diseño permite consultas eficientes para obtener los votos por video y para generar rankings por jugador y ciudad, cumpliendo con los requisitos funcionales y de seguridad de la plataforma.