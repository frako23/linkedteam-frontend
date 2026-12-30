# Constitución de LinkedTeam

> Copia de `.specify/memory/constitution.md`, del espacio de trabajo de LinkedTeam (2026-12-29).
> No la edites aquí: cambia el original y vuelve a copiarlo en los dos repos.

## Principios fundamentales

### I. Simplicidad para el usuario final (NO NEGOCIABLE)

LinkedTeam existe para que un gerente o un asesor de seguros registre y siga sus negocios
sin pensar en la herramienta. Ante cualquier conflicto entre este principio y otro, gana este.

- Toda funcionalidad MUST describirse como una tarea del gerente, del asesor o del admin
  ("registrar un negocio", "ver el embudo de mi equipo"), con sus palabras, antes de diseñarse.
  Si no se puede enunciar así, no se construye.
- Las tareas frecuentes (crear un negocio, moverlo de etapa, registrar una actividad,
  crear o cerrar una tarea) MUST completarse en 3 interacciones o menos desde la pantalla
  donde el usuario ya está, sin cambiar de página.
- Cada vista MUST tener una sola acción principal (botón `--primary`). Las demás acciones
  van como secundarias, en menús o no van.
- Los formularios MUST pedir solo los datos necesarios para la tarea; todo lo demás tiene un
  valor por defecto razonable o se completa después. Un campo, opción, pantalla o ajuste
  nuevo MUST justificar qué problema del usuario resuelve; ante la duda, se deja fuera.
- Se prefieren valores por defecto a configuraciones: no se agrega una opción para algo que
  puede decidir el sistema.
- Cada usuario MUST ver solo lo que su rol puede usar (admin, gerente, asesor). No se muestran
  opciones deshabilitadas sin explicación ni secciones vacías sin una acción para llenarlas.
- Toda pantalla privada MUST poder usarse en un teléfono de 360 px de ancho sin scroll
  horizontal de la página (el tablero Kanban puede desplazarse dentro de su propio carril).
- Una funcionalidad que nadie usa, que quedó a medias o que duplica otra MUST retirarse de la
  interfaz en lugar de quedarse visible.

**Razón:** los usuarios son vendedores, no técnicos; cada paso, campo o concepto extra
compite con su tiempo de venta y es la principal causa de que dejen de registrar datos.

### II. Lenguaje claro y respuesta inmediata

- Todo texto visible MUST estar en español, con tuteo, tipo oración y verbos en imperativo
  ("Nuevo negocio", "Registra tu meta"), según "Tono y microcopy" de `DESIGN.md`.
- Las etapas del embudo MUST nombrarse siempre igual y en el mismo orden: Prospecto,
  Contactado, Primera Cita, Negociación, Cerrado (mapa `ETAPAS` de `lib/etapas.js`). La etapa de
  un negocio usa su `status`; los carriles y totales usan su `label` (Prospectos, Contactados,
  Primera cita, Negociación, Cierres). No hay otros nombres.
- La interfaz MUST NOT mostrar términos técnicos: ids, códigos HTTP, nombres de campos de la
  base de datos, trazas, "token", "Failed to fetch", JSON ni el texto de una excepción
  (`error.message` en el frontend, `error.args` de un error no previsto en la API).
