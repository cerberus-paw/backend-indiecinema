# IndieCinema · back-end

Back-end de **IndieCinema**, la plataforma para organizar proyecciones de cine amateur e
independiente en salas indie. Trabajo Práctico Integrador de Programación en Ambiente Web
(UNLu), grupo Cerberus.

Es un monorepo: acá están el `docker-compose.yml`, la configuración de nginx, el script inicial
de MySQL y una carpeta por subsistema. Lo visual (plantillas, CSS y JavaScript) está en el otro
repositorio, [frontend-indiecinema](https://github.com/cerberus-paw/frontend-indiecinema), que
cada subsistema instala como paquete de Composer.

## El sitio publicado

https://indiecinema.duckdns.org, con los datos de la demo cargados: salas, obras y funciones.

| Rol | Cómo entrar |
|---|---|
| Visitante | sin cuenta: portada, cartelera, fichas y salas |
| Espectador | `eva@indiecinema.test`, o «Crear cuenta» con cualquier correo |
| Organizador | `organizador@indiecinema.test`, dueño de las salas de la demo |
| Administrador | `administrador@indiecinema.test` |

Las contraseñas de los tres van en la entrega de Classroom: el
repositorio es público, y con ellas se entra al sitio de verdad. El recorrido para probarlo todo
está en [`docs/guion-de-prueba.md`](docs/guion-de-prueba.md). Cada cambio pasa primero por el
sitio de desarrollo, y lo que entra a `main` se publica solo (ver «Ramas y entornos»).

## Estructura

```
backend-indiecinema/
├── docker-compose.yml     nginx, un contenedor PHP por subsistema y MySQL
├── docker-compose.https.yml  HTTPS en el VPS (se activa desde .env)
├── .env.ejemplo           puerto y claves de MySQL (copiar a .env)
├── .github/workflows/     integración continua y despliegue continuo
├── nginx/
│   ├── templates/         ruteo por prefijo, validación de sesión y límites de intentos (con los secretos de .env)
│   └── comprobar-desde-afuera.sh  que /interno/ no se alcance desde afuera
├── php/                   Dockerfile común a los subsistemas (php:8.4-apache, sin root)
├── mysql/
│   ├── init/              esquemas, usuarios y permisos; corre una vez, con la base vacía
│   └── herramientas/      aplicar migraciones y comprobar que cada subsistema sólo ve su esquema
├── herramientas/          servidor de desarrollo sin Docker y despliegue en el VPS
├── docs/seguridad.md      seguridad por capa: qué protege cada una y dónde está configurado, y
│                          las amenazas ordenadas por impacto y probabilidad
├── docs/guion-de-prueba.md  el recorrido de punta a punta en el sitio publicado, con cada rol
├── docs/recomendaciones.md  con qué variables y reglas sugiere algo el reporte
├── nucleo/                MVC común: ruteo, middleware, base de datos, vistas y errores
├── cuentas/               /cuenta/   registro, ingreso, sesión, roles y usuarios del administrador
├── programacion/          /          obras, salas, funciones, cartelera, votación de títulos y pedidos de títulos
├── funciones/             /funcion/  las reservas con el cupo de cada función, sus paneles y el acuerdo de fecha
├── moderacion/            /moderacion/  las solicitudes de sala con su documentación, las obras pendientes y las denuncias
└── recaudacion/           /recaudacion/ los reportes, el reparto de lo cobrado, las liquidaciones por mes y los beneficios (puntos, cupones y comercios)
```

Cada subsistema tiene la misma estructura por dentro:

```
<subsistema>/
├── composer.json          depende de nucleo y del paquete front
├── public/index.php       único punto de entrada; todo lo demás queda fuera del webroot
├── rutas.php              método + ruta → controlador, y el rol mínimo de cada ruta
├── src/
│   ├── Controladores/     validan la entrada y deciden la respuesta; sin SQL ni reglas de negocio
│   ├── Servicios/         reglas del dominio, y los clientes de la API interna de otro subsistema
│   ├── Modelo/            entidades y enumeraciones de estado
│   └── Repositorios/      todo el SQL del subsistema, con consultas preparadas
├── migraciones/           001_*.sql, 002_*.sql… sólo sobre el esquema propio
├── herramientas/          datos-de-prueba.php, que carga los de la demo (cuentas y programación), e historial-de-prueba.php (programación y funciones)
├── datos-prueba/          las fotos de las salas y los afiches de la demo (sólo programación)
├── tests/
└── config/
    ├── config.ejemplo.ini se versiona
    └── config.ini         no se versiona: base, prefijo, tokens y secretos
```

Las plantillas no están acá: viven en el paquete front, en una carpeta por subsistema, para que
todo el sitio se vea igual aunque lo sirvan subsistemas distintos.

## Decisiones

- **Núcleo propio con Twig, sin framework.** La arquitectura dejaba abierto «un núcleo propio y
  Twig o Laravel». Los docentes pidieron trabajar con lo mínimo de librerías («vanilla»), así que
  el ruteo, los controladores, el middleware, el acceso a la base y el manejo de errores los
  escribimos nosotros. Sólo usamos una librería donde reinventarla sería un riesgo o no suma nada:

  | Librería | Para qué | Por qué no la escribimos |
  |---|---|---|
  | `twig/twig` | Plantillas | Escapa el HTML por defecto, que es el control contra XSS que prometimos, y es el motor de las plantillas del paquete front |
  | `psr/log` | Interfaz del registro de errores (PSR-3) | Son sólo interfaces; el registro que escribe el log es nuestro |
  | `phpunit/phpunit` | Pruebas del núcleo y de cada subsistema | Sólo en desarrollo, no llega al servidor |

- **El resto de la tecnología.** PHP 8.4, porque es el lenguaje de la materia y con tipos
  estrictos, clases `readonly` y enumeraciones (roles y estados) el modelo se escribe como lo
  pensamos. MySQL 8.4 (LTS), porque los datos son relacionales (salas con sus funciones, y
  funciones con sus obras) y porque con un usuario por esquema la separación en subsistemas también vale en la base.
  nginx, como único punto de entrada: valida la sesión una sola vez (`auth_request`), limita los
  intentos y termina el HTTPS. Docker Compose, para que la máquina de cada uno y el VPS corran lo
  mismo.
- **Cada problema común de una aplicación web tiene su módulo en el núcleo** (TP3, punto 1), y
  donde hay una recomendación del PHP-FIG la seguimos o tomamos su idea:

  | Problema | Módulo | PSR |
  |---|---|---|
  | Analizar la petición HTTP | `Http/Peticion.php`: se arma una vez desde las globales y no se modifica; cada `con…()` devuelve una copia | la idea de PSR-7 (mensajes inmutables, los `with…()`), sin su interfaz |
  | Mapear URLs a funcionalidades | `Ruteo/Router.php` y `Ruta.php`, con las rutas y el rol mínimo de cada una en el `rutas.php` del subsistema | — |
  | Generar la respuesta | `Http/Respuesta.php` (también inmutable), `ExcepcionHttp` y `Errores/ManejadorDeErrores.php` | la idea de PSR-7 |
  | Registros | `Log.php`, a la salida de errores | PSR-3: implementa `LoggerInterface` de `psr/log` |
  | Persistencia | `BaseDeDatos.php` (PDO con sentencias preparadas) y los `Repositorios/` de cada subsistema | — |
  | Configuración | `Configuracion.php`, que lee el `config.ini` del subsistema | — |
  | Representaciones | `Vista.php` (HTML con Twig) y `Respuesta::json()`; el CSV de la cartelera y las fotos de las salas, en programación | — |
  | Armar los objetos | `Contenedor.php`, que construye cada controlador mirando su constructor | la idea de PSR-11, sin su interfaz |

  Además, la carga de clases es PSR-4 (el `autoload` de cada `composer.json`), y escribimos con el
  estilo de PSR-1 y PSR-12, aunque ninguna herramienta lo controla.

- **El núcleo es un paquete de Composer dentro del monorepo** (`nucleo/`, instalado con un
  repositorio `path`). Cuentas, programación y funciones usan el mismo código, así un error se
  arregla una sola vez.
- **El front es la carpeta hermana.** Los dos repositorios se clonan uno al lado del otro y cada
  subsistema instala `../../frontend-indiecinema` como paquete. Los dos paquetes `path` se
  declaran como `dev-main`: si no, Composer anota en el `composer.lock` la rama en la que está
  cada uno, y el lock cambiaría (y chocaría) en cada rama. Para cada entrega, los dos se
  etiquetan (`entrega-N`) sobre lo que está publicado desde `main`.
- **Cada contenedor monta sólo lo suyo**: su carpeta, el núcleo y el front. Ningún subsistema ve
  el `config.ini` de otro, así que si uno queda comprometido no se lleva los secretos de los
  demás; las credenciales de Mercado Pago (`[mercadopago]`) están sólo en funciones.
- **Los subsistemas corren sin privilegios.** Una sola imagen para los tres (`php:8.4-apache`,
  la versión mínima que pide `composer.json`) con Apache entero como `www-data`, que por eso
  escucha en el 8080. En el compose, sin ninguna capacidad de root y con el sistema de archivos de
  sólo lectura: el código se monta así y sólo se puede escribir en el volumen de archivos subidos
  y en `/tmp`. PHP usa `php.ini-production` también en desarrollo; el detalle de los errores en
  pantalla lo decide `config.ini`.
- **Los archivos subidos van a un volumen del subsistema dueño**, fuera del webroot, y los entrega
  un controlador: `archivos-programacion` guarda las fotos de las salas y los afiches de las obras,
  y `archivos-moderacion` la documentación de las salas y las fotos de las denuncias.
- **La ficha de una función es `/cartelera/{id}`, y la sirve programación.** nginx reparte por
  prefijo y manda todo `/funcion/` al subsistema funciones, pero la ficha (las obras, la sala, la
  fecha, el precio y el estado) es de programación, que tiene esos datos: bajo `/funcion/` le
  llegaría a funciones. Va debajo de la cartelera, que es de donde se llega, y no pide un prefijo
  nuevo en nginx. Lo que sí es de funciones (reservar, pagar, calificar) sigue bajo `/funcion/` y
  enlaza a la ficha con el mismo id. La tarjeta del paquete front enlaza ahí por defecto.
- **Sólo nginx publica un puerto.** MySQL y los subsistemas están en la red interna: desde
  afuera no se llega a la base ni a las rutas `/interno/`.
- **El HTTPS lo termina el mismo nginx, sólo en el VPS** (`docker-compose.https.yml`): sigue
  siendo el único punto de entrada y ve la IP real de cada cliente, que es la que cuenta el
  límite de intentos. El certificado es de Let's Encrypt y lo renueva certbot en el servidor; el
  puerto 80 sólo redirige y las respuestas llevan HSTS.
- **La sesión llega en cabeceras de nginx.** En cada pedido a un subsistema, nginx hace un
  `auth_request` a `/interno/sesion` de cuentas, que valida la cookie, y manda `X-Usuario-Id`,
  `X-Rol` y `X-Usuario-Nombre`, más `X-Nginx-Secreto` con el secreto de ese subsistema; sin el
  secreto, el núcleo ignora las otras. Las que manda el navegador se reemplazan. Los secretos y el
  token con el que nginx llama a cuentas salen de `.env`: la configuración de nginx son plantillas
  (`nginx/templates/`) que la imagen completa al arrancar. El nombre no estaba en la E2, que
  decía pedírselo a cuentas: el encabezado lo muestra en todas las páginas y sería una llamada
  más por cada una. Va codificado con `rawurlencode()`.
- **La sesión es nuestra y vive en la base de cuentas**, no en `session_start()`: los subsistemas
  no guardan estado. El identificador son 32 bytes de `random_bytes` que viajan en la cookie; la
  tabla `sesion` guarda sólo su SHA-256, así quien la lea no puede usarlas. Se cierra con dos horas
  sin uso y dura como mucho siete días desde que se abre; `Sesion::sigueViva()` decide con las dos
  cosas. Borrar la fila la cierra en el pedido siguiente: por eso cambiar el rol o el estado de un
  usuario (sólo por `RepositorioDeUsuarios`) borra sus sesiones en la misma transacción, y al
  volver a entrar los datos que manda nginx ya están al día. No usamos triggers porque, con el log
  binario de MySQL, crearlos pide un privilegio de administrador que el usuario de migraciones no
  tiene.
- **Límite de intentos en nginx.** Ingresar y registrarse admiten 5 POST por minuto por IP, con un
  margen de 3 seguidos; al pasarse, 429. Es el control contra la fuerza bruta en la capa de red:
  frena antes de llegar a PHP y a Argon2id, que es caro a propósito. Cuentan sólo los POST (abrir
  el formulario no gasta intentos) y cada ruta tiene su cuenta. La solicitud de sala y la denuncia
  (EF-07.8) admiten 2 por minuto, con un margen de 2.
- **CSRF con doble envío:** el token está en la cookie `csrf` y en cada formulario (campo
  `_csrf`, o la cabecera `X-CSRF-Token` desde JavaScript), y un POST pasa sólo si coinciden. Los
  subsistemas no guardan sesión, así que no hay dónde tener el token del lado del servidor.
- **A la base sólo se llega con consultas preparadas.** `BaseDeDatos` del núcleo no tiene un
  método para mandar SQL armado a mano: cada consulta lleva los valores aparte, y las preparadas
  son del servidor (sin emulación) y de una sola sentencia. Los repositorios la reciben por el
  constructor, y la conexión se abre recién cuando alguno la pide.
- **El log va a la salida de errores**, así lo muestra `docker compose logs` sin archivos ni
  volúmenes. Una línea por pedido con método, patrón de la ruta (`/salas/{id}`), estado y
  duración, y los errores con su traza. Sin datos personales: ni la consulta de la URL, ni el
  cuerpo, las cookies, la IP o el usuario. Del contexto sólo se escribe lo que nombra el mensaje.
- **Las migraciones se aplican desde el contenedor de MySQL.** El usuario con permiso para crear
  y alterar tablas nunca está en un contenedor de la aplicación; cada subsistema se conecta con un
  usuario que sólo lee y escribe datos de su propio esquema.
- **Los secretos no se versionan.** Cada subsistema tiene su `config.ini` y compose lee `.env`;
  en el repositorio están sólo los ejemplos, con `cambiar` en cada clave, token y secreto. Con
  `entorno = "produccion"` el subsistema no arranca si queda alguno, así un valor de ejemplo
  (que es público) no llega al VPS. Cada `config.ini` tiene además las URL internas de los otros
  subsistemas (`[subsistemas]`), para las llamadas a `/interno/`.
- **La API interna se autoriza con el token de quien llama.** `ClienteInterno` del núcleo manda
  `X-Llamador` con el nombre del subsistema y su token en `Authorization: Bearer`; del otro lado,
  la ruta `/interno/` pasa sólo si el token es el de ese llamador y si la ruta lo declara entre los
  suyos (si no, 403). Cada subsistema guarda en `[llamadores]` el SHA-256 del token de los otros y
  no el token: si uno queda comprometido, lo que lee en su `config.ini` no le sirve para hacerse
  pasar por otro. nginx también es un llamador, de `/interno/sesion` en cuentas. Si el otro
  subsistema no responde en dos segundos, la página corta con un 503 en lugar de quedar colgada.
  `GET /interno/estado` responde quién es y a quién reconoció, para probar la conexión. La
  primera ruta de verdad es `GET /interno/funciones/{id}` de programación: le da a funciones el
  estado, la fecha, el precio, el cupo, los títulos, la sala y el organizador de una función;
  `GET /interno/funciones?ids=…` da lo mismo de hasta 20 juntas, para una página de «Mis
  reservas».
  Cuentas tiene `GET /interno/usuarios/{id}` (el nombre y el correo, para moderación y para los
  correos de funciones) y `POST /interno/usuarios/{id}/roles`, que llama moderación desde la
  bandeja de solicitudes de sala.
  Programación tiene la API de salas para moderación (EF-07.1): `POST /interno/salas` crea la sala
  de una solicitud aprobada (o completa la que ya existía), `POST /interno/salas/{id}/habilitacion`
  la publica o la retira con un motivo, y `GET /interno/salas?ids=…` la lee para la bandeja. Desde
  EF-07.6 el alta lleva el `solicitud_id`: con otra solicitud que la última que se le aplicó, a una
  sala habilitada le pone los datos de un cambio de dirección aprobado; con la misma, es un
  reintento y no la toca.
  Las obras nuevas (EF-07.7) quedan pendientes hasta que la moderación las revisa con la API de
  obras de programación: `GET /interno/obras/pendientes` las lista, primero la más vieja;
  `GET /interno/obras/{id}` lee una en cualquier estado, y `POST /interno/obras/{id}/revision` la
  aprueba o la rechaza con un motivo. Rechazar una aprobada la saca de las votaciones abiertas y
  borra sus votos; si era la única candidata, la función se cancela.
  Las denuncias (EF-07.8) son de moderación, pero lo denunciado es de otro: moderación lee la sala
  (`GET /interno/salas?ids=…`), la obra (`GET /interno/obras/{id}`) y la función
  (`GET /interno/funciones/{id}`, que también le responde) de programación, y el comentario de una
  calificación de funciones (`GET /interno/calificaciones/{id}`). Para resolverlas, suspende la
  sala (`POST /interno/salas/{id}/habilitacion`, con la suspensión de causa `denuncia`), rechaza la
  obra (`POST /interno/obras/{id}/revision`) u oculta el comentario
  (`POST /interno/calificaciones/{id}/ocultar` de funciones: deja de verse y el puntaje sigue
  contando). Las últimas calificaciones que da funciones llevan su id, para denunciar cada
  comentario.
  Moderación tiene `GET /interno/solicitudes/ultima/{usuario}` para cuentas (EF-07.6): el estado
  y el motivo de la última solicitud de sala, que «Mi cuenta» muestra si moderación responde.
  Funciones tiene `GET /interno/funciones/{id}/ocupacion` y `GET /interno/ocupacion?funciones=…`
  (una página de tarjetas en un solo pedido): los lugares ocupados, con los que programación
  muestra los libres. Si funciones no responde, la cartelera y la ficha se muestran sin ese dato.
  Al cancelar una función programada, programación llama a `POST
  /interno/funciones/{id}/cancelar-reservas` de funciones, que cancela sus reservas y les avisa por
  correo a los espectadores (la dirección se la pide a cuentas). Cada cambio de estado de una
  reserva queda en la tabla `cambio_reserva`, con quién lo hizo.
  Recaudación reparte lo cobrado pero no lo mueve: lo pide a `GET /interno/funciones/{id}/cobros`
  y `GET /interno/cobros?funciones=…` de funciones, la única con la credencial de Mercado Pago.
  El acuerdo de fecha (las franjas, el mínimo y los «Me sirve») se guarda en funciones, que es
  la que después cuenta los lugares, pero sus pantallas están en la ficha y en «Mis funciones»,
  que sirve programación: programación lo maneja con `/interno/acuerdos` de funciones (proponer,
  votar, quitar el voto, confirmar y cerrar sin mínimo). La votación de títulos, en cambio, es
  toda de programación (tabla `voto`).
- **Pedir ser organizador es pedir una sala**, como el recorrido de la E2 (sección 7): la
  solicitud de sala (`/solicitar-sala`, de moderación desde EF-07.2) guarda la sala que propone y
  le avisa al equipo por correo; la sala recién existe en programación cuando se aprueba. Aprobarla
  le pide a cuentas el rol de organizador, después le pide a programación la sala publicada y
  recién ahí queda aprobada: si alguno no responde, sigue pendiente y se puede reintentar, y nunca
  queda una sala publicada cuyo dueño no puede entrar a «Mis salas». La resuelve un moderador
  (EF-07.3), que no resuelve la suya. Lleva el seguro y la habilitación en PDF con su vencimiento
  (EF-07.4), en el volumen de moderación; los bajan quien la mandó y la moderación
  (`/moderacion/documentos/{id}`).
- **Los correos salen por SMTP con el curl de PHP** (`ClienteSmtp` del núcleo), sin librerías.
  El servidor y el remitente están en `[correo]` del `config.ini` de cada subsistema que manda
  correos: moderación, el aviso de cada solicitud de sala, y funciones, los de los espectadores
  (la reserva confirmada, con el código y el enlace al comprobante, y la función cancelada). El
  enlace sale de `[sitio] url` de funciones, la dirección pública del sitio sin la barra final:
  si falta o no es http(s), reservar responde 500 y el motivo queda en el log. Si un correo no
  sale, la reserva queda igual y el log lo cuenta con el id de la reserva, sin la dirección.
  Por ahora el correo se simula, también en el VPS: va al buzón de prueba del
  compose (`COMPOSE_PROFILES=buzon` en `.env`), que en el VPS sólo escucha en la máquina y se ve
  con `ssh -L 8025:127.0.0.1:8025 …`. Con un proveedor de verdad, un servidor con usuario exige
  `smtps://` o STARTTLS para no mandar la clave sin cifrar.
- **Las tareas programadas** las dispara el cron del servidor con
  `docker compose exec -T <subsistema> php bin/<tarea>.php`, en lugar de sumar un contenedor sólo
  para eso. Están en «Tareas programadas»: los cierres por fecha límite de la votación y del
  acuerdo, el fin de las funciones, el recordatorio del día antes y las reservas que vencieron sin
  pagar. El organizador puede cerrar la votación y el acuerdo antes desde la ficha.
- **Los reportes los arma recaudación** (`/recaudacion/reportes`) pidiendo lo que necesita por la
  API interna: las funciones finalizadas y sus votos a programación, y las ventas y calificaciones
  a funciones. Si uno no responde, sale lo que hay con un aviso. Desde dónde sugiere una promoción,
  un título para repetir o lo que el público pidió está en `[reportes]` de su `config.ini`. Los
  totales van de a un mes por página, y el CSV trae todas las funciones del período. El dueño de
  una obra ve cómo le fue en cualquier sala, también en las votaciones que perdió.
  Cómo llega a cada recomendación, también las que cruzan varias variables (EF-22.3), está en
  [`docs/recomendaciones.md`](docs/recomendaciones.md).
- **El reparto de lo cobrado es un parámetro con fecha de vigencia**, no una constante
  (`/recaudacion/administracion/reparto`, EF-08.1): el administrador carga con cuánto se reparte
  entre la sala, el dueño de la obra y la plataforma —70/15/15 es lo que deja la migración— y
  desde cuándo rige. Un parámetro no se corrige ni se borra: cada cambio es una fila nueva, el
  anterior queda en el historial y cada función se reparte con el vigente en su `fecha_hora`, así
  un cambio no mueve lo de las funciones que ya pasaron. La vigencia puede ser futura, para
  anunciarlo antes, pero no anterior a ahora. Los porcentajes van en `DECIMAL(5,2)` y la base
  controla que sumen 100 exacto; la aplicación los maneja en centésimas de punto (70 % es 7000),
  porque con `float` un reparto como 33,33 / 33,33 / 33,34 no suma 100 y quedaría plata sin dueño.
- **El reparto de cada función lo hace una tarea y queda escrito una sola vez** (`repartir`,
  EF-08.2): la tarea le pide a programación las funciones finalizadas desde la última que repartió
  —por `funcion.finalizada_en`, no por la fecha de la función, así una que se finalizó tarde no se
  saltea— y a funciones lo cobrado de cada una, que ya viene neto de reembolsos. Guarda una fila en
  `reparto` por función, con la clave única de `funcion_id` que hace que correrla de más no duplique
  nada, y una en `reparto_parte` por beneficiario. Las partes suman exactamente lo cobrado: cada una
  sale de una división entera y lo que se pierde en los redondeos queda en la parte de la
  plataforma. Si una función proyectó varias obras, la parte del dueño se divide en partes iguales
  entre ellas, y dos obras del mismo dueño son una sola parte, que es lo que se le va a liquidar.
  Las funciones a la gorra, y las pagas que no cobraron un peso, quedan registradas con 0 y sin
  partes: no reparten, pero así la tarea no las vuelve a mirar en cada pasada. Si una función no se
  puede repartir, la tarea corta ahí y no sigue con las que vienen después, para no dejarla atrás
  del cursor sin repartir.
- **La liquidación es por mes y por beneficiario, y no se vuelve a tocar una vez transferida**
  (`/recaudacion/liquidaciones` y `/recaudacion/administracion/liquidaciones`, EF-08.3): la tarea
  del reparto suma las partes de cada organizador y de cada dueño del mes y las deja en
  `liquidacion`, una fila por beneficiario y período. El mes es el de la finalización de la
  función, el mismo criterio con el que la tarea recorre los repartos, así una función que se
  finalizó tarde se liquida en el mes en que se finalizó y no queda afuera de todos. La
  transferencia se hace fuera del sitio: el administrador la marca con la fecha y una nota, y
  desde ahí el monto no se mueve aunque después se reparta otra función de ese mes. El detalle por
  función sale de lo que el reparto guardó (la fecha, la sala y los títulos), no de volver a
  preguntarle a programación: una liquidación es el comprobante de lo que se pagó y tiene que
  seguir diciendo de qué función fue aunque la sala se dé de baja.
- **Las rutas dentro del contenedor copian las del disco** (`/src/backend-indiecinema/<subsistema>`
  y `/src/frontend-indiecinema`), así los repositorios `path` de Composer funcionan igual si se
  instala desde afuera o desde adentro del contenedor.

## Levantar el entorno

Requisitos: Docker con Docker Compose y Git. PHP y Composer no hacen falta en la máquina (ver
abajo cómo correr Composer con Docker), aunque con PHP 8.4 o superior se puede usar el servidor
sin Docker y correr las pruebas.

Los dos repositorios van uno al lado del otro: cada subsistema instala el front desde la carpeta
hermana.

```
git clone https://github.com/cerberus-paw/backend-indiecinema.git
git clone https://github.com/cerberus-paw/frontend-indiecinema.git
cd backend-indiecinema

cp .env.ejemplo .env
cp cuentas/config/config.ejemplo.ini cuentas/config/config.ini
cp programacion/config/config.ejemplo.ini programacion/config/config.ini
cp funciones/config/config.ejemplo.ini funciones/config/config.ini
cp moderacion/config/config.ejemplo.ini moderacion/config/config.ini
cp recaudacion/config/config.ejemplo.ini recaudacion/config/config.ini

composer install -d cuentas && composer install -d programacion && composer install -d funciones && composer install -d moderacion && composer install -d recaudacion
docker compose up -d --build

# La primera vez, MySQL crea los esquemas y aplica las migraciones antes de aceptar conexiones:
# esperar a que el log diga «ready for connections» con «port: 3306» (Ctrl+C para salir).
docker compose logs -f mysql

# Los datos de prueba (ver abajo): usuarios, salas, obras y funciones.
docker compose exec cuentas php herramientas/datos-de-prueba.php
docker compose exec programacion php herramientas/datos-de-prueba.php
```

En desarrollo los ejemplos sirven tal cual. En el VPS hay que cambiar cada `cambiar` (con
`entorno = "produccion"` el subsistema no arranca si queda alguno), y la clave de cada usuario de
MySQL tiene que ser la misma en `.env` y en el `config.ini` de su subsistema, y lo mismo el
secreto de nginx de cada uno (`NGINX_SECRETO_*` y `[nginx] secreto`). El token de nginx
(`NGINX_TOKEN_INTERNO`) va en `.env`, y su SHA-256 en `[llamadores] nginx` de cuentas.

Sin PHP en la máquina, Composer corre en un contenedor. Monta la carpeta que contiene a los dos
repositorios, porque el núcleo y el front se instalan desde rutas relativas:

```
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD/..:/app" -w /app/backend-indiecinema/cuentas composer:2 install
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD/..:/app" -w /app/backend-indiecinema/programacion composer:2 install
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD/..:/app" -w /app/backend-indiecinema/funciones composer:2 install
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD/..:/app" -w /app/backend-indiecinema/moderacion composer:2 install
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD/..:/app" -w /app/backend-indiecinema/recaudacion composer:2 install
```

### Qué queda andando

| URL | Qué es |
|---|---|
| http://localhost:8080/ | la portada, con el carrusel de destacadas, las próximas funciones y algunas salas |
| http://localhost:8080/cartelera | la cartelera pública, con filtros, paginado y descarga en CSV; con `Accept: application/json`, la misma consulta en JSON |
| http://localhost:8080/cartelera/{id} | la ficha de una función: con sesión de espectador, votar el título, marcar las franjas que le sirven o reservar, según su estado; los lugares libres se actualizan solos |
| http://localhost:8080/acerca-de | «Acerca de IndieCinema»: quiénes somos y cómo funciona |
| http://localhost:8080/salas | el listado público de salas habilitadas |
| http://localhost:8080/salas/{id} | la ficha de una sala: su foto, la dirección, sus parámetros y sus próximas funciones |
| http://localhost:8080/obras | «Películas»: el catálogo de obras con su afiche y un buscador |
| http://localhost:8080/obras/{id} | la ficha de una película: el afiche, la dirección, la duración, los géneros, la sinopsis y sus próximas funciones |
| http://localhost:8080/organizador/salas | «Mis salas», con sesión de organizador |
| http://localhost:8080/organizador/obras | las obras del catálogo, con sesión de organizador: el alta y la edición con el afiche, y la baja de una obra sin funciones futuras |
| http://localhost:8080/organizador/funciones | «Mis funciones»: las de sus salas, en cualquier estado y con su fecha; desde ahí se programa una función o se la abre a votación de títulos, y se proponen las franjas del acuerdo |
| http://localhost:8080/cuenta/ | «Mi cuenta», con sesión: el nombre, el correo y los roles, y el enlace a «Mis reservas». Sin sesión, `/cuenta/ingresar` y `/cuenta/registro` |
| http://localhost:8080/solicitar-sala | la solicitud de sala, con sesión: se guarda la sala propuesta con su seguro y su habilitación en PDF, y le llega al equipo por correo |
| http://localhost:8080/moderacion/solicitudes | la bandeja de solicitudes de sala, para aprobarlas (publica la sala y da el rol de organizador; exige los cuatro puntos del checklist de requisitos), rechazarlas o, si un documento no sirve, devolverlas marcando cuál falta (quien la mandó lo vuelve a subir en `/solicitar-sala` dentro de `[solicitudes] plazo_devolucion_dias` del `config.ini`, 15 días, o la solicitud vence; mientras tanto espera aparte, en «Esperando al solicitante»), siempre con un motivo, el historial, y retirar o volver a publicar la sala con un motivo; para el moderador (y el administrador) |
| http://localhost:8080/moderacion/documentos | la pestaña «Documentos» de la bandeja: el seguro o la habilitación nuevos que suben los organizadores, para aceptarlos (vuelve a publicar la sala si estaba suspendida sólo por ese papel) o rechazarlos con un motivo; para el moderador (y el administrador) |
| http://localhost:8080/moderacion/salas/{id}/documentacion | la documentación de una sala para su organizador, desde «Mis salas»: por qué está suspendida, sus documentos y la renovación que sube |
| http://localhost:8025 | el buzón de prueba (Mailpit): los correos que mandan los subsistemas, sin que salgan a nadie |
| http://localhost:8080/cuenta/administracion/usuarios | usuarios y roles, con los números de las cuentas, buscador por nombre o correo, filtros de rol, estado y año de alta, y el rol de cada uno en un desplegable (espectador, organizador o moderador), con «Guardar cambios» para toda la tabla; sólo el administrador |
| http://localhost:8080/funcion/reservas | «Mis reservas», con sesión: las del espectador, con su estado, el comprobante (que se imprime) y cancelar mientras se pueda |
| http://localhost:8080/funcion/organizador/funciones/{id}/reservas | las reservas de una función para su organizador: lugares reservados y libres, asistencia con el código y descarga en CSV |
| http://localhost:8080/funcion/administracion/reservas | todas las reservas, con filtro por estado y la anulación; sólo el administrador |
| http://localhost:8080/estaticos/… | CSS, JavaScript e imágenes del paquete front |

Las rutas `/interno/` dan 404 desde afuera: sólo se llaman entre subsistemas, por la red del
compose (`http://cuentas:8080/interno/…`). Lo comprueba `nginx/comprobar-desde-afuera.sh
http://localhost:8080`, también con rutas disfrazadas, y lo corre la CI. MySQL no publica ningún
puerto.

Si el 8080 está ocupado, se cambia `PUERTO_HTTP` en `.env`. Si nginx ya se había creado con el
puerto ocupado, queda andando pero sin el puerto abierto («no se pudo conectar» en el navegador),
y un `up` no lo arregla: hay que recrearlo con `docker compose up -d --force-recreate nginx`.

### Día a día

```
docker compose logs -f programacion       # el log de un subsistema: una línea por pedido y los errores
docker compose up -d --build              # después de cambiar php/Dockerfile o php/php.ini
docker compose restart nginx              # después de cambiar nginx/templates/
docker compose up -d                      # después de cambiar .env (recrea lo que cambió)
docker compose down                       # apagar todo (los datos de MySQL quedan)
```

El código PHP se monta en los contenedores, así que un cambio se ve al recargar la página, sin
reiniciar nada. Un cambio en `composer.json` necesita otro `composer install` del subsistema.

Después de cada `git pull`, `php herramientas/comprobar-config.php` dice qué secciones y claves de
los `config.ejemplo.ini` y del `.env.ejemplo` le faltan a la configuración local (sólo los nombres,
nunca los valores), y sale con 1 si falta algo. Un cambio que suma una clave a un ejemplo deja
atrás los `config.ini` de los demás, que no se versionan, y sin esto el síntoma aparece recién al
usar esa parte (un correo que no sale, un 500 al reservar).

### La base de datos

La primera vez que arranca MySQL, con el volumen vacío, corre `mysql/init/`: crea los esquemas
`cuentas`, `programacion`, `funciones`, `moderacion` y `recaudacion`, cada uno con un usuario del mismo nombre que sólo puede
leer y escribir datos de su esquema (`SELECT`, `INSERT`, `UPDATE`, `DELETE`). Las claves son las
`MYSQL_CLAVE_*` de `.env`, las mismas que van en `[base] clave` de cada `config.ini`. `root` sólo
entra desde adentro del contenedor de MySQL, nunca desde la red.

Las tablas las crean las migraciones de cada subsistema, con un usuario aparte (`migraciones`)
que es el único con permiso para crear y alterar tablas, sólo entra desde adentro del contenedor
de MySQL y la aplicación nunca usa. Con la base recién creada se aplican solas; las que se sumen
después, con:

```
docker compose exec mysql bash /herramientas/migrar.sh                # todos los subsistemas
docker compose exec mysql bash /herramientas/migrar.sh programacion   # uno solo
```

- Van en `<subsistema>/migraciones/`, con nombres como `001_tabla_sala.sql`, y se aplican en
  orden. Cada una corre con el esquema de su subsistema como base, así que no hace falta
  nombrarlo (`CREATE TABLE sala …`).
- Lo aplicado se anota en el esquema `control_migraciones`, que ningún subsistema ve: correr el
  comando de nuevo no hace nada si no hay migraciones nuevas.
- Una migración aplicada no se edita: el comando lo detecta y frena. El cambio va en una nueva.
- Un subsistema nuevo en un servidor que ya está andando, donde `mysql/init/` no vuelve a correr:
  antes de mergearlo, `bash herramientas/sumar-subsistema.sh moderacion` le genera sus secretos y
  su `config.ini`, y lo suma a los de los demás. Después del despliegue, `docker compose exec mysql
  bash /herramientas/crear-esquema.sh moderacion` crea su esquema, su usuario y sus permisos. En
  un servidor nuevo, todo junto: `bash herramientas/generar-secretos.sh`.
- MySQL no deshace un `CREATE` ni un `ALTER`: si una migración falla a mitad de camino, no se
  anota, y hay que revisar qué quedó antes de correrla de nuevo. Conviene una sola cosa por
  migración.

#### Datos de prueba

Para la demo y para probar cada rol sin cargar nada a mano, cuentas y programación tienen un
script que carga sus datos de prueba. Primero cuentas, porque las salas y las obras de
programación son de su organizador.

Cuentas carga un administrador, un organizador y dos espectadores. Se cargan con la conexión de
cuentas, como cualquier registro (Argon2id, el usuario y sus roles juntos), con estas contraseñas
sólo en desarrollo, porque son públicas (para producción, ver más abajo). Correrlo de nuevo
agrega sólo los que falten. A diferencia del registro, cada uno tiene un id fijo, porque los datos
de programación ponen salas y obras a nombre del organizador; si la base ya tenía estos usuarios
con otro id, de antes de que fuera fijo, hay que borrarlos y volver a cargarlos:

```
docker compose exec cuentas php herramientas/datos-de-prueba.php
```

| Rol | Nombre | Correo | Contraseña |
|---|---|---|---|
| administrador | Ana Administradora | `administrador@indiecinema.test` | `administrador2026` |
| moderador | Mora Moderadora | `moderador@indiecinema.test` | `moderador2026` |
| organizador | Omar Organizador | `organizador@indiecinema.test` | `organizador2026` |
| espectador | Eva Espectadora | `eva@indiecinema.test` | `espectador2026` |
| espectador | Elías Espectador | `elias@indiecinema.test` | `espectador2026` |

Todos tienen además el rol de espectador, como cualquier cuenta. El primer administrador sale de
acá: la web no asigna ese rol. Los correos son del dominio `.test`, que está reservado y no llega
a ninguna casilla.

Después, programación, todo a nombre de Omar Organizador (el detalle está en
[`programacion/datos-prueba/`](programacion/datos-prueba/README.md)):

- ocho géneros;
- cuatro salas habilitadas, cada una en una localidad: Cine Club El Alambique (Luján), Espacio
  Cultural La Trocha (Mercedes), Cine Teatro Eureka (General Rodríguez) y Cine Club Areco (San
  Antonio de Areco);
- doce obras de dominio público, cada una con su afiche;
- quince funciones programadas, entre una semana y un mes después del día en que se cargan.

Las fotos de las salas (ilustraciones con licencia CC0) y los afiches (los de las películas, de
dominio público) se copian
al volumen de archivos de programación. Pasan por los mismos repositorios que la web, y correrlo de
nuevo agrega sólo lo que falte, buscando cada cosa por su id: lo que ya estaba no se toca, aunque
se haya cambiado a mano. Por eso una función que ya estaba conserva su fecha, y pasado un mes queda
en el pasado.

```
docker compose exec programacion php herramientas/datos-de-prueba.php
#   generos     8 agregados,  0 ya estaban
#   salas       4 agregados,  0 ya estaban
#   obras      12 agregados,  0 ya estaban
#   funciones  15 agregados,  0 ya estaban
#   fotos       4 agregados,  0 ya estaban
#   afiches    12 agregados,  0 ya estaban
```

La segunda vez, todo sale en «ya estaban». Para comprobar la carga en el navegador:

- http://localhost:8080/salas muestra las cuatro salas, con su localidad y su foto.
- Con la sesión de `organizador@indiecinema.test` (contraseña `organizador2026`, en
  http://localhost:8080/cuenta/ingresar), http://localhost:8080/organizador/salas muestra las
  cuatro como `PUBLICADA`, y cada una se puede editar.
- http://localhost:8080/cartelera muestra las quince funciones, cada una con su afiche.

Después, moderación, para mostrar las reglas de las denuncias (EF-22.11). Sobre Cine Club El
Alambique carga dos denuncias medias que la moderación ya tomó, una de Eva y otra de Elías,
dentro del período: la sala queda a una del aviso. Carga además una denuncia alta abierta de Eva
sobre su función de «Metrópolis», que la bandeja muestra «Para suspender». Le pide la sala y la
función a programación, así que va después de sus datos de prueba, con programación andando; si
no las encuentra, lo dice y no carga nada. Las fechas se cuentan hacia atrás desde el día en que
se carga, y correrlo de nuevo no agrega nada:

```
docker compose exec moderacion php herramientas/datos-de-prueba.php
#   agregada  00000007-0000-4000-8000-000000000001
#   agregada  00000007-0000-4000-8000-000000000002
#   agregada  00000007-0000-4000-8000-000000000003
```

Para disparar el aviso al organizador, con la sesión de `administrador@indiecinema.test`:

1. En http://localhost:8080/moderacion/denuncias, el Alambique dice «2 de 3 para aviso».
2. Denunciar la sala desde su ficha (http://localhost:8080/salas), con un motivo de gravedad
   media, como «Información falsa o engañosa»: el administrador es el tercer denunciante.
3. En la bandeja, elegir la sala, «Tomarlas» con un motivo y enviar.
4. El correo «Tu sala acumula denuncias» le llega a Omar Organizador en el buzón de prueba
   (http://localhost:8025).

Para que la sala baje al final de la cartelera hacen falta cinco denunciantes: registrar dos
cuentas más, o bajar `cartelera_cantidad` en la sección `[denuncias]` del `config.ini` de
moderación.

Para que los reportes de recaudación tengan qué mostrar, hay además un historial: dos meses de
funciones que ya terminaron en tres de esas salas, con sus votaciones, sus ventas, la asistencia y
las calificaciones. Programación carga las funciones y los votos, y funciones, lo que se vendió y
quiénes fueron. Va después de los datos de prueba y en ese orden:

```
docker compose exec programacion php herramientas/historial-de-prueba.php
docker compose exec funciones php herramientas/historial-de-prueba.php
#   funciones         28 agregadas,  0 ya estaban
#   reservas        1112 agregadas
#   calificaciones   620 agregadas
```

Está armado para que el reporte (`/recaudacion/reportes`, como Omar Organizador) muestre cada
sugerencia: los miércoles flojos del Alambique, «Metrópolis» y «Nosferatu» para repetir, y
«El gabinete del Dr. Caligari», que pierde todas sus votaciones y no se proyecta. Las fechas se
cuentan hacia atrás desde el día en que se carga, y correrlo de nuevo no agrega nada.

En producción (cualquier `entorno` que no sea `"desarrollo"`) no hace nada sin la confirmación
explícita, para que los datos inventados no lleguen al sitio real por un comando copiado de acá.
Para cargarlos en el servidor, a propósito:

```
docker compose exec cuentas php herramientas/datos-de-prueba.php --confirmar-produccion
docker compose exec programacion php herramientas/datos-de-prueba.php --confirmar-produccion
```

El historial, igual: los dos scripts con `--confirmar-produccion`.

En producción, cuentas carga sólo el administrador, el organizador y Eva, con las contraseñas
de la sección `[datos_de_prueba]` de su `config.ini` (está comentada en el ejemplo). Si falta
alguna, o si es la del README, no carga nada.

Para reiniciar el sitio publicado con sólo los datos de la demo, desde la carpeta del back en el
VPS (se pierde todo lo demás, también las fotos subidas):

```
docker compose down -v
herramientas/desplegar.sh
docker compose exec -T cuentas php herramientas/datos-de-prueba.php --confirmar-produccion
docker compose exec -T programacion php herramientas/datos-de-prueba.php --confirmar-produccion
```

Para comprobar que ningún subsistema sale de su esquema: entra con el usuario de cada uno e
intenta leer los esquemas de los otros, crear y borrar tablas y leer el control de migraciones.
Todo tiene que dar `command denied`; si algo pasa, sale con error.

```
docker compose exec mysql bash /herramientas/comprobar-aislamiento.sh
```

Lo mismo desde la aplicación de programación, con su propia conexión (es lo que se muestra en la
demo):

```
docker compose exec programacion php -r 'require "vendor/autoload.php"; $base = IndieCinema\Nucleo\BaseDeDatos::conectar(IndieCinema\Nucleo\Configuracion::desdeArchivo("config/config.ini")); try { $base->filas("SELECT * FROM cuentas.usuario"); } catch (PDOException $e) { echo $e->getMessage(), PHP_EOL; }'
#   SQLSTATE[42000]: Syntax error or access violation: 1142 SELECT command denied to user 'programacion'@… for table 'usuario'
```

Los scripts de `mysql/init/` corren sólo con el volumen vacío. Para empezar de cero (se pierden
los datos):

```
docker compose down -v
docker compose up -d
```

### Preparar el servidor

Lo que lleva una EC2 nueva antes de clonar los repositorios (docs/seguridad.md, «Sistema
operativo»). En AWS: el security group sólo con el 22, el 80 y el 443 de entrada, y los metadatos
sólo con IMDSv2 (Actions → Instance settings → Modify instance metadata options → IMDSv2
Required). En el servidor:

```
sudo apt install unattended-upgrades fail2ban
sudo usermod -aG docker ubuntu        # con Docker ya instalado; vale desde el próximo ingreso

# Sin entrar como root. Las contraseñas ya vienen apagadas en la imagen de Ubuntu de AWS.
echo 'PermitRootLogin no' | sudo tee /etc/ssh/sshd_config.d/10-sin-root.conf
sudo sshd -t && sudo systemctl reload ssh

# La jaula sshd del paquete mira la unidad de Debian (sshd.service); en Ubuntu es ssh.service, y
# sin esto no ve ningún intento.
printf '[sshd]\njournalmatch = _SYSTEMD_UNIT=ssh.service + _COMM=sshd\n' \
  | sudo tee /etc/fail2ban/jail.d/sshd-ubuntu.local
sudo systemctl restart fail2ban
```

Para comprobarlo: `sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication'` y
`sudo fail2ban-client status sshd`, que después de un ingreso fallido lo cuenta en «Total failed».

### HTTPS en el VPS

Con un dominio que apunte al servidor y los puertos 80 y 443 abiertos. El primer certificado se
saca con nginx detenido, porque todavía no tiene uno con el que arrancar en HTTPS:

```
sudo apt install certbot && sudo mkdir -p /var/www/certbot
docker compose stop nginx
sudo certbot certonly --standalone -d indiecinema.ejemplo.org
```

En `.env` van `PUERTO_HTTP=80`, `COMPOSE_FILE=docker-compose.yml:docker-compose.https.yml` y
`DOMINIO=indiecinema.ejemplo.org`; después, `docker compose up -d`. Para que las renovaciones
anden con nginx en marcha y lo recarguen al terminar:

```
sudo certbot reconfigure --cert-name indiecinema.ejemplo.org --webroot -w /var/www/certbot \
  --deploy-hook "docker compose --project-directory $PWD exec -T nginx nginx -s reload"
sudo certbot renew --dry-run
```

### Tareas programadas

Las corre el cron de cada servidor. Están en `herramientas/crontab` y las instala
`desplegar.sh` en cada despliegue, así un merge a `main` las lleva a producción. Correrlas de más
no duplica nada:

- `liberar-vencidas`: cancela las reservas que vencieron sin pagar (ver «Mercado Pago»).
- `cerrar-por-fecha`: cierra las votaciones vencidas con las obras más votadas que entran
  en la duración de la sala, tantas como películas por función tiene. En los acuerdos
  vencidos, programa la franja que llegó al mínimo, o cancela la función y avisa a los que
  marcaron «Me sirve». También la cancela si la franja ganadora se pisa con otra función de la
  sala, y el correo dice ese motivo. El acuerdo que el organizador cerró sin mínimo antes de la
  fecha límite le da 7 días para proponer otras franjas: si no lo hace, la tarea cancela la
  función y avisa igual.
- `finalizar-funciones`: pasa a finalizada cada función terminada (su hora más la duración de
  las funciones de la sala) y deja «ausente» a quien no fue.
- `recordar-funciones`: manda el recordatorio por correo a las reservas confirmadas de las
  funciones de las próximas 24 horas.
- `repartir` (recaudación, una vez por hora, a los veinte): reparte lo cobrado de cada función paga
  finalizada entre la sala, los dueños de las obras que se proyectaron y la plataforma, con los
  porcentajes que regían en la fecha de la función (ver «El reparto de lo cobrado»). Le pide a
  programación las finalizadas desde la última que repartió y a funciones lo cobrado de cada una,
  que ya viene neto de reembolsos. Las funciones a la gorra no reparten. Con lo que repartió
  rearma las liquidaciones de esos meses (EF-08.3).
- `suspender-vencidas` (moderación, una vez por día): suspende las salas con el seguro o la
  habilitación aceptados vencidos y las apaga en programación, hasta que se acepte uno nuevo. Le
  avisa por correo al organizador siete días antes y al suspenderla. Con `[documentos]
  exigible_desde` en el `config.ini` de moderación, a las salas habilitadas que no tienen los dos
  documentos les da 30 días desde esa fecha (con un aviso al empezar y otro siete días antes del
  fin) y después las suspende. Al desplegar EF-07.5, poner ahí la fecha del despliegue.
- `vencer-devueltas` (moderación, una vez por día, después de `suspender-vencidas`): cierra como
  vencidas las solicitudes de sala devueltas a las que se les pasó el plazo para completarlas
  (`[solicitudes] plazo_devolucion_dias`) y se lo avisa por correo al solicitante, que después
  pide la sala de cero. `recordatorio_devolucion_dias` antes del último día le manda un
  recordatorio, uno por devolución.

- `respaldar` (todos los días a las 4): el respaldo de la base y de los archivos (ver «Respaldos»).

En local no se instalan: se prueban a mano con el `docker compose exec` de cada línea, y los correos
llegan a Mailpit.

### Respaldos

`herramientas/respaldar.sh` guarda cada día, en un solo archivo cifrado, el volcado de los cinco
esquemas (y `control_migraciones`) y los volúmenes de archivos de programación y de moderación. Lo
cifra con la clave pública de `~/.config/indiecinema/respaldo.asc`: en el servidor no hay con qué
descifrarlo. Deja los últimos 14 días en `~/respaldos/diarios` y, si existe
`~/.config/indiecinema/respaldo-destino`, copia cada uno afuera del servidor (`s3://bucket/carpeta`
con la AWS CLI, o `usuario@host:carpeta` con scp). Lo que pasó queda en `~/respaldos/respaldar.log`.

Para preparar un servidor, una vez:

```
mkdir -p ~/.config/indiecinema && chmod 700 ~/.config/indiecinema
# la pública del grupo (gpg --armor --export respaldos@indiecinema.test), nunca la privada
cat > ~/.config/indiecinema/respaldo.asc
echo s3://bucket/indiecinema/produccion > ~/.config/indiecinema/respaldo-destino   # opcional
bash herramientas/respaldar.sh
```

La clave privada la guarda el grupo fuera de los servidores. Con ella, `herramientas/restaurar.sh
<respaldo>` lo descifra, lo carga en un MySQL descartable y muestra las filas de cada tabla para
compararlas con las del servidor: es la restauración probada que pide la propuesta antes de cada
entrega (en `docs/seguridad.md`, la última).

### Ramas y entornos

Hay dos sitios, cada uno en su EC2, con su base y sus secretos:

| Rama | Sitio | Para qué |
| --- | --- | --- |
| `dev` (por defecto) | https://indiecinema-dev.duckdns.org | Probar lo que se integra, con datos que se pueden borrar |
| `main` y los tags `entrega-N` | https://indiecinema.duckdns.org | Lo que revisa el profesor |

Cada subtarea sale de `dev` y su PR apunta ahí. Para publicar, un PR de `dev` a `main`, con lo
nuevo probado en el sitio de desarrollo. El front tiene las mismas dos ramas.

### Despliegue continuo

Cuando la CI pasa en un push a `main` o a `dev` del back o del front, su último trabajo llama al
workflow `CD` (`cd.yml`, reutilizable), que entra por SSH al servidor de esa rama y corre `herramientas/desplegar.sh`: trae los dos repositorios (cada
servidor tiene clonada su rama), instala las dependencias, recrea lo que cambió, migra y comprueba
que el sitio responda. A mano: Actions → CD → Run workflow, eligiendo la rama. Cada repositorio
tiene un environment por servidor, `produccion` y `desarrollo`, con el secreto
`SSH_CLAVE_DESPLIEGUE` (una clave ed25519 sólo para esto, distinta en cada uno) y las variables
`SERVIDOR` (`ubuntu@<ip>`) y `SSH_HUELLA_SERVIDOR` (su línea de `known_hosts`). El environment lo
elige el workflow por la rama. El CD va dentro de la CI y no se dispara con `workflow_run`, que GitHub
corre siempre en la rama por defecto: así el despliegue figura con la rama y el commit que publica. En el
servidor, la clave pública sólo puede correr ese script: la línea de `authorized_keys` está en su
encabezado.

Después de publicar `dev`, el CD corre las pruebas de punta a punta del front contra ese
sitio (su `e2e/README.md`). Para eso el environment `desarrollo` tiene además la variable `E2E_URL`,
los secretos `E2E_CORREO` y `E2E_CLAVE` (una cuenta de espectador) y la variable `E2E_FUNCION` (el
id de una función con lugares), distintas de las del front para que las dos corridas no se pisen.
Las dos funciones las crea, gratuitas y a un año, `programacion/herramientas/funciones-e2e.php`
(en el servidor de dev, con `--confirmar-produccion`): en una paga, con Mercado Pago activo, la
reserva queda pendiente de pago y las pruebas fallan, y las de los datos de prueba van pasando.

### Sin Docker

Para ver las pantallas rápido, `herramientas/servidor-local.php` hace con el servidor de PHP lo que
hace nginx: manda cada prefijo a su subsistema, sirve `/estaticos/` desde el front y bloquea
`/interno/`. Con `ROL` simula una sesión, para probar el menú según el rol sin pasar por el inicio
de sesión. Sólo sirve para desarrollo.

```
php -S localhost:8080 herramientas/servidor-local.php
env ROL=organizador NOMBRE="Salvador Baez" php -S localhost:8080 herramientas/servidor-local.php
```

Necesita los `config.ini` y el `composer install` de cada subsistema, como arriba. Los datos de
prueba se cargan con Docker: el `config.ini` apunta a `mysql`, que sólo existe en la red del
compose, y los archivos van al volumen de programación.

## Pruebas

```
herramientas/pruebas.sh funciones                    # nucleo, cuentas, programacion, funciones, moderacion o recaudacion
herramientas/pruebas.sh funciones --filter Reservas  # lo que sigue va a PHPUnit
herramientas/pruebas.sh                              # los cuatro
```

No necesita PHP ni Composer: corre el análisis estático (PHPStan, como el CI) y PHPUnit con la
imagen de los subsistemas, instala las dependencias con la de Composer si faltan y levanta un MySQL
descartable (`mysql-pruebas`) que queda andando para la próxima, también en `127.0.0.1:3307` (se
apaga con `docker stop mysql-pruebas`). Más abajo, cómo correrlas con el PHP de la máquina.

El HTML de la portada, la cartelera, la ficha de una función, la reserva, ingresar y registro pasa
por el validador del W3C, como en el CI:

```
herramientas/validar-html.sh
```

Corre las pruebas que dibujan esas páginas, que las guardan en `.paginas-para-validar/`, y las
valida con la imagen del validador (`ghcr.io/validator/validator`, la misma versión que el CI).
Falla si alguna tiene un error de HTML; los avisos no la hacen fallar.

El núcleo y los subsistemas tienen las suyas (las de los subsistemas necesitan el
`composer install` de arriba, que trae PHPUnit):

```
composer install -d nucleo
composer pruebas -d nucleo
composer pruebas -d cuentas
composer pruebas -d programacion
composer pruebas -d funciones
composer pruebas -d moderacion
composer pruebas -d recaudacion
```

Las que tocan la base corren contra un MySQL de verdad: sin la variable `PRUEBAS_MYSQL_HOST` se
saltean. En programación son las de punta a punta (rutas, roles, token CSRF, plantillas del front y
las tablas de las migraciones, con las restricciones de sala, obra y sus géneros, y función y sus
obras, los repositorios de obras, de funciones y de géneros, y la cartelera con cada filtro, el
paginado e intentos de inyección SQL, y `/cartelera` con los filtros por la URL, los parámetros
inválidos y el 404, la misma consulta en JSON según la cabecera `Accept`, `/cartelera.csv` con los
mismos filtros, la ficha de la función en cada estado, con sus 404, la ficha de la sala, con quién
la ve, sus próximas funciones y el camino de la función a su sala y de vuelta, el buscador del
listado de salas, la API interna de salas para moderación, la votación de títulos
(votar, cambiar el voto y cerrarla con las más votadas que entran en la sala, hasta las películas por función), el acuerdo de fecha visto desde
programación, los lugares libres de la ficha y de las tarjetas, la cancelación de una función con
reservas, la portada con las destacadas y las próximas funciones, «Acerca de», con los enlaces del encabezado y del pie, las opciones del
menú y del pie que ve cada rol, y la página de error, que vuelve a la portada); en cuentas, el
registro de punta a punta, la API interna de usuarios (quién es y el rol de organizador, sólo para
moderación), el listado de usuarios del administrador con su buscador, su paginado, dar y quitar
el rol de organizador y quién entra (en cuentas y en programación, una prueba recorre todas las
rutas del panel y comprueba que sólo entra el administrador; en programación, otra hace lo
mismo con las del organizador y fija cuáles son públicas), y las restricciones de las tablas
usuario y rol (correo único, y roles sin repetir y sólo de un usuario que existe); en funciones, las
restricciones de la tabla reserva (código único, cantidad positiva y total no negativo) y el cupo de
la reserva, con varios procesos a la vez por el último lugar, sus cambios de estado, y la reserva de punta a punta (sesión,
token CSRF, cantidad inválida, sin lugares, la reserva de otro y la cancelación), el correo de la
reserva confirmada (también sin cuentas, sin servidor de correo o sin `[sitio] url`), «Mis
reservas» (el orden, el paginado, sólo las propias y programación caída), los paneles de reservas
del organizador y del administrador (la asistencia, el CSV y la anulación), la ocupación que lee
programación y la API interna del acuerdo de fecha; en moderación, la solicitud de sala con las
mismas validaciones en el navegador y en el servidor, la foto y el correo al equipo, la bandeja del
administrador contra una cuentas y una programación de mentira (aprobar pide el rol y crea la
sala, rechazar exige motivo, el historial, retirar y volver a publicar la sala con motivo, y quién
entra), la tabla de solicitudes con una pendiente por sala y la migración que mudó las de
programación. Para correrlas con el PHP
de la máquina (8.4 o superior, con `pdo_mysql`), contra un MySQL descartable:

```
docker run -d --rm --name mysql-pruebas -e MYSQL_ROOT_PASSWORD=pruebas -e MYSQL_DATABASE=pruebas -p 127.0.0.1:3307:3306 mysql:8.4
# tarda unos segundos en aceptar conexiones
env PRUEBAS_MYSQL_HOST=127.0.0.1 PRUEBAS_MYSQL_PUERTO=3307 PRUEBAS_MYSQL_CLAVE=pruebas composer pruebas -d nucleo
env PRUEBAS_MYSQL_HOST=127.0.0.1 PRUEBAS_MYSQL_PUERTO=3307 PRUEBAS_MYSQL_CLAVE=pruebas composer pruebas -d cuentas
env PRUEBAS_MYSQL_HOST=127.0.0.1 PRUEBAS_MYSQL_PUERTO=3307 PRUEBAS_MYSQL_CLAVE=pruebas composer pruebas -d programacion
env PRUEBAS_MYSQL_HOST=127.0.0.1 PRUEBAS_MYSQL_PUERTO=3307 PRUEBAS_MYSQL_CLAVE=pruebas composer pruebas -d funciones
docker stop mysql-pruebas
```

### Probar con sesión

Se entra en http://localhost:8080/cuenta/ingresar con uno de los [datos de prueba](#datos-de-prueba)
o con una cuenta creada en http://localhost:8080/cuenta/registro, siempre por `localhost`: sin
HTTPS, los navegadores sólo aceptan la cookie `Secure` de la sesión ahí. Todo usuario nace
espectador; para probar otro rol con una cuenta propia, se le suma en la base y se recarga la
página (el rol se lee en cada pedido):

```
docker compose exec mysql mysql -uroot -p cuentas -e "INSERT INTO rol (usuario_id, tipo) SELECT id, 'organizador' FROM usuario WHERE correo = 'vos@ejemplo.com'"
```

### Mercado Pago

El cobro de las entradas (X-01) usa Checkout Pro con la cuenta de un vendedor de prueba, y se
prende con la sección `[mercadopago]` del `config.ini` de funciones. Con `activo = false` (como
en el ejemplo) o sin la sección, una función paga se confirma sin cobrar, igual que una gratuita.

Para tener las credenciales de prueba:

1. Entrar a https://www.mercadopago.com.ar/developers/panel/app con una cuenta de Mercado Pago y
   crear una aplicación de **Checkout Pro** (pagos online, sin plataforma de e-commerce).
2. En la aplicación, «Cuentas de prueba»: crear un **vendedor** y un **comprador**, los dos de
   Argentina. Con el comprador se paga en el sitio; nunca con una cuenta de verdad.
3. Ingresar a Mercado Pago **como el vendedor de prueba** (en una ventana privada), crear ahí
   también una aplicación de Checkout Pro y copiar sus «Credenciales de producción»: el access
   token empieza con `APP_USR-`, pero es de una cuenta de prueba y no mueve plata de verdad. Va
   en `access_token`.
4. En esa misma aplicación, «Webhooks» → «Configurar notificaciones»: la URL de producción es
   `https://<sitio>/funcion/pagos/aviso`, con el evento «Pagos». Al guardar, Mercado Pago muestra
   la **clave secreta** con la que firma cada aviso: va en `clave_webhook`.
5. `activo = true`, y reiniciar funciones (`docker compose restart funciones`).

El aviso de pago necesita una URL pública, así que en `localhost` el pago queda pendiente hasta
que vence: se prueba de punta a punta en el servidor de desarrollo.

Una reserva pendiente deja de ocupar sus lugares en cuanto vence. Para que además figure como
cancelada en «Mis reservas» y en los paneles, la cancela `liberar-vencidas` cada cinco minutos
(ver «Tareas programadas»).

Para pagar con el comprador de prueba, las tarjetas de prueba están en la documentación de
Checkout Pro («Tarjetas de prueba»), con el titular `APRO` para un pago aprobado y `OTHE` para
uno rechazado.

Cancelar una reserva pagada le devuelve la plata al espectador (EF-06.4), y las tres cancelaciones
pasan por lo mismo: la del espectador desde su reserva, la anulación del administrador y la
cancelación de la función. Se devuelve el pago entero, y una sola vez: la reserva guarda el
`reembolso_id` que contestó Mercado Pago, y el pedido va con la clave de idempotencia
`reembolso-<pago>`, así que repetirlo no devuelve dos veces.

Si Mercado Pago no responde o lo rechaza, la cancelación queda igual —el espectador no se come un
error por algo que se arregla del otro lado— y la reserva queda con el **reembolso pendiente**:
cancelada, con pago y sin reembolso. El panel del administrador la marca así y el motivo queda en
el log. Lo que se devolvió no se reparte: el neto de `/interno/cobros` lo descuenta, y lo que quedó
pendiente sigue contando, porque la plata todavía está en la cuenta.

El total del panel del organizador cuenta lo mismo (EF-06.5): las reservas con pago de Mercado
Pago que no se devolvió, `Reserva::cobrada()`. Una pendiente todavía no pagó, y una confirmada con
el cobro apagado —o a la gorra— no pagó nunca, aunque su total diga 3500; una cancelada que espera
su reembolso sigue contando, y el total baja recién cuando la plata vuelve. Por eso la tarjeta dice
«Total cobrado» y no «Total de las reservas». Y «A la gorra» es de la función: si cobra entrada y
todavía no entró nada, el panel muestra `$ 0`.

Al espectador se le dice en qué quedó su reserva (EF-06.3). Una cancelada no se queda en
«Cancelada»: «Mis reservas» y el comprobante muestran el motivo del historial —«Venció el plazo
para pagar.», «Se canceló la función.», «Anulada por el administrador.»—, que lo escribe quien
cancela y ya está redactado para el espectador, y la fecha del reembolso si la plata volvió. La que
canceló el espectador no muestra ningún motivo: la canceló él. Un reembolso pendiente no se le
anuncia, que todavía no hay nada que reintentar: lo ve el administrador en su panel.

Las credenciales nunca van al repositorio: gitleaks frena un `APP_USR-…` o un `TEST-…` en el CI.

### Integración continua

En cada PR y en cada push a `main` o a `dev`, GitHub Actions (`.github/workflows/ci.yml`) corre:

- **gitleaks** sobre todo el historial, con las reglas que trae más las de `.gitleaks.toml` (el
  access token de Mercado Pago, que gitleaks no conoce). Si encuentra algo, el log no lo muestra.
- **El análisis estático** de cada paquete con PHPStan (`composer analisis`, nivel 5): lo que ya
  estaba antes de sumarlo queda en su `phpstan-baseline.neon`, y marca sólo lo nuevo. Al arreglar
  algo de la lista, se regenera con `composer analisis -- --generate-baseline`.
- **Las pruebas** del núcleo, cuentas, programación, funciones y recaudación contra un MySQL 8.4, con el front al lado: el
  de la rama del mismo nombre si existe en el front, y si no el de la base del PR (`dev` o `main`). Un cambio que toca los
  dos repositorios va en ramas que se llaman igual, y sus dos PR pasan sin esperar al otro.
- **`composer audit`** sobre el `composer.lock` de cada subsistema y del núcleo.
- **La configuración**: que el compose sea válido y que nginx acepte las plantillas (`nginx -t`).

gitleaks se corre igual en la máquina antes de subir algo:

```
docker run --rm -v $PWD:/repo ghcr.io/gitleaks/gitleaks:v8.30.1 git /repo --redact
```

## Uso de inteligencia artificial

Claude Code (Anthropic) se usó para:

- escribir y corregir código del back y del front (controladores, servicios, migraciones, plantillas Twig, CSS y JavaScript) en los cinco subsistemas;
- las pruebas de PHPUnit y Playwright, la CI/CD y el despliegue en AWS;
- la documentación.

Cada cambio salió de una tarea de Jira, fue en su propio PR con la CI en verde y se probó a mano antes de darlo por terminado. Las decisiones de diseño, el modelo de datos y las reglas del negocio son del grupo.
