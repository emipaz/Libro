# Anexo — HTML, CSS y JavaScript para programadores de Python

Hay un momento en la vida de casi todo programa de Python en que la terminal deja de alcanzar. El script funciona, imprime sus resultados, hace exactamente lo que pediste. Y entonces alguien pregunta: «¿me lo podés mandar por mail?». Lo mandás: una captura de pantalla, o un archivo de texto que el otro abre en el celular y no entiende. Dos semanas después la pregunta cambia: «¿y no hay un botoncito para que lo genere solo?».

Ese botón vive en un navegador. Y el navegador no ejecuta Python. Ejecuta tres lenguajes que se reparten el trabajo: **HTML** describe la estructura del documento, **CSS** decide cómo se ve y **JavaScript** le da comportamiento. Ninguno de los tres reemplaza a Python: lo complementan. Python sigue del lado del servidor, preparando los datos; el navegador los convierte en algo que una persona puede mirar y tocar.

La promesa de este anexo es concreta: al terminar vas a poder leer y armar una página, entender qué hace cada una de las tres capas, y conectar ese mundo con el tuyo usando **Jinja2**, el motor de plantillas que casi todos los frameworks (marcos de trabajo) de Python eligen para generar HTML. No es un manual completo de desarrollo web: es el puente entre los datos que venís manipulando desde la Parte IX y la pantalla donde alguien los va a usar.

> **Dato clave:** en la web hay dos programas que conversan. Uno es el navegador, que corre en la máquina del usuario; el otro es el servidor, donde corre Python. Todo lo que sigue en este anexo es la historia de ese diálogo.

## 1. De la terminal al navegador

Un programa de Python que imprime en la terminal escribe en la salida estándar, un flujo de texto que solo ve quien está sentado frente a esa terminal. Un programa que sirve una página escribe en un socket, y del otro lado hay un navegador que interpreta esos bytes como un documento. La diferencia no es cosmética: cambia quién puede usar el programa, desde dónde y con qué.

Pensá en el organizador de carpetas del capítulo 27. Corre en tu máquina, recorre un directorio y mueve archivos. Para usarlo, alguien tiene que abrir una terminal, saber qué comando escribir y tener Python instalado. Si en cambio el organizador expone una página con un botón y una lista, lo puede usar cualquiera con un navegador: no necesita Python, ni la terminal, ni permiso para escribir comandos.

Las tres capas tienen responsabilidades distintas, y confundirlas es la causa de la mitad de los problemas de una página:

| Capa | Lenguaje | Qué decide | Dónde se ejecuta |
|---|---|---|---|
| Estructura | HTML | Qué contenido hay y cómo se relaciona (títulos, párrafos, listas, formularios) | El navegador la interpreta |
| Presentación | CSS | Cómo se ve ese contenido (colores, tamaños, posición) | El navegador la aplica |
| Comportamiento | JavaScript | Qué pasa cuando el usuario hace algo (clics, teclado, pedidos al servidor) | El navegador lo ejecuta |
| Datos y lógica | Python | Qué información existe, cómo se valida y cómo se guarda | El servidor |

HTML no es un lenguaje de programación: es una notación de marcado. No tiene variables, ni bucles, ni condiciones. Describe una jerarquía de elementos. CSS tampoco programa: declara reglas de estilo que el navegador aplica en cascada. JavaScript sí es un lenguaje de programación completo, con funciones, objetos y asincronía, y por eso es el que más se parece a Python.

> **Dato clave:** el navegador es un entorno que no controlás. No sabés qué versión usa el visitante, ni el tamaño de su pantalla, ni la velocidad de su conexión. Un programa de escritorio asume una máquina; una página tiene que funcionar en miles.

## 2. Historia I — el documento (1989–1995)

A finales de los ochenta, el CERN era un lugar con un problema muy concreto: miles de físicos, computadoras de marcas distintas y documentación repartida en formatos que no se hablaban entre sí. Un investigador escribía un informe en una máquina, otro lo quería leer en otra, y el archivo no abría o abría con el formato roto.

En marzo de 1989, Tim Berners-Lee, que trabajaba en el CERN, propuso una solución: un sistema de documentos enlazados que cualquiera pudiera leer desde cualquier máquina. La idea tenía tres piezas que hoy seguimos usando todos los días:

- Una forma de nombrar cada documento en cualquier computadora del mundo: la **URL** (*Uniform Resource Locator*, localizador uniforme de recursos).
- Un protocolo para pedirlo y recibirlo: **HTTP** (*HyperText Transfer Protocol*, protocolo de transferencia de hipertexto).
- Un formato para escribirlo, con enlaces a otros documentos: **HTML** (*HyperText Markup Language*, lenguaje de marcado de hipertexto).

Entre 1990 y 1991 ya funcionaban el primer servidor y el primer navegador, ambos escritos por Berners-Lee. En agosto de 1991 la primera página estuvo disponible públicamente. Era, literalmente, un documento: un título, unos párrafos y enlaces a otras páginas. Nada de botones ni de aplicaciones.

El salto llegó en 1993 con **Mosaic**, el navegador que mostró imágenes dentro del texto y funcionó en Windows, Mac y Unix. Mosaic hizo visible la web para gente que no era del CERN. En 1994 se fundó el **W3C** (*World Wide Web Consortium*), el organismo que desde entonces coordina los estándares, y en 1995 se publicó HTML 2.0, la primera especificación formal.

Por eso la web temprana era un mundo de documentos: páginas estáticas que un servidor entregaba tal como estaban escritas. El servidor no calculaba nada. Solo encontraba el archivo y lo mandaba.

> **Dato clave:** la web no ganó por ser la más potente. Ganó por ser la más simple y la más abierta: cualquiera podía escribir un servidor, cualquiera podía escribir un navegador y cualquier documento podía enlazar a cualquier otro sin pedir permiso.

## 3. Historia II — la aplicación (1995–hoy)

El documento estático se volvió insuficiente rápido. La gente quiso buscar, comprar, reservar y publicar. Eso exige que la página mande datos al servidor y que el servidor responda algo distinto según lo que recibió.

La pieza que lo hizo posible fue el **formulario** HTML y, del lado del servidor, la interfaz **CGI** (*Common Gateway Interface*): un mecanismo para que el servidor ejecute un programa y le pase lo que el usuario escribió. En 1995 aparecieron tres tecnologías que marcaron la década:

- **PHP**, un lenguaje pensado para incrustarse en HTML y correr del lado del servidor. Su creador, Rasmus Lerdorf, lo armó para su propia página personal; la facilidad para mezclar código y HTML lo volvió ubicuo en el hospedaje barato.
- **JavaScript**, creado por Brendan Eich en Netscape en unos diez días, para dar comportamiento dentro del navegador. Se llamó Mocha, después LiveScript y finalmente JavaScript, por una decisión de marketing que todavía confunde a mucha gente: no tiene relación con Java.
- **Java**, que llegó al navegador con los *applets*, pequeñas aplicaciones incrustadas. Fue una promesa enorme que terminó apagándose.

En paralelo se libró la **guerra de los navegadores**: Netscape contra Internet Explorer. Cada uno inventaba etiquetas y funciones propias, y las páginas dejaban de funcionar al cambiar de navegador. De esa guerra salió la lección que sostiene la web hasta hoy: sin estándares comunes, el ecosistema se rompe.

Las mejoras llegaron por capas. En 1996 se publicó **CSS 1**, el estándar de hojas de estilo que separó la presentación de la estructura. En 1998 llegó CSS 2; después el estándar se dividió en módulos independientes, y así pudieron avanzar por separado las consultas de medios, las transiciones y los sistemas de diseño. **Flexbox** se estabilizó alrededor de 2012 y **Grid** en 2017: dos formas de ordenar elementos que antes exigían trucos.

Del lado del comportamiento, la pieza clave fue **XMLHttpRequest**, una API que permitía pedir datos al servidor sin recargar la página. Internet Explorer la tenía desde finales de los noventa; en 2005 se popularizó con el nombre de **AJAX** y con aplicaciones como Gmail, que se sentían más como un programa que como un documento. JavaScript creció en paralelo: en 1997 se estandarizó como **ECMAScript**, en 2009 llegó ES5 y en 2015 ES6, la versión que trajo clases, módulos, promesas y `let`/`const`.

Mientras tanto, HTML se estancó en XHTML y en 2004 un grupo de fabricantes de navegadores formó el **WHATWG** para empujar una versión más práctica. Ese trabajo se convirtió en **HTML5**, recomendación oficial en 2014, con etiquetas semánticas, validación de formularios, audio, video y lienzo para dibujar.

Python entró en esta historia por la puerta del servidor. En 2003 se estandarizó **WSGI** (*Web Server Gateway Interface*), la interfaz que desacopla un framework de Python del servidor que lo ejecuta. Sobre esa base llegaron **Django** en 2005, con su lema de «pilas incluidas»; **Jinja2** en 2008, un motor de plantillas inspirado en la sintaxis de Django pero independiente de él; **Flask** en 2010, minimalista y fácil de extender; y **FastAPI** en 2018, con tipos, validación y asincronía de primera clase.

> **Dato clave:** la web evolucionó por acumulación, no por reinicio. Un navegador de hoy sigue entendiendo una página de 1995. Esa compatibilidad hacia atrás es lo que permitió que treinta años de contenido no quedaran obsoletos de un día para el otro.

## 4. Cliente y servidor: quién le pide qué a quién

Cada vez que escribís una dirección en el navegador y apretás Enter, ocurre un diálogo. El navegador, que es el **cliente**, arma un pedido HTTP y lo manda al **servidor**; el servidor lo procesa y devuelve una respuesta. La respuesta tiene un cuerpo —normalmente HTML— y una serie de encabezados que le dicen al navegador qué hacer con él.

La dirección que escribís, la URL, tiene partes que conviene reconocer:

```text
https://agencia.example:443/catalogo?destino=Rosario&peso=2.5#resultados
└─┬──┘ └──────┬───────┘└┬─┘└───┬───┘└──────────┬──────────┘└────┬───┘
esquema       host    puerto   ruta        consulta         fragmento
```

El **esquema** indica el protocolo (`https`). El **host** es el nombre del servidor. El **puerto** se omite cuando es el estándar (443 para HTTPS, 80 para HTTP). La **ruta** identifica el recurso dentro del servidor. La **consulta** (*query string*) lleva pares `clave=valor` separados por `&`. El **fragmento** es un ancla interna del documento: no viaja al servidor, la usa el navegador para saltar a una sección.

Python trae en la biblioteca estándar las herramientas para desarmar esa dirección:

