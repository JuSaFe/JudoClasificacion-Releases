# Cómo funciona

## 1. Qué es y qué no es

Es una aplicación de escritorio de **un solo proyecto** que lee archivos, los guarda en PostgreSQL y
escribe archivos. No tiene API, ni servicio, ni red.

Eso la separa de JudoAdministración a propósito. Aquélla la usan cinco puestos a la vez en un pabellón
y tiene que aguantar que dos personas anoten resultados al mismo tiempo: por eso además de PostgreSQL
tiene una API y un servicio de servidor. Ésta la abre **una persona, en su equipo**, para montar el
ranking de la temporada y sacar el PDF: le basta con hablar con PostgreSQL directamente.

Lo que sí comparte es el **motor de base de datos**, y a propósito. Quien usa esta aplicación ya tiene
PostgreSQL montado, porque es lo que necesita JudoAdministración. Aprovecharlo evita tener dos
tecnologías de base de datos en la misma federación para las mismas competiciones: una copia de
seguridad, un procedimiento de recuperación y un sitio donde mirar cuando algo va mal. La base es
SUYA —con su propio rol y su propia base, sin tocar la de JudoAdministración— pero vive en el mismo
clúster.

Lo que sí se comparte con JudoAdministración es todo lo que se ve y todo lo que se publica: la misma
paleta (`Styles/Tema.axaml`), los mismos estilos de botón, la misma cabecera en los PDF y el mismo
workflow de instaladores. Las dos acaban en el mismo tablón y tienen que parecer de la misma casa.

## 2. Las piezas

```
Models/          Los dos archivos JSON con los que habla: resultados y participantes.
Services/
  Datos/         PostgreSQL: la conexión, el esquema, las temporadas y los ajustes.
  Sistema/       Ejecutar órdenes con permisos de administrador (portado de JudoAdministración).
  Actualizacion/ Comprobar, descargar y sustituir la aplicación.
  Importacion/   Meter un resultados.json en la base de datos.
  Clasificacion/ El cálculo del ranking. Es el corazón.
  Ranking/       Poner el puesto (campo Wrl, «Rank») en un participantes.json.
  Pdf/           El informe, con QuestPDF.
ViewModels/      Una por pantalla. CommunityToolkit.Mvvm.
Views/           Su XAML. Las empareja ViewLocator por el nombre.
Idiomas/         Los textos de la interfaz en cada idioma (ver el apartado 7).
```

## 3. La base de datos

PostgreSQL, en el equipo. El esquema entero está en `Services/Datos/BaseDatos.cs`, con un comentario
por tabla explicando para qué está.

Tres piezas que conviene no confundir:

- **`ConfiguracionConexion`** — a qué base apunta ESTE equipo. Un JSON en la carpeta de datos del
  usuario, no junto al ejecutable: en Windows la aplicación se instala en Archivos de programa, donde
  un usuario normal no puede escribir, y además una actualización reemplaza esa carpeta entera.
- **`InstalacionBaseDatos`** — crear el rol y la base entrando como superusuario. Se hace una vez.
- **`SesionDatos`** — la conexión con la que trabaja la aplicación ahora mismo, **si la hay**. No es
  un singleton fijo a propósito: en un primer arranque no existe, y en uno cualquiera puede haber
  configuración pero no conexión (PostgreSQL parado, contraseña cambiada). Registrarla como servicio
  fijo impediría abrir la aplicación justo cuando hay que entrar a arreglarlo.

Lo importante del esquema:

- **`temporadas`** → **`circuitos`** → **`competiciones`** → **`resultados`**. Una competición es un
  archivo importado, o sea un evento de JudoAdministración, o sea **una categoría**.
- **`temporadas`** es el curso deportivo, de septiembre a agosto. Se da de alta sola al importar el
  primer archivo que caiga en ella (`Temporadas.Asegurar`, desde la fecha) y también a mano desde
  ajustes, que es lo que permite preparar el curso siguiente antes de que llegue. La **etiqueta** es
  la clave real: `EtiquetaDeFecha` la calcula de la fecha del archivo, así que una temporada con
  cualquier otro formato se quedaría vacía para siempre. De ahí `Temporadas.EtiquetaValida`.
- **`circuitos`** es el grupo dentro del que se clasifica: el oficial de la federación, el
  extraoficial de iniciación. Una temporada no produce un ranking sino varios, y sumarlos mezclaría
  dos que no se parecen ni en el nivel ni en quién compite. Todo el cálculo pasa **dentro de uno**:
  las jornadas se numeran por circuito (`competiciones.orden`), los puntos suman por circuito y el
  informe sale por circuito con su propio título (`circuitos.titulo`). Ver el apartado 5.
