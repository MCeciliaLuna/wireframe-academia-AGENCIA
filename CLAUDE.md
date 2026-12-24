# CLAUDE.md

> **⚠ Este documento es anterior a las decisiones de negocio del 07/09/2026 en adelante** (aviso del
> 05/11/2026). El prototipo sigue siendo la referencia visual y funcional aprobada, pero **ante una
> diferencia manda `planes/DECISIONES.md`** de la carpeta `ACADEMIA-SIGMMA`, y el producto construido en
> `academia-agencias/` y `academia-gestioninterna/`. Lo que cambió desde que se escribió:
>
> - **Los planes son tres:** Professional · Business · Corporate (decisión 3), no dos.
> - **La Meet está diferida** y fuera de la v1 (decisiones 4, 17 y 28): el soporte va por WhatsApp.
> - **El documento del titular sale del ERP** y no se pide en pantalla; el número completo se guarda y el
>   backoffice ve los últimos 4 dígitos (decisiones del 08/09 y 62).
> - **Un banco necesita 11 preguntas para publicar** (decisión 79), de 4 o 5 opciones (decisión 80).
> - **El 80 % por posición del cursor es el criterio de producción** (decisión 1).
> - **Regrabar no caduca la aprobación** (decisiones 10 y 11).
> - **El plan a nivel video existe** y lo declara la planilla de videos, como piso (decisión 50).
>
> **Ojo con la numeración:** cuando este documento dice «decisión 1, 2 o 6», usa una numeración propia
> del prototipo, que **no** es la de `planes/DECISIONES.md`.

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es esto

Prototipo navegable de alta fidelidad de la **Academia de Autocapacitación SIGMMA** (lado agencia),
derivado de un wireframe de baja fidelidad de 16 pantallas. Ticket Jira: **SGM-1834**.

No es una aplicación de producción: **no hay backend, SSO, API ni YouTube real**. El reproductor de
video está simulado. Sirve como referencia de construcción para desarrollo y como pieza presentable a
negocio.

**Los módulos, secciones y videos son los reales del mapa de contenido**, no inventados: 11 módulos
BAK, 31 secciones y 55 videos con su ID permanente `BAK-Mxx.yyy`, tomados de
`ACADEMIA-BACKLOG/Estrategia_Grabado_Academia_SIGMMA_mapa_pareto_v2.md.pdf`, con el agrupamiento en
secciones de `Cotejo_Wireframe_Academia_SIGMMA.md` (Parte B). Sí son ficticias las personas, las dos
agencias, las duraciones de los videos, las notas y los bancos de preguntas. Todo vive en
`assets/js/mock-data.js`.

Se recorre con **cuatro personas de prueba** (`?u=`), una por situación: en curso, recorrido
terminado, sin ninguna interacción, y plan Business.

Documentos de referencia, fuera de este repo:

| Documento | Qué define |
|---|---|
| `ACADEMIA-BACKLOG/MD-PROYECTO-CLAUDE.md` | Alcance funcional del MVP: jerarquía de datos, ABMs, reglas de negocio |
| `ACADEMIA-BACKLOG/Estrategia_Grabado_..._pareto_v2.md.pdf` | Mapa de contenido: los 55 videos con ID, tag de plan y prioridad Pareto |
| `Cotejo_Wireframe_Academia_SIGMMA.md` | Cotejo de 82 casos del flujo + propuesta de secciones |

La UI está **íntegramente en español rioplatense** (voseo: "Empezá", "Contanos", "Pasame"). Los
comentarios de código también. Mantené ese registro al escribir copy nuevo.

## Comandos

```bash
npm install
npm run dev        # tailwindcss --watch sobre src/input.css
npm run build      # compilado minificado → assets/css/academia.css (versionado en git)
npm run build:dev  # igual pero sin minificar, más legible para inspeccionar
npm run build:icons # regenera assets/js/icons.js desde @tabler/icons (versionado en git)
npm run serve      # servidor estático en http://localhost:4321
```

**No hay suite de tests.** La verificación en este repo es visual y estructural (ver abajo).

`assets/css/academia.css` y `assets/js/icons.js` **están versionados a propósito**: son artefactos
generados, pero permiten abrir cualquier `.html` con doble click sobre `file://` sin instalar nada.
Si tocás `src/input.css`, recompilá y commiteá el CSS; si tocás el mapa de
`scripts/build-icons.mjs`, regenerá y commiteá `icons.js`.

## Arquitectura

### Sistema de tokens cerrado (Tailwind v4, CSS-first)

Todo el diseño vive en `src/input.css`. No hay `tailwind.config.js`: la configuración es el bloque
`@theme`. **La paleta, los pesos, los tamaños de texto, los radios, las sombras, los breakpoints y
los contenedores por defecto de Tailwind fueron borrados** con `--color-*: initial` y equivalentes.

Consecuencia práctica: `bg-blue-500`, `font-medium`, `text-2xl`, `sm:`, `xl:` **no compilan**. Si
necesitás un valor nuevo, se agrega al `@theme` con un nombre semántico — nunca un hex suelto en el
HTML ni una clase de la paleta default. Esto es deliberado: la guía de diseño marca los nombres
numéricos (`color-2-normal`) y los pesos sintetizados como deuda a no repetir.

Los tokens se nombran **por rol**: `primary`, `accent`, `indigo`, `cta`, `success`, `error`,
`warning`, `info`, `ink`, `ink-soft`, `surface`, `line`. Breakpoints: solo base, `md` (768) y `lg` (1024).
Pesos: solo 400 y 700.