```python
from urllib.parse import parse_qs, urlsplit

url = "https://agencia.example/catalogo?destino=Rosario&peso=2.5&bultos=3"
partes = urlsplit(url)

print(partes.scheme, partes.netloc)
print(partes.path)
print(parse_qs(partes.query))
```

```text
https agencia.example
/catalogo
{'destino': ['Rosario'], 'peso': ['2.5'], 'bultos': ['3']}
```

`parse_qs` devuelve una lista de valores por cada clave, porque una misma clave puede repetirse (`?tag=a&tag=b`). Ese detalle importa: el formato de la consulta no garantiza un único valor.

Del otro lado, el pedido viaja con un **método**. Los dos que vas a usar todo el tiempo son `GET`, para pedir algo, y `POST`, para enviar algo que cambia el estado del servidor. La respuesta trae un **código de estado** que resume qué pasó:

| Familia | Significado | Ejemplos |
|---|---|---|
| `2xx` | Todo salió bien | `200 OK`, `201 Created` |
| `3xx` | El recurso se movió | `301 Moved Permanently`, `304 Not Modified` |
| `4xx` | El pedido tiene un problema | `400 Bad Request`, `404 Not Found`, `422 Unprocessable Entity` |
| `5xx` | El servidor falló | `500 Internal Server Error`, `503 Service Unavailable` |

Una respuesta HTTP cruda, antes de que el navegador la interprete, se parece a esto:

```text
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8

<!DOCTYPE html>
<html lang="es">
  <body><h1>Catálogo</h1></body>
</html>
```

El encabezado `Content-Type` es la pieza que conecta los dos mundos: le dice al navegador que esos bytes son HTML y que están codificados en UTF-8. Si el servidor manda una imagen con `Content-Type: text/html`, el navegador intentará mostrarla como texto y verás basura. El tipo no es un detalle decorativo: es el contrato entre cliente y servidor.

> **Dato clave:** el servidor no «dibuja» la página. Manda bytes con un tipo declarado; el navegador decide qué hacer con ellos. Esa separación es la misma que ya conocés entre un dato y su representación: el mismo objeto puede viajar como JSON, como CSV o como HTML.

## 5. El documento HTML: estructura antes que apariencia

Un archivo HTML es texto plano con una jerarquía de **elementos**. Cada elemento se abre con una etiqueta (`<p>`) y se cierra con la misma etiqueta precedida por una barra (`</p>`). Algunos no tienen contenido y se cierran solos (`<meta>`, `<img>`, `<br>`, `<input>`). Entre la apertura y el cierre puede haber texto y otros elementos: eso produce el **anidamiento**.

Todo documento tiene un esqueleto mínimo:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Catálogo — Agencia de envíos</title>
  <link rel="stylesheet" href="estilos.css">
</head>
<body>
  <h1>Agencia de envíos</h1>
  <p>Paquetes para todo el país.</p>
</body>
</html>
```

Cuatro piezas hacen el trabajo pesado. `<!DOCTYPE html>` le avisa al navegador que el documento es HTML moderno; sin esa línea, algunos navegadores activan un modo de compatibilidad con páginas de los noventa y cambian el tamaño de las cajas. `<html lang="es">` declara el idioma, que usan los lectores de pantalla y los traductores. `<head>` contiene metadatos que no se ven: la codificación (`charset="utf-8"`), la escala de la ventana y el título de la pestaña. `<body>` contiene lo que sí se ve.

La etiqueta `<meta name="viewport" ...>` merece una explicación aparte: le dice al navegador del celular que use el ancho real del dispositivo en lugar de fingir una pantalla de escritorio. El *viewport* es la ventana visible del navegador. Sin esa etiqueta, una página se ve diminuta y hay que hacer zoom con los dedos. Es una línea y arregla la mitad de los problemas de un sitio en el teléfono.

Adentro del `body`, conviene usar etiquetas que describan el significado y no solo la apariencia. Un `<div>` es una caja genérica; un `<header>`, `<nav>`, `<main>`, `<section>`, `<article>` o `<footer>` dicen qué papel cumple cada zona. El navegador no se ve distinto, pero los lectores de pantalla, los buscadores y quien lea tu código entienden la estructura.

```html
<body>
  <header>
    <h1>Agencia de envíos</h1>
    <nav>
      <a href="#catalogo">Catálogo</a>
      <a href="#seguimiento">Seguimiento</a>
    </nav>
  </header>

  <main>
    <section id="catalogo">
      <h2>Paquetes disponibles</h2>
      <p>Elegí el paquete que mejor se adapte a tu envío.</p>
      <ul>
        <li>Express: llega en 24 horas.</li>
        <li>Standard: llega en 3 a 5 días.</li>
      </ul>
    </section>
  </main>

  <footer>
    <p>© 2026 Agencia de envíos</p>
  </footer>
</body>
```

Los títulos van de `<h1>` a `<h6>` y forman la tabla de contenidos del documento: no se eligen por tamaño, se eligen por jerarquía. Un `<h2>` es una sección dentro del `<h1>`; saltear niveles desorienta a quien navega con lector de pantalla. Si querés un texto grande que no sea un título, eso es trabajo de CSS.

Para datos tabulares existe `<table>`, con `<caption>` para el título, `<thead>` y `<tbody>` para separar encabezados de filas, y `<th scope="col">` para indicar que una celda encabeza una columna:

```html
<table>
  <caption>Últimos envíos</caption>
  <thead>
    <tr>
      <th scope="col">Código</th>
      <th scope="col">Destino</th>
      <th scope="col">Peso</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>P-001</td><td>Rosario</td><td>2,5 kg</td></tr>
    <tr><td>P-002</td><td>Córdoba</td><td>8 kg</td></tr>
  </tbody>
</table>
```

Las tablas son para datos, no para maquetar: durante años se usaron para acomodar elementos en la pantalla, y el resultado fue un desastre de accesibilidad y mantenimiento. Para ubicar cosas se usa CSS, que es el tema de las próximas secciones.

Cuando el navegador lee el documento, construye un árbol en memoria: el **DOM** (*Document Object Model*, modelo de objetos del documento). Cada etiqueta es un nodo, y los nodos se anidan igual que en el texto. Es el mismo tipo de estructura que estudiaste en el capítulo 22: una raíz, ramas y hojas. Ese árbol es lo que JavaScript modifica después, y por eso conviene tenerlo claro desde ahora.

```text
document
└── html
    ├── head
    │   ├── meta
    │   └── title
    └── body
        ├── header
        │   ├── h1
        │   └── nav
        └── main
            └── section
```

> **Dato clave:** el navegador perdona errores: si olvidás cerrar una etiqueta, intenta adivinar dónde termina y sigue. Ese perdón es útil para una página vieja y peligroso para tu código, porque el árbol que construye puede no ser el que imaginaste. Validá el HTML en lugar de confiar en la suerte.

## 6. Formularios: el canal de vuelta

Hasta acá el servidor manda y el navegador muestra. El formulario invierte el flujo: el usuario escribe, el navegador empaqueta y el servidor recibe. Es la pieza que convierte una página en una aplicación.

```html
<form action="/envios" method="post">
  <label for="nombre">Nombre</label>
  <input id="nombre" name="nombre" type="text" required>

  <label for="destino">Destino</label>
  <select id="destino" name="destino">
    <option value="rosario">Rosario</option>
    <option value="cordoba">Córdoba</option>
  </select>

  <label for="peso">Peso (kg)</label>
  <input id="peso" name="peso_kg" type="number" step="0.1" min="0.1" required>

  <label>
    <input type="checkbox" name="fragil" value="si">
    Es frágil
  </label>

  <button type="submit">Cotizar envío</button>
</form>
```

Cada control tiene un `name`, que es la clave con la que viaja el dato, y un `value`, que es el valor. El `id` conecta el control con su `<label>`: cuando el `for` del label coincide con el `id` del input, tocar el texto enfoca el campo, y los lectores de pantalla anuncian qué se espera. Un formulario sin labels es un formulario que mucha gente no puede completar.

El atributo `required` delega una validación básica al navegador: no deja enviar si el campo está vacío. `type="number"` muestra un teclado numérico en el celular y rechaza letras; `min` y `step` acotan el rango. Esa validación mejora la experiencia, pero no reemplaza la del servidor: cualquiera puede mandar un pedido HTTP sin pasar por tu formulario.

La diferencia entre `GET` y `POST` no es un detalle de estilo:

| Aspecto | `GET` | `POST` |
|---|---|---|
| Dónde van los datos | En la URL, después de `?` | En el cuerpo del pedido |
| Visibilidad | Quedan en el historial y en los logs | No se ven en la barra de direcciones |
| Tamaño | Limitado por la longitud de la URL | Sin un límite práctico tan bajo |
| Cuándo usarlo | Consultas, búsquedas, filtros | Altas, cambios, datos sensibles |
| Repetible | Sí, no debería cambiar nada | No: repetirlo puede duplicar una operación |

El navegador codifica los datos para que puedan viajar en una URL: los espacios se convierten en `+`, los caracteres especiales en porcentajes y cada par se une con `&`. Python sabe hacer ese trabajo y deshacerlo:

```python
from urllib.parse import parse_qs, urlencode

datos = {"nombre": "Ana Pérez", "peso_kg": "2.5", "bultos": "3"}
cuerpo = urlencode(datos)

print(cuerpo)
print(parse_qs(cuerpo))
```

```text
nombre=Ana+P%C3%A9rez&peso_kg=2.5&bultos=3
{'nombre': ['Ana Pérez'], 'peso_kg': ['2.5'], 'bultos': ['3']}
```

Fijate en la `é` convertida en `%C3%A9`: son los dos bytes de la letra en UTF-8, escapados en hexadecimal. Ese formato se llama *percent-encoding* (codificación por porcentaje) y es la razón por la que una URL nunca debería tener espacios ni acentos crudos.

> **Importante:** nunca pongas una contraseña ni un dato sensible en un formulario `GET`. Viaja en la URL, queda en el historial del navegador, en los logs del servidor y en cualquier proxy intermedio. Para credenciales, siempre `POST` y siempre HTTPS.

## 7. CSS I: selectores, cascada y modelo de cajas

HTML dice qué hay; CSS dice cómo se ve. La forma recomendada de aplicarlo es un archivo externo que se enlaza desde el `head`, como en el esqueleto de la sección anterior. También existen el atributo `style` en una etiqueta y un bloque `<style>` en el documento, pero mezclar estructura y presentación en el mismo archivo hace que todo sea más difícil de mantener: el mismo criterio de separación de responsabilidades que aplicás en Python.

Una hoja de estilo es una lista de **reglas**. Cada regla tiene un **selector** que elige a qué elementos aplica y un bloque de **declaraciones** entre llaves:

```css
/* selector: p; declaraciones: color y line-height */
p {
  color: #1f2933;
  line-height: 1.5;
}
```

Hay varios tipos de selector, y conviene conocer los básicos:

| Selector | Ejemplo | A qué elementos alcanza |
|---|---|---|
| Elemento | `p` | Todos los párrafos |
| Clase | `.tarjeta` | Los elementos con `class="tarjeta"` |
| Id | `#catalogo` | El único elemento con ese `id` |
| Descendiente | `nav a` | Los enlaces dentro de un `nav` |
| Pseudo-clase | `a:hover` | El enlace mientras el puntero está encima |
| Atributo | `input[type="number"]` | Solo los campos numéricos |

