# Contrato de interfaz: LinkedTeam en el teléfono, con registro sin conexión

> Copia de `specs/001-pwa-offline-sync/contracts/ui.md`, del espacio de trabajo de LinkedTeam (2026-12-29).
> No la edites aquí: cambia el original y vuelve a copiarlo en los dos repos.

**Feature**: `001-pwa-offline-sync` | **Sistema visual**: `LinKedteam-frontend/DESIGN.md`

Todo se construye con los componentes de shadcn/ui que ya están en `src/js/components/ui/`
(`Badge`, `Button`, `Sheet`, `Empty`, `AlertDialog`, `Spinner`), íconos de lucide-react y
toasts de Sonner. No se agregan componentes de shadcn nuevos. Los textos siguen "Tono y
microcopy": tuteo, tipo oración e imperativo.

## 1. Indicador de conexión — `components/offline/estado-conexion.jsx`

Vive en el encabezado del `AppShell`, alineado a la derecha (`ml-auto`), en todas las pantallas
privadas (FR-023). Es un `Button variant="ghost" size="sm"` que abre la lista de pendientes.

| Estado | Se ve | Ícono |
|--------|-------|-------|
| Con conexión, sin pendientes | Nada (no ocupa espacio) | — |
| Con conexión, enviando | "Enviando…" | `Spinner` |
| Con conexión, con pendientes (en espera o rechazados) | `Badge variant="secondary"` "3 pendientes" | `CloudUpload` |
| Sin conexión | "Sin conexión" y, si hay pendientes, `Badge` con el número | `WifiOff` |
| Sesión vencida con pendientes | "Inicia sesión para enviar" | `LogIn` |

- A 360 px el texto "Sin conexión" se mantiene y el número va en el `Badge`; el breadcrumb se
  trunca antes que el indicador (`min-w-0 truncate` en el breadcrumb).
- `aria-live="polite"` en el contenedor, para que los lectores de pantalla anuncien el cambio
  de estado.

## 2. Lista de cambios pendientes — `components/offline/lista-pendientes.jsx`

`Sheet` (`side="right"`, `sm:max-w-md`; en teléfono ocupa el ancho completo como los demás
Sheet). Se abre desde el indicador y desde la acción "Ver" del toast de rechazo.

- **Título**: "Cambios pendientes".
- **Descripción**: con conexión, "Se envían solos en unos segundos."; sin conexión, "Se
  enviarán cuando vuelvas a tener conexión. Datos actualizados {hace 2 horas}." (tiempo
  relativo con `formatDistanceToNow` de date-fns y locale `es`).
- **Cada fila**: ícono por tipo (`ClipboardPen` interacción, `Plus` negocio, `ArrowRight`
  etapa), título y hora relativa en `text-xs text-muted-foreground`.

  | Tipo | Título |
  |------|--------|
  | Interacción | "Cita con Ana Pérez", "Llamada con …", "Mensaje a …" |
  | Negocio | "Nuevo negocio: Luis Gómez" |
  | Etapa | "Ana Pérez → Primera Cita" (insignia de etapa de `ETAPAS`) |

- **Estado de cada fila** (`Badge`):

  | Estado | Texto | Variante |
  |--------|-------|----------|
  | `pendiente` | "Pendiente" | `secondary` |
  | `enviando` | "Enviando…" | `secondary` + `Spinner` |
  | `rechazado` | "No se pudo enviar" + `motivo` debajo en `text-sm text-destructive` | `outline` |
  | `bloqueado` | "En espera" + "Depende de un negocio que no se pudo guardar." | `outline` |

- **Acciones** (solo en `rechazado`): "Corregir" (`outline`, solo para negocios) y "Descartar"
  (`ghost`). "Descartar" pide confirmación con `AlertDialog`:
  - Título: "¿Descartar este cambio?"
  - Descripción: "Lo que escribiste se borrará de este teléfono. Esta acción no se puede
    deshacer." Si es un negocio con dependientes, se agrega: "También se descartarán sus 2
    interacciones pendientes."
  - Botones: "Cancelar" y "Descartar" (`variant="destructive"`).
- **Vacío**: `Empty` con `CloudCheck`, "Todo está enviado" / "Tus cambios ya están en
  LinkedTeam."

## 3. Marcas de pendiente en el embudo

