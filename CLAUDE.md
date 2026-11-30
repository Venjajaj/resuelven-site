# resuelven.pro

Sitio de Resuelven, productora audiovisual híbrida (Santa Fe, Argentina). HTML, CSS y JavaScript a mano, sin framework ni build. Tres archivos y una carpeta de assets.

## Cómo se publica

Esta carpeta **es** el repositorio. Para publicar un cambio:

```bash
git add -A && git commit -m "que cambio" && git push
```

GitHub Pages reconstruye solo y en un minuto está en https://resuelven.pro. Para mirar el estado del build:

```bash
gh api repos/Venjajaj/resuelven-site/pages/builds/latest --jq .status
```

No hay que copiar archivos a ningún lado ni reescribir rutas. Las rutas son relativas porque el sitio se sirve desde la raíz del dominio.

## Reglas que no se rompen

**El archivo `CNAME` de la raíz no se borra nunca.** Contiene `resuelven.pro` y es lo que ata el dominio a GitHub Pages. Si desaparece, el sitio devuelve "Site not found". Ya pasó una vez al reescribir el historial.

**El DNS está en Spaceship y ahí también vive el mail.** Se pueden tocar los registros A de `@` y el CNAME de `www`. **Nunca** los nameservers, los MX ni los TXT: los MX apuntan a mx1/mx2.spacemail.com y sostienen hola@, info@ y team@resuelven.pro.

Registros actuales del web: cuatro A en `@` a 185.199.108.153, .109.153, .110.153 y .111.153, más un CNAME de `www` a venjajaj.github.io. Para volver atrás en una emergencia, el A viejo de Carrd era 172.66.0.70.

## Videos

Todos comprimidos con H.264 CRF 20 preset slow, misma resolución que el original. Los originales sin comprimir están en `assets/_originales-sin-comprimir/`, fuera del repositorio.

La única pieza que no se sirve desde acá es el cortometraje **Manual para cazar una ballena**, que sigue embebido desde Google Drive por su tamaño. Es una decisión tomada, no un pendiente.

Para agregar un video nuevo:

```bash
./agregar-video.sh /ruta/al/video.mp4 nombre-corto
```

Comprime, genera la portada y saca el clip de preview. **Ojo**: el script todavía imprime la entrada con el formato del array `WORKS`, que ya no existe; ignorá esa salida.

Después de correrlo, la ficha se escribe a mano en `index.html`, y hay que tocar **cuatro cosas** o el sitio queda inconsistente:

1. **La ficha** en `#workgrid`, copiando una existente. Los `data-*` mandan: `data-cat` (ficcion/animacion/publicidad), `data-media`, `data-src`, `data-fmt`, `data-client` (se omite si es igual al título), `data-country` (se omite si no aplica) y `data-roles` separados por coma. Además lleva **`style="--ar:<proporción>"` como número decimal** (1.778 para 16:9, 0.5625 para 9:16, 2.39 para cine): de ahí sale el ancho de la ficha. Escrito como `16/9` la ficha queda con ancho cero.
2. **Las banderas de visibilidad**: solo las primeras once llevan `data-hidden-by-more="false"` y no llevan la clase `work--hidden`; el resto al revés. Si agregás una arriba, hay que recalcular todas. La galería arma filas del mismo alto con cada pieza en su formato, así que el orden decide cómo quedan las filas: conviene mirar el resultado.
3. **El JSON-LD** del `<head>`: sumar el `ListItem`, renumerar todas las `position` y actualizar `numberOfItems`.
4. **Las etiquetas nuevas** en `TYPE_LABELS`, `COUNTRY_LABELS` o `ROLE_LABELS` de `js/main.js`, en inglés y castellano. Si falta una, el crédito sale como `undefined`.

El texto alternativo de la portada se escribe **mirando el fotograma**, describiendo lo que se ve, no repitiendo el título.

La portada va **sin franjas negras** (recortada al contenido real) y a no más de 1600 px de ancho; las verticales, a 900. Sin subtítulos quemados ni logos grandes si el video tiene un cuadro limpio.

Regla al comprimir: si el resultado pesa **más** que el original, se deja el original. Pasa cuando la fuente ya venía bien codificada a bitrate bajo.

## Previews de la galería