La **cascada** es la regla que decide qué estilo gana cuando dos reglas afectan al mismo elemento. Gana la declaración más específica: un `id` pesa más que una clase, y una clase pesa más que una etiqueta. Si dos reglas empatan, gana la que aparece más abajo en la hoja. El atributo `style` inline gana sobre todo lo demás, y `!important` gana sobre todo, incluso sobre lo que no debería. Por eso `!important` se considera una señal de alarma: casi siempre significa que la cascada está desordenada.

Cada elemento se dibuja como una caja con cuatro capas concéntricas:

```text
+---------------------------+
|  margin                   |
|  +---------------------+  |
|  |  border             |  |
|  |  +---------------+  |  |
|  |  |  padding      |  |  |
|  |  |  +---------+  |  |  |
|  |  |  |contenido|  |  |  |
|  |  |  +---------+  |  |  |
|  |  +---------------+  |  |
|  +---------------------+  |
+---------------------------+
```

El **contenido** es el texto o la imagen; el **padding** es el espacio interno entre el contenido y el borde; el **border** es la línea; el **margin** es el espacio externo que separa la caja de las demás. Por omisión, el ancho de una caja se calcula sobre el contenido, así que agregar padding y borde la agranda. La declaración `box-sizing: border-box` cambia el cálculo para que el ancho incluya el padding y el borde, que es lo que casi siempre querés:

```css
* {
  box-sizing: border-box;
}
```

Las unidades también tienen su lógica. `px` es un píxel, una medida absoluta que no se adapta al tamaño de la letra. `rem` es relativo al tamaño de la letra de la raíz del documento, y por eso es la unidad preferida para espaciados y tipografía: si el usuario agranda la letra en su navegador, todo escala. `%` es relativo al contenedor, y `vw`/`vh` son porcentajes del ancho y del alto de la ventana.

Así se ve una tarjeta completa, con las propiedades más usadas:

```css
.tarjeta {
  padding: 1rem;
  border: 1px solid #d5dbe1;
  border-radius: 0.5rem;
  background: white;
  color: #1f2933;
  box-shadow: 0 1px 2px rgb(0 0 0 / 10%);
}

.tarjeta h3 {
  margin-top: 0;
  font-size: 1.25rem;
}
```

> **Buenas prácticas:** separá la presentación en un archivo `.css`. Un HTML con estilos inline se vuelve imposible de mantener cuando hay más de diez elementos, y peor todavía cuando varias páginas comparten el mismo diseño.

## 8. CSS II: layout moderno y diseño adaptable

Durante años, ubicar elementos en la pantalla —lo que en el oficio se llama *layout*, la disposición— exigió trucos con `float` y posicionamiento absoluto. Hoy hay dos sistemas pensados para eso: **Flexbox**, para distribuir elementos en una línea o columna, y **Grid**, para armar una grilla en dos dimensiones.

Flexbox resuelve el caso más común: una barra de navegación, una fila de botones, una tarjeta con imagen a un lado y texto al otro.

```css
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  padding: 1rem;
  background: #0b5d4b;
  color: white;
}

nav {
  display: flex;
  gap: 1rem;
}

nav a {
  color: white;
  text-decoration: none;
}

nav a:hover {
  text-decoration: underline;
}
```

`display: flex` convierte al contenedor en un contexto flexible y pone a sus hijos en fila. `justify-content` reparte el espacio en el eje principal (horizontal, en este caso); `align-items` alinea en el eje cruzado (vertical). `gap` separa los hijos sin necesidad de márgenes entre ellos.

Grid resuelve el caso de un catálogo: muchas tarjetas del mismo tamaño que deben acomodarse solas según el ancho disponible.

```css
.catalogo {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1rem;
  padding: 1rem;
}
```

La línea clave es `repeat(auto-fit, minmax(220px, 1fr))`: «armá todas las columnas que entren, cada una de al menos 220 píxeles, y repartí el espacio sobrante en partes iguales». Si la pantalla es ancha entran cuatro columnas; si es angosta, una. Sin una sola consulta de medios.

Para adaptar el diseño a pantallas chicas se usan **consultas de medios** (*media queries*): bloques de reglas que solo se aplican cuando se cumple una condición.

```css
@media (max-width: 640px) {
  header {
    flex-direction: column;
    align-items: flex-start;
  }
}
```

Adentro de la consulta, el `header` deja de ser una fila y pasa a ser una columna. El resto del diseño no cambia. La estrategia recomendada se llama *mobile-first* (primero el móvil): escribir los estilos base para pantallas chicas y agregar complejidad con `min-width` a medida que hay más espacio.

Las **variables CSS** evitan repetir valores y permiten cambiar un color en un solo lugar:

```css
:root {
  --color-primario: #0b5d4b;
  --color-texto: #1f2933;
  --espacio: 1rem;
}

body {
  margin: 0;
  font-family: system-ui, sans-serif;
  line-height: 1.5;
  color: var(--color-texto);
  background: #f7f9fb;
}

.tarjeta {
  padding: var(--espacio);
}

.boton {
  background: var(--color-primario);
  color: white;
  border: 0;
  padding: 0.5rem 1rem;
  border-radius: 0.25rem;
}
```

`var(--color-primario)` lee el valor definido en `:root`, que es el elemento raíz del documento. Cambiar esa línea cambia todos los botones, encabezados y bordes que la usen. No es magia de preprocesador: es CSS estándar desde hace años.

| Necesidad | Flexbox | Grid |
|---|---|---|
| Distribuir elementos en una línea | Sí, es su caso natural | Posible, pero con más ceremonia |
| Alinear vertical y horizontalmente | Sí | Sí |
| Grilla de filas y columnas | Solo con trucos | Sí, es su caso natural |
| Acomodar tarjetas automáticamente | Con `flex-wrap` | Con `auto-fit` y `minmax` |
| Cuándo elegirlo | Barras, menús, grupos de botones | Páginas, catálogos, tableros |

> **Dato clave:** no hay que elegir «Flexbox o Grid» para todo el sitio. Se combinan: Grid arma la página y Flexbox ordena lo que va adentro de cada tarjeta. La regla práctica es simple: si pensás en una dimensión, Flexbox; si pensás en filas y columnas a la vez, Grid.

## 9. JavaScript I: el lenguaje para quien ya sabe Python

JavaScript se ejecuta en el navegador, pero también fuera de él: **Node.js** es un entorno que lo corre en el servidor o en la terminal. Esa doble vida es útil para probar: el mismo código que manipula datos puede ejecutarse sin abrir una página, y por eso los ejemplos de esta sección se pueden verificar con `node archivo.js`.

La sintaxis va a resultarte familiar, con diferencias que conviene tener presentes desde el principio:

| Python | JavaScript | Detalle |
|---|---|---|
| `def f(x):` | `function f(x) {}` o `const f = (x) => {}` | La flecha (`=>`) es una función expresión |
| `x = 1` | `let x = 1;` o `const x = 1;` | `const` impide reasignar, no congelar el objeto |
| `[1, 2]` | `[1, 2]` | Parecido, pero los métodos cambian de nombre |
| `{"a": 1}` | `{a: 1}` | Las claves sin comillas si son identificadores |
| `None` | `null` / `undefined` | `undefined` es «no asignado»; `null` es «vacío a propósito» |
| `True` / `False` | `true` / `false` | Minúsculas |
| `and` / `or` / `not` | `&&` / `||` / `!` | Misma idea, distinto símbolo |
| `len(x)` | `x.length` | Propiedad, no función |
| `x.append(y)` | `x.push(y)` | Agrega al final |
| `f"{x}"` | `` `${x}` `` | Plantillas de cadena |
| `for x in xs:` | `for (const x of xs)` | Para recorrer valores |
| `range(5)` | `for (let i = 0; i < 5; i++)` | No hay `range` nativo |

Las variables se declaran con `let` cuando van a cambiar y con `const` cuando no. Usar `const` por omisión es una buena costumbre: evita reasignaciones accidentales y hace que el lector sepa de un vistazo qué valores se mueven. Ojo con una trampa: `const` protege la referencia, no el contenido. Un arreglo declarado con `const` se puede modificar; lo que no se puede es apuntarlo a otro arreglo.

Los tipos básicos son `number`, `string`, `boolean`, `undefined`, `null`, `object` y `symbol`. No hay enteros separados de flotantes: todos los números son de coma flotante de 64 bits, con las consecuencias que ya conocés.

```js
const casos = {
  cero: 0,
  textoVacio: "",
  nulo: null,
  indefinido: undefined,
  noEsNumero: NaN,
  arregloVacio: [],
  objetoVacio: {},
  textoCero: "0",
};

for (const [nombre, valor] of Object.entries(casos)) {
  console.log(nombre, "→", Boolean(valor));
}

console.log(0 == "0", 0 === "0");
console.log(null == undefined, null === undefined);
console.log(0.1 + 0.2);
```

```text
cero → false
textoVacio → false
nulo → false
indefinido → false
noEsNumero → false
arregloVacio → true
objetoVacio → true
textoCero → true
true false
true false
0.30000000000000004
```

Hay dos lecciones en esa salida. La primera: en JavaScript un arreglo vacío y un objeto vacío son **verdaderos**, a diferencia de una lista o un diccionario vacíos en Python. La segunda: `==` convierte tipos antes de comparar (`0 == "0"` es `true`), mientras que `===` compara valor y tipo. Salvo que tengas una razón muy concreta, usá siempre `===` y `!==`.

La suma `0.1 + 0.2` da `0.30000000000000004` por la misma razón que en Python: los decimales se guardan en binario. La diferencia es que Python muestra `0.30000000000000004` solo si lo pedís, mientras que JavaScript lo imprime sin pedir permiso. Para dinero, ni en Python ni en JavaScript uses flotantes: usá enteros en centavos o una biblioteca decimal.

Las funciones se escriben con `function` o con la forma abreviada de flecha. Los parámetros pueden tener valor por omisión, y el operador `...` cumple un papel parecido a `*args`:

```js
const cotizar = (peso, fragil = false) => {
  const base = peso * 1200;
  return fragil ? base + 500 : base;
};

const paquete = { codigo: "P-001", destino: "Rosario", peso: 2.5, fragil: true };
const { codigo, destino } = paquete;

console.log(`${codigo} → ${destino}: $${cotizar(paquete.peso, paquete.fragil)}`);
console.log(Object.keys(paquete));

const sumar = (...valores) => valores.reduce((total, valor) => total + valor, 0);
console.log(sumar(1, 2, 3));

console.log(typeof 42, typeof "hola", typeof true, typeof undefined, typeof null, typeof []);
```

```text
P-001 → Rosario: $3500
[ 'codigo', 'destino', 'peso', 'fragil' ]
6
number string boolean undefined object object
```

La línea `const { codigo, destino } = paquete;` es **desestructuración**: extrae propiedades de un objeto a variables con el mismo nombre. Es el equivalente a `codigo = paquete["codigo"]`, pero en una sola línea y con nombres explícitos. La última línea revela una rareza histórica: `typeof null` devuelve `"object"`. No es un error que vayas a arreglar; es un detalle de la primera versión del lenguaje que quedó para siempre.

Los arreglos tienen los métodos que ya conocés del paradigma funcional, con otros nombres y una diferencia importante: se encadenan porque devuelven un arreglo nuevo en lugar de modificar el original.

```js
const paquetes = [
  { codigo: "P-001", destino: "Rosario", peso: 2.5, fragil: true },
  { codigo: "P-002", destino: "Córdoba", peso: 8.0, fragil: false },
  { codigo: "P-003", destino: "Rosario", peso: 1.2, fragil: false },
];

const aRosario = paquetes.filter((paquete) => paquete.destino === "Rosario");
const pesoTotal = paquetes.reduce((total, paquete) => total + paquete.peso, 0);

console.log(aRosario.map((paquete) => paquete.codigo));
console.log(pesoTotal);
console.log(`${paquetes.length} paquetes, ${pesoTotal} kg`);
```

```text
[ 'P-001', 'P-003' ]
11.7
3 paquetes, 11.7 kg
```

`filter` recibe una función que devuelve verdadero o falso; `map` transforma cada elemento; `reduce` acumula un valor. Son las mismas ideas de `filter`, `map` y `reduce` de Python, y se combinan igual. La diferencia de nombres (`length` en lugar de `len`) es cosmética; la diferencia de fondo es que en JavaScript estos métodos viven en el arreglo y se encadenan con punto.

> **Buenas prácticas:** usá `===` en lugar de `==`, `const` en lugar de `let` cuando el valor no cambia, y `textContent` en lugar de `innerHTML` cuando el contenido viene de una persona. Las tres reglas evitan la mayoría de los errores silenciosos de JavaScript.

## 10. JavaScript II: objetos, clases y módulos

JavaScript no tuvo clases durante sus primeros veinte años. Tenía **prototipos**: cada objeto puede tener otro objeto como prototipo, y hereda de él sus propiedades. La palabra clave `class`, que llegó con ES6, es una forma más clara de escribir eso mismo; por debajo sigue habiendo prototipos.

Una clase se parece bastante a una de Python, con diferencias de sintaxis y una capacidad que Python no tiene: campos privados de verdad.

```js
export class Paquete {
  #codigo;

  constructor(codigo, destino, peso) {
    this.#codigo = codigo;
    this.destino = destino;
    this.peso = peso;
  }

  get codigo() {
    return this.#codigo;
  }

  get costo() {
    return this.peso * 1200;
  }

  describir() {
    return `${this.codigo} → ${this.destino} (${this.peso} kg)`;
  }

  static desdeFila([codigo, destino, peso]) {
    return new Paquete(codigo, destino, Number(peso));
  }
}

export class PaqueteFragil extends Paquete {
  constructor(codigo, destino, peso, recargo) {
    super(codigo, destino, peso);
    this.recargo = recargo;
  }

  get costo() {
    return super.costo + this.recargo;
  }
}
```

El `#` delante de `codigo` declara un campo privado: fuera de la clase, `paquete.#codigo` es un error de sintaxis. No es una convención como el guion bajo de Python, que cualquiera puede violar: es una restricción del lenguaje. `get codigo()` define una propiedad calculada que se lee sin paréntesis, igual que una `@property` del capítulo 14. `static` define un método que pertenece a la clase, no a la instancia. `extends` y `super` hacen lo mismo que en Python, y `instanceof` equivale a `isinstance`.

El ejemplo se completa con un archivo que importa la clase:

```js
import { Paquete, PaqueteFragil } from "./paquetes.mjs";

const filas = [
  ["P-001", "Rosario", "2.5"],
  ["P-002", "Córdoba", "8"],
];

const paquetes = filas.map(Paquete.desdeFila);
const fragil = new PaqueteFragil("P-003", "Salta", 1.2, 500);

for (const paquete of [...paquetes, fragil]) {
  console.log(paquete.describir(), "| costo:", paquete.costo);
}

console.log("fragil es Paquete:", fragil instanceof Paquete);
```

```text
P-001 → Rosario (2.5 kg) | costo: 3000
P-002 → Córdoba (8 kg) | costo: 9600
P-003 → Salta (1.2 kg) | costo: 1940
fragil es Paquete: true
```

La extensión `.mjs` le indica a Node que el archivo es un módulo. En el navegador, un módulo se carga con `<script type="module" src="app.js"></script>`. Los módulos tienen su propio ámbito: lo que no se exporta no existe afuera, y `import` solo puede usarse en el nivel superior del archivo. Es el equivalente a los imports de Python, con una diferencia de estilo: en JavaScript se nombra lo que se importa (`import { Paquete }`) y en Python se importa el módulo o el nombre con `from`.

Hay un detalle de `this` que sorprende a quien viene de Python. En un método, `this` es el objeto sobre el que se llamó; pero si extraés el método y lo llamás suelto, `this` se pierde:

```js
const paquete = {
  codigo: "P-001",
  describir() {
    return `Paquete ${this.codigo}`;
  },
};

const suelta = paquete.describir;

console.log(paquete.describir());

try {
  console.log(suelta());
} catch (error) {
  console.log(`${error.constructor.name}: ${error.message}`);
}

const contador = {
  total: 0,
  sumar(valor) {
    const acumular = (numero) => {
      this.total += numero;
    };
    acumular(valor);
    return this.total;
  },
};

console.log(contador.sumar(5));
```

```text
Paquete P-001
TypeError: Cannot read properties of undefined (reading 'codigo')
5
```

La función flecha de `sumar` captura el `this` del método que la contiene, y por eso el contador funciona. Una función declarada con `function` tendría su propio `this` y fallaría igual que la llamada suelta. Esa diferencia es la razón por la que las flechas son tan comunes en el código moderno: donde antes había que guardar `const self = this`, ahora alcanza con `=>`.

> **Dato clave:** en Python, `self` es un parámetro explícito y siempre sabés de dónde sale. En JavaScript, `this` depende de cómo se llama la función, no de dónde se define. Las funciones flecha existen, en gran parte, para devolverle a `this` la previsibilidad que tenía en Python.

## 11. JavaScript III: promesas y el bucle de eventos

JavaScript tiene un solo hilo para ejecutar código. Si una operación tarda —pedir datos a un servidor, leer un archivo, esperar un temporizador—, no puede quedarse bloqueando ese hilo, porque la página se congelaría. La solución es un **bucle de eventos** (*event loop*): las operaciones lentas se delegan y, cuando terminan, dejan una función en una cola para que el hilo la ejecute.

Una **promesa** (*promise*) es el objeto que representa un resultado que todavía no está. Tiene tres estados: pendiente (*pending*), cumplida (*fulfilled*) o rechazada (*rejected*). Se consume con `then`, `catch` y `finally`, o con `async`/`await`, que es la forma que se lee como código sincrónico.

Antes de ver promesas, conviene entender el orden:

```js
console.log("1");
setTimeout(() => console.log("2"), 0);
Promise.resolve().then(() => console.log("3"));
console.log("4");
```

```text
1
4
3
2
```

El código sincrónico corre primero: `1` y `4`. Después se vacían las microtareas, donde vive el `then` de la promesa: `3`. Por último, las macrotareas, donde vive el `setTimeout`: `2`. Aunque el temporizador tenga cero milisegundos, no se adelanta a una promesa ya resuelta. Ese orden es la clave para entender por qué un `console.log` «aparece después» aunque esté escrito antes.

`Promise.all` espera a que todas las promesas se cumplan y falla en cuanto una se rechaza. `Promise.allSettled` espera a todas y devuelve el estado de cada una, sin cortar el proceso. `Promise.race` devuelve la primera que termine, sea éxito o error.

```js
const espera = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

const tareas = [
  espera(30).then(() => "paquete"),
  espera(10).then(() => {
    throw new Error("sin stock");
  }),
];

const resultados = await Promise.allSettled(tareas);
for (const resultado of resultados) {
  const detalle = resultado.status === "fulfilled" ? resultado.value : resultado.reason.message;
  console.log(resultado.status, detalle);
}

try {
  await Promise.all(tareas);
} catch (error) {
  console.log("Promise.all falló:", error.message);
}
```

```text
fulfilled paquete
rejected sin stock
Promise.all falló: sin stock
```

`await` pausa la función que lo contiene hasta que la promesa se resuelve, pero no bloquea el hilo: mientras espera, el bucle de eventos sigue atendiendo otras tareas. Es la misma idea que `await` en `asyncio` del capítulo 36, con una diferencia de modelo: en Python hay un bucle explícito que administra las corrutinas; en JavaScript el bucle está integrado en el entorno.

Los ejemplos de esta sección usan `await` en el nivel superior del archivo porque Node lo permite en los módulos. En el navegador, el mismo código va dentro de `<script type="module">`; un `<script>` común no admite `await` suelto.

La trampa más común es encadenar esperas sin necesidad. Dos `await` seguidos tardan la suma de los tiempos; dos promesas lanzadas juntas y esperadas con `Promise.all` tardan el máximo:

```js
const espera = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

const inicio = performance.now();
await espera(100);
await espera(100);
const secuencial = performance.now() - inicio;

const inicioParalelo = performance.now();
await Promise.all([espera(100), espera(100)]);
const paralelo = performance.now() - inicioParalelo;

console.log("secuencial > paralelo:", secuencial > paralelo);
console.log("paralelo cerca de 100, no de 200:", paralelo < 150);
```

```text
secuencial > paralelo: true
paralelo cerca de 100, no de 200: true
```

