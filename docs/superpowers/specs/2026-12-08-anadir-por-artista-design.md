# Añadir discos desde la discografía del artista

## Por qué

Ahora, para seguir un disco hay que escribir el artista y el título exactos. Se quiere escribir solo el artista, ver su discografía y marcar los discos que se quieren seguir.

## Objetivos

- Buscar un artista por su nombre y ver su discografía, sacada de MusicBrainz, con portada y año.
- Marcar varios discos y seguirlos de golpe. Después se buscan en las tiendas igual que un disco añadido a mano.
- Si hay varios artistas con ese nombre (Low, Nirvana…), elegir cuál.

## Fuera del alcance

- Ver qué venden las tiendas de ese artista (opción B, descartada por lenta).
- Quitar el formulario manual: se queda, para lo que MusicBrainz no tenga.
- Autocompletar en el formulario.

## Lo que no debe pasar

- Que la búsqueda tarde: tiene que salir en pocos segundos.
- Saltarse el límite de MusicBrainz (1 petición por segundo, compartido con la búsqueda de portadas).
- Añadir dependencias: solo Python estándar, como el resto del proyecto.

## Enfoques considerados

1. **Página de búsqueda aparte**, generada en el servidor, con formularios normales. **Elegido**: encaja con cómo está hecha la web (casi sin JavaScript) y permite marcar varios discos de una vez.
2. Resultados desplegados en la misma página con JavaScript: más ágil, pero mucho más JavaScript en una web que casi no lo usa.
3. Autocompletar el título en el formulario actual: el cambio más pequeño, pero no deja ver la discografía entera.

## Cómo funciona

**Flujo**
1. Junto al formulario de añadir hay un campo «Buscar por artista», que lleva a `GET /artista?q=<nombre>`.
2. Se busca el artista en MusicBrainz (`/ws/2/artist`).
   - Si hay un solo candidato claro, se pasa directamente a su discografía.
   - Si hay varios con puntuación alta, se muestra una lista para elegir: nombre, aclaración de MusicBrainz, país y años de actividad.
   - Cada candidato enlaza a `GET /artista?id=<mbid>`.
3. La discografía se saca de `/ws/2/release-group?artist=<mbid>&type=album|ep`, paginando si hace falta.
   - Por defecto se muestran solo los álbumes de estudio: tipo principal Album, sin tipos secundarios.
   - Unas casillas muestran además los EPs, los directos (Live) y los recopilatorios (Compilation).
   - Los singles no se piden.
   - Orden: por año de la primera edición. Cada disco lleva su portada pequeña (Cover Art Archive, `front-250`), su título y su año.
4. Cada disco tiene una casilla. Los que ya se siguen salen marcados como «ya lo sigues», sin casilla; se comparan con `normalizar()`.
5. Al pulsar «Seguir los N marcados» se hace `POST /seguir`:
   - Añade cada disco con el nombre del artista y el título tal como los escribe MusicBrainz.
   - Si estaba en «Búsquedas sin resultado», lo devuelve a la lista.
   - Lo encola en el actualizador como disco nuevo, igual que `/anadir`.
   - Vuelve a la lista principal.

**Datos**
- La tabla `discos` gana una columna `mbid`, con el id del release group, que se añade con la misma técnica de migración que ya usa `db.conectar()`.
- Al seguir un disco desde aquí se guardan ya su `mbid` y su `anio`. Así `portadas.py` usa ese `mbid` en lugar de buscarlo, y la portada sale bien aunque el título sea ambiguo.

**Errores**
- Si MusicBrainz no responde o devuelve 503, se muestra un mensaje en la página («MusicBrainz no responde, prueba en un momento») y no salta una excepción.
- Si no hay resultados, se dice así y se ofrece el formulario manual.

## Decisiones de Claude (para revisar)

- Las portadas de la discografía las carga el navegador directamente desde Cover Art Archive, con carga diferida, en lugar de pasarlas por el servidor. Es más simple; a cambio, el navegador consulta archive.org.
- El «candidato claro» se decide por la puntuación que da MusicBrainz. El umbral exacto lo fija quien lo construya; con «Low» o «Nirvana» debe salir la lista para elegir.
- Las consultas a MusicBrainz se mueven a un módulo común (o se reutiliza la pausa de `portadas.py`), para que la búsqueda y las portadas compartan el límite de 1 petición por segundo.

## Lo que queda a criterio de quien lo construya

- Los nombres exactos de las funciones y del módulo.
- El estilo visual, que debe seguir el CSS que ya existe: tarjetas, variables de color y modo oscuro.
- Guardar unos minutos en memoria la discografía consultada, si hace falta para que las casillas de tipos no repitan peticiones.
