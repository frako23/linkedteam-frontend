# Contrato de API: sincronización sin conexión

> Copia de `specs/001-pwa-offline-sync/contracts/api.md`, del espacio de trabajo de LinkedTeam (2026-12-29).
> No la edites aquí: cambia el original y vuelve a copiarlo en los dos repos.

**Feature**: `001-pwa-offline-sync` | **Base**: `${BACKEND_URL}` (incluye `/api`)

Los tres endpoints ya existen. Los cambios son **aditivos**: un cliente que no envía los campos
nuevos sigue funcionando como hoy. Todos siguen protegidos con `any_user` y con la regla de
acceso actual (solo el dueño del negocio, o un admin para el cambio de etapa); FR-020.

Formato de errores: se mantiene el de `routes.py`. Las validaciones (`400`) devuelven un
**string JSON** con el mensaje, y los errores de acceso o existencia devuelven `{"msg": "…"}`.
El frontend lee `typeof cuerpo === "string" ? cuerpo : cuerpo.msg`. Todos los mensajes están en
español, sin nombres de campos, y listos para mostrarse (Principio II).

---

## POST /api/clientes

Crea un negocio del usuario del token.

**Cuerpo** (campos nuevos en negrita):

```json
{
  "name": "Luis Gómez",
  "cellphone": "0414-5551234",
  "email": "",
  "birthdate": "",
  "amount": "0",
  "status": "Prospecto",
  "trust": "Alta",
  "notes": "Referido de Ana Pérez",
  "tag": "white",
  "offline_id": "3f2b9c1e-6a4d-4c8e-9b1a-2d7e5f0a8c33"
}
```

| Campo | Regla |
|-------|-------|
| `offline_id` | **Nuevo, opcional.** UUID (máx. 36 caracteres). Si ya existe un `Cliente` de este usuario con ese `offline_id`, no se crea otro. |
| `status` | **Ahora validado**: `Prospecto`, `Contactado`, `Primera Cita`, `Negociación`, `Cerrado` o `Cliente`. |
| `user_id` | Se ignora si viene (comportamiento actual). |

**Respuestas**

| Código | Cuándo | Cuerpo |
|--------|--------|--------|
| `201` | Negocio creado | `Cliente.serialize()` (ahora incluye `offline_id`) |
| `200` | Ya existía un negocio de este usuario con ese `offline_id` | `serialize()` del existente, sin modificarlo |
| `400` | Falta el nombre | `"Escribe el nombre del negocio."` |
| `400` | Falta o no es válida la etapa | `"Elige la etapa."` |
| `400` | Falta el nivel de confianza | `"Elige el nivel de confianza."` |
| `401` | Token vencido o inválido, o usuario inactivo | `{"msg": "…"}` (de flask-jwt-extended o de `roles_required`) |

**Concurrencia**: si dos peticiones con el mismo `offline_id` llegan a la vez, la segunda
viola la restricción única `(user_id, offline_id)`. El endpoint hace `rollback`, busca el
existente y responde `200`.

---

## POST /api/client_activity/<client_id>

Registra una interacción del usuario del token con uno de sus negocios.

**Cuerpo**:

```json
{
  "date": "2026-11-01",
  "contact_type": "cita",
  "comment": "Le interesa la póliza de salud familiar. Llamar el lunes.",
  "offline_id": "a8e0d3f4-1b2c-4d5e-8f90-1a2b3c4d5e6f"
}
```

| Campo | Regla |
|-------|-------|
| `offline_id` | **Nuevo, opcional.** Igual que en `POST /clientes`, dentro de las interacciones del usuario. |
| `date` | Obligatorio. Es la fecha que eligió el usuario, no la del envío (FR-013). |
| `contact_type` | Obligatorio. **Ahora validado**: `llamada`, `mensaje` o `cita`. |
| `comment` | Obligatorio. |
| `user_id`, `client_id` | Se ignoran si vienen; salen del token y de la URL (comportamiento actual). |

**Respuestas**

| Código | Cuándo | Cuerpo |
|--------|--------|--------|
| `201` | Interacción creada | **Cambia**: `Client_Activity.serialize()` (antes `{"msg": "Actividad creada"}`) |
| `200` | Ya existía una interacción de este usuario con ese `offline_id` | `serialize()` de la existente |
| `400` | Falta la fecha | `"Elige la fecha."` |
| `400` | Falta o no es válido el tipo de contacto | `"Elige el tipo de contacto."` |
| `400` | Falta el comentario | `"Escribe un comentario."` |
| `401` | Token vencido o inválido | `{"msg": "…"}` |
| `403` | El negocio no es del usuario | `{"msg": "No tienes permisos para esta acción"}` |
| `404` | El negocio no existe | `{"msg": "No existe el cliente"}` |