En una corrida típica, la versión secuencial ronda los 200 milisegundos y la paralela los 100. Los números exactos varían con la máquina, por eso el ejemplo compara en lugar de imprimir el valor: lo que importa es la relación, no el decimal.

> **Importante:** una función `async` siempre devuelve una promesa, incluso si adentro hacés `return 42`. Si la llamás sin `await` ni `then`, no obtenés `42`: obtenés una promesa que contiene `42`. Y si nadie la espera, un error puede pasar desapercibido.

## 12. JavaScript IV: el DOM y los eventos

El DOM es el árbol que el navegador construye a partir del HTML. JavaScript puede leerlo, modificarlo y reaccionar a lo que hace el usuario. Para seleccionar elementos se usan selectores CSS: `document.querySelector(".tarjeta")` devuelve el primero que coincide, y `querySelectorAll` devuelve todos.

```html
<form id="alta">
  <label for="texto">Tarea</label>
  <input id="texto" name="texto" required>
  <button>Agregar</button>
</form>
<ul id="tareas"></ul>
```

```js
const formulario = document.querySelector("#alta");
const lista = document.querySelector("#tareas");

formulario.addEventListener("submit", (evento) => {
  evento.preventDefault();

  const texto = formulario.elements.texto.value.trim();
  if (!texto) return;

  const item = document.createElement("li");
  item.textContent = texto;
  lista.append(item);
  formulario.reset();
});

lista.addEventListener("click", (evento) => {
  if (evento.target.matches("li")) {
    evento.target.classList.toggle("hecha");
  }
});
```

El `submit` del formulario dispara la navegación por omisión, que recarga la página. `evento.preventDefault()` la cancela para que el manejador haga su trabajo. `formulario.elements.texto` accede al control por su `name`, `value` trae lo escrito y `trim()` quita los espacios de los extremos, igual que en Python.

`document.createElement("li")` crea un elemento nuevo, `textContent` le asigna texto y `append` lo inserta al final de la lista. El segundo manejador está en la lista, no en cada ítem: se llama **delegación de eventos** y aprovecha que los eventos suben por el árbol. Un solo listener atiende todos los ítems, incluso los que se crean después.

La diferencia entre `textContent` e `innerHTML` no es de comodidad: es de seguridad. `textContent` trata el valor como texto; `innerHTML` lo interpreta como HTML. Si el valor viene de una persona, `innerHTML` permite inyectar etiquetas y scripts.

```js
const elemento = document.querySelector("body");
const comentario = '<img src="x" onerror="alert(1)">';

elemento.textContent = comentario;  // muestra el texto tal cual
elemento.innerHTML = comentario;    // crea una imagen y ejecuta el manejador
```

Ese es el mismo problema que vas a ver del lado del servidor en la sección 17, con otro nombre: **XSS** (*Cross-Site Scripting*, secuencia de comandos entre sitios). La regla es la misma en las dos orillas: el dato de una persona nunca se interpreta como código.

> **Importante:** los bloques de esta sección se ejecutan en el navegador, no en Node. Node no tiene `document` ni `window`; para probar código del DOM hace falta un navegador o una biblioteca que lo simule. La lógica de datos, en cambio, se puede probar en Node como en las secciones anteriores.

## 13. JavaScript V: `fetch`, JSON y el servidor

Cuando una página necesita datos que no tiene, se los pide al servidor sin recargar. La herramienta estándar es `fetch`, que devuelve una promesa con la respuesta HTTP. El cuerpo de esa respuesta suele ser JSON, el mismo formato del capítulo 28, y se convierte a objetos con `response.json()`.

Del otro lado hace falta un servidor. Este es un servidor mínimo en Python, con la biblioteca estándar, que devuelve un paquete y acepta altas:

```python
import json
import threading
from http.server import BaseHTTPRequestHandler, HTTPServer
from urllib.request import Request, urlopen

PAQUETES = {7: {"codigo": "P-007", "destino": "Mendoza", "peso": 4.2}}
SIGUIENTE_ID = 8


class Manejador(BaseHTTPRequestHandler):
    def responder(self, estado, datos):
        cuerpo = json.dumps(datos).encode("utf-8")
        self.send_response(estado)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(cuerpo)))
        self.end_headers()
        self.wfile.write(cuerpo)

    def do_GET(self):
        numero = int(self.path.rsplit("/", 1)[-1])
        paquete = PAQUETES.get(numero)
        if paquete is None:
            self.responder(404, {"error": "no existe"})
            return
        self.responder(200, paquete)

    def do_POST(self):
        global SIGUIENTE_ID
        largo = int(self.headers["Content-Length"])
        datos = json.loads(self.rfile.read(largo))
        nuevo = {"id": SIGUIENTE_ID, **datos}
        PAQUETES[SIGUIENTE_ID] = nuevo
        SIGUIENTE_ID += 1
        self.responder(201, nuevo)

    def log_message(self, formato, *args):
        pass  # silencio: sin log en la consola


servidor = HTTPServer(("127.0.0.1", 8899), Manejador)
threading.Thread(target=servidor.serve_forever, daemon=True).start()
base = f"http://127.0.0.1:{servidor.server_port}"

with urlopen(f"{base}/paquetes/7") as respuesta:
    print(respuesta.status, json.load(respuesta))

pedido = Request(
    f"{base}/paquetes",
    data=json.dumps({"codigo": "P-010", "destino": "Salta"}).encode("utf-8"),
    headers={"Content-Type": "application/json"},
    method="POST",
)
with urlopen(pedido) as respuesta:
    print(respuesta.status, json.load(respuesta))

servidor.shutdown()
```

```text
200 {'codigo': 'P-007', 'destino': 'Mendoza', 'peso': 4.2}
201 {'id': 8, 'codigo': 'P-010', 'destino': 'Salta'}
```

El bloque levanta el servidor en `127.0.0.1:8899`, se hace un pedido a sí mismo y lo apaga al final para no dejar el proceso colgado. `do_GET` responde con el paquete pedido o con `404`; `do_POST` lee el cuerpo, lo interpreta como JSON, agrega un `id` y responde `201`. `Content-Length` es obligatorio cuando el cliente necesita saber cuántos bytes leer.

El cliente, del lado del navegador, se escribe así:

```js
const base = "http://127.0.0.1:8899";

const respuesta = await fetch(`${base}/paquetes/7`);
if (!respuesta.ok) {
  throw new Error(`HTTP ${respuesta.status}`);
}
const paquete = await respuesta.json();
console.log(paquete.codigo, paquete.destino);

const alta = await fetch(`${base}/paquetes`, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ codigo: "P-010", destino: "Salta" }),
});
console.log(alta.status);
console.log(await alta.json());

const perdido = await fetch(`${base}/paquetes/99`);
console.log(perdido.ok, perdido.status);
console.log(await perdido.json());
```

```text
P-007 Mendoza
201
{ id: 8, codigo: 'P-010', destino: 'Salta' }
false 404
{ error: 'no existe' }
```

El cliente presupone que el servidor está levantado en el puerto 8899. Para probarlo de verdad, guardá el servidor del bloque anterior en un archivo, quitale el `shutdown()` y dejalo corriendo en una terminal mientras ejecutás el cliente en otra.

Hay una trampa que conviene memorizar: `fetch` **no** rechaza la promesa cuando el servidor responde `404` o `500`. Solo rechaza si no pudo hablar con el servidor —por ejemplo, si no hay red o el dominio no existe—. Un `404` es una respuesta perfectamente válida y llega como `response.ok === false`. Por eso el `if (!respuesta.ok)` no es opcional: es la diferencia entre detectar un error y procesar un cuerpo de error como si fueran datos.

Para enviar datos, `method`, `headers` y `body` arman el pedido. `JSON.stringify` convierte el objeto a texto, y el encabezado `Content-Type: application/json` le dice al servidor cómo interpretarlo. Sin ese encabezado, el servidor podría recibir el texto y no saber que es JSON.

La versión con `async`/`await` dentro de una función se lee igual:

```js
async function cargarCatalogo() {
  try {
    const respuesta = await fetch("/paquetes");
    if (!respuesta.ok) throw new Error(`HTTP ${respuesta.status}`);
    const paquetes = await respuesta.json();
    return paquetes;
  } catch (error) {
    console.error("No se pudo cargar el catálogo:", error.message);
    return [];
  }
}
```

El `try`/`catch` atrapa tanto el rechazo de la promesa como el error que lanzaste a mano después de mirar `response.ok`. Es el mismo patrón de manejo de errores del capítulo 6, aplicado a operaciones que pueden fallar por la red.

> **Dato clave:** `fetch` no es `requests`. En Python, `requests.get` bloquea hasta que llega la respuesta y lanza una excepción si el estado es de error. En JavaScript, `fetch` devuelve una promesa que se resuelve con cualquier respuesta HTTP, incluso un `500`. Revisar `response.ok` es parte del trabajo, no un extra.

## 14. El HTML repetido y la idea de plantilla

Hasta acá el HTML fue escrito a mano, una vez. En un programa real, la página del catálogo no es un archivo fijo: se genera a partir de los datos. Y ahí aparece un problema que ya conocés de otros capítulos: el texto que se repite con pequeños cambios.

La primera solución es la más obvia: armar el HTML con una función de Python que recorre los datos y pega las partes.

```python
from html import escape

paquetes = [
    {"codigo": "P-001", "destino": "Rosario", "peso": 2.5, "fragil": True},
    {"codigo": "P-002", "destino": "Córdoba", "peso": 8.0, "fragil": False},
]

filas = []
for paquete in paquetes:
    fragil = " · Frágil" if paquete["fragil"] else ""
    filas.append(
        f'<li>{escape(paquete["codigo"])} — {escape(paquete["destino"])}'
        f' ({paquete["peso"]} kg){fragil}</li>'
    )

html = "<ul>\n" + "\n".join(filas) + "\n</ul>"
print(html)
```

```text
<ul>
<li>P-001 — Rosario (2.5 kg) · Frágil</li>
<li>P-002 — Córdoba (8.0 kg)</li>
</ul>
```

Funciona, y para dos campos está bien. Pero la función crece: cada bloque de HTML nuevo agrega una f-string, cada condición agrega un `if`, y el código que describe la página queda mezclado con el código que calcula los datos. Un diseñador no puede tocar ese archivo sin aprender Python; un programador no puede cambiar el cálculo sin atravesar una maraña de comillas y llaves.

Hay un segundo problema, más grave, escondido en esa función: `escape`. Si te olvidás de aplicarlo a un solo campo, cualquier visitante puede meter etiquetas en el texto y romper la página, o algo peor. Lo viste en la sección anterior con `innerHTML` y lo vas a ver de nuevo en la 17.