Al pasar el mouse por una ficha se reproduce un clip mudo de 6 segundos que tapa la portada. Vive en `assets/previews/` con **el mismo nombre de archivo que el video** de `data-src`; no hay atributo aparte. Son de 540 px de alto, CRF 28, y arrancan al 35 % de la duración de la pieza. Para cambiar el tramo de una pieza se regenera el clip con otro `-ss`. Si el clip no existe, la ficha se queda con la portada fija. Solo corre con mouse (no en táctil) y se apaga con `prefers-reduced-motion`. Las piezas embebidas (Drive, YouTube) no tienen preview.

## Lightbox

Debajo del video muestra título, ficha y créditos, que copia de la ficha de la galería, y a la derecha el contador y las flechas. Recorre las fichas visibles en ese momento, así que respeta el filtro y el "ver todos". Las flechas del teclado también pasan de pieza, salvo cuando el foco está en el video, donde adelantan y retroceden.

## Archivo privado

`resuelven.pro/archivo/` es una página que no está linkeada ni indexada. Muestra arriba los trabajos que no pueden ser públicos y abajo toda la galería pública, que trae sola de `index.html`.

**El repo es público**: todo lo que entra a `assets/` lo puede bajar cualquiera aunque no esté linkeado. Por eso los trabajos privados se suben cifrados (AES-256-GCM) a `archivo/m/`, con nombres que no dicen nada. La clave viaja en el fragmento del link (`resuelven.pro/archivo/#clave`), que el navegador nunca manda al servidor, y la página la saca de la barra antes de que cargue la medición. Sin la clave, la página muestra solo lo público.

Las fuentes sin cifrar, la lista de trabajos (`trabajos.json`) y la clave (`clave.txt`) viven en `archivo/_privado/`, que está en `.gitignore`. **Si se pierde `clave.txt`, el link deja de andar** y hay que cifrar todo de nuevo con una clave nueva.

Para sumar un trabajo privado: copiar el video y su portada a `archivo/_privado/`, agregarlo a `trabajos.json` y correr:

```bash
node archivo/cifrar.mjs
```

Cifra solo lo nuevo, borra lo que ya no se usa e imprime el link para mandar. Los videos se cifran en pedazos de 1 MB (`<id>-000.bin`, `<id>-001.bin`...) y `archivo/sw.js`, un service worker, los descifra a medida que el reproductor los pide: el video arranca enseguida y se puede adelantar. En un navegador sin service worker se bajan todos los pedazos y recién ahí se reproduce.

## Estructura

- `index.html` — todo el marcado, con atributos `data-i18n` para los textos. **Las 20 fichas de la galería están escritas acá**, no las genera el JS: cada `.work` lleva en `data-*` su categoría, el medio del lightbox y los créditos (`fmt`, `client`, `country`, `roles`), y los textos en castellano ya vienen puestos para que los lea un buscador. Para agregar una pieza se agrega la ficha a mano.
- `css/style.css` — hoja formateada en varias líneas. Estuvo minificada en una sola línea por herencia de Carrd hasta agosto de 2026, cuando se desminificó porque cada lectura costaba carísimo.
- `js/main.js` — diccionarios de idioma y de etiquetas (`TYPE_LABELS`, `COUNTRY_LABELS`, `ROLE_LABELS`), traducción de los créditos de cada ficha, filtros, lightbox y el opener
- `assets/` — videos, posters e imágenes
- `branding/` — logos en SVG y PNG, y el manual de marca
- `serve.mjs` — servidor para previsualizar local en el puerto 8791

## Hero