Los componentes (`.btn`, `.card`, `.badge`, `.progress`, `.field`, `.modal`, `.table-app`,
`.brand-edge`…) están en `@layer components` del mismo archivo.

### Sin build de HTML — chrome duplicado a propósito

Los `.html` son archivos planos, sin templating. El header + nav de la app está **copiado literal en
las 6 páginas que lo llevan** —`modulos`, `modulo`, `video`, `meet`, `agencia` y
`certificaciones`—, delimitado por:

```html
<!-- app-shell: sincronizar con src/partials/app-header.html -->
...
<!-- /app-shell -->
```

Las otras tres quedan afuera a propósito: `index.html` no tiene chrome, `evaluacion.html` lleva uno
**reducido** —durante un intento no hay navegación lateral y la única salida guarda el intento— y
`design-system.html` lo muestra como muestra.

`src/partials/app-header.html` es la **fuente canónica** (no se sirve). Si modificás el chrome,
replicá el cambio en las 6 páginas y actualizá el partial. Al copiarlo, cambiá solo el
`aria-current="page"` al link que corresponda.

### El contrato de URL: todas las pantallas en 8 archivos

Los estados transversales y los overlays no tienen archivo propio: se abren sobre su pantalla padre
con query params. Esto replica cómo se comportarían en el producto real.

| Param | Valores | Efecto |
|---|---|---|
| `?state=` | `error`, `empty`, `loading`, `complete`, `sent`, `expired` | Estado alternativo de la pantalla |
| `?phase=` | `quiz`, `result` (+ `&score=N`) | Fase del quiz en `evaluacion.html` |
| `?confirm=1` | — | Abre el modal de preguntas sin responder |
| `?menu=open` | — | Abre el menú de avatar |
| `?meet=` | `sin-lugares`, `abierto`, `agendado`, `consumido` | Fuerza el estado del cupo de Meet en `modulo.html`, para inspección |
| `?cert=` | `datos`, `error`, `emitido` | Abre el modal de datos del titular en `certificaciones.html`, para inspección. **Pasa por la guarda**: sin recorrido completo no monta nada |
| `?ver=` | `ranking` | Vista de ranking del equipo en `agencia.html` |
| `?m=` | `0`, `10`, `20` … `95` | Módulo. Es el número del mapa, **no** la posición en el recorrido |
| `?v=` | `BAK-M20.030` | Video, por ID permanente. Alcanza solo: el módulo se deduce del video |
| `?u=` | `lucia`, `martin`, `nicolas`, `sofia` | Persona de prueba. Se persiste: alcanza pasarla una vez |
| `?reset=1` | — | Vuelve el prototipo al estado inicial de las cuatro personas |

**Nunca leas `?m=` a mano.** Usá `UI.moduloDeLaUrl()`: el primer módulo del recorrido tiene `id: 0`
(`BAK-M00`), así que cualquier `Number(UI.param("m") || 30)` suelto lo trataría como ausente. Sin
`?m=`, el helper cae en `moduloActual()`.

`?state=expired` funciona en **cualquier** página (lo maneja `ui.js` de forma global).
`design-system.html` tiene la tabla completa de las URLs enlazada — es el índice canónico y hay que
actualizarlo si se agrega una pantalla o estado. Ahí está también la tabla de **decisiones abiertas**,
que hay que mantener sincronizada con lo que el prototipo resuelve de una manera sin que esté decidido.

### JS: globales clásicos, orden de carga fijo

No hay módulos ES (romperían `file://`). Cada archivo expone un global vía IIFE:

| Archivo | Global | Rol |
|---|---|---|
| `mock-data.js` | `ACADEMIA` | Datos + derivados (`recorrido()`, `posicion(id)`, `estadoEfectivo(id)`, `secciones(id)`, `banco(id)`, `cupoMeet(id)`) y la persona activa (`persona`, `agencia`, `claveStorage()`, `claveAgencia()`) |
| `icons.js` | `ICONS`, `renderIcons()` | Mapa de paths SVG + hidratación. **Generado** por `npm run build:icons` |
| `ui.js` | `UI` | `param()`, `moduloDeLaUrl()`, `showModal()`, `avisoPantalla()`, `bloquearModulo()`, `sessionExpired()` |
| `meet.js` | `Meet` | Bloque de estado, cola y formulario de duda. Solo pinta: las reglas están en `mock-data.js` |
| `quiz.js` | `Quiz` | Máquina de estados de la evaluación (solo lógica, sin DOM) |
| `player.js` | `Player` | Reproductor simulado con umbral del 80 % |
| `certificado.js` | `Certificado` | Modal de datos del titular antes de descargar. Solo pinta: el catálogo de tipos y la validación están en `mock-data.js` |

**Orden obligatorio:** `mock-data.js` → `icons.js` → `ui.js` → (`quiz.js` / `player.js` / `meet.js` /
`certificado.js`) → script inline de la página. El script inline de cada página es su controlador.

### Hidratación por `data-*`

`ui.js` completa automáticamente al arrancar, en cualquier página:
`data-user-name`, `data-user-agency`, `data-user-profile`, `data-user-initials`, `data-user-email`,
`data-support-link` (link de WhatsApp con `target="_blank" rel="noopener"`).

También cablea sin configuración: `data-dropdown` + `data-dropdown-trigger` + `data-dropdown-menu`
(menú accesible con flechas y `Esc`), `data-modal-open` / `data-modal-close` (modal con foco
atrapado), `data-sortable` + `data-sort-key` (orden de tabla), `data-counter-for` (contador de
caracteres).

### Iconos: Tabler, generados, no dibujados