```python
from html import escape

comentario = '<script>alert("hola")</script>'

print(f"<li>{comentario}</li>")
print(f"<li>{escape(comentario)}</li>")
```

```text
<li><script>alert("hola")</script></li>
<li>&lt;script&gt;alert(&quot;hola&quot;)&lt;/script&gt;</li>
```

La primera línea inserta el texto crudo: el navegador lo interpreta como una etiqueta y ejecuta el script. La segunda lo convierte en texto visible: `&lt;` es el signo menor que, `&quot;` es la comilla. Ese reemplazo se llama **escapado** (*escaping*) y es obligatorio para todo dato que venga de afuera.

La solución que usan los frameworks de Python se llama **motor de plantillas** (*template engine*): un archivo de texto con marcadores, que un programa combina con los datos para producir el HTML final. La plantilla la puede editar alguien que sepa HTML; los datos los prepara Python; el escapado lo hace el motor, sin que tengas que acordarte en cada línea.

> **Dato clave:** una plantilla no es un lenguaje de programación completo. Tiene bucles, condiciones y poco más. Esa pobreza es una virtud: obliga a que la lógica viva en Python, donde se puede probar, y deja en la plantilla solo la presentación.

## 15. Jinja2 I: marcadores, filtros y bucles

**Jinja2** es el motor de plantillas que adoptó Flask y el que inspira a la mayoría de las herramientas de Python que generan HTML; Django trae el suyo, con una sintaxis muy parecida. Se instala con `pip install jinja2`. Su sintaxis tiene tres marcas que conviene reconocer de un vistazo:

| Marca | Qué hace | Ejemplo |
|---|---|---|
| `{{ ... }}` | Muestra un valor | `{{ paquete.codigo }}` |
| `{% ... %}` | Ejecuta una instrucción | `{% for p in paquetes %}` |
| `{# ... #}` | Comentario, no sale en el resultado | `{# pendiente: agregar IVA #}` |

El objeto central es `Environment`, que guarda la configuración del motor: de dónde salen las plantillas, cómo se escapan los valores y qué filtros hay disponibles. La forma más corta de probar es `from_string`, que convierte un texto en plantilla:

```python
from jinja2 import Environment

paquetes = [
    {"codigo": "P-001", "destino": "rosario", "peso": 2.5, "fragil": True},
    {"codigo": "P-002", "destino": "córdoba", "peso": 8.0, "fragil": False},
    {"codigo": "P-003", "destino": "salta", "peso": 1.2, "fragil": False},
]

plantilla = Environment(autoescape=True).from_string(
    """<ul>
{% for paquete in paquetes -%}
  <li>{{ loop.index }}. {{ paquete.codigo }} — {{ paquete.destino|title }} ({{ paquete.peso }} kg){% if paquete.fragil %} · Frágil{% endif %}</li>
{% endfor -%}
</ul>"""
)

print(plantilla.render(paquetes=paquetes))
```

```text
<ul>
<li>1. P-001 — Rosario (2.5 kg) · Frágil</li>
<li>2. P-002 — Córdoba (8.0 kg)</li>
<li>3. P-003 — Salta (1.2 kg)</li>
</ul>
```

Tres cosas de esa plantilla merecen atención. `paquete.codigo` accede a una clave del diccionario con la misma sintaxis que un atributo: Jinja2 prueba primero el atributo y después la clave, y por eso sirve tanto para diccionarios como para objetos. `loop.index` es una variable que el bucle crea solo y que empieza en 1; `loop.index0` empieza en 0 y `loop.first` y `loop.last` dicen si estás en el primero o el último. `|title` es un **filtro**: transforma el valor antes de mostrarlo, y equivale a `str.title()` en Python.

El `-` dentro de `-%}` recorta el espacio en blanco que sigue a la etiqueta. Sin él, cada línea del bucle dejaría un salto de línea extra y el HTML saldría lleno de huecos. Es un detalle cosmético que importa cuando comparás salidas o generás archivos que otra herramienta va a leer.

Hay decenas de filtros y vale la pena conocer los más usados:

| Filtro | Qué hace | Ejemplo |
|---|---|---|
| `title` | Pone en mayúscula la inicial de cada palabra | `{{ destino|title }}` |
| `upper` / `lower` | Todo mayúsculas o minúsculas | `{{ codigo|upper }}` |
| `default` | Valor de reemplazo si está vacío o no existe | `{{ comentario|default("—") }}` |
| `length` | Cantidad de elementos | `{{ paquetes|length }}` |
| `join` | Une una lista con un separador | `{{ destinos|join(", ") }}` |
| `round` | Redondea un número | `{{ peso|round(1) }}` |
| `tojson` | Convierte a JSON seguro para JavaScript | `{{ datos|tojson }}` |

`autoescape=True` es la pieza que evita el problema de la sección anterior: cuando está activo, todo valor que se muestra con `{{ }}` se escapa solo. Ese es el comportamiento de Flask en los archivos `.html`, pero el `Environment` de Jinja2 viene con `autoescape=False` por omisión, porque también se usa para generar correos, configuración y otros textos donde escapar sería un error. Al crear el entorno, decidilo a conciencia.

En un proyecto real las plantillas son archivos, no cadenas. El entorno se configura con un **cargador** que sabe encontrarlas:

```python
from jinja2 import Environment, FileSystemLoader

entorno = Environment(
    loader=FileSystemLoader("plantillas"),
    autoescape=True,
)
plantilla = entorno.get_template("catalogo.html")
```

`FileSystemLoader("plantillas")` busca los archivos en esa carpeta y bloquea los intentos de salir de ella con rutas como `../../etc/passwd`. Es una defensa deliberada: la plantilla la elige el programa, nunca el visitante.

> **Buenas prácticas:** dejá `autoescape=True` en cualquier entorno que genere HTML. Si necesitás mostrar HTML ya confiable —por ejemplo, un fragmento que armó tu propio código— usá el filtro `|safe` de forma explícita y justificada, no como costumbre.

## 16. Jinja2 II: herencia de plantillas

Una página web no es un archivo suelto: es un encabezado, un menú, un contenido y un pie que se repiten en todas las pantallas. Copiar ese esqueleto en cada plantilla es la versión HTML de copiar y pegar código: el día que cambia el pie, hay que tocar veinte archivos.

Jinja2 resuelve eso con **herencia de plantillas**. Se escribe una plantilla base con el esqueleto y **bloques** vacíos, y cada página hija extiende la base y llena los bloques que le corresponden.

```python
from jinja2 import DictLoader, Environment

plantillas = {
    "base.html": """<!DOCTYPE html>
<html lang="es">
<head><title>{% block titulo %}Agencia{% endblock %}</title></head>
<body>
  <header><h1>{{ titulo }}</h1></header>
  <main>{% block contenido %}{% endblock %}</main>
  <footer>© Agencia de envíos</footer>
</body>
</html>""",
    "catalogo.html": """{% extends "base.html" %}
{% block titulo %}{{ titulo }} — Agencia{% endblock %}
{% block contenido %}
  <ul>
{% for codigo, destino in paquetes -%}
    <li>{{ codigo }} → {{ destino }}</li>
{% endfor -%}
  </ul>
{% endblock %}""",
}

entorno = Environment(loader=DictLoader(plantillas), autoescape=True)
texto = entorno.get_template("catalogo.html").render(
    titulo="Catálogo",
    paquetes=[("P-001", "Rosario"), ("P-002", "Córdoba")],
)
print(texto)
```

```text
<!DOCTYPE html>
<html lang="es">
<head><title>Catálogo — Agencia</title></head>
<body>
  <header><h1>Catálogo</h1></header>
  <main>
  <ul>
<li>P-001 → Rosario</li>
<li>P-002 → Córdoba</li>
</ul>
</main>
  <footer>© Agencia de envíos</footer>
</body>
</html>
```

`DictLoader` es un cargador que busca las plantillas en un diccionario en memoria; es ideal para probar. En un proyecto real se usa `FileSystemLoader`, como en la sección anterior. Lo importante es el mecanismo: `{% extends "base.html" %}` le dice a la plantilla hija que herede el esqueleto, y cada `{% block %}` redefine solo la parte que cambia. El `{% block titulo %}` de la base tiene un valor por omisión (`Agencia`), que la hija pisa.

La herencia admite más de un nivel: una base general, una intermedia para las páginas internas y una plantilla final para una pantalla concreta. También existen los **includes**, que insertan un fragmento sin herencia:

```jinja
{% include "pie.html" %}
```

La diferencia es de intención. `extends` dice «esta página **es** una variante de la base»; `include` dice «esta página **usa** este fragmento». Para el menú y el pie de un sitio, la herencia es lo natural; para un formulario que aparece en varios lugares, el include evita repetirlo.

Las **macros** son funciones dentro de la plantilla, útiles cuando un fragmento necesita parámetros:

```jinja
{% macro tarjeta(codigo, destino, peso) %}
  <article class="tarjeta">
    <h3>{{ codigo }}</h3>
    <p>{{ destino }} · {{ peso }} kg</p>
  </article>
{% endmacro %}

{{ tarjeta("P-001", "Rosario", 2.5) }}
```

Una macro no reemplaza a una función de Python: no valida, no consulta la base, no decide reglas de negocio. Sirve para no repetir la misma estructura de etiquetas con distintos datos.

> **Dato clave:** la herencia de plantillas es la misma idea que la herencia de clases del capítulo 14, aplicada a archivos de texto: una base define lo común y las hijas completan lo particular. La diferencia es que acá no hay métodos ni estado, solo bloques de HTML.

## 17. Jinja2 III: escapar, XSS y datos para JavaScript

El escapado automático es la defensa más importante de una página, y también la más fácil de desactivar sin querer. Conviene ver las tres salidas juntas para entender qué cambia en cada caso.

```python
from jinja2 import Environment

comentario = '<script>alert("hola")</script>'
plantilla = Environment().from_string("<p>{{ comentario }}</p>")

print(plantilla.render(comentario=comentario))
print(Environment(autoescape=True).from_string("<p>{{ comentario }}</p>").render(
    comentario=comentario
))
print(Environment(autoescape=True).from_string("<p>{{ comentario|safe }}</p>").render(
    comentario=comentario
))
```

```text
<p><script>alert("hola")</script></p>
<p>&lt;script&gt;alert(&#34;hola&#34;)&lt;/script&gt;</p>
<p><script>alert("hola")</script></p>
```

La primera línea usa un entorno sin `autoescape`: el texto entra crudo y el navegador ejecuta el script. La segunda escapa: el navegador muestra las etiquetas como texto y no ejecuta nada. La tercera vuelve a desactivar el escapado con `|safe`, y el script vuelve a correr. `|safe` no significa «este texto es seguro»: significa «confío en quien lo escribió». Si el texto viene de un formulario, esa confianza es un error.