El fondo del hero es un reel de unos 65 segundos (33 planos desde el 29 nov 2026) sin sonido y con grano, armado con primeros planos y detalles de los trabajos (los planos generales delatan la IA, por eso casi no van; la excepción pedida por él es el plano general de DOBLEVÉ donde la gente lo corre y entra al edificio): `assets/videos/reel.mp4` (1080p) y `reel-540.mp4` (celular, lo elige el navegador por el `media` del `<source>`). **Orden que fijó él el 29 nov 2026: los planos van agrupados por pieza, no intercalados (dijo que "el reel no termina de resolver ninguna escena"). Primero Genghis, segundo DOBLEVÉ, tercero Manual para cazar una ballena, cuarto Antípodas, quinto Stranded, y después el resto en el orden del portfolio** (La Villa de Moisés, Cooler Kid, Kodex1, The Strange Forces, Muterra y las de más abajo). **The Strange Forces es vertical y entra como tríptico**: tres planos verticales uno al lado del otro con la placa de título de la serie fundida sobre el del medio, que va oscurecido (se arma aparte con ffmpeg y queda en `archivo/_privado/reel-fuentes/fx_triptych.mp4`; los planos se eligen sin subtítulo o recortando la franja de abajo). Los dos planos de `bektar.mp4` salieron del reel por ser Genghis viejo. El plano de la mano y la máquina lo sacó; la portada del video (`reel_poster.jpg`) se regenera del primer cuadro. **No lleva trabajos privados ni retirados de la galería.** **El 29 nov 2026 pidió sumar planos de DOBLEVÉ (`Renders/DOBLEVE.mp4`), de STRANDED (de `Documents/Claude Code/Capitulos/`, nunca de `STRANDED/POST` que es baja calidad; **solo de la Part Three y solo desde los minutos que indicó él en adelante, porque lo anterior no es de ellos: desde 21:27 Evan rodando por la ladera y el plano general donde terminan de caer los dos (el salto de Anya del barranco, 21:23, NO es de ellos), y desde 26:59 la cabra de tres ojos seguida de Evan apuntando y el disparo**; de DOBLEVÉ van la persecución, la fachada y el colectivo con el aviso; los que elegí yo de las partes uno y dos los rechazó: "justo de esas partes no") y del Genghis nuevo; esos planos no tienen pieza en la galería; DOBLEVÉ y Stranded igual muestran su nombre en "En pantalla" (en `SHOTS` van como `"=Nombre"`, sin link), pedido suyo.** El Genghis nuevo (bajado del YouTube de Authors First, corte hasta 5:31 antes de los títulos blancos) es muy oscuro: su plano en el reel lleva los niveles estirados (`colorlevels` en `branding/reel-planos.txt`), la pieza de la galería va tal cual. **Los planos de la versión vieja de Genghis se sacaron del reel a pedido suyo** (quedan los dos de `bektar.mp4`). La versión anterior del video quedó en git y en `archivo/_privado/genghis-version-anterior.mp4`. La portada de la tarjeta es `genghis_poster.jpg`: **un cuadro limpio de la versión anterior (primer plano del guerrero, segundo 65,6) con el color de la versión nueva copiado encima**, idea suya del 29 nov 2026 porque la copia de YouTube está demasiado comprimida. El color se copia canal por canal (media y desvío de rojo, verde y azul, con `lutrgb`) contra cuadros de la batalla nueva, más un viñeteado suave, y subiendo la exposición 2,3 veces para que la tarjeta no quede negra. La primera copia, hecha igualando brillo y saturación en conjunto, la rechazó ("nada que ver la corrección de color"): salía gris verdosa y la versión nueva es azul índigo, con el rojo muy abajo (15/22/31 de media). Dato útil: a los cuadros de la versión nueva les alcanza con una ganancia pareja (multiplicar por 2,6) para verse bien; lo que hacía la aureola eran las curvas. Antes probé el arquero sacado directo de la versión nueva (minuto 1:27). **Reglas que dejó él: la portada y los planos de Genghis salen solo de los primeros 5:31 (la batalla); la escena del fuego y el nacimiento NO va ("las del fuego no van, las de guerra").** El material es muy oscuro y tiene viñeteado: estirar niveles a lo bruto deja una aureola que rechazó ("está horrible"). Lo que funciona es compensar el viñeteado antes de aclarar: `vignette=angle=PI/8:mode=backward,gradfun=5:28,curves=all='0/0 0.05/0.03 0.16/0.40 0.3/0.80 0.45/0.96 1/1',eq=saturation=0.85`; **En el reel, Genghis sale SOLO de la versión nueva** (la batalla, primeros 5:31): una secuencia de guerra de ocho planos seguidos: **abre con el tiro completo respetando los cortes del montaje original (el arquero apunta, suelta la flecha, le pega al jinete y el jinete cae; de 1:26,6 a 1:35,3)** y sigue con el jefe gritando, el ejército en la loma y el viejo gritando. **Los dos últimos (la carga a caballo y el khan con espada) los sacó el 29 nov 2026: "las últimas 2 partecitas de Genghis sobran".** La primera versión cortaba justo antes de soltar la flecha y lo marcó ("¿por qué cortás la parte que tira la flecha? empieza muy mal el reel"), aclarada con ganancia pareja x3 (`lutrgb val*3.0`, sin curvas, que es lo que no hace aureola). Pidió que Genghis tuviera planos más largos o más tomas porque "el reel no termina de resolver ninguna escena". **Yo había armado esa secuencia con planos de la versión vieja recoloreados y se enojó ("¿por qué estás usando la versión vieja?"): lo de recolorear la versión vieja lo propuso él solo para la portada, no para el reel. Ya había pedido sacar del reel las partes viejas de Genghis.** Las portadas viejas no se borran ("no borres de nuestro archivo"). Genghis va segunda en la grilla, antes de Cooler Kid.