`icons.js` hidrata `<span class="icon" data-icon="nombre">`. Se usa un mapa en JS en vez de un sprite
SVG externo porque `<use href="archivo.svg#id">` no carga bajo `file://`.

**El mapa no se edita a mano: lo genera `npm run build:icons`** desde `@tabler/icons` (variante
`outline`, devDependency). El bloque entre los marcadores `/* @generado:inicio */` y
`/* @generado:fin */` se sobrescribe entero; el IIFE de hidratación que viene después sí es código a
mano y el generador no lo toca.

Para sumar un icono, agregá la entrada al mapa de `scripts/build-icons.mjs` y regenerá. **El nombre de
la izquierda es el que va al HTML y no cambia nunca**, aunque Tabler renombre el suyo: para eso existe
el mapa. Hoy son **29** — exactamente los que se usan, sin catálogo muerto.

`play-circle` es el único sin equivalente literal: Tabler no publica `play-circle` ni `circle-play`,
así que apunta a `circle-caret-right`, que es el mismo caret sobre el círculo `r=9` de `circle-check`.

**El trazo se declara por CSS, no en el SVG.** El atributo `stroke-width="2"` del wrapper queda de
respaldo, pero manda `--icon-stroke` / `--icon-stroke-sm` (`src/input.css`): el ancho *efectivo*
depende del tamaño, y a 14 px un nominal de 2 sobre grilla de 24 rinde 1,17 px —sub-píxel, se ve
gris—. Con 2,5 rinde 1,46 y empareja con los 1,50 de `.icon`. Si agregás un tamaño nuevo, hacé la
cuenta: `nominal × px / 24`.

## Reglas de negocio que están cableadas

No las cambies sin que venga del alcance funcional. Vienen del wireframe y del MVP acordado:

- Video **visto al 80 %** de la duración, e **irreversible** (no vuelve a incompleto).
- **10 preguntas** al azar del banco, se aprueba con **8** (80 %), **reintentos ilimitados** con set
  nuevo cada vez.
- La evaluación está **siempre habilitada**: no exige haber visto los videos.
- Un intento interrumpido se retoma en **la misma pregunta y con el mismo set** (persiste en
  `localStorage`, clave `academia:intento:<moduloId>`).
- En el repaso de un intento desaprobado **nunca se muestra cuál era la respuesta correcta**, solo se
  marca la elegida. Sin lenguaje punitivo.
- **Una sola Meet por módulo POR AGENCIA**, con cola de dudas compartida y un coordinador que
  agenda. Es la regla que más cambió y tiene su propia sección más abajo.
- Un **único certificado final**, sin parciales. La regla vive en `ACADEMIA.puedeCertificar()` y
  ninguna pantalla la reimplementa. Antes de descargar se confirman **tipo y número de documento**:
  se valida solo el FORMATO (`ACADEMIA.validarDocumento`), porque el modelo no tiene documento
  cargado, y **no se persiste nada** — se piden en cada descarga.
- El `sub-tema` de cada pregunta es **el nombre de una sección de su módulo**. Las dos taxonomías
  están alineadas a propósito: es lo que después permite garantizar cobertura por sección en el
  sorteo y sugerir los videos de la sección fallada.

### El recorrido: plan de la agencia + desbloqueo secuencial

Hay **dos** reglas que deciden si un módulo se puede abrir, y no dicen lo mismo. Las dos viven enteras
en `mock-data.js` y **ninguna pantalla las reimplementa**:

**1 · Plan de la agencia.** Cada módulo declara `planes: ["Professional", "Business"]`. El recorrido
de la usuaria son los módulos que su plan incluye. Los que no incluye **se muestran igual**,
deshabilitados y con un aviso que nombra el plan que sí los tiene — son una superficie comercial además
de pedagógica. Pero **no entran a la cadena de desbloqueo ni a ninguna base de cálculo**: para una
agencia Professional, aprobar `BAK-M80` completa el recorrido y `BAK-M90` nunca se habilita.

**2 · Desbloqueo secuencial.** Un módulo se habilita solo si el anterior **del recorrido** tiene la
evaluación aprobada. El primero siempre está abierto.

| Función | Para qué |
|---|---|
| `ACADEMIA.recorrido()` | Los módulos del plan, en orden. Es la lista sobre la que corre todo lo demás |
| `ACADEMIA.aplica(id)` | ¿El plan de la agencia lo incluye? |
| `ACADEMIA.posicion(id)` / `rotulo(id)` | Posición 1..N en el recorrido, y `"Módulo 04"`. **Es el único número de módulo que va a pantalla:** los ids del mapa van de 10 en 10 y saltan (95 sigue a 90). `null` para un módulo fuera de plan |
| `ACADEMIA.desbloqueado(id)` | ¿Puede entrar? Contempla las dos reglas |
| `ACADEMIA.motivoBloqueo(id)` | `null` \| `"secuencia"` \| `"plan"`. La razón, para poder decir cosas distintas |
| `ACADEMIA.estadoEfectivo(id)` | Estado a mostrar, con las dos reglas aplicadas. `plan` gana sobre todo; después manda la secuencia, en las dos direcciones. **Nunca leer `m.estado` crudo para pintar.** |
| `ACADEMIA.prerequisito(id)` / `siguienteModulo(id)` | El anterior y el siguiente **del recorrido**, no `id ± 1` |
| `ACADEMIA.moduloActual()` | Primer módulo habilitado sin aprobar. Es el destino de los CTA de las pantallas de bloqueo: el anterior puede estar bloqueado también y se rebota |
| `ACADEMIA.registrarAprobacion(id, nota)` | Deja el módulo aprobado de forma persistente |
| `UI.bloquearModulo(modulo)` | Guarda de acceso. Lee el motivo y pinta el aviso que corresponde. Devuelve `true` si bloqueó → el controlador tiene que `return` |