La cola del frontend muestra `403` y `404` como "Ese cliente ya no está en tu cartera.", sin
importar el texto del servidor (data-model §2).

---

## PUT /api/cliente/<id>

Cambia la etapa de un negocio. Lo usan el arrastre en el embudo y la cola.

**Cuerpo**:

```json
{
  "status": "Primera Cita",
  "changed_at": "2026-11-01T15:42:10.512-04:00"
}
```

| Campo | Regla |
|-------|-------|
| `status` | Obligatorio. **Ahora validado** contra la misma lista que `POST /clientes`. |
| `changed_at` | **Nuevo, opcional.** ISO 8601 con zona horaria: momento en que el usuario movió el negocio. Si falta, es inválido o está en el futuro respecto del servidor, se usa la hora del servidor. |

**Regla "gana el cambio más reciente"** (FR-016, research R6):

1. Sea `t = changed_at` (ya recortado a la hora del servidor).
2. Si `cliente.status_changed_at` no es `NULL` y `t < cliente.status_changed_at`, no se modifica
   nada y se responde `409`.
3. Si no, `cliente.status = status`, `cliente.status_changed_at = t`, `commit` y `200`.

Repetir la misma petición produce el mismo resultado: con `t` igual a `status_changed_at` se
aplica de nuevo la misma etapa, así que la cola puede reintentarla sin riesgo.

**Respuestas**

| Código | Cuándo | Cuerpo |
|--------|--------|--------|
| `200` | Etapa aplicada | `Cliente.serialize()` |
| `409` | Hubo un cambio de etapa posterior | `{"msg": "Ana Pérez quedó en Negociación porque se movió ahí después de tu cambio.", "cliente": Cliente.serialize()}` |
| `400` | Falta o no es válida la etapa | `"Elige la etapa."` |
| `401` | Token vencido o inválido | `{"msg": "…"}` |
| `403` | El negocio no es del usuario y el usuario no es admin | `{"msg": "No tienes permisos para esta acción"}` |
| `404` | El negocio no existe | `{"msg": "No existe el cliente"}` |

---

## PUT /api/modify_cliente/<id> (cambio menor)

Sin campos nuevos. Si el cuerpo trae un `status` distinto del actual, se valida contra la misma
lista (`400` `"Elige la etapa."` si no es válido) y se guarda
`status_changed_at = hora del servidor`. Así, un cambio de etapa hecho desde el formulario de
edición también cuenta en la regla de `PUT /cliente/<id>`.

---

## Pruebas obligatorias (`LinKedteam-backend/tests/test_sincronizacion.py`)

Cubren el Principio VI: el caso exitoso, un error de validación y el caso permitido/denegado
de cada endpoint modificado.

| # | Caso | Esperado |
|---|------|----------|
| 1 | `POST /clientes` dos veces con el mismo `offline_id` | `201` y luego `200` con el mismo `id`; un solo registro |
| 2 | Dos usuarios usan el mismo `offline_id` | Cada uno obtiene `201` y su propio registro |
| 3 | `POST /clientes` con `status: "Ganado"` | `400` `"Elige la etapa."` |
| 4 | `POST /client_activity/<id>` dos veces con el mismo `offline_id` | `201` y luego `200`; una sola interacción; la respuesta trae `id` |
| 5 | `POST /client_activity/<id>` sobre un negocio de otro usuario | `403`; nada creado |
| 6 | `POST /client_activity/<id>` con `contact_type: "fax"` o sin comentario | `400` con el mensaje correspondiente |
| 7 | `PUT /cliente/<id>` con `changed_at` anterior al último cambio | `409` con `msg` y `cliente`; la etapa no cambia |
| 8 | `PUT /cliente/<id>` con `changed_at` posterior | `200`; etapa y `status_changed_at` actualizados |
| 9 | `PUT /cliente/<id>` con `changed_at` en el futuro | `200`; `status_changed_at` ≤ hora del servidor |
| 10 | `PUT /cliente/<id>` repetido con el mismo cuerpo | `200` las dos veces, mismo resultado |
| 11 | `PUT /cliente/<id>` sobre un negocio de otro usuario (no admin) | `403` |
| 12 | `PUT /cliente/<id>` con `status` inválido | `400` |
| 13 | `PUT /modify_cliente/<id>` que cambia la etapa, seguido de un `PUT /cliente/<id>` con un `changed_at` anterior | `409` |