**Desde el 30 nov 2026 el título arranca ya girando: "resuelven" no se arma al cargar** (lo eligió él, "para que no queme el resuelven y la magia de ponerte sobre él y que pare"); solo aparece al frenarlo. Ese mismo día el logo de la barra y el de la pantalla de carga pasaron de `<text>` a trazos (los `path` de `branding/logo/svg/resuelven-horizontal-fondo-oscuro.svg`), porque con la tipografía cargando sin bloquear, en celular la palabra salía en la letra de reemplazo y se pisaba con los cuadrados. Los logos de `blog/` y `archivo/` siguen en `<text>`. La frase del hero es "We develop original IP and partner with agencies, production companies and projects worldwide as technical-creative allies" (no le gustan "work" ni "trabajamos" en esa frase; "act like" lo descartamos) (eligió esa entre tres; "nuestras propias IP" le sonó chafa y redundante, y lo propio va primero, no como "también").

El reel arranca directo, sin transición (se probó una de píxeles y se sacó). No hay fundidos al hacer scroll.

El título del hero es una sola palabra: "re" queda fijo y cambia el resto (resuelven, revuelven, revelan...; **"redoblan" la sacó el 29 nov 2026**, quedan 13). **Al pasar el mouse por el título frena en cuatro vueltas y queda como el logo: "resuelve" en letra blanca y **la n del logo, igual al logo y bien alineada**: los siete cuadrados de 6 con paso de 8 en grilla de 4 x 3, apoyados en la línea de base y separados de la "e" lo mismo que en el logo (se mide el hueco del logo a tamaño 40 y se escala), más los dos sueltos. Juega con los píxeles: entran de a uno y el séptimo, abajo a la derecha, queda en su lugar titilando sin asentarse nunca; los dos sueltos titilan más suave. (Antes el suelto de arriba viajaba a completar la n y volvía; prefirió que quede titilando.) **La entrada no es un barrido**: "resuelve" aparece toda junta en cuadrados gruesos, se afina y cada celda se vuelve letra por su cuenta, en desorden, como una imagen que se decodifica (armarla de izquierda a derecha la rechazó: "se ve como un barrido de PowerPoint"). **Mientras está frenada tampoco queda quieta**: cada tanto una celda o una fila de alguna letra se desarma y se vuelve a decodificar en el lugar, en puntos sorteados (`band` en `render()`), nunca barriendo; pidió que al formarse "siga esa animación pero de otra forma, con el estilo visual de lo que viene antes". Versiones rechazadas: cuadrados finos ("que se parezca más al logo") y una n de tres columnas calzada en la letra ("quedó muy pegada a la palabra, tiene que quedar igual al logo") (`land()` y `logoHold()`; idea suya: "que parezca que está por terminar la n pero nunca la termina"). La primera versión, con destello azul y golpecito de escala, la rechazó ("hace una transición horrible"). **Un clic con el título frenado limpia la pantalla** (`setClean()`: se van texto, botones, barra de navegación, línea de tiempo y oscurecido, queda el reel solo; vuelve con otro clic, Escape, scroll o moviendo el mouse más de 140 px). Antes el clic hacía desfilar las 14 palabras; eligió la pantalla limpia. En táctil el primer toque frena el título 2,6 s y el segundo limpia. **Decisión del 25 nov 2026 a la noche: "queda mejor que nunca se quede en ninguna, y aflojemos un poco a los glitches".** Ya no se forma "resuelven" cada tres pasadas (`due = false` en `run()`); solo al cargar se arma una vez y arranca enseguida. Las fallas (franjas corridas, parpadeos, "re" roto, cuadrados más gruesos) bajaron a menos de la mitad. Lo que sigue sobre "resuelven" quedándose quieta es historia. **Desde el 25 nov 2026 (versión en prueba local, propuesta mía como punto medio y aceptada para probar) no se detiene en ninguna palabra**: `run()` va en péndulo sin parar y en cada pasada se traba 0,3 a 0,4 s en una o dos palabras sorteadas, que se leen en cuadrados finos y temblando (`PASS_FAST` y `STALL` ajustan los tiempos); solo "resuelven" termina de formarse: al cargar y después cada tres pasadas queda quieta algo más de un segundo, con "resuelve" en letra blanca y toda en letra blanca. **La n de cuadrados del logo se probó tres veces en el título (pegada, en 6 filas, y con las medidas exactas del logo) y no calza: "ya fue, el logo se ve en otro lado".** Los dos cuadraditos sueltos del logo también se probaron (quietos al final y como "punto que genera" al frente) y se sacaron: "esos puntos ahora sobran". **Del logo no va nada en el título.** Lo que quedó de esa prueba es que las palabras se arman de izquierda a derecha (`front`), en la entrada, en cada trabada y cuando "resuelven" se forma; la entrada desde el centro la rechazó ("no tiene mucho sentido"). El "re" queda fijo pero cada tanto, mientras el resto pasa rápido, se rompe un instante en cuadrados (`reGlitch()`). Lo que sigue describe la versión anterior, la que frenaba y quedaba en una palabra, por si pide volver. **Tiene ritmo de tragamonedas** (pedido textual: "como si fuera la maquinita del casino"): pasan doce vueltas muy rápido, **en péndulo: un giro va de la palabra más angosta a la más ancha hasta la que queda, y el siguiente de la más ancha a la más angosta** (pedido del 25 nov 2026, "así se ve mejor"; el orden sale del ancho real en píxeles, `route()`), **con fallas sorteadas en cada giro** ("como si fallara y en algunos momentos se noten las palabras": una o dos trabadas donde la palabra se lee, franjas corridas de costado, un parpadeo y el ritmo desparejo), en cuadrados gruesos, aguantan a toda velocidad y frenan de golpe al final (de 26 ms a 170 ms por palabra; el 25 nov 2026 pidió el giro más rápido y la palabra quieta un poco menos; la curva se ajusta con `SPIN_FAST`, `SPIN_SLOW` y `SPIN_CURVE`), y **la última vuelta ya es la palabra que queda**: sus cuadrados finos se vuelven letra zona por zona, sin volver a romperse (antes había un cambio más después de frenar y se notaba un salto); después queda quieta menos de un segundo y arranca otra tirada, en el próximo corte del reel si llega a tiempo (`heroCue()` avisa con el evento `reelcut`). **Se probó que la palabra cayera justo en el corte y se sacó: algunos cortes son muy cortos.** Todo se dibuja en un canvas encima del texto real. **El azul del logo marca el giro**: mientras gira, más de la mitad de los cuadrados sale en azul, se va yendo con el frenado y la palabra que queda termina blanca. "resuelven" es una palabra más de la mezcla, sin trato especial (se probó hacerla caer más seguido y se sacó). Al cargar, "resuelven" entra resolviéndose desde cuadrados. La lista está en `HERO_TAILS`, arriba de todo en `js/main.js`, sin el "re"; el tamaño en celu (15,6vw) está calculado para que entre la más larga, "reencuadran"; **en escritorio tiene tope de 96 px**: se publicó a más del doble y lo rechazó ("quedó enorme, nada que ver"), porque lo había visto solo en el panel angosto. Antes de mostrarle el hero, mirarlo a 1440 y 1920 de ancho. Es igual en los dos idiomas. Con `prefers-reduced-motion` queda fija en "resuelven". **La "n" de píxeles del logo se probó en el título a gran tamaño y se sacó: no se adapta a esa escala.** Tampoco es la transición de píxeles del arranque del reel, que también se probó y se sacó; acá los píxeles son solo del texto al cambiar.