**Nunca hagas aritmética sobre el id.** `id - 1` no es el módulo anterior: los ids son `0, 10, 20 … 90,
95`, y además el anterior del recorrido puede no ser el anterior del mapa si el plan saltea uno.

**Esconder el link no alcanza: la URL es adivinable.** Las **cuatro** pantallas que dan acceso a un
módulo —`modulo.html`, `video.html`, `evaluacion.html` y `meet.html`— arrancan su script inline con:

```js
const m = UI.moduloDeLaUrl();
if (UI.bloquearModulo(m)) return;
```

Si agregás una pantalla que dé acceso a un módulo, va a necesitar la misma guarda.

**`meet.html` es la única excepción, y es deliberada.** El coordinador agenda la Meet del equipo por
su ROL, no por su avance: las dudas de la cola son de gente que sí aprobó el módulo. Si le exigiéramos
su propio avance, una cola podría quedar sin nadie que la atienda. Así que ahí la guarda corre con
`{ ignorarSecuencia: ACADEMIA.esCoordinador() }`: **el plan sigue bloqueando** —un módulo fuera del
plan de la agencia no puede tener cola, porque nadie de esa agencia puede aprobarlo— pero la
secuencia no. Sofía coordina Andes Receptivo, aprobó hasta `BAK-M20` y tiene que poder agendar
`BAK-M40`, donde dejaron dudas Ramiro y Julieta.

De ahí se sigue algo que es fácil pasar por alto: **el coordinador necesita un punto de entrada que
no sea el detalle del módulo**, porque `modulo.html?m=40` sí lo bloquea. Ese punto de entrada es el
bloque «Meets del equipo» de `agencia.html`.

### Plan a nivel video

`BAK-M80.030` (Dashboard de KPIs) es el único video con `planes` propio, distinto del de su módulo. El
alcance funcional del MVP pone el plan en el módulo, así que esto es una extensión: se le aplica la
misma regla —se lista con su aviso y no cuenta para el progreso ni para la duración de su sección—.
Está anotado como decisión a confirmar en la tabla de `design-system.html`.

Para contar, usá siempre `videosAplicables(id)` / `vistosDelModulo(id)` / `progresoModulo(id)`, no
`videosDelModulo(id)` (que devuelve todos, incluido el que el plan no habilita).

### La Meet de soporte: una por módulo, por AGENCIA

Es lo que más se aparta del wireframe original, y el motivo es de negocio: con una Meet por módulo
**por usuario**, la carga de Soporte escala con el plantel de cada agencia —algo que SIGMMA no
controla—. Con los dos planteles del prototipo, el techo pasa de **109 Meets** a **20**. Por eso el
cupo es de la agencia, y por eso este es el único estado del prototipo que **no** cuelga de la
persona.

Las reglas viven enteras en `mock-data.js` y ninguna pantalla las reimplementa:

| Función | Para qué |
|---|---|
| `ACADEMIA.esCoordinador()` | ¿La persona activa coordina su agencia? Deriva de `agencia.coordinadorId` |
| `ACADEMIA.coordinador()` | La fila del plantel de quien agenda, para poder nombrarlo |
| `ACADEMIA.cupoMeet(id)` | `{ estado, dudas[], mias[], meet }` de **la agencia activa** |
| `ACADEMIA.puedeDejarDuda(id)` | Aprobado con ≥8/10 **y** cupo no consumido |
| `ACADEMIA.puedeAgendar(id)` | Coordinador **+** plan **+** cupo abierto. **No** mira la secuencia |
| `ACADEMIA.turnosDisponibles(id)` | Turnos libres de la franja. `[]` = franja agotada |
| `ACADEMIA.colasAbiertas()` | Módulos con cola esperando turno. Alimenta `agencia.html` |
| `ACADEMIA.registrarDuda / retirarDuda / agendarMeet / cancelarMeet` | Mutaciones, todas persistentes |
| `ACADEMIA.horaART(iso)` | `"14/08/2026 15:00 (ART)"`. Todo horario en pantalla pasa por acá |

**El estado del cupo no se guarda: se deriva.** Un `estado` almacenado se desincroniza en cuanto
alguien retira una duda. Sin dudas → `sin-lugares`; con dudas y sin turno → `abierto`; turno a futuro
→ `agendado`; turno ya pasado → `consumido`. **No hay `vencido`: la cola no caduca.** Por eso la
matriz de estados tiene **10** filas y no las 11 de la especificación original, que contemplaba una
cola con vencimiento.

`meet.js` pinta esos estados y no decide ninguno. La numeración de las filas está en su comentario de
cabecera y en la tabla de URLs de `design-system.html`, enlazadas una a una.

**El storage es por agencia, no por persona.** `claveAgencia("meet")` → `academia:meet:<agenciaId>`.
Es la excepción a `claveStorage()`, y es justamente lo que hace demostrable el modelo:

```
?u=lucia   → dejar una duda en BAK-M10
?u=martin  → la ve, con autor, y puede agendar
?u=nicolas → ve que hay 3 dudas, NO el texto de las ajenas
?u=sofia   → no ve nada: es de la otra agencia
```

**Los coordinadores son Martín (Viajes del Sur) y Sofía (Andes Receptivo).** No es arbitrario: las 9
Meets que el seed de Martín tenía como suyas se reinterpretan sin inventar nada como las Meets de la
agencia que él coordinó; y Sofía coordina un módulo que **no aprobó** (`BAK-M40`, con dudas de Ramiro
y Julieta, que van más adelante que ella), que es la única forma de demostrar que el coordinador
agenda por su rol. Lucía, la persona por defecto, queda del lado no coordinador, que es el caso
mayoritario.

