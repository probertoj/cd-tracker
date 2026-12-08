# Añadir discos desde la discografía del artista — Plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Escribir un artista, ver su discografía (MusicBrainz) y seguir de golpe los discos marcados.

**Architecture:** Nuevo módulo `musicbrainz.py` con el cliente común (límite de 1 petición/s compartido, caché corta, errores propios) que usan tanto la página nueva como `portadas.py`. `db.py` gana la columna `mbid`. `web.py` añade `GET /artista` (búsqueda, elección de artista y discografía) y `POST /seguir`, con HTML generado en el servidor como el resto de la web.

**Tech Stack:** Python 3 solo con la biblioteca estándar (`urllib`, `sqlite3`, `http.server`, `unittest`).

**Spec:** `docs/superpowers/specs/2026-12-08-anadir-por-artista-design.md`

## Global Constraints

- Sin dependencias nuevas: solo biblioteca estándar, también en los tests (`unittest`, no pytest).
- MusicBrainz: como máximo 1 petición por segundo en total (pausa de 1,1 s), compartida entre la web y la búsqueda de portadas, con el `USER_AGENT` de `tiendas`.
- Textos de la interfaz en español, con el tono del README y de la web actual.
- Todo texto que venga de MusicBrainz se pasa por `html.escape` antes de meterlo en la página.
- El estilo sigue el `CSS` que ya existe en `web.py` (variables `--card`, `--line`, `--accent`…, modo oscuro incluido).
- Tests: `py -m unittest discover -s tests -t . -v` desde la raíz del repo (en Mac/Linux, `python3`).

## Review Focus

1. Artistas con caracteres especiales (`AC/DC`, `Sigur Rós`, nombres con comillas): la consulta va escapada y no rompe la búsqueda → test en Task 1.
2. MusicBrainz caído o respondiendo 503: la página `/artista` dice «MusicBrainz no responde, prueba en un momento» con código 200, sin error 500 → test en Task 3.
3. Seguir un disco que estaba en «Búsquedas sin resultado»: vuelve a la lista principal y se busca → test en Task 3.
4. Discos sin fecha en MusicBrainz: salen al final, sin año, y sin romper el orden → test en Task 1.
5. Pulsar «Seguir» sin marcar nada: vuelve a la lista sin añadir nada ni dar error → test en Task 3.

---

### Task 1: Cliente de MusicBrainz común

**Files:**
- Create: `musicbrainz.py`
- Modify: `portadas.py` (quitar `_ultima_mb` y la pausa propia; `_consultar_musicbrainz` usa `musicbrainz.pedir`)
- Create: `tests/__init__.py` (vacío), `tests/test_musicbrainz.py`

**Interfaces:**
- Produces:
  - `class ErrorMusicBrainz(Exception)`: cualquier fallo de red o HTTP tras los reintentos.
  - `musicbrainz._descargar(url: str) -> bytes`: única función que toca la red; los tests la sustituyen.
  - `musicbrainz.pedir(ruta: str, params: dict) -> dict`: `GET https://musicbrainz.org/ws/2/{ruta}` con `fmt=json` más `params`. Pausa global de 1,1 s protegida con `threading.Lock`. Reintenta 429/503 hasta 3 veces, esperando 3·(i+1) s. Caché en memoria de 600 s por `(ruta, params ordenados)`.
  - `musicbrainz.buscar_artistas(nombre: str) -> list[dict]`: claves `mbid`, `nombre`, `aclaracion` (str, `""` si no hay), `pais` (str o `""`), `anios` (`"1993–2022"`, `"desde 1993"` o `""`), `puntuacion` (int). Consulta `artist:"<nombre escapado>"` con `limit=10`; el escapado es el mismo que hace `frase()` en `portadas.py`.
  - `musicbrainz.candidato_claro(candidatos: list[dict]) -> dict | None`: devuelve el candidato si es el único con `puntuacion >= 90`; si no, `None`.
  - `musicbrainz.artista(mbid: str) -> dict`: las mismas claves que `buscar_artistas`, sin `puntuacion`.
  - `musicbrainz.discografia(mbid: str) -> list[dict]`: claves `mbid`, `titulo`, `anio` (int o None), `clase` (`"album"`, `"ep"`, `"directo"` o `"recopilatorio"`). Pide `release-group` con `artist=<mbid>`, `type=album|ep`, `limit=100` y pagina con `offset` hasta `release-group-count`. Orden: `(anio is None, anio or 0, titulo en minúsculas)`.
  - `musicbrainz.URL_PORTADA = "https://coverartarchive.org/release-group/{}/front-250"`