- **Tarjeta de negocio** (`kanban-board.jsx`): si `cliente.pendiente`, junto al nombre va un
  `Badge variant="secondary"` "Pendiente" con `Clock` de 12 px. Si su estado es `rechazado`, el
  texto es "No se pudo enviar" y se toca para abrir la lista. Las tarjetas con id temporal
  (negativo) no muestran "Eliminar", y "Editar" abre en solo lectura.
- **Historial de interacciones** (`activity-dialog.jsx`): las filas con `pendiente` muestran el
  mismo `Badge` "Pendiente" en la columna de tipo.
- El conteo de llamadas, mensajes y citas de la tarjeta incluye las interacciones pendientes.

## 4. Formularios y acciones del embudo

| Acción | Con conexión (envío en menos de 5 s) | Sin conexión, o si el servidor tarda más de 5 s |
|--------|------------------------------------|-------------------------------------|
| Registrar actividad (`RegisterActivity.js`) | `toast.success("Actividad registrada")` | `toast.success("Interacción guardada", { description: "Se enviará cuando vuelvas a tener conexión." })` |
| Nuevo negocio (`nuevoNegocio.js`) | `toast.success("Negocio guardado")` | `toast.success("Negocio guardado", { description: "Se enviará cuando vuelvas a tener conexión." })` |
| Arrastrar a otra etapa (`kanban.js`) | `toast.success("Ana Pérez pasó a Primera Cita")` | `toast.success("Ana Pérez pasó a Primera Cita", { description: "Se enviará cuando vuelvas a tener conexión." })` |
| Rechazo inmediato del servidor (`400`) | `toast.error("No se pudo guardar", { description: motivo })` y el cambio queda en la lista como rechazado | — |

- **Registrar actividad**: la fecha llega precargada con el día de hoy. "Comentarios" pasa a ser
  obligatorio. El botón "Guardar" se desactiva mientras se guarda (caso "doble toque"):
  `FormSheet` recibe una prop nueva `guardando`.
- **Editar sin conexión** (`modifyClient.js`): el `FormSheet` abre con todos los campos en un
  `<fieldset disabled>`, sin botón "Guardar", y la descripción dice "Sin conexión: puedes ver
  los datos, pero para editarlos necesitas internet." `FormSheet` recibe una prop nueva
  `soloLectura`.
- **Acciones que necesitan conexión** (eliminar negocio, importar Excel): al tocarlas sin
  conexión no se abre nada y aparece `toast.info("Necesitas conexión para eliminar un
  negocio")` / `"Necesitas conexión para importar desde Excel"`.
- **Subtítulo del embudo** (`SalesFunnel.js`): sin conexión, la descripción cambia a "Sin
  conexión. Datos actualizados {hace 2 horas}." (US1, escenario 1).

## 5. Avisos al terminar un envío

| Situación | Toast |
|-----------|-------|
| Se enviaron cambios que se habían guardado sin conexión (`avisar: true`) | `toast.success("Se enviaron 3 cambios")` (singular: "Se envió 1 cambio") |
| Uno o más quedaron rechazados | `toast.error("No se pudo enviar 1 cambio", { description: "Revísalo en Cambios pendientes.", action: { label: "Ver", onClick: abrirLista } })` |
| Un cambio de etapa perdió contra uno más reciente (`409`) | `toast.info(msg)` con el mensaje del servidor, por ejemplo "Ana Pérez quedó en Negociación porque se movió ahí después de tu cambio." |
| La sesión venció | `toast.warning("Tu sesión venció", { description: "Inicia sesión para enviar tus cambios pendientes.", action: { label: "Iniciar sesión", onClick: ir a /login } })`, una sola vez por pausa |
| No se pudo escribir en el teléfono | `toast.error("No se pudo guardar en tu teléfono", { description: "Libera espacio e inténtalo de nuevo." })`, y el formulario sigue abierto con lo escrito |

## 6. Secciones que necesitan conexión — `components/offline/requiere-conexion.jsx`

Envuelve en `layout.js` las rutas `/perfil`, `/clients`, `/todo`, `/associatesalesfunnel`,
`/courses`, `/ownAgencyCourses`, `/tutorialVideos`, `/video/:theid`, `/videoTutorial/:theid`,
`/pricing` y `/bugs` (FR-009). Si `store.conexion` es `false`, muestra en lugar de la página:

- `Empty` con `EmptyMedia variant="icon"` + `WifiOff`.
- Título: "Esta sección necesita conexión".
- Descripción: "Conéctate a internet para verla. Mientras tanto, puedes registrar
  interacciones y negocios desde tu embudo."
- Una sola acción: `Button` "Ir a mi embudo" (`default`) → `/salesFunnel`.

Cuando vuelve la conexión, renderiza la página normal y sus efectos cargan los datos.

## 7. Cerrar sesión con pendientes (`app-sidebar.jsx`)

1. Si hay conexión, se espera a que termine el envío ("Enviando tus cambios…" con
   `toast.promise`).
2. Si quedan pendientes, aparece un `AlertDialog`:
   - Título: "¿Cerrar sesión sin enviar tus cambios?"
   - Descripción: "Tienes 3 cambios sin enviar. Si cierras sesión, se borrarán de este
     teléfono."
   - Botones: "Cancelar" y "Cerrar sesión" (`variant="destructive"`).
3. Sin pendientes, cierra sesión como hoy.

## 8. Acceso sin conexión (`login.js`)

Con `store.conexion === false`, sobre el formulario se muestra en `text-sm text-destructive`:
"Sin conexión. Necesitas internet para iniciar sesión." El botón "Ingresar" sigue visible, pero
al tocarlo no se envía nada y se repite el mensaje en un toast (FR-025).

La redirección automática a `/perfil` solo ocurre si el token sigue vigente (`exp`) y
`store.sesionVencida` es `false`. Con un token vencido se muestra el formulario, para poder
volver a iniciar sesión y enviar los pendientes (research R9).

## 9. Invitación a instalar — `components/offline/instalar-app.jsx`

Tarjeta discreta arriba del contenido de las pantallas privadas, solo en teléfono, si la app no
está instalada y no se descartó en los últimos 30 días (FR-003).

- `rounded-xl border bg-card p-3`, con el ícono de LinkedTeam (`linkedteam-mark.svg`) a la
  izquierda.
- Título `text-sm font-medium`: "Instala LinkedTeam en tu teléfono".
- Descripción `text-xs text-muted-foreground`:
  - Android (hay `beforeinstallprompt`): "Ábrela desde tu pantalla de inicio, incluso sin
    conexión." + `Button variant="secondary" size="sm"` "Instalar". Se usa `secondary` para no
    competir con la acción principal de la página (Principio I).
  - iPhone: "Toca Compartir (ícono `Share`) y luego «Agregar a inicio»." Sin botón.
- Cerrar: `Button variant="ghost" size="icon-sm"` con `X` y `aria-label="Ahora no"`. Guarda
  `instalar.descartadoEn`.
- Tras instalar (`appinstalled`) desaparece y no vuelve.

## 10. Manifiesto y metadatos

`public/manifest.webmanifest`:

```json
{
  "name": "LinkedTeam",
  "short_name": "LinkedTeam",
  "description": "Tu embudo de ventas y tus clientes, también sin conexión.",
  "lang": "es",
  "start_url": "/app",
  "scope": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#ffffff",
  "icons": [
    { "src": "/brand/linkedteam-icon-192.png", "sizes": "192x192", "type": "image/png", "purpose": "any" },
    { "src": "/brand/linkedteam-icon-512.png", "sizes": "512x512", "type": "image/png", "purpose": "any" },
    { "src": "/brand/linkedteam-icon-maskable-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ]
}
```

`template.html` agrega `<link rel="manifest" href="/manifest.webmanifest">`,
`<meta name="theme-color" content="#ffffff" media="(prefers-color-scheme: light)">`,
`<meta name="theme-color" content="#09090b" media="(prefers-color-scheme: dark)">`,
`<meta name="mobile-web-app-capable" content="yes">`,
`<meta name="apple-mobile-web-app-title" content="LinkedTeam">` y
`<meta name="apple-mobile-web-app-status-bar-style" content="default">`.

## 11. Verificación visual (Principio III)

Cada pieza de las secciones 1 a 9 se revisa en tema claro y oscuro y a 360 px, con los roles
asesor y gerente. No se usan colores hex en el JSX. Los únicos hex son los de
`manifest.webmanifest` y `template.html`, que no admiten variables CSS.