**Visibilidad:** el coordinador ve todas las dudas con autor; el resto ve la cantidad del equipo y el
texto solo de las propias. Está marcado como decisión a confirmar (`M-2`).

El texto de las dudas lo escribe la usuaria, así que **se escapa** (`Meet.esc`). Es el único
contenido del prototipo que no viene del mock.

### Las cuatro personas de prueba

El avance de una sola usuaria no puede mostrar a la vez el recorrido en curso, el terminado y el que
no empezó. Por eso hay cuatro personas, y **el contenido no sabe nada del avance**: en `modulos` todos
los módulos arrancan `bloqueado` y todos los videos sin ver. Lo que decide el estado es el `seed` de
la persona activa, que se aplica encima al arrancar.

| `?u=` | Persona | Agencia · plan | Cómo llega |
|---|---|---|---|
| `lucia` *(default)* | Lucía Fernández | Viajes del Sur · Professional | `BAK-M00` y `BAK-M10` aprobados, `BAK-M20` en curso (2 de 6 vistos), `BAK-M30`–`BAK-M80` bloqueados por secuencia, `BAK-M90`/`BAK-M95` con candado de plan |
| `martin` | Martín Ruiz | Viajes del Sur · Professional | Los 9 aprobados, los 45 videos aplicables vistos, certificado emitido y **coordina las Meets** de su agencia. `moduloActual()` devuelve `null` |
| `nicolas` | Nicolás Vera | Viajes del Sur · Professional | Nada: solo `BAK-M00` abierto, sin puesto en el ranking, y su fila del plantel en «Sin actividad» |
| `sofia` | Sofía Bianchi | Andes Receptivo · **Business** | Recorrido de **11**: `BAK-M90` y `BAK-M95` entran con ordinales 10 y 11, y `BAK-M80.030` deja de tener candado. **Coordina las Meets** de su agencia, incluido `BAK-M40`, que ella no aprobó |

Son las mismas personas del plantel de su agencia (`empleadoId`): entrar como alguien mueve el flag
`esVos` a su fila. Las filas de las cuatro se derivan de su seed, no se cargan a mano — si no, con
quién estás logueada cambiaría los números de las demás.

**El plan es de la agencia, no de la persona.** Por eso Sofía no está en Viajes del Sur: `agencias`
tiene dos, cada una con su plan y su plantel, y `usuario.perfil` sale de ahí.

Al agregar una persona alcanza con sumarla a `personas`: la tabla de `design-system.html` se pinta
desde `ACADEMIA.personas` y no hay que tocarla.

### Aprobaciones que persisten, por persona

El prototipo no tiene backend, pero el desbloqueo no se puede demostrar si aprobar se olvida al
navegar. `mock-data.js` guarda las aprobaciones en `localStorage` y las aplica sobre el seed al
arrancar. Consecuencias al trabajar acá:

- **Toda clave cuelga de la persona** y la compone `ACADEMIA.claveStorage(sufijo)`:
  `academia:aprobados:<clave>`, `academia:intento:<moduloId>:<clave>`. Aprobar como una no le puede
  ensuciar el avance a otra. No compongas la clave a mano.
- **Con una excepción: la Meet.** La cola de dudas es del equipo, así que cuelga de la AGENCIA con
  `ACADEMIA.claveAgencia("meet")` → `academia:meet:<agenciaId>`. Es a propósito: si se aislara por
  persona, el modelo entero dejaría de poder demostrarse.
- La persona activa vive en `academia:persona`, y se resuelve **antes que nada** en el IIFE: del
  plan de su agencia sale el recorrido.
- **`?reset=1` en cualquier página** borra el avance de las cuatro y vuelve a Lucía. `?u=` se lee
  después del reset, así que `?u=nicolas&reset=1` entra limpio **como Nicolás**. Usalo antes de
  comparar contra el wireframe o de una demo.
- Solo un intento **realmente terminado** registra la aprobación (en `terminar()`, no en
  `pintarResultado()`): los deep links `?phase=result` son para mirar la pantalla y no ensucian el
  estado.
- Los videos vistos **no** persisten entre páginas: al volver, cuenta el avance del seed. Está
  anotado como límite del prototipo en la tabla de decisiones abiertas. Las dudas y las Meets **sí**
  persisten, porque sin eso la cola compartida no se puede mostrar.

### Progreso: por usuario, agregado por agencia (Opción C)

Decisión ratificada. El avance y el desbloqueo son **por usuario**; la agencia se mira **agregada** en
`agencia.html`. Las dos cosas conviven y hay que decirlo en pantalla: sin nombrarlo, dos números
distintos se leen como un error de la pantalla.

La regla de agregación es explícita: **promedio de módulos aprobados por persona sobre los del
recorrido del plan**, y está rotulada en la propia pantalla. Toda base de cálculo —progreso general,
certificado, promedio de la agencia— usa `ACADEMIA.total()`, que son los módulos **del recorrido**
(9 con Professional, 11 con Business), nunca los 11 fijos.

**Los dos porcentajes tienen una sola definición cada uno, y ninguna pantalla los recalcula.** Las
dos aceptan un argumento por la misma razón que `puedeCertificar(n)`: hay pantallas que muestran un
avance *hipotético* —la primera visita, `?state=complete`, el módulo recién aprobado que todavía no
se registró, el plantel filtrado— y sin el parámetro terminaban reimplementando la cuenta inline:

| Función | Para qué |
|---|---|
| `ACADEMIA.progresoGeneral(n?)` | % del recorrido. Sin argumento, el avance real; con `n`, uno hipotético. La usan `modulos.html`, `evaluacion.html` y `certificaciones.html` |
| `ACADEMIA.avanceAgencia(lista?)` | % promedio del plantel. Sin argumento, el completo; con lista, un plantel filtrado. La usa `agencia.html` |

### Bancos de preguntas: cuatro escritos, siete de estructura

`ACADEMIA.banco(moduloId)` devuelve el banco del módulo, nunca uno global. `BAK-M00`, `BAK-M10`,
`BAK-M20` y `BAK-M30` tienen preguntas escritas de verdad. Los otros siete usan `bancoEstructural()`,
que genera 12 preguntas sobre la **estructura** del módulo (a qué sección pertenece cada video, qué
videos componen cada sección). No afirman nada sobre el comportamiento del producto, que es lo que no
se puede inventar, y la antesala lo avisa cuando `modulo.bancoEstructural` es `true`.

Al escribir un banco real, el `subtema` de cada pregunta tiene que ser el título de una sección de ese
módulo, y el banco tiene que quedar con **más de 10 preguntas**: con exactamente 10, dos intentos
seguidos traerían el mismo set y se rompería la regla de "set nuevo cada vez".

## Diseño: dónde está la autoridad

`ESTILOS-ACADEMIA.md` es la guía de diseño extraída del repo `web-2026` (el sitio sigmma.net) y es la
fuente de verdad visual. Contiene además una sección explícita de "qué **no** replicar".

Convenciones que el prototipo aplica y conviene respetar:

- **El borde de gradiente celeste→azul es el gesto de marca** (`.brand-edge`). Está definido una sola
  vez y **encoda estado**: lo lleva la card del módulo en curso (una sola por vez) y el botón
  secundario. No lo repartas.
- **El naranja `#ff6b35` aparece una sola vez en todo el producto**: el botón de descargar el
  certificado. Nunca como color de estado.
- Jerarquía por **borde de 1 px + fondo gris**, no por sombra. Sombra solo en modal y menú.
- Un solo patrón de modal para todo (el sitio original tiene dos, es deuda).
- `prefers-reduced-motion` es parte del sistema, no un agregado.

### Correcciones de accesibilidad sobre la paleta heredada

Tres colores del sistema original no llegan a WCAG AA y se ajustaron. Están documentados en el
`@theme` con el motivo. **No los revirtáis a los hex "de marca" sin recalcular contraste:**

- CTA naranja con texto blanco daba 2.84:1 → el botón lleva texto oscuro (`--color-cta-ink`).
- Verde `#219667` sobre fondo verde claro daba 3.46:1 → el tono de *texto* es `#17694a`.
- Barra de progreso en celeste sobre pista gris daba 1.63:1 → usa el gradiente azul institucional.

## Verificación

No hay tests automatizados. Lo que sí se corre antes de dar algo por terminado:

`design-system.html` se excluye de los tres primeros: es el catálogo, ahí los hex y la mención a
`font-medium` son contenido legítimo.

```bash
PAGS=$(ls *.html | grep -v design-system.html)

grep -n "font-medium\|font-semibold" $PAGS          # → vacío
grep -nE "#[0-9a-fA-F]{6}\b" $PAGS | grep -v href=  # → vacío (sin hex sueltos)
grep -noE "\b(bg|text|border)-(red|blue|green|slate|sky|amber|emerald)-[0-9]{2,3}" $PAGS  # → vacío

# El naranja: solo certificaciones.html (+ design-system.html, que lo cataloga)
grep -ln "btn-cta" *.html
```

### El set de iconos

Dos cosas que se rompen fácil: que el generador deje basura de Tabler en el artefacto, y que alguien
pida por `data-icon` un icono que no está en el mapa. Ojo con el shim: `require` dispara el IIFE de
hidratación, así que hace falta un `document` falso además del `window`.

```bash
npm run build:icons     # tiene que decir: 29 iconos desde Tabler Icons (outline)

node -e '
global.document={readyState:"complete",querySelectorAll:()=>[],addEventListener:()=>{}};
global.window={}; const fs=require("fs"); require("./assets/js/icons.js");
const I=window.ICONS;
console.log("iconos", Object.keys(I).length);
console.log("caja de recorte sin limpiar:",
  Object.keys(I).filter(k=>/stroke="none"|M0 0h24v24H0z/.test(I[k])));
const files=fs.readdirSync(".").filter(f=>f.endsWith(".html"))
  .concat(fs.readdirSync("assets/js").map(f=>"assets/js/"+f));
const pedidos=new Set();
files.forEach(f=>{const s=fs.readFileSync(f,"utf8");
  (s.match(/data-icon="([a-z0-9-]+)"/g)||[]).forEach(m=>pedidos.add(m.slice(11,-1)));
  /* `pause` solo aparece así, en player.js: un grep de data-icon no lo ve */
  (s.match(/dataset\.icon\s*=\s*"([a-z0-9-]+)"/g)||[]).forEach(m=>pedidos.add(m.split(/"/)[1]));});
pedidos.delete("nombre");   /* literal de la doc en design-system.html */
console.log("pedidos sin definir:", [...pedidos].filter(p=>!I[p]));
console.log("definidos sin uso:", Object.keys(I).filter(k=>!pedidos.has(k)));'
```

Tiene que dar `iconos 29` y las tres listas vacías.

### Integridad del modelo de contenido