**La línea de montaje** vive en la franja negra de abajo: un bloque por plano del reel, del ancho de su duración, que se va llenando con el video. A la derecha dice qué pieza está en pantalla; un clic en un bloque salta a ese plano y un clic en el nombre abre la pieza en el lightbox. Los tiempos de corte y la pieza de cada plano están escritos a mano en `SHOTS`, dentro de `heroCue()` en `js/main.js`. **Si se rearma el reel hay que rehacer esa lista**; los cortes se sacan con:

```bash
ffmpeg -i assets/videos/reel.mp4 -vf "select='gt(scene,0.25)',showinfo" -an -f null - 2>&1 | grep -o "pts_time:[0-9.]*"
```

Desde el 29 nov 2026 los tiempos se calculan sumando los cuadros de cada plano al armar el reel, no con ese comando. Los planos de `bg.mp4` e `hibrido.mp4` no están en la galería y no muestran nombre.

## Diseño

Una sola familia, Space Grotesk, que es también la del logo. Se probó una condensada (Barlow Condensed y otras siete) para los títulos grandes y se descartó: la letra tiene que ser la misma que la del logo.
## Textos

El sitio es bilingüe. Todo el copy vive en el objeto `I18N` de `js/main.js`, en `en` y `es`. El idioma por defecto es español.