- Clasificación (en `discografia`): si los tipos secundarios incluyen `Live` → `directo`; si incluyen `Compilation` → `recopilatorio`; con cualquier otro tipo secundario (Soundtrack, Remix, Demo…) se descarta; sin tipos secundarios, `Album` → `album` y `EP` → `ep`.

- [ ] **Step 1: Escribir los tests que fallan** en `tests/test_musicbrainz.py`, sustituyendo `musicbrainz._descargar` por una función que devuelve JSON fijo y apunta las URLs pedidas, y poniendo la pausa a 0 en `setUp` (exponer `musicbrainz.PAUSA` para ello) y vaciando la caché:
  - `test_buscar_artistas_escapa_comillas`: con `buscar_artistas('Say "Hi"')`, la URL pedida, una vez descodificada, contiene `artist:"Say \"Hi\""`.
  - `test_buscar_artistas_campos`: un artista con `life-span {begin:"1993", end:"2022"}`, `country:"US"`, `disambiguation:"Duluth band"` y `score:100` da `{"mbid":…, "nombre":"Low", "aclaracion":"Duluth band", "pais":"US", "anios":"1993–2022", "puntuacion":100}`; sin `end` da `"desde 1993"`.
  - `test_candidato_claro`: `[{puntuacion:100},{puntuacion:45}]` → el primero; `[{100},{100}]` → `None`; `[]` → `None`.
  - `test_discografia_clasifica_y_ordena`: con los release groups Album sin secundarios (2001), EP (1996), Album+Live (2005), Album+Compilation (sin fecha), Album+Soundtrack (2003) y Album sin fecha, el resultado es `[ep 1996, album 2001, directo 2005, …]`, sin el Soundtrack, y los dos sin fecha al final con `anio=None`.
  - `test_discografia_pagina`: con `release-group-count: 150`, se hacen dos peticiones (`offset=0` y `offset=100`) y salen los 150.
  - `test_error_de_red`: si `_descargar` lanza `urllib.error.URLError`, `pedir` lanza `ErrorMusicBrainz`.
- [ ] **Step 2: Ejecutarlos y ver que fallan.** Run: `py -m unittest tests.test_musicbrainz -v`. Expected: ERROR `No module named 'musicbrainz'`.
- [ ] **Step 3: Implementar `musicbrainz.py`** con las interfaces de arriba.
- [ ] **Step 4: Cambiar `portadas.py`.** `_consultar_musicbrainz` llama a `musicbrainz.pedir("release-group", {"query": q, "limit": 10})`. Se borran `_ultima_mb` y su pausa. `_abrir` se queda para descargar de Cover Art Archive.
- [ ] **Step 5: Ejecutar los tests y ver que pasan.** Run: `py -m unittest discover -s tests -t . -v`. Expected: todos OK.
- [ ] **Step 6: Commit.** `git add musicbrainz.py portadas.py tests/` y `git commit -m "Cliente común de MusicBrainz con límite compartido"`.

### Task 2: Guardar el id de MusicBrainz de cada disco

**Files:**
- Modify: `db.py` (migración en `conectar()`, `anadir_disco`)
- Modify: `portadas.py` (`buscar`, `actualizar_portada`)
- Create: `tests/test_db.py`

**Interfaces:**
- Consumes: `musicbrainz.pedir` (Task 1, de forma indirecta, a través de `portadas._musicbrainz`).
- Produces:
  - Columna `discos.mbid TEXT` (id del release group), añadida con el mismo patrón `PRAGMA table_info` / `ALTER TABLE` que las demás.
  - `db.anadir_disco(con, artista, titulo, precio_objetivo=None, mbid=None, anio=None) -> int`: devuelve el id del disco, sea nuevo o ya existente. Si ya existía, rellena `mbid` y `anio` solo si estaban a NULL. Las llamadas que ya existen siguen funcionando sin cambios.
  - `portadas.buscar(artista, titulo, imagenes_tienda=(), mbid=None)`: con `mbid`, no busca en MusicBrainz y descarga la portada directamente de `URL_PORTADA`.
  - `actualizar_portada` pasa `disco["mbid"]`.