```bash
grep -c 'codigo: "BAK-M' assets/js/mock-data.js   # → 11 módulos
grep -c 'v("BAK-M'        assets/js/mock-data.js   # → 55 videos

# Sin aritmética de id ni contadores paralelos al syllabus
grep -nE "\.id - 1|\.id \+ 1|n <= 1" assets/js/*.js *.html   # → vacío
grep -rn "m\.videos\b" *.html                                 # → vacío

# La regla del certificado no vuelve a duplicarse, y el modal no se abre por el
# cableado genérico de `ui.js`, que saltearía la guarda
grep -rnE "aprobados\s*===\s*total|===\s*(API|ACADEMIA)\.total\(\)" *.html assets/js/*.js  # → vacío
grep -rn 'data-modal-open="modal-certificado"' *.html assets/js/*.js                        # → vacío

# Los dos porcentajes tampoco: ninguna pantalla recalcula lo que ya vive en el modelo
grep -nE "Math\.round\(.*(aprobados|reduce)" *.html                                          # → vacío
```

Y con Node, que carga `mock-data.js` sin navegador — 31 secciones, subtemas que son secciones de su
módulo, y ningún banco de 10 o menos:

```bash
node -e '
global.window = { location:{search:""}, localStorage:{getItem:()=>null,setItem:()=>{},removeItem:()=>{}} };
require("./assets/js/mock-data.js"); const A = window.ACADEMIA;
let s=0,v=0; A.modulos.forEach(m=>{s+=m.secciones.length;m.secciones.forEach(x=>v+=x.videos.length)});
console.log("módulos",A.modulos.length,"secciones",s,"videos",v,"| base",A.total());
let mal=[]; A.modulos.forEach(m=>{const n=m.secciones.map(x=>x.titulo);
  if(A.banco(m.id).length<=A.quizConfig.preguntasPorIntento) mal.push(m.codigo+" banco chico");
  A.banco(m.id).forEach(q=>{ if(n.indexOf(q.subtema)<0) mal.push(q.id+" subtema");
    if(!(q.correcta>=0&&q.correcta<q.opciones.length)) mal.push(q.id+" rango"); })});
console.log(mal.length?mal:"integridad de bancos ok");
const ids=new Set(A.modulos.map(m=>m.id)), vids=new Set();
A.modulos.forEach(m=>m.secciones.forEach(x=>x.videos.forEach(y=>vids.add(y.id))));
let seeds=[]; A.personas.forEach(p=>{ if(!A.agenciaDe(p)) seeds.push(p.clave+" agencia");
  p.seed.aprobados.forEach(r=>{ if(!ids.has(r.id)) seeds.push(p.clave+" módulo "+r.id);
    if(!(r.nota>=0&&r.nota<=10)) seeds.push(p.clave+" nota "+r.nota); });
  Object.keys(p.seed.videos).forEach(id=>{ if(!vids.has(id)) seeds.push(p.clave+" video "+id); })});
console.log(seeds.length?seeds:"integridad de seeds ok");'
```

### El certificado: la regla y el formato del documento

`validarDocumento()` es pura —no toca storage ni DOM— justamente para poder verificarla acá:

```bash
node -e '
global.window={location:{search:"?u=martin"},localStorage:{getItem:()=>null,setItem:()=>{},removeItem:()=>{}}};
require("./assets/js/mock-data.js"); const A=window.ACADEMIA;
console.log("martin", A.aprobados()+"/"+A.total(), "certifica", A.puedeCertificar());
console.log("fila 8/9", A.puedeCertificar(8), "· 9/9", A.puedeCertificar(9));
const casos=[["DNI","30123456",true],["DNI","30.123.456",true],["DNI","123",false],
 ["DNI","301234567",false],["DNI","3012345A",false],["PASAPORTE","aab123456",true],
 ["PASAPORTE","AB12",false],["CI","12345678K",true],["CI","1234",false],
 ["LC-LE","5123456",true],["LC-LE","51234",false],["DNI","",false],["NOEXISTE","30123456",false]];
let mal=[]; casos.forEach(c=>{const ok=A.validarDocumento(c[0],c[1])===null;
  if(ok!==c[2]) mal.push(c[0]+" \""+c[1]+"\"")});
console.log(mal.length?mal:"validación de documento ok", "|", A.normalizarDocumento(" 30.123.456 "));'
```

Tiene que dar `martin 9/9 certifica true`, `fila 8/9 false · 9/9 true` y
`validación de documento ok | 30123456`. **Martín es la única de las cuatro que llega al modal por
avance real**; las otras tres solo con `?state=complete`.

### Las cuatro personas

Con el mismo shim de Node, pasando `search: "?u=<clave>"` y un `localStorage` de verdad (un objeto),
se recorren las cuatro sin navegador:

```bash
for u in lucia martin nicolas sofia; do node -e '
const u=process.argv[1], store={};
global.window={location:{search:"?u="+u},localStorage:{
  getItem:k=>store[k]||null,setItem:(k,v)=>{store[k]=v},removeItem:k=>{delete store[k]}}};
require("./assets/js/mock-data.js"); const A=window.ACADEMIA;
const vistos=A.modulos.reduce((a,m)=>a+A.vistosDelModulo(m.id),0);
console.log(u.padEnd(8),"|",A.usuario.perfil.padEnd(12),"| aprob "+A.aprobados()+"/"+A.total(),
 "| vistos "+vistos, "| coord "+(A.esCoordinador()?"SÍ":"no"),
 "| actual "+(A.moduloActual()?A.moduloActual().codigo:"null"),
 "| ords ["+A.recorrido().map(m=>A.posicion(m.id)).join(",")+"]");' $u; done
```