**Nada de guiones largos en el copy.** Coma o punto y coma en su lugar. Es una preferencia explícita del dueño y aplica a todo el texto visible.

## Medición

Dos herramientas gratuitas, cada una para una pregunta distinta. Las dos se prenden pegando su ID en el objeto `MEDICION` de `js/analytics.js`. **Con los IDs vacíos no se carga ni se envía nada**, así que el archivo puede estar publicado sin medir.

- **GA4** contesta de dónde viene la gente y si el reach de LinkedIn funciona.
- **Clarity** graba las sesiones para ver qué miraron y dónde se fueron.

Eventos propios que ya están cableados:

| evento | dato | dónde se dispara |
|---|---|---|
| `trabajo_abierto` | nombre del trabajo | `openLightbox()` en `js/main.js` |
| `contacto` | `nav`, `hero` o `cierre` | clic en cualquier `.wa-link` |
| `mail` | la dirección | clic en cualquier `mailto:` |
| `idioma` | a qué idioma cambió | `setLang()` en `js/main.js` |

Todos pasan por `window.medir(evento, datos)`, que vive en `analytics.js` y no rompe si no hay nada configurado. Para sumar un evento nuevo alcanza con llamar `window.medir?.("nombre", { dato })` donde haga falta.

**Links para prospectos de LinkedIn.** El nombre del prospecto viaja en `utm_campaign`, en minúscula y con guiones:

```
https://resuelven.pro/?utm_source=linkedin&utm_medium=dm&utm_campaign=nombre-del-estudio
```

Se guarda en `sessionStorage` apenas entra, viaja en todos los eventos y además queda como etiqueta de Clarity, así se pueden filtrar las grabaciones de una persona concreta.

## Pendientes conocidos

- **SEO**: hechos en agosto 2026 la meta description por idioma, Open Graph y Twitter card completos (con `card.jpg` propia de 1200x630), canonical, hreflang, `sitemap.xml`, `robots.txt`, las fichas de la galería servidas en el HTML, los **datos estructurados** (un `@graph` de JSON-LD en el `<head>` de `index.html` con Organization, WebSite, WebPage y un ItemList de los 15 trabajos) y el **alt text real** de la galería, escrito mirando cada miniatura en vez de repetir el título. Queda pendiente **la línea de decisión por caso**, que diga en cada ficha qué se filmó y qué se generó. Esa línea la tiene que aportar el dueño, no se puede inferir del repo.
- `prologue.mp4` pesa 50 MB desde el 29 nov 2026 (el Genghis nuevo), en el límite de lo que GitHub recomienda por archivo.
- **Banner de consentimiento**: GA4 y Clarity usan cookies no esenciales, así que hace falta uno para los visitantes europeos. No está puesto. Mientras los IDs de `analytics.js` estén vacíos no se envía nada y el tema no corre.