- [ ] **Step 1: Escribir los tests que fallan** en `tests/test_db.py`. Cada test usa una base temporal: poner `db.DB_PATH` apuntando a un archivo en `tempfile.TemporaryDirectory()`.
  - `test_anadir_devuelve_id`: dos llamadas con el mismo artista y título devuelven el mismo id, y hay una sola fila.
  - `test_anadir_guarda_mbid_y_anio`: `anadir_disco(con, "Low", "Things We Lost in the Fire", mbid="abc", anio=2001)` guarda `mbid="abc"` y `anio=2001`.
  - `test_anadir_no_pisa_mbid`: un disco con `mbid="abc"` no cambia al añadirlo otra vez con `mbid="xyz"`; uno con `mbid` NULL sí se rellena.
  - `test_portada_usa_mbid`: con `portadas._abrir` sustituido, `portadas.buscar("X", "Y", mbid="abc")` pide `URL_PORTADA.format("abc")` y no llama a `musicbrainz.pedir`, que también está sustituido y falla si se le llama.
- [ ] **Step 2: Ejecutarlos y ver que fallan.** Run: `py -m unittest tests.test_db -v`. Expected: FAIL o ERROR (`anadir_disco` devuelve None o no acepta `mbid`).
- [ ] **Step 3: Implementar** la migración, `anadir_disco` y el cambio en `portadas.py`.
- [ ] **Step 4: Ejecutar todos los tests.** Run: `py -m unittest discover -s tests -t . -v`. Expected: todos OK.
- [ ] **Step 5: Comprobar que una base antigua migra.** Run: `py -c "import db; c=db.conectar(); print([r['name'] for r in c.execute('PRAGMA table_info(discos)')])"` sobre una copia de una `cdtracker.db` existente (o una recién creada). Expected: la lista incluye `mbid`.
- [ ] **Step 6: Commit.** `git commit -m "Guardar el id de MusicBrainz de cada disco"`.

### Task 3: Página «Buscar por artista» y botón «Seguir»

**Files:**
- Modify: `web.py` (formulario en `pagina`, `pagina_artista`, `do_GET` para `/artista`, `do_POST` para `/seguir`, CSS)
- Modify: `README.md` (apartado «Añadir discos»: explicar la búsqueda por artista)
- Create: `tests/test_web.py`

**Interfaces:**
- Consumes: `musicbrainz.buscar_artistas`, `candidato_claro`, `artista`, `discografia`, `URL_PORTADA`, `ErrorMusicBrainz` (Task 1); `db.anadir_disco(..., mbid, anio) -> int` (Task 2); `db.recuperar_sin_resultados`, `actualizador.pedir(id, nuevo=True)`, `normalizar` (ya existen).
- Produces:
  - `pagina_artista(con, q: str = "", mbid: str = "", ver: set[str] = frozenset()) -> str`.
  - `GET /artista?q=<texto>`: si `candidato_claro` da uno, se muestra directamente su discografía; si no, la lista de candidatos (nombre, aclaración, país y años), cada uno con enlace a `/artista?id=<mbid>`. Sin candidatos: «No he encontrado a ese artista en MusicBrainz», más un enlace a `/`, donde está el formulario manual.
  - `GET /artista?id=<mbid>&ver=ep&ver=directo&ver=recopilatorio`:
    - Cabecera con el nombre del artista, su aclaración y un enlace «otro artista» que vuelve a buscar con `q`.
    - Formulario GET con tres casillas (EPs, Directos, Recopilatorios) y botón «Aplicar». Los `album` se muestran siempre.
    - Formulario `POST /seguir`, con una fila por disco: portada (`<img loading='lazy'>` desde `URL_PORTADA`, con `onerror` que la oculta), título y año.
    - Cada fila lleva una casilla `name='rg' value='<mbid>'` y los campos ocultos `titulo_<mbid>` y `anio_<mbid>`. Además hay un campo oculto `artista` con el nombre de MusicBrainz y el botón «Seguir los marcados».
    - Un disco cuyo `(normalizar(artista), normalizar(titulo))` coincide con un disco que ya está en seguimiento (`sin_resultados IS NULL`) sale con «ya lo sigues», sin casilla.
  - `POST /seguir`: por cada `rg` marcado llama a `db.anadir_disco(con, artista, titulo, mbid=rg, anio=anio or None)`, luego a `db.recuperar_sin_resultados(con, id)`, y encola todos los ids juntos con `actualizador.pedir(tuple(ids), nuevo=True)`. Vuelve a `/` con el mensaje `"Siguiendo N disco(s)"`. Sin nada marcado, vuelve a `/` sin mensaje.
  - Si salta `ErrorMusicBrainz`, la página `/artista` responde 200 con «MusicBrainz no responde, prueba en un momento.».
  - En `pagina()`, debajo del formulario `.anadir`, un formulario `GET /artista` con un campo `q` («Buscar por artista…») y el botón «Ver discografía», con el mismo estilo que `.anadir`.