Tiene que dar: `lucia` 2/9 y 12 vistos, no coordina · `martin` 9/9, 45 vistos, **coordina**, y
`moduloActual()` en `null` · `nicolas` 0/9 y 0 vistos · `sofia` 3/11, **coordina**, con ordinales de
1 a 11.

Y el aislamiento, que es lo que se rompe fácil: aprobar como una persona, cambiar de `?u=` y ver que
la otra no se movió; `?u=nicolas&reset=1` entra limpio **como Nicolás**; `?u=` inválido cae en Lucía.

### El aislamiento de la cola de Meet

Es lo contrario del anterior y por eso hay que probarlo aparte: acá el estado **sí** tiene que
cruzarse entre personas de la misma agencia, y **no** cruzarse entre agencias. Con un solo `store`
compartido entre las cuatro "sesiones", como pasa en el navegador:

```bash
node -e '
const store={};
function entrar(u){
  delete require.cache[require.resolve("./assets/js/mock-data.js")];
  global.window={location:{search:"?u="+u},localStorage:{
    getItem:k=>store[k]||null,setItem:(k,v)=>{store[k]=v},removeItem:k=>{delete store[k]}}};
  require("./assets/js/mock-data.js"); return window.ACADEMIA;
}
entrar("lucia").registrarDuda(10,{texto:"Una duda de prueba"});
["lucia","martin","nicolas","sofia"].forEach(u=>{ const A=entrar(u), c=A.cupoMeet(10);
  console.log(u.padEnd(8), "cola", c.dudas.length,
    "· textos visibles", c.dudas.filter(d=>A.esMia(d)||A.esCoordinador()).length); });'
```

Tiene que dar: `lucia` 3 con 2 textos · `martin` 3 con 3 (coordina) · `nicolas` 3 con 0 · `sofia`
**0**, que es de la otra agencia. Y `?reset=1` tiene que borrar `academia:meet:<agenciaId>` — ojo
que un `localStorage` falso con las claves fuera del objeto hace que `Object.keys()` del reset no vea
nada y el reseteo parezca funcionar sin hacerlo.

### Recorrido en el navegador

Con `google-chrome --headless=new --dump-dom` se puede verificar el DOM ya hidratado sin abrir nada a
mano — así se validaron las guardas y los conteos de esta versión.

Siempre arrancando con `?reset=1`. Lo mínimo: las guardas de módulo con sus dos motivos (`?m=50`
secuencia, `?m=90` plan) en `modulo` / `video` / `evaluacion`, y en `meet` **solo la de plan** si
entrás como coordinador —`?u=sofia&m=40` tiene que ENTRAR a `meet.html` y seguir bloqueado en
`modulo.html`—; que los ordinales del
listado vayan de 1 a 9 **sin huecos** y las dos cards fuera de plan no tengan ordinal; que `?m=40`
muestre la sección 3 con el video `050` antes del `040`; que `?m=80` liste el dashboard de KPIs sin
link; y que aprobar `BAK-M80` cierre el recorrido **sin** ofrecer `BAK-M90`.

Con `?u=`: que `martin` tenga el certificado descargable (`btn-cta`) y vaya 1º en el ranking; que
`nicolas` diga «Vas a entrar al ranking cuando apruebes tu primer módulo»; que `sofia` vea `?m=90`
bloqueado por **secuencia** y no por plan; y que el plantel de la agencia dé los mismos números
mirado desde cualquiera de las cuatro.

Los **diez estados de la Meet** están enlazados uno por uno en la tabla de URLs de
`design-system.html` (filas `14.1` a `14.10`); el bloque expone `data-meet-fila="N"`, así que se
verifican sin leer el copy:

```bash
for q in "u=nicolas&m=0" "u=lucia&m=10&meet=sin-lugares" "u=lucia&m=10" \
         "u=lucia&m=10&meet=agendado" "u=lucia&m=10&meet=consumido" \
         "u=martin&m=70" "u=martin&m=10" "u=martin&m=20" "u=martin&m=30" "u=martin&m=80"; do
  printf "%-34s " "$q"
  google-chrome --headless=new --disable-gpu --dump-dom "file://$PWD/modulo.html?reset=1&$q" 2>/dev/null \
    | grep -o 'data-meet-fila="[0-9]*"' | head -1
done
```

Tiene que dar 1, 2, 3, 4, 5, 6, 7, 8, 9 y 10, en ese orden.

La **guarda del certificado** se verifica igual, contando si el modal llegó a montarse. Se inyecta
perezosamente, así que quien no puede certificar ni siquiera lo tiene en el DOM:

```bash
for q in "u=lucia&cert=datos" "u=nicolas&cert=emitido" "u=sofia&cert=error" \
         "u=martin&cert=datos" "state=complete&cert=datos"; do
  printf "%-28s " "$q"
  google-chrome --headless=new --disable-gpu --dump-dom "file://$PWD/certificaciones.html?reset=1&$q" 2>/dev/null \
   | grep -c 'id="modal-certificado"'; done
```

Tiene que dar `0 0 0 1 1`, en ese orden.

Más: recorrer los deep links de `design-system.html` y compararlos contra el wireframe; revisar a
375 / 768 / 1024 px sin scroll horizontal; y probar el recorrido de teclado (foco visible, `Esc` en
modales y menú, foco que vuelve al disparador — al dejar o retirar una duda el bloque se repinta
entero, así que el foco tiene que caer en el encabezado «Meet con Soporte» y no en el `body`).

## Git

Repo: `git@github.com:MCeciliaLuna/wireframe-academia-AGENCIA.git`, rama principal **`main`**.

Solo tiene remoto `origin` (a diferencia de otros repos de SIGMMA, no hay remoto `aws`). Commits en
Conventional Commits, en español.