Una página vulnerable permite que un visitante ejecute código en el navegador de otro. El ataque se llama **XSS** (*Cross-Site Scripting*, secuencia de comandos entre sitios) y las consecuencias van desde robar la sesión hasta modificar lo que ve la víctima. No hace falta un `<script>`: un `<img src="x" onerror="...">` también ejecuta código, y por eso la defensa no es buscar la palabra `script`, sino escapar todo.

Hay un lugar donde el escapado normal no alcanza: cuando el dato va dentro de un `<script>`, porque ahí el navegador no aplica las reglas de HTML sino las de JavaScript. Jinja2 trae el filtro `tojson`, que serializa el dato y escapa lo necesario para que no cierre la etiqueta:

```python
from jinja2 import Environment

datos = {"codigo": "P-001", "destino": "Rosario"}

plantilla = Environment(autoescape=True).from_string(
    '<script>const paquete = {{ datos|tojson }};</script>'
)
print(plantilla.render(datos=datos))
```

```text
<script>const paquete = {"codigo": "P-001", "destino": "Rosario"};</script>
```

Ese es el puente entre las dos mitades de este anexo: Python arma el dato, `tojson` lo convierte en un literal de JavaScript válido, y el código de la página lo usa como cualquier objeto. Si el dato tuviera un `</script>` adentro, `tojson` lo escaparía para que no rompa la etiqueta.

### Jinja2 también escribe CSS y JavaScript

Hay un malentendido que conviene desarmar: Jinja2 no trabaja «dentro del HTML», trabaja sobre texto. Una plantilla es un archivo de texto con marcadores, y al motor le da igual si ese texto termina siendo una página, una hoja de estilos o un script: recorre la plantilla, resuelve los marcadores y devuelve el resultado. Mientras el CSS y el JavaScript estén escritos en la misma plantilla que el HTML, `{{ }}` y `{% %}` funcionan igual que en cualquier otra parte.

Eso permite algo práctico: que los colores de estado y la lista de paquetes que ya viajan desde Python se escriban una sola vez. Suponé que los colores salen de un diccionario:

```python
from jinja2 import Environment

colores = {"pendiente": "#b45309", "enviado": "#0b5d4b", "entregado": "#1f2933"}

plantilla = Environment(autoescape=True).from_string(
    """<style>
{% for estado, color in colores.items() -%}
.estado-{{ estado }} { color: {{ color }}; }
{% endfor -%}
{% if modo_compacto -%}
.tarjeta { padding: 0.5rem; }
{% endif -%}
</style>"""
)

print(plantilla.render(colores=colores, modo_compacto=True))
```

```text
<style>
.estado-pendiente { color: #b45309; }
.estado-enviado { color: #0b5d4b; }
.estado-entregado { color: #1f2933; }
.tarjeta { padding: 0.5rem; }
</style>
```

El bucle genera una clase por cada estado y el condicional agrega la regla compacta solo si hace falta. Los nombres de las clases se arman con el dato (`estado-{{ estado }}`), así que agregar un estado nuevo en Python no obliga a tocar la hoja de estilos. Los guiones al final de las etiquetas (`-%}`) recortan el espacio en blanco para que la salida no quede llena de líneas vacías.

El mismo mecanismo sirve para llenar un arreglo de objetos en JavaScript. Acá no conviene interpolar a mano: cada valor pasa por `tojson`, que produce un literal válido y escapa lo necesario.

```python
from jinja2 import Environment

paquetes = [
    {"codigo": "P-001", "peso": 2.5},
    {"codigo": "P-002", "peso": 8.0},
]

plantilla = Environment(autoescape=True).from_string(
    """<script>
  const agencia = {{ agencia|tojson }};
  const paquetes = [{% for paquete in paquetes %}
    { codigo: {{ paquete.codigo|tojson }}, peso: {{ paquete.peso|tojson }} },{% endfor %}
  ];
</script>"""
)

print(plantilla.render(agencia="Agencia de envíos", paquetes=paquetes))
```

```text
<script>
  const agencia = "Agencia de env\u00edos";
  const paquetes = [
    { codigo: "P-001", peso: 2.5 },
    { codigo: "P-002", peso: 8.0 },
  ];
</script>
```

La salida muestra dos detalles. Primero, el bucle deja un objeto por línea y la coma final no rompe nada. Segundo, `tojson` escribió `"Agencia de env\u00edos"`: el acento viajó como secuencia de escape, así que el archivo se puede servir en cualquier codificación sin que se corrompa. Del lado del navegador, `agencia` es una cadena normal.

**Una advertencia sobre el escapado.** `autoescape` protege el contexto HTML: convierte `<` en `&lt;` y las comillas en entidades. Dentro de un `<script>`, en cambio, el navegador no lee HTML sino JavaScript, y una entidad HTML no significa nada ahí. Mirá qué pasa con un apellido que trae un apóstrofo:

```python
from jinja2 import Environment

nombre = "O'Brien"

mal = Environment(autoescape=True).from_string(
    "<script>const nombre = {{ nombre }};</script>"
)
bien = Environment(autoescape=True).from_string(
    "<script>const nombre = {{ nombre|tojson }};</script>"
)

print(mal.render(nombre=nombre))
print(bien.render(nombre=nombre))
```

```text
<script>const nombre = O&#39;Brien;</script>
<script>const nombre = "O\u0027Brien";</script>
```

La primera versión escapa con las reglas equivocadas: `O&#39;Brien` no es una cadena de JavaScript, es texto suelto que rompe el script. La segunda usa `tojson` y obtiene `"O\u0027Brien"`, una cadena válida que además no puede cortar la etiqueta. La regla no cambia según el lenguaje de la plantilla: cambia según el contexto donde cae el dato.

**Lo que Jinja2 no toca.** Todo esto vale para el CSS y el JavaScript que están *dentro* de la plantilla. Un archivo `.css` o `.js` servido aparte no pasa por el motor: el servidor lo manda tal cual, con los `{{ }}` intactos. Si necesitás datos de Python en una hoja de estilos, o la escribís en la plantilla, o la generás como una ruta más que devuelve texto con el `Content-Type` correcto.

> **Dato clave:** una plantilla es texto. Jinja2 reemplaza marcadores antes de que el navegador vea nada, así que el mismo mecanismo sirve para HTML, CSS y JavaScript; lo único que cambia es el contexto donde termina cada dato.

La regla completa tiene cuatro partes:

- Todo dato de una persona se escapa al mostrarlo en HTML, y `autoescape=True` lo hace por omisión.
- Todo dato que va dentro de un `<script>` pasa por `tojson`, nunca por una f-string.
- El CSS y el JavaScript escritos en la misma plantilla se arman con marcadores de Jinja2; los archivos `.css` y `.js` servidos aparte no pasan por el motor.
- `|safe` se usa solo con fragmentos que generó tu propio código, y se justifica con un comentario.

> **Importante:** validar en el servidor no reemplaza escapar en la salida, y escapar no reemplaza validar. Son dos defensas distintas: la validación rechaza datos que no deberían entrar; el escapado impide que los datos que entraron se conviertan en código. Una página necesita las dos.

## 18. PHP y los otros caminos

El anexo habló de Python, pero la web se construyó con otros lenguajes, y tarde o temprano vas a cruzar uno de los más influyentes: **PHP**. Vale la pena entender qué es y por qué, durante años, fue la puerta de entrada a la web.

PHP nació en 1994 como una colección de scripts de Rasmus Lerdorf para su página personal y se publicó al año siguiente. La idea era simple: un archivo `.php` mezcla HTML con código entre `<?php ... ?>`, y el servidor ejecuta ese código antes de mandar el resultado. Así se ve el mismo saludo que ya viste en HTML, pero generado:

```php
<?php
$paquetes = [
    ["codigo" => "P-001", "destino" => "Rosario", "peso" => 2.5],
    ["codigo" => "P-002", "destino" => "Córdoba", "peso" => 8.0],
];
?>
<!DOCTYPE html>
<html lang="es">
<body>
  <ul>
    <?php foreach ($paquetes as $paquete): ?>
      <li><?= htmlspecialchars($paquete["codigo"]) ?> —
          <?= htmlspecialchars($paquete["destino"]) ?></li>
    <?php endforeach; ?>
  </ul>
</body>
</html>
```

El `$` marca las variables, `=>` arma pares clave-valor y `htmlspecialchars` es el equivalente a `escape` de Python. La estructura es la misma que viste con Jinja2: un esqueleto HTML con huecos que el servidor completa. La diferencia es que en PHP el código y la etiqueta viven en el mismo archivo, mientras que en el mundo de Python la plantilla y la lógica se separan.

El ejemplo no trae salida porque el foco no es el lenguaje sino la forma: el servidor resuelve la mezcla de etiquetas y código antes de entregar la página, y el navegador recibe HTML limpio, igual que con Jinja2.

Esa separación no es un capricho. Cuando el código de negocio está mezclado con el HTML, cada cambio de diseño obliga a leer lógica y cada cambio de lógica arriesga romper el diseño. Los frameworks de Python —Django, Flask, FastAPI— imponen cierta distancia: la ruta calcula, la plantilla muestra. PHP moderno hace lo mismo con herramientas como Laravel o Twig, pero el lenguaje arrastra la fama de la mezcla original.

| Camino | Lenguaje del servidor | Motor de plantillas típico | Cuándo aparece |
|---|---|---|---|
| Clásico | PHP | PHP mismo, Twig | Hospedaje barato, sitios existentes |
| JavaScript de punta a punta | Node.js | EJS, Pug, React | Aplicaciones con mucho cliente |
| Python con pilas incluidas | Python | Django Templates | Proyectos grandes con reglas claras |
| Python minimalista | Python | Jinja2 | APIs y sitios medianos |
| Python asíncrono | Python | Jinja2 | APIs con muchas conexiones |

El navegador no sabe en qué lenguaje se generó la página. Recibe HTML, CSS y JavaScript, y eso es todo. Por eso podés empezar con HTML estático, pasar a Jinja2 y después a Flask sin reescribir la mitad de lo que corre en el cliente: las tres capas del navegador son las mismas.

> **Dato clave:** aprender un segundo lenguaje de servidor no es empezar de cero. Los conceptos —ruta, pedido, respuesta, plantilla, formulario— son idénticos; solo cambia la sintaxis. Lo que transferís es el modelo, no las palabras clave.

## 19. De este anexo a la Parte XII

Este anexo tuvo dos mitades que ahora se encuentran. La primera fue el navegador: HTML para la estructura, CSS para la presentación, JavaScript para el comportamiento y `fetch` para hablar con el servidor. La segunda fue el servidor: Python que recibe un pedido, prepara los datos y los combina con una plantilla de Jinja2 para devolver HTML.