- [ ] **Step 1: Escribir los tests que fallan** en `tests/test_web.py`.
  - Preparación: base temporal (como en Task 2). Las funciones de `musicbrainz` se sustituyen por datos fijos y `web.actualizador.pedir` por una que apunta lo que recibe. Se llama a `web.pagina_artista` directamente y, para los POST, se arranca `ThreadingHTTPServer(("127.0.0.1", 0), web.Handler)` en un hilo y se pide con `urllib`, sin seguir redirecciones.
  - `test_varios_candidatos_muestra_lista`: dos candidatos con puntuación 100 → el HTML contiene los dos nombres, sus aclaraciones y `/artista?id=`.
  - `test_candidato_claro_muestra_discografia`: un solo candidato claro → el HTML contiene los títulos de los álbumes y no contiene los EPs; con `ver={"ep"}` sí salen los EPs.
  - `test_escapa_html`: un título `<b>Hola</b> & "más"` sale escapado (`&lt;b&gt;`) y no en crudo.
  - `test_ya_lo_sigues`: con «LOW – things we lost in the fire» ya en la base, el disco sale con «ya lo sigues» y sin `value='<su mbid>'`.
  - `test_musicbrainz_caido`: si `buscar_artistas` lanza `ErrorMusicBrainz`, el HTML contiene «MusicBrainz no responde».
  - `test_seguir_anade_y_encola`: un POST a `/seguir` con dos `rg` responde 303 a `/?msg=…`, deja dos discos con su `mbid` y su `anio`, y `pedir` recibe una tupla con sus dos ids y `nuevo=True`.
  - `test_seguir_recupera_sin_resultados`: un disco con `sin_resultados` puesto queda con `sin_resultados` NULL después de seguirlo.
  - `test_seguir_sin_marcar`: un POST sin `rg` responde 303 a `/`, no añade discos y no llama a `pedir`.
- [ ] **Step 2: Ejecutarlos y ver que fallan.** Run: `py -m unittest tests.test_web -v`. Expected: ERROR (`web` no tiene `pagina_artista`).
- [ ] **Step 3: Implementar** `pagina_artista`, las rutas, el formulario de la página principal y el CSS (filas con portada de 56 px; en móvil, una columna).
- [ ] **Step 4: Ejecutar todos los tests.** Run: `py -m unittest discover -s tests -t . -v`. Expected: todos OK.
- [ ] **Step 5: Probarlo de verdad.** Arrancar la web con una carpeta de datos temporal: `CDTRACKER_DATOS=<temporal>` y `py cdtracker.py web`. Luego, en el navegador:
  - Buscar «Low»: sale la lista de artistas. Elegir el de Duluth: salen los álbumes con portada y año.
  - Marcar EPs y Aplicar: aparecen los EPs.
  - Marcar dos discos y Seguir: vuelven a la lista principal con «Buscando…».
  - Buscar «Radiohead»: va directo a la discografía.
- [ ] **Step 6: Actualizar el README** (apartado 3, «Añadir discos»): explicar «Buscar por artista» y dejar el formulario manual como alternativa.
- [ ] **Step 7: Commit.** `git commit -m "Buscar por artista y seguir discos de su discografía"`.