- Los mensajes de error MUST decir qué pasó y qué hacer ("No se pudo importar el archivo.
  Revisa que use la plantilla de LinkedTeam."). Los mensajes que devuelve la API MUST estar en
  español y listos para mostrarse al usuario.
- Toda acción que cambia datos MUST confirmar su resultado con un toast de Sonner. Toda acción
  irreversible MUST pedir confirmación con `AlertDialog` antes de ejecutarse.
- Toda carga de datos MUST mostrar `Skeleton` o `Spinner`; nunca una pantalla en blanco. Todo
  listado vacío MUST usar `Empty` con un texto que explique qué falta y, si aplica, la acción
  para crearlo.
- Montos y fechas MUST mostrarse con los helpers compartidos (`formatoMonto`, formato `es-VE`),
  nunca como número crudo o fecha ISO.

**Razón:** el usuario debe entender siempre qué está pasando y qué hacer después sin pedir
ayuda; un error confuso equivale a una tarea abandonada.

### III. Un solo sistema visual

- `LinKedteam-frontend/DESIGN.md` es la fuente única del sistema visual. Toda pantalla MUST
  construirse con shadcn/ui (base Radix, estilo `radix-nova`), Tailwind CSS v4, lucide-react
  y Sonner, usando los tokens de `src/styles/globals.css`.
- MUST NOT usarse Bootstrap, react-bootstrap, SweetAlert2, react-hot-toast, `window.confirm`,
  `alert`, otras familias de íconos, colores hex en el JSX ni estilos en línea para color.
- Los colores de etapa MUST salir del mapa `ETAPAS` y mostrarse como punto, insignia suave o
  serie de gráfico, siempre acompañados de su nombre; nunca como relleno de botones o tarjetas.
- Los formularios de crear y editar MUST usar `FormSheet` y `Campo` de
  `components/form-kit.jsx`, salvo que `DESIGN.md` indique un `Dialog` para formularios cortos.
- Toda pantalla nueva o modificada MUST verificarse en tema claro y oscuro.

**Razón:** cuando todo se ve y se comporta igual, el usuario aprende la app una sola vez;
la consistencia es una forma de simplicidad.

### IV. Seguridad y privacidad por defecto

- Todo endpoint privado MUST protegerse con `roles_required` (o sus alias `any_user` /
  `admin_only`); `@jwt_required()` solo no basta.
- Todo endpoint que reciba un id de usuario o de cliente MUST validar el acceso con
  `can_access_user` / `can_access_client`: cada quien ve lo suyo, el gerente ve lo de sus
  asesores y el admin ve todo. No hay otra regla de acceso.
- El registro público MUST NOT asignar rol, gerente ni datos de otro usuario; los cambios de
  rol y de estatus solo los hace un admin.
- Todo valor que llegue en el body y se guarde (rol, estatus, etapa, gerente, montos, fechas)
  MUST validarse en el backend contra los valores permitidos antes de persistirse.
- Los secretos (`FLASK_APP_KEY`, credenciales de base de datos, llaves de despliegue) MUST
  vivir en variables de entorno o secretos de GitHub, nunca en el código ni en commits. La app
  MUST negarse a arrancar fuera de `development` con una clave débil.
- Las contraseñas MUST guardarse con hash y salt por usuario; nunca en texto plano ni en logs.
- Las páginas privadas MUST llevar al login cuando no hay sesión válida, con un mensaje claro.
  Única excepción: sin conexión, el embudo propio sigue disponible aunque la sesión haya vencido,
  y se pide iniciar sesión al recuperar la conexión.
- En producción, la app y la API MUST servirse por HTTPS. La API MUST correr con un servidor WSGI
  (gunicorn, no `flask run`) y aceptar solo los orígenes del frontend (CORS).
- Los datos guardados en el teléfono MUST limitarse a la cartera propia del usuario, separarse por
  usuario y borrarse al cerrar sesión, junto con sus datos de perfil. El service worker MUST NOT
  guardar respuestas de la API.

**Razón:** el CRM guarda datos personales de clientes de seguros; un usuario solo confía en
una herramienta simple si nunca ve datos ajenos ni pierde los suyos.

### V. Simplicidad técnica

- Cada problema MUST resolverse con los patrones que ya existen antes de introducir otros:
  modelos con `__init__`/`create`/`serialize` en `api/models.py`, endpoints en el blueprint
  `api` con el patrón de errores de `routes.py`, y llamadas HTTP como actions en
  `store/flux.js` (los componentes no hacen `fetch` directo).
- Una dependencia, framework, librería de estado o servicio nuevo MUST justificarse en el
  `plan.md` (sección "Complexity Tracking") explicando por qué lo existente no alcanza.
- Antes de usar una action de `flux.js` MUST confirmarse que su ruta existe en
  `LinKedteam-backend/api/routes.py`. El código muerto o comentado que se toque en un cambio
  MUST eliminarse, no extenderse.
- Los valores de `Cliente.status` (las cinco etapas y `Cliente`, que usa la página de clientes)
  son un contrato entre `ESTADOS_CLIENTE` (`api/models.py`), `ETAPAS` (`lib/etapas.js`),
  `ETAPAS_VALIDAS` (`lib/pendientes.js`), los datos guardados y los cambios pendientes en los
  teléfonos. Renombrarlos o agregar etapas MUST actualizar las tres listas, en los dos repos,
  dentro de la misma funcionalidad e incluir una migración de datos.
- Todo cambio de esquema MUST hacerse con una migración de Alembic (`flask db migrate`) y
  aplicarse con `flask db upgrade`; nunca editando la base de datos a mano.
- Se construye solo lo que pide la especificación actual (YAGNI): sin abstracciones,
  parámetros ni extensiones "por si acaso".

**Razón:** un código pequeño y predecible permite cambiar rápido lo que el usuario necesita;
cada pieza extra es un lugar más donde aparecen fallos que el usuario sí ve.

### VI. Verificación proporcional al riesgo

- Todo cambio en autenticación, permisos o acceso a datos MUST incluir pruebas en
  `LinKedteam-backend/tests/` que cubran el caso permitido y el denegado
  (`python -m pytest tests -q`), y la suite MUST pasar antes de integrar.
- Todo endpoint nuevo o modificado MUST tener al menos una prueba del caso exitoso y de un
  error de validación.
- Todo cambio en la cola sin conexión MUST incluir pruebas de su lógica en
  `LinKedteam-frontend/tests/` (`npm test`) y, si toca un endpoint que recibe la cola, pruebas de
  envío repetido y de conflicto en `LinKedteam-backend/tests/`.
- El trabajo sin conexión MUST probarse con el build de producción (`npm run build`, servido desde
  `public/`), porque el servidor de desarrollo no registra el service worker.
- Todo cambio de interfaz MUST probarse en la app real (`linkedteam up`) con los usuarios
  demo de `seed.py`, recorriendo el flujo con cada rol afectado, en tema claro y oscuro y a
  ancho de teléfono.
- Toda historia de usuario MUST tener un criterio de aceptación que un gerente o asesor pueda
  comprobar por la interfaz.
- Las pruebas que exige este principio MUST aparecer como tareas en `tasks.md`; no son opcionales
  aunque la plantilla las marque así.

**Razón:** las pruebas automáticas protegen lo que no se ve (permisos y datos); la prueba
manual con roles reales protege lo que sí se ve (la simplicidad del flujo).

### VII. Ningún registro se pierde (trabajo sin conexión)

- Registrar una interacción, crear un negocio y moverlo de etapa desde el embudo propio MUST
  funcionar sin conexión, con el mismo formulario y los mismos pasos que con conexión.
- Esas acciones MUST pasar siempre por la cola (`encolarCambio` en `store/flux.js`), también con
  conexión. Una acción nueva que funcione sin conexión MUST usar esa misma cola, no otra.
- Lo que necesita conexión MUST decirlo: las secciones con `RequiereConexion` y las acciones con
  un mensaje que explique qué hacer. Nunca una pantalla en blanco ni un intento que falla.
- Un cambio pendiente MUST conservarse en el teléfono, aunque se cierre la app, hasta que el
  servidor lo resuelva o el usuario confirme que lo descarta. Un rechazo MUST mostrar el motivo y
  mantener visible el contenido; MUST NOT borrarse en silencio.
- Reenviar un cambio MUST NOT duplicarlo: todo registro que crea la cola lleva un `offline_id`
  único por usuario y, si llega repetido, la API devuelve el registro existente.
- Si dos cambios mueven el mismo negocio, gana el más reciente (`changed_at`), y el usuario MUST
  recibir un aviso cuando el suyo no fue el que quedó.
- Los endpoints que recibe la cola MUST seguir aceptando los cambios que envíe una versión anterior
  de la app: sus contratos solo crecen con campos opcionales.
- Toda pantalla privada MUST mostrar si no hay conexión y cuántos cambios faltan por enviar.

**Razón:** el asesor registra justo después de hablar con su cliente, muchas veces en la calle y
sin señal; si un registro se pierde o se duplica una vez, deja de confiar en la herramienta.

## Restricciones de producto y técnicas

- **Usuarios:** admin, gerente (`manager`) y asesor (`associated`) de equipos de venta de
  seguros. El producto cubre CRM con embudo Kanban, clientes y pólizas, actividades, tareas,
  tablero de métricas, cursos/videos de formación y uso desde el teléfono con registro sin
  conexión. Funcionalidades fuera de ese alcance requieren una enmienda o una especificación
  aprobada.
- **Teléfono:** app web que se instala desde el navegador, sin tiendas de apps, en Android y
  iPhone con navegadores de los últimos 2 años. Sin conexión solo funciona el embudo propio, con
  hasta 500 negocios por usuario. Los cambios se envían con la app abierta; no se promete
  enviarlos con la app cerrada.
- **Idioma y región:** interfaz y mensajes de la API en español; montos y fechas con
  formato `es-VE`.
- **Repositorios:** `LinKedteam-backend` y `LinKedteam-frontend` son dos repos de git
  independientes, cada uno con su historial, dependencias, pruebas y despliegue. MUST NOT unirse
  en un monorepo ni importar código uno del otro; solo se comunican por la API HTTP. La carpeta
  que los contiene es el espacio de trabajo local (Spec Kit y `linkedteam`), no un repo.
- **Backend (`LinKedteam-backend`):** Python 3.10, Flask, Flask-SQLAlchemy con SQLAlchemy
  1.4, Flask-Migrate (Alembic), Flask-JWT-Extended y PostgreSQL. Dependencias con Pipenv
  (`Pipfile.lock` es la referencia; `requirements.txt` no). Despliegue con Docker Compose en
  el VPS mediante `.github/workflows/deploy.yml` al hacer push a `main`.
- **Frontend (`LinKedteam-frontend`):** React 19, webpack configurado a mano, estado global
  con el patrón flux de `store/flux.js`, shadcn/ui + Tailwind v4, IndexedDB con `idb-keyval` y
  service worker generado por Workbox en el build de producción. Node ≥ 20 (≥ 22 para
  `npm test`). Variables de entorno incrustadas en el build (`BACKEND_URL` con sufijo `/api`).
  `public/sw.js` y los chunks del build no se versionan. Despliegue en Vercel.
- **Entorno local:** `linkedteam up | down | status` levanta backend (:5000) y frontend
  (:3000); `python seed.py` carga los datos demo.
- **Documentos de referencia:** `CLAUDE.md` de cada repo (arquitectura y problemas conocidos),
  `DESIGN.md` (sistema visual) y los contratos de cada funcionalidad en `specs/`. Cuando un cambio
  los deja desactualizados, MUST actualizarse en el mismo cambio.

## Flujo de desarrollo y puertas de calidad

- Las funcionalidades siguen el flujo de Spec Kit: `/speckit-specify` → `/speckit-clarify`
  (si hay dudas) → `/speckit-plan` → `/speckit-tasks` → `/speckit-implement`. Los cambios
  pequeños (correcciones, textos, ajustes visuales) pueden hacerse sin especificación, pero
  MUST cumplir igualmente los principios.
- Las especificaciones MUST escribir los requisitos y criterios de éxito en términos de
  tareas del usuario y su resultado visible, no de tecnología.
- **Prueba de simplicidad** — el "Constitution Check" de cada `plan.md` MUST responder, antes
  de la investigación y otra vez después del diseño:
  1. ¿Qué tarea del gerente, asesor o admin resuelve, dicha en una frase con sus palabras?
  2. ¿En cuántas interacciones se completa desde donde el usuario ya está? (máximo 3 para
     tareas frecuentes)
  3. ¿Qué campos, pantallas, opciones o conceptos nuevos agrega, y por qué cada uno es
     imprescindible?
  4. ¿Qué decide el sistema por defecto para que el usuario no tenga que decidirlo?
  5. ¿Qué ve cada rol y qué no ve?
  6. ¿Qué pasa si el usuario se queda sin conexión a mitad de la tarea, y qué le dice la app?
  7. ¿Cumple los principios II a VII (textos, sistema visual, permisos, patrones existentes,
     pruebas, trabajo sin conexión)?
  Toda respuesta que no cumpla MUST registrarse en "Complexity Tracking" con su justificación
  y la alternativa más simple que se descartó; sin justificación, el plan no avanza.
- Una funcionalidad que toca los dos repos MUST entregarse con commits separados en cada uno, y
  cada tarea de `tasks.md` MUST indicar la ruta con el repo al que pertenece. Como se despliegan
  por separado, el cambio de la API se integra primero y MUST seguir funcionando con el frontend
  ya publicado.
- Antes de integrar en `main` de un repo (que despliega a producción), el cambio MUST pasar las
  pruebas de ese repo (pytest en el backend, `npm test` en el frontend) y la verificación manual
  del Principio VI. Si cambia el contrato de la API, MUST pasar las pruebas de los dos.

## Gobernanza

- Esta constitución prevalece sobre cualquier otra práctica, guía o documento del proyecto.
  Si `CLAUDE.md`, `DESIGN.md`, un README o una especificación la contradicen, se corrige ese
  documento o se enmienda la constitución; no se ignora.
- **Enmiendas:** se proponen con `/speckit-constitution`, quedan descritas en el Sync Impact
  Report con su motivo, las aprueba el mantenedor del proyecto y se acompañan de la
  actualización de los documentos y plantillas afectados en el mismo cambio.
- **Versionado (SemVer):** MAJOR cuando se elimina o redefine un principio de forma
  incompatible; MINOR cuando se agrega un principio o sección o se amplía una regla de manera
  material; PATCH para aclaraciones y redacción sin cambio de significado.
- **Cumplimiento:** cada `plan.md` pasa la Prueba de simplicidad; cada revisión de código
  verifica los principios afectados; `/speckit-analyze` trata un incumplimiento de esta
  constitución como hallazgo crítico. Las desviaciones heredadas que se encuentren se
  corrigen al tocar ese código o se registran en "Problemas conocidos" del `CLAUDE.md`
  correspondiente.
- La constitución se revisa cuando una regla bloquea de forma repetida una mejora real para el
  usuario o deja de reflejar cómo trabaja el equipo.

**Versión**: 1.1.0 | **Ratificada**: 2026-11-01 | **Última enmienda**: 2026-12-29