El recorrido que sigue encaja en ese esquema. En la Parte XII vas a guardar los datos en una base **SQL** y a consultarlos desde Python con **SQLAlchemy**, que es la herramienta que traduce objetos a tablas y vuelta. Con eso, el catálogo deja de vivir en una lista y pasa a vivir en una base. Después vas a exponerlo con **Flask** o **FastAPI**: el framework recibe el pedido, consulta la base, arma el contexto y renderiza la plantilla. La línea que conecta todo es la misma que ya escribiste a mano:

```text
pedido HTTP → ruta de Python → consulta a la base → contexto → plantilla Jinja2 → HTML → navegador
```

Cada flecha de esa línea ya la viste funcionar por separado. Lo que falta es el pegamento, y ese pegamento es el framework. Flask, en particular, usa Jinja2 tal cual: el `Environment` que configuraste en la sección 15 es, en esencia, el que Flask crea por vos.

Hay una pieza que este anexo no cubre y que va a aparecer más adelante: **HTMX**, una biblioteca que permite actualizar partes de la página desde el servidor sin escribir JavaScript a mano. No hace falta ahora; conviene tenerla presente como el siguiente escalón cuando el `fetch` manual empiece a repetirse.

> **Dato clave:** no necesitás saber todo lo que corre en el cliente para construir una aplicación útil. Con HTML semántico, un poco de CSS, un formulario y una plantilla, ya podés poner tus datos de Python frente a una persona. El resto se agrega cuando el problema lo pide.

## 20. Resumen

Recorriste tres capas y un puente. HTML describe la estructura con elementos anidados y etiquetas semánticas; CSS decide cómo se ve, con selectores, cascada, modelo de cajas y disposiciones modernas; JavaScript agrega comportamiento, con objetos, clases, promesas y el DOM. Del lado del servidor, Python recibe pedidos HTTP, prepara los datos y los combina con Jinja2, que escapa por omisión, permite heredar plantillas para no repetir el esqueleto y también arma el CSS y el JavaScript que dependen de esos datos.

La idea que sostiene todo es la separación de responsabilidades. Estructura, presentación y comportamiento viven en archivos distintos y se conectan por contratos: el `Content-Type` de una respuesta, el `name` de un campo de formulario, el `id` de un elemento del DOM, el nombre de un bloque de plantilla. Cuando algo falla, casi siempre falló uno de esos contratos, no la herramienta.

Y la idea que sostiene la seguridad es la desconfianza sistemática. Todo dato que viene de afuera se valida al entrar y se escapa al salir. `fetch` no lanza error en un `404`, `innerHTML` interpreta lo que `textContent` muestra, `|safe` desactiva la defensa. Ninguna de esas trampas se arregla memorizando; se arreglan entendiendo de dónde viene cada dato.

Checklist para cuando armes tu primera página:

- [ ] El documento tiene `<!DOCTYPE html>`, `lang`, `charset` y `viewport`.
- [ ] Los títulos respetan la jerarquía y no saltean niveles.
- [ ] Cada control de formulario tiene su `label` y su `name`.
- [ ] Los datos sensibles viajan por `POST` y por HTTPS, nunca por `GET`.
- [ ] El CSS está en un archivo aparte y usa `box-sizing: border-box`.
- [ ] La disposición se adapta con Flexbox, Grid o una consulta de medios.
- [ ] Las comparaciones de JavaScript usan `===` y los datos del usuario van por `textContent`.
- [ ] `fetch` revisa `response.ok` antes de leer el cuerpo.
- [ ] La plantilla hereda de una base y no repite el esqueleto.
- [ ] `autoescape` está activo y `tojson` se usa dentro de `<script>`.
- [ ] El CSS y el JavaScript que necesitan datos de Python están en la plantilla, no en archivos aparte.

> **Dato clave:** la web no es un lenguaje más para memorizar, sino un conjunto de contratos entre programas que no se conocen. Entender esos contratos —qué pide el navegador, qué promete el servidor, qué significa cada código de estado— vale más que recordar la propiedad exacta de CSS, porque las propiedades se buscan y los contratos se razonan.

## 21. Ejercicios

### Ejercicio 1: Una página semántica

Armá el HTML de una página de seguimiento de un envío. Debe tener un `header` con el nombre de la agencia, un `main` con un `h1` que diga el código del paquete, una lista con el destino y el peso, y un `footer` con el año. No uses `<div>` para nada.

**Verificación:** el documento valida, usa al menos cuatro etiquetas semánticas distintas y no tiene ningún `<div>`.

### Ejercicio 2: Grilla de tarjetas

Escribí el CSS de un contenedor `.catalogo` que muestre tarjetas de al menos 240 píxeles, en tantas columnas como entren, con 1 rem de separación. Cada `.tarjeta` debe tener padding, borde redondeado y sombra. Definí el color principal como variable CSS.

**Verificación:** en una pantalla ancha se ven tres o más columnas; en un celular, una sola. Cambiar la variable cambia el color de todas las tarjetas.

### Ejercicio 3: Filtrar y sumar

Dado un arreglo de paquetes, escribí una función que devuelva los códigos de los paquetes que pesan más de 2 kg y otra que devuelva el peso total. Resolvelo con `filter` y `reduce`, sin bucles `for`.

**Verificación:** con tres paquetes de 2.5, 8 y 1.2 kg, la primera devuelve `["P-001", "P-002"]` y la segunda `11.7`.

### Ejercicio 4: Esperar sin bloquear

Escribí una función `cargarTodo(urls)` que reciba una lista de URLs, pida todas en paralelo con `fetch` y devuelva un arreglo con los resultados en el mismo orden. Si una falla, el arreglo debe incluir el error en esa posición en lugar de cortar todo.

**Verificación:** con dos URLs válidas y una inválida, el arreglo tiene tres elementos: dos respuestas y un error. El tiempo total es cercano al de la más lenta, no a la suma.

### Ejercicio 5: Heredar una plantilla

Escribí una plantilla base con bloques `titulo` y `contenido`, y una plantilla hija que muestre una tabla de paquetes. Renderizala con `DictLoader` y comprobá que el encabezado y el pie de la base aparecen en la salida.

**Verificación:** la salida contiene el `<!DOCTYPE html>` de la base, la tabla de la hija y el pie con el nombre de la agencia.

### Ejercicio 6: Leer un formulario en Python

Simulá lo que hace un servidor al recibir un formulario `POST`: tomá el cuerpo `nombre=Ana+Pérez&peso_kg=2.5&bultos=3`, interpretalo con `parse_qs` y convertí `peso_kg` y `bultos` a número. Imprimí un diccionario con los valores ya tipados.

**Verificación:** la salida es `{'nombre': 'Ana Pérez', 'peso_kg': 2.5, 'bultos': 3}`, con números donde corresponde.

Las soluciones están a continuación, cada una con la salida que deberías obtener.

### Soluciones

#### Respuesta 1

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Seguimiento — Agencia de envíos</title>
</head>
<body>
  <header>
    <p>Agencia de envíos</p>
  </header>
  <main>
    <h1>Paquete P-001</h1>
    <ul>
      <li>Destino: Rosario</li>
      <li>Peso: 2,5 kg</li>
    </ul>
  </main>
  <footer>
    <p>2026</p>
  </footer>
</body>
</html>
```

#### Respuesta 2

```css
:root {
  --color-primario: #0b5d4b;
}

.catalogo {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 1rem;
}

.tarjeta {
  padding: 1rem;
  border: 1px solid #d5dbe1;
  border-radius: 0.5rem;
  box-shadow: 0 1px 2px rgb(0 0 0 / 10%);
  border-top: 4px solid var(--color-primario);
}
```

#### Respuesta 3

```js
const paquetes = [
  { codigo: "P-001", peso: 2.5 },
  { codigo: "P-002", peso: 8 },
  { codigo: "P-003", peso: 1.2 },
];

const pesados = paquetes
  .filter((paquete) => paquete.peso > 2)
  .map((paquete) => paquete.codigo);

const total = paquetes.reduce((suma, paquete) => suma + paquete.peso, 0);

console.log(pesados);
console.log(total);
```

```text
[ 'P-001', 'P-002' ]
11.7
```

#### Respuesta 4

```js
async function cargarTodo(urls) {
  const respuestas = await Promise.allSettled(urls.map((url) => fetch(url)));
  return Promise.all(
    respuestas.map(async (resultado) => {
      if (resultado.status === "rejected") return resultado.reason;
      const respuesta = resultado.value;
      if (!respuesta.ok) return new Error(`HTTP ${respuesta.status}`);
      return respuesta.json();
    })
  );
}
```

#### Respuesta 5

```python
from jinja2 import DictLoader, Environment

plantillas = {
    "base.html": """<!DOCTYPE html>
<html lang="es">
<body>
  <header><h1>{% block titulo %}Agencia{% endblock %}</h1></header>
  <main>{% block contenido %}{% endblock %}</main>
  <footer>© Agencia de envíos</footer>
</body>
</html>""",
    "paquetes.html": """{% extends "base.html" %}
{% block titulo %}Paquetes{% endblock %}
{% block contenido %}
  <table>
    <tr><th>Código</th><th>Destino</th></tr>
{% for paquete in paquetes -%}
    <tr><td>{{ paquete.codigo }}</td><td>{{ paquete.destino }}</td></tr>
{% endfor -%}
  </table>
{% endblock %}""",
}

entorno = Environment(loader=DictLoader(plantillas), autoescape=True)
print(entorno.get_template("paquetes.html").render(paquetes=[
    {"codigo": "P-001", "destino": "Rosario"},
    {"codigo": "P-002", "destino": "Córdoba"},
]))
```

```text
<!DOCTYPE html>
<html lang="es">
<body>
  <header><h1>Paquetes</h1></header>
  <main>
  <table>
    <tr><th>Código</th><th>Destino</th></tr>
<tr><td>P-001</td><td>Rosario</td></tr>
<tr><td>P-002</td><td>Córdoba</td></tr>
</table>
</main>
  <footer>© Agencia de envíos</footer>
</body>
</html>
```

#### Respuesta 6

```python
from urllib.parse import parse_qs

cuerpo = "nombre=Ana+P%C3%A9rez&peso_kg=2.5&bultos=3"
datos = {clave: valores[0] for clave, valores in parse_qs(cuerpo).items()}
datos["peso_kg"] = float(datos["peso_kg"])
datos["bultos"] = int(datos["bultos"])

print(datos)
```

```text
{'nombre': 'Ana Pérez', 'peso_kg': 2.5, 'bultos': 3}
```