- **`personas`** va por **`id_licencia`**. Es la diferencia grande con el ranking que había antes:
  aquél leía PDF y tenía que reconocer al mismo judoka por el nombre, con su lista de alias para los
  acentos rotos y los apellidos a medias. Aquí la identidad la da la federación y no cambia.
- **`resultados.peso_clave`** es el peso ya normalizado con el que se agrupa el ranking. Se calcula
  **al importar** y se guarda, en vez de al vuelo, para que una fila corregida a mano se quede donde
  la han puesto.
- **`resultados.activo`** permite anular un resultado sin borrarlo, con su motivo: es lo que hace
  falta para justificar por qué la clasificación publicada no coincide con el acta.
- **`competiciones.por_equipos`** marca las que vinieron de un evento por equipos. Sus resultados no
  están en `resultados` sino en **`resultados_equipos`** (con sus judokas en `miembros_equipo`), y sus
  jornadas se numeran **aparte** de las individuales de la misma categoría: si no, el ranking
  individual tendría una columna vacía por cada copa por equipos.
- **`baremos` + `baremo_reglas` + `competiciones.id_baremo`** es lo que hace que cambiar el baremo no
  reescriba el histórico. Ver el apartado 4.

El esquema se crea al arrancar y solo da de alta lo que falta (`CREATE TABLE IF NOT EXISTS`), igual
que en JudoAdministración: los cambios sobre una base que ya existe se aplican a mano, con la
excepción acotada del bloque `Migraciones` de `BaseDatos.cs`. Ver 03-La-base-de-datos, «Cambios de
esquema».

## 4. El baremo se versiona

Es la decisión de diseño menos evidente de la aplicación, así que conviene tenerla clara antes de
tocar `BaremoTabla`.

El baremo es **de cada circuito** (`baremos.id_circuito`) y dentro de él es una sucesión de versiones.
Cada competición guarda con cuál entró (`competiciones.id_baremo`) y sigue puntuando con ésa. El que
usarán las que se carguen después es el ajuste `baremo_actual` **de su circuito**. La pantalla de
configuración edita siempre el circuito elegido en la barra de arriba.

`BaremoTabla.Guardar` decide qué hacer con lo que hay en pantalla: si es igual que una versión del
circuito, vuelve a usar ésa; si la de partida no la usa ninguna competición (ni otro circuito), la
corrige en sitio; y si no, **crea una nueva**. Cuando hay competiciones del circuito que puntúan con
otra, la pantalla pregunta si también pasan a ésta o se quedan como están.

El motivo: la federación cambia el baremo de un año para otro, y a veces a mitad de temporada. Si las
reglas se editaran en sitio, ese cambio reescribiría hacia atrás la clasificación que ya se publicó en
noviembre —quien iba tercero pasaría a ir quinto sin que nadie hubiera tocado un resultado—. Eso no es
configurar, es falsear el histórico.

Consecuencia para el cálculo: **los puntos se resuelven fila a fila**, con el baremo de la competición
de cada resultado, y no de una vez con una sola tabla. En una temporada a mitad de cambio conviven
dos, así que `Clasificador` se los trae todos juntos (`BaremoTabla.ReglasDe`) en vez de consultar uno
por jornada.

Recalcular hacia atrás —un baremo que se metió MAL desde el principio— se hace desde esa pregunta para
todo el circuito, o fila a fila en la pantalla de competiciones (`BaremoTabla.Reasignar`). Nunca sin
preguntar. La excepción es mover una competición de circuito, o reimportarla en otro: toma el baremo
del destino, porque el que traía era de otra clasificación.

### Los ajustes de cada circuito

Las mejores jornadas, juntar los pesos élite y puntuar a los descalificados también son del circuito:
están en `ajustes_circuito`, y `Ajustes.DeCircuito` dice cuáles son. La tabla `ajustes` guarda lo que
es de toda la aplicación y el valor de partida de esos cinco. `Circuitos.CompletarAjustes`, que corre
al arrancar y al crear un circuito, rellena solo lo que falte: el baremo de sus competiciones, o lo
del circuito que se llame igual en otra temporada, o el valor de partida.

### Llevar la configuración a otro equipo

«Exportar» escribe un JSON con el baremo y la forma de sumar que hay **en pantalla** (`ArchivoBaremo`),
por puesto y por nombre: sin ids, que en otra base no significan nada. «Importar» lo pone en el circuito
que se esté editando, se llame como se llame el del archivo, y pasa por el mismo guardado que hacerlo a
mano. `Formato` es lo que lo distingue de un `resultados.json`.

De la pantalla no se sale con cambios sin guardar sin preguntar: `ConfiguracionViewModel.PuedeSalirAsync`,
que consulta la ventana antes de cambiar de circuito, de temporada o de sección. El circuito se activa en
la base **después** de la respuesta.

## 5. El cálculo

Todo en `Services/Clasificacion/Clasificador.cs`, y solo ahí: la tabla de la pantalla y la del PDF
salen las dos de él, así que no pueden decir cosas distintas.

Los cuatro pasos están escritos en el comentario de cabecera de esa clase. Lo que conviene tener
presente al tocarlo:

- **Todo pasa dentro de un circuito.** Las funciones públicas (`Categorias`, `Jornadas`,
  `Individual`, `PorClub`, `PorEquipos`) reciben un `idCircuito`, no una temporada: el circuito ya sabe de qué
  temporada es, y pasar las dos cosas solo abriría la puerta a que no casaran. Quien llama resuelve
  el circuito activo con `Circuitos.Activo(conn, idTemporada)`.
- **El grupo es (categoría, sexo, peso).** El sexo no está dentro de la clave del peso porque no es
  parte del peso: es otra tabla. Un −44 masculino y un −44 femenino se llaman igual y no tienen nada
  que ver.
- **Las N mejores jornadas** es lo que evita que quien no puede ir a todas las copas quede
  descolgado. Las que no cuentan salen igualmente en el informe, en gris y en cursiva: son resultados
  reales y la gente los busca.
- **Los empates comparten posición** (1, 2, 3, 3, 5…). El nombre solo ordena; no deshace el empate. En la
  de clubes, después de los bronces deciden los cuartos, los quintos y los séptimos, puntúen o no.
- **Una categoría tiene un solo nombre en la base.** «Júnior» y «Junior» son la misma: al importar se
  guarda como ya estuviera, y lo cargado antes se junta al arrancar (ver `Categorias`).

### Tres clasificaciones que no se mezclan

| | Individual | Clubes | Equipos |
|---|---|---|---|
| De qué competiciones | individuales | individuales | **por equipos** |
| La tabla | categoría + sexo + peso | una para todo el circuito | categoría + división (+ sexo) |
| Quién | el judoka (licencia) | el club del judoka | la **agrupación** del equipo |
| Escala del baremo | `puntos` | `puntos_club` | `puntos_equipo` |
| Por jornada | el de su peso | todo suma | su mejor equipo |
| Jornadas que suman | las N mejores (o todas) | todas | todas |
| Columnas extra | — | competiciones | competiciones y mejor puesto |

**Las competiciones por equipos solo cuentan en la de equipos.** En ellas el puesto es del equipo, no
de cada judoka, así que no hay nada individual que sumar; `Categorias` y `Jornadas` las separan con
`porEquipos` para que una categoría que solo ha tenido una copa por equipos no salga en el individual
como una tabla vacía.

**La escala de equipos es una columna más del baremo** (`baremo_reglas.puntos_equipo` y
`cuenta_equipo`), no una tabla aparte, para que se versione con las otras dos: una competición por
equipos se queda con el baremo con el que entró, como cualquier otra. No se reutiliza la de clubes
porque mide otra cosa —lo que aporta un judoka a su club, que de fábrica no puntúa quintos ni
séptimos—; la de equipos puntúa el puesto de un equipo en su cuadro, que es lo que un judoka en su
peso, y por eso de partida copia la individual.

**Por jornada, su mejor equipo**: un club que lleva dos equipos a la misma división puntúa una vez.
**Se ordena por** puntos, oros, platas y bronces, y los empates comparten posición como en el individual.

## 6. Actualizar

`Services/Actualizacion` está portado de **JudoCombates**, pieza por pieza y con los mismos nombres,
porque allí funciona y conviene que quien arregle una reconozca la otra:

| Pieza | De qué se ocupa |
|---|---|
| `ServicioActualizacion` | Preguntar a GitHub qué hay publicado y descargarlo. |
| `Instalacion` | Todo el conocimiento de plataforma: dónde está puesta esta copia, si se puede sustituir, si hace falta permiso y **qué órdenes** hay que dar. |
| `CarpetaTrabajo` | La carpeta temporal del intento. |
| `Relevo` | Escribir el guion, lanzarlo (elevado si hace falta) y esperar la señal de que el sistema lo ha autorizado. |

Lo que no es evidente: un programa no puede sobrescribirse a sí mismo mientras se ejecuta, así que
`Relevo` escribe un guion, lo deja lanzado y cierra la aplicación; el guion espera a que el proceso
muera, sustituye y vuelve a abrirla. El permiso de administrador se pide **antes** de cerrar, no
después: un diálogo de contraseña que aparece cuando la aplicación ya ha desaparecido de la pantalla
no se entiende, y si nadie lo contesta el equipo se queda sin la versión vieja y sin la nueva.

Para poder pedirlo antes hay que saber si se ha dado **sin esperar a que el guion acabe** —no puede
acabar hasta que nos cerremos, y no nos cerramos hasta saberlo—. De ahí la **marca**: el guion, en su
primera línea, crea un archivo vacío. Que aparezca significa «el sistema lo ha autorizado y ya está en
marcha», que es lo único que hace falta saber para cerrarse tranquilo.

Dos cosas que hay que respetar al tocar esto, porque son las que lo tuvieron roto:

- **La carpeta del intento no se borra al terminar.** El guion la usa cuando la aplicación ya se ha
  cerrado, así que borrarla en un `finally` deja al guion sin el instalador que tenía que aplicar.
  Quien limpia es el intento siguiente (ver `CarpetaTrabajo`).
- **El `.dmg` se monta en un punto de montaje propio** (`hdiutil attach -mountpoint`). El punto por
  omisión sale del *nombre del volumen*, y dar ese nombre por sabido es frágil y ya falló una vez.

Aquí la actualización **no toca la base de datos**, a diferencia de la de JudoAdministración, que
antes de nada tiene que volcar la del servidor. Las tablas que falten las crea la propia aplicación al
arrancar.

## 7. Idiomas

La interfaz y el PDF salen en español, inglés, francés o alemán (estos dos, en beta), con la misma
solución que JudoAdministración (su `Documentación/06-Internacionalizacion.md`, y su
`Herramientas/i18n/glosario.md` para los términos):

- Los textos están en `Idiomas/Textos.resx` (español, el neutro) y `Idiomas/Textos.<idioma>.resx`
  (`en`, `fr`, `de`). La clase
  `Textos` la genera MSBuild: una clave que no exista no compila, tampoco en el XAML
  (`{x:Static i:Textos.Clave}`).
- **Se elige por equipo** en el engranaje ▸ Idioma, se guarda en `idioma.json` junto a
  `conexion.json` y se aplica al arrancar: elegir otro ofrece reiniciar (`Services/Sistema/Aplicacion`).
- **Dos culturas**: la de la interfaz es la elegida; la de los datos (fechas, decimales, el orden de
  los nombres) es siempre es-ES (`Configuracion/CulturaAplicacion`).
- **Lo que es dato no se traduce**: categorías, etiquetas del baremo, divisiones, nombres de circuito
  y de temporada se guardan en español. Las categorías y las etiquetas de fábrica del baremo se
  traducen solo al enseñarlas (`Idiomas/TextoVisible`).
- Para añadir textos: un lote JSON en `Herramientas/i18n/lotes/` y `textos.py anadir` (o
  `extraer_cs.py` / `extraer_axaml.py`, que además cambian el código). En Debug hay un pseudo-idioma
  (`[Ƥšéûðö]`) que deja ver lo que se ha quedado sin extraer; `textos.py comprobar` lo cuenta.

## 8. Lo que no está hecho

- **Control de licencias.** La licencia de esta aplicación (LICENSE) concede el uso gratuito e
  ilimitado, como la de JudoCombates, así que no hay nada que comprobar. Si algún día se decide
  cobrarla, lo que hay que portar es `Services/Licencia` de JudoAdministración entero
  (`ArchivoLicencia`, `ClaveLicencias`, `HuellaEquipo`, `ServicioLicencia`) con **su propio par de
  claves**, poner su pantalla delante de la ventana principal y cambiar la cláusula 2 del LICENSE.
  Importante: el orden que describe `ClaveLicencias` —emitir primero, publicar la clave después— no
  es opcional.
- **Editar un resultado desde la pantalla.** La tabla `resultados` tiene ya `activo` y `nota` para
  anular uno concreto, pero no hay interfaz. Mientras tanto se corrige en JudoAdministración y se
  vuelve a exportar, que además es lo correcto: el ranking no debería poder decir algo que el acta no
  dice.
