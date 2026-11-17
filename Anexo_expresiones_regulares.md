# Anexo — Expresiones regulares: encontrar estructura dentro del texto

Hasta acá, cuando necesitabas buscar un dato en una cadena, conocías dos herramientas: comparar texto literal y recorrer carácter por carácter. Las dos siguen siendo útiles. Pero los datos reales rara vez se presentan exactamente como los esperabas: un teléfono tiene guiones o espacios, una fecha aparece en distintos formatos, un log mezcla hora, nivel y mensaje, y un CSV trae texto que hay que limpiar antes de usar.

Una **expresión regular**, o *regex*, es una forma de describir un patrón de texto. No pregunta «¿esta cadena es igual a esta otra?», sino «¿dentro de esta cadena hay una secuencia que cumple estas reglas?». En Python las expresiones regulares viven en el módulo estándar `re`: no hay que instalar nada.

Este capítulo conecta con varios temas anteriores. Del capítulo 3 recuperamos la diferencia entre `str` y `bytes`: una regex de `re` trabaja con texto (`str`). Del capítulo 27 recuperamos los archivos y su codificación: al buscar en un archivo primero hay que leerlo correctamente. Y de los capítulos de funciones y manejo de errores recuperamos dos hábitos de oficio: encapsular una tarea en una función y contemplar el caso en que no haya coincidencia.

La promesa del capítulo es concreta: al terminar vas a poder **buscar**, **extraer**, **validar con cuidado** y **transformar** texto, y también vas a saber cuándo una expresión regular no es la herramienta adecuada.

## 1. Primer patrón: del texto a la coincidencia

Empezamos por una búsqueda literal. `re.search()` recorre el texto y devuelve la primera coincidencia; si no encuentra ninguna, devuelve `None`.

```python
import re

texto = "El curso de Python empieza el lunes."
coincidencia = re.search(r"Python", texto)

if coincidencia:
    print(coincidencia.group())
    print(coincidencia.span())
    print(coincidencia.start(), coincidencia.end())
```

`group()` devuelve el texto encontrado. `span()` devuelve el par `(inicio, fin)`, con el final excluido, igual que los cortes de una secuencia de Python. Si `coincidencia` vale `None`, no hay objeto sobre el que llamar `group()`, por eso conviene comprobar el resultado antes.

Una cadena literal también puede ser un patrón. La diferencia aparece cuando usamos **metacaracteres**: símbolos que tienen un significado especial para el motor regex. Estos son algunos de los más comunes:

```text
.  ^  $  *  +  ?  { }  [ ]  \  |  ( )
```

Si necesitás buscar uno de esos símbolos literalmente, hay que escaparlo en la regex. Por ejemplo, `r"\+"` encuentra el signo `+`, y `r"\."` encuentra un punto. Más adelante vamos a ver cómo hacerlo con `re.escape()` cuando el texto de búsqueda viene de una variable.

> **Idea clave:** una regex describe una forma posible. No garantiza que un dato exista, sea verdadero o cumpla reglas de negocio.

## 2. La doble capa de las barras invertidas

En Python una barra invertida también inicia escapes de cadena. Por ejemplo, `"\n"` representa un salto de línea. Las regex, a su vez, usan secuencias como `\d` para representar un dígito. Para que Python no intente interpretar esas barras primero, se acostumbra escribir patrones como **cadenas crudas**:

```python
patron = r"\d{4}-\d{2}-\d{2}"
```

El prefijo `r` no es una sintaxis de regex: le pide a Python que conserve las barras invertidas de la cadena. El patrón que recibe `re` sigue siendo `\d{4}-\d{2}-\d{2}`.

También se puede escribir una cadena normal duplicando las barras (`"\\d+"`), pero es más difícil de leer y más fácil de equivocarse. En patrones regulares, usá `r"..."` como regla general.

## 3. Clases de caracteres

Una **clase** coincide con un carácter de un conjunto. Los corchetes significan «uno de estos», no «la palabra completa».

```python
import re

texto = "pato gato pato"
print(re.findall(r"[pg]ato", texto))
```

El resultado contiene las palabras que empiezan con `p` o `g` y terminan en `ato`. Se pueden escribir rangos: `[0-9]`, `[a-z]` o `[A-F]`. Dentro de una clase, el guion indica un rango si está entre dos extremos; para buscar un guion literal, ubicalo al principio o al final, o escapalo.

<center>

| Secuencia | Significado habitual |
|---|---|
| `[aeiou]` | Una vocal minúscula de esa lista |
| `[A-Z]` | Una letra ASCII mayúscula |
| `[0-9]` | Un dígito ASCII |
| `[^0-9]` | Un carácter que no sea dígito; `^` niega la clase si aparece primero |
| `\d` | Un dígito Unicode por defecto |
| `\D` | Un carácter que no sea dígito |
| `\w` | Un carácter de palabra: letras, dígitos o guion bajo; en Unicode incluye más letras |
| `\W` | Un carácter que no sea de palabra |
| `\s` | Un espacio en blanco, tabulación o salto de línea |
| `\S` | Un carácter que no sea espacio en blanco |

</center>

`\w` no significa «una letra»: también puede incluir números y `_`. Y `\d` no siempre se limita a los dígitos ASCII `0` a `9`. Si el formato de entrada exige ASCII estricto, usá `[0-9]` o la bandera `re.ASCII`.

El punto `.` coincide con cualquier carácter salvo el salto de línea, a menos que se active `re.DOTALL`. Por eso un patrón como `r"a.c"` encuentra `abc`, `a-c` y `a7c`, pero no cruza una línea nueva por defecto.

## 4. Cuantificadores: cuántas veces

Un cuantificador modifica el elemento que tiene inmediatamente a su izquierda.

<center>

| Cuantificador | Significado | Ejemplo |
|---|---|---|
| `*` | Cero o más | `r"ab*c"` coincide con `ac`, `abc`, `abbc` |
| `+` | Una o más | `r"ab+c"` coincide con `abc`, pero no con `ac` |
| `?` | Cero o una | `r"colou?r"` coincide con `color` y `colour` |
| `{3}` | Exactamente 3 | `r"\d{3}"` |
| `{2,5}` | Entre 2 y 5 | `r"\w{2,5}"` |
| `{2,}` | Al menos 2 | `r"a{2,}"` |

</center>

Una comparación ayuda a ver qué parte modifica el cuantificador:

```python
import re

texto = "A A1 A12 A123 A1234"
print(re.findall(r"A\d*", texto))
print(re.findall(r"A\d+", texto))
print(re.findall(r"A\d{2,3}", texto))
```

Sin otro modificador, los cuantificadores suelen ser **codiciosos**: intentan tomar tanto texto como les permita el patrón. Agregar `?` los vuelve **perezosos**: intentan tomar lo mínimo necesario.

```python
texto = "<uno><dos>"
print(re.findall(r"<.*>", texto))
print(re.findall(r"<.*?>", texto))
```

El primer patrón puede abarcar desde el primer `<` hasta el último `>`. El segundo produce cada fragmento entre pares de delimitadores. La forma perezosa no es siempre «mejor»: es una decisión sobre cuánto texto debe abarcar el patrón. Siempre probá con entradas que tengan más de una coincidencia posible.

## 5. Posiciones y límites

Las **anclas** describen una posición; no consumen un carácter.

<center>

| Ancla | Significado |
|---|---|
| `^` | Inicio del texto; con `re.MULTILINE`, inicio de cada línea |
| `$` | Final del texto; con `re.MULTILINE`, final de cada línea |
| `\A` | Inicio del texto, sin el comportamiento por línea de `^` |
| `\Z` | Final del texto |
| `\b` | Límite entre un carácter de palabra y uno que no lo es |

</center>

Por ejemplo, `r"^ERROR"` busca un texto que empiece con `ERROR`. Sin la bandera `re.MULTILINE`, no vuelve a probar el inicio después de un salto de línea.

El límite `\b` sirve para no confundir una palabra con una parte de otra:

```python
import re

texto = "Python y MicroPython"
print(re.findall(r"Python", texto))
print(re.findall(r"\bPython\b", texto))
```

No interpretes `\b` como una regla lingüística universal. Se calcula a partir de la definición de carácter de palabra de la regex, que incluye letras, dígitos y `_`.

## 6. Alternativas y grupos

La barra vertical `|` expresa una alternativa. Los paréntesis limitan el alcance de esa alternativa:

```python
import re

texto = "Quiero te o café. Prefiero té frío."
print(re.findall(r"(?:té|café)", texto, flags=re.IGNORECASE))
```

`(?:...)` es un **grupo sin captura**: sirve para agrupar, pero no agrega un resultado capturado. Usá `(...)` cuando quieras recuperar una parte de la coincidencia.

```python
texto = "Pedidos A-204 y B-917"
patron = r"([A-Z])-(\d{3})"

for codigo in re.finditer(patron, texto):
    print(codigo.group(0))
    print(codigo.group(1), codigo.group(2))
    print(codigo.groups())
```

El grupo `0` siempre es la coincidencia completa. Los grupos `1`, `2`, etcétera, son las capturas en orden. Para patrones más largos, los **grupos con nombre** evitan tener que recordar números:

```python
patron = re.compile(
    r"(?P<letra>[A-Z])-(?P<numero>\d{3})"
)
coincidencia = patron.search("Pedido B-917")

if coincidencia:
    print(coincidencia.groupdict())
    print(coincidencia.group("numero"))
```

Los nombres se escriben con `(?P<nombre>...)`. También se pueden usar en una referencia posterior: `(?P=nombre)` exige que vuelva a aparecer el texto capturado por ese grupo. Por ejemplo, `r"(?P<palabra>\w+)\s+(?P=palabra)"` encuentra palabras consecutivas repetidas.

## 7. Elegir la función correcta de `re`

Las funciones de `re` no son intercambiables. Esta tabla es la brújula:

<center>

| Función | Busca dónde | Qué devuelve |
|---|---|---|
| `re.search(patron, texto)` | En cualquier posición | Primer objeto `Match` o `None` |
| `re.match(patron, texto)` | Solo desde el principio | Objeto `Match` o `None` |
| `re.fullmatch(patron, texto)` | Debe cubrir todo el texto | Objeto `Match` o `None` |
| `re.findall(patron, texto)` | En todo el texto | Lista de coincidencias |
| `re.finditer(patron, texto)` | En todo el texto | Iterador de objetos `Match` |
| `re.sub(patron, reemplazo, texto)` | En todo el texto | Texto con reemplazos |
| `re.subn(patron, reemplazo, texto)` | En todo el texto | Tupla `(texto, cantidad)` |
| `re.split(patron, texto)` | Donde coincide el patrón | Lista de fragmentos |
| `re.compile(patron)` | Prepara un patrón | Objeto reutilizable con esos métodos |

</center>

```python
import re

texto = "Orden A-120 y orden B-305"
patron = r"[A-Z]-\d{3}"

print(re.search(patron, texto).group())
print(re.match(patron, texto))
print(re.fullmatch(patron, "A-120"))
print(re.findall(patron, texto))
print([m.span() for m in re.finditer(patron, texto)])
```

El resultado de `re.match()` es `None` porque la cadena empieza con `Orden`, no con el código. A `match` se le pasan primero el patrón y después el texto: `re.match(patron, texto)`.

### Una precaución sobre `findall`

El resultado de `findall` cambia según cuántos grupos de captura haya:

```python
import re

texto = "12/05 y 24/11"
print(re.findall(r"\d{2}/\d{2}", texto))
print(re.findall(r"(\d{2})/(\d{2})", texto))
```

Sin grupos devuelve cadenas completas; con dos grupos devuelve tuplas. Si necesitás objetos `Match`, posiciones o capturas con nombre, preferí `finditer()`.

## 8. Banderas: ajustar cómo se interpreta el patrón

Las banderas se pasan con `flags=` y modifican el comportamiento de la búsqueda.

<center>

| Bandera | Efecto |
|---|---|
| `re.IGNORECASE` o `re.I` | No distingue mayúsculas y minúsculas |
| `re.MULTILINE` o `re.M` | `^` y `$` también funcionan en límites de cada línea |
| `re.DOTALL` o `re.S` | El punto `.` también coincide con saltos de línea |
| `re.VERBOSE` o `re.X` | Permite escribir patrones en varias líneas con espacios y comentarios |
| `re.ASCII` o `re.A` | Hace que `\w`, `\d`, `\s` y límites relacionados usen semántica ASCII |

</center>

```python
import re

texto = "inicio\nERROR: disco lleno\nfin"
patron_linea = r"^ERROR:.*$"
print(re.findall(patron_linea, texto, flags=re.MULTILINE))

patron_legible = re.compile(
    r"""
    (?P<codigo> [A-Z]{2} )   # dos letras de categoría
    -
    (?P<numero> \d{4} )     # cuatro dígitos
    """,
    flags=re.VERBOSE,
)
print(patron_legible.fullmatch("AB-2048").groupdict())
```

Con `re.VERBOSE`, los espacios de formato se ignoran, salvo dentro de una clase (`[...]`) o si se escapan. Los comentarios con `#` facilitan mantener patrones, pero para buscar un `#` literal hay que escaparlo o ponerlo dentro de una clase.

## 9. Extraer y transformar

Una regex también puede servir para cambiar texto. `re.sub()` reemplaza cada coincidencia; los grupos capturados se pueden reordenar con `\g<1>` o `\g<nombre>`.

```python
import re

fecha = "27/09/2026"
patron_fecha = r"(?P<dia>\d{2})/(?P<mes>\d{2})/(?P<anio>\d{4})"
fecha_iso = re.sub(patron_fecha, r"\g<anio>-\g<mes>-\g<dia>", fecha)
print(fecha_iso)

texto, cantidad = re.subn(r"\s+", " ", "  muchas   separaciones\n")
print(repr(texto), cantidad)
```

`re.split()` usa una coincidencia como separador. Si el separador tiene grupos de captura, esos grupos pueden aparecer intercalados en la lista devuelta; si no los necesitás, usa un grupo no capturante o un patrón sin paréntesis.

```python
import re

registro = "ana@example.com; luis@example.org, mora@example.net"
correos = re.split(r"[,;]\s*", registro)
print(correos)
```

Para una transformación especial, `re.sub()` acepta una función como reemplazo. Es útil si el nuevo texto depende de la coincidencia, pero si alcanza con una cadena y grupos con nombre, preferí la versión más simple.

## 10. Patrones prácticos y límites de validación

### Teléfono con un formato fijo

```python
import re

patron_telefono = re.compile(r"\d{3}-\d{3}-\d{4}")
for valor in ["555-123-4567", "55-123-4567", "555-123-45678"]:
    print(valor, bool(patron_telefono.fullmatch(valor)))
```

El patrón impone el formato `XXX-XXX-XXXX`, no comprueba que el número esté asignado. Si necesitás admitir varios formatos de teléfono y normalizarlos por país, usá una biblioteca especializada y definí antes qué países soporta el sistema.

### Fecha: forma no es calendario

`r"\d{4}-\d{2}-\d{2}"` reconoce una **forma** como `2026-09-27`, pero también podría reconocer `2026-99-88`. Una regex ve cantidades de dígitos y separadores; no conoce las reglas del calendario.

```python
import re
from datetime import date

patron_fecha_iso = re.compile(r"\d{4}-\d{2}-\d{2}")

def es_fecha_iso(valor):
    if not patron_fecha_iso.fullmatch(valor):
        return False
    try:
        date.fromisoformat(valor)
    except ValueError:
        return False
    return True

for valor in ["2024-02-29", "2025-02-29", "2026-13-01", "2026-09-27"]:
    print(valor, es_fecha_iso(valor))
```

Primero verificamos la forma; luego delegamos la regla calendárica a una función que ya la conoce. Este principio se repite: **regex para la estructura local, código especializado para las reglas semánticas**.

### Correo electrónico: una aproximación, no una certificación

Este patrón es útil en ejemplos y filtros simples:

```python
import re

patron_email_simple = re.compile(
    r"[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}"
)
print(bool(patron_email_simple.fullmatch("ana+curso@example.com")))
```

No implementa todas las formas permitidas por los estándares de correo, no comprueba que el dominio exista y no demuestra que alguien controle esa dirección. En un formulario real, una estrategia más confiable es validar una forma razonable y después enviar un mensaje de confirmación.

### URL y otros formatos complejos

Una regex puede ayudar a localizar algo que **parece** una URL, pero no es un analizador completo de URL ni comprueba que el destino exista. Para interpretar componentes de una URL en Python, usá `urllib.parse`. Para JSON, HTML o código fuente, usá un parser de ese formato, no una regex que intente cubrir todos los casos posibles.

## 11. Limpiar texto sin perder información

Para colapsar espacios repetidos:

```python
import re

texto = "  Ana\tLópez   envió\nuna consulta.  "
limpio = re.sub(r"\s+", " ", texto).strip()
print(limpio)
```

`\s+` encuentra uno o más espacios, tabulaciones o saltos de línea. Si los espacios son significativos —por ejemplo, en código, contraseñas o texto monoespaciado— esa normalización puede cambiar el significado; limpiar no es siempre sinónimo de mejorar.

Las regex no eliminan automáticamente acentos ni normalizan Unicode. Si una comparación necesita tratar formas Unicode equivalentes, se puede normalizar con `unicodedata.normalize`; quitar marcas diacríticas es otra decisión, porque `ñ` y `n` no son intercambiables en todos los textos.

```python
import unicodedata

texto = "café"
normalizado = unicodedata.normalize("NFC", texto)
print(normalizado)
```

## 12. Leer archivos y buscar registros

Como vimos en el capítulo 27, la regex trabaja con cadenas de texto. Primero abrí el archivo indicando su codificación; después buscá sobre el contenido:

```python
from pathlib import Path
import re

ruta = Path("datos") / "servidor.log"
if ruta.exists():
    registros = ruta.read_text(encoding="utf-8")
    patron_error = re.compile(
        r"^(?P<fecha>\d{4}-\d{2}-\d{2}) "
        r"(?P<nivel>ERROR|WARN) "
        r"(?P<mensaje>.*)$",
        flags=re.MULTILINE,
    )
    for coincidencia in patron_error.finditer(registros):
        print(coincidencia.groupdict())
else:
    print(f"No existe el archivo de ejemplo: {ruta}")
```

La condición evita que una demostración falle si no descargaste el archivo de ejemplo. En un programa de producción, decidí explícitamente si un archivo ausente es un error, un caso vacío o una tarea que debe omitirse.

## 13. Patrones reutilizables y entradas literales

`re.compile()` conviene cuando el mismo patrón se va a usar varias veces, o cuando querés separar su definición de la lógica del programa:

```python
import re

codigo = re.compile(r"[A-Z]{2}-\d{4}")

for valor in ["AB-2048", "ab-2048", "ABC-2048"]:
    print(valor, bool(codigo.fullmatch(valor)))
```

`re.escape()` hace que un texto variable se trate como literal, incluso si contiene puntos, paréntesis u otros metacaracteres:

```python
import re

busqueda_del_usuario = "precio (final) + IVA"
patron_literal = re.compile(re.escape(busqueda_del_usuario), re.IGNORECASE)
texto = "El PRECIO (FINAL) + IVA se calcula al pagar."
print(patron_literal.search(texto).group())
```

Sin `re.escape()`, una entrada de usuario como `a.b` se interpretaría como patrón y el punto coincidiría con cualquier carácter. Si el usuario debe escribir un fragmento literal, escapalo antes de componer una regex.

## 14. Regex en columnas de `pandas`

Las operaciones de texto de pandas aplican patrones a toda una columna. `extract()` necesita al menos un grupo de captura; `contains()` busca en cualquier parte de cada valor y `fullmatch()` sirve para verificar la cadena completa.

```python
import pandas as pd

contactos = pd.Series([
    "Ana: ana@example.com",
    "Luis: luis+ventas@correo.org",
    "Mora: correo pendiente",
], name="contacto")

patron_email = r"([A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,})"
print(contactos.str.extract(patron_email, expand=False))
print(contactos.str.contains(patron_email, regex=True, na=False))
```

Para buscar un formato fijo en una cadena completa:

```python
codigos = pd.Series(["AB-2048", "AB-20", " texto AB-2048"], dtype="string")
print(codigos.str.fullmatch(r"[A-Z]{2}-\d{4}", na=False))
```

Si el patrón de `contains` tiene capturas que no necesitás, pandas puede advertirlo. En ese caso cambiá `( ... )` por `(?: ... )` o usá una versión sin grupos. Para varias ocurrencias por fila, investigá `Series.str.extractall()`.

## 15. Errores comunes y cómo evitarlos

1. **Confundir las cadenas de Python con el patrón.** Usá `r"\d+"`; una regex vive dentro de una cadena.
2. **Usar `match` para buscar en cualquier lugar.** `match` empieza desde el inicio; `search` recorre el texto; `fullmatch` exige la cadena completa.
3. **Olvidar que `findall` cambia con los grupos.** Probá el resultado con cero, uno y dos grupos antes de usarlo.
4. **Validar fechas solo con dígitos.** Comprobá la forma con regex y el calendario con `date.fromisoformat` o `datetime.strptime`.
5. **Creer que encontrar un correo o una URL prueba que exista.** La regex solo compara caracteres.
6. **Dejar un cuantificador codicioso sin probar el caso límite.** Usá una entrada con varias parejas de delimitadores y observá qué abarca.
7. **Escribir un patrón imposible de mantener.** Para patrones largos, separá nombres en variables, compilá y considerá `re.VERBOSE`.
8. **Aplicar regex a un formato con gramática anidada.** JSON, HTML y código necesitan parsers apropiados.

Cuando un patrón complejo no compila, Python lanza `re.error`. Mantené el patrón cerca del código que lo usa y agregá pruebas con casos positivos, negativos y fronterizos.

## 16. Práctica

Intentá resolver cada consigna antes de mirar el ejemplo. Anotá también un caso que debería coincidir y uno que no.

1. Extraé todos los códigos `AB-1234` de una frase, donde hay dos letras mayúsculas y cuatro dígitos.
2. Comprobá que una cadena completa sea un identificador: debe empezar con letra o `_`, y después admite letras, números y `_`.
3. Convertí espacios repetidos, tabulaciones y saltos de línea en un solo espacio.
4. Extraé día, mes y año de `27/09/2026` con grupos con nombre.
5. Buscá palabras consecutivas repetidas, como `muy muy` o `dato dato`.
6. Separá una lista de etiquetas delimitadas por coma o punto y coma, admitiendo espacios alrededor.

### Soluciones

```python
import re

# 1. Buscar códigos en una frase.
codigos = re.findall(r"\b[A-Z]{2}-\d{4}\b", "AB-1234 y ZZ-0007")
print(codigos)

# 2. Validar el identificador completo.
patron_identificador = re.compile(r"[A-Za-z_]\w*")
print(bool(patron_identificador.fullmatch("_dato7")))
print(bool(patron_identificador.fullmatch("7dato")))

# 3. Normalizar espacios.
print(re.sub(r"\s+", " ", "  hola\t\nmundo  ").strip())

# 4. Capturar componentes de la fecha.
fecha = re.fullmatch(
    r"(?P<dia>\d{2})/(?P<mes>\d{2})/(?P<anio>\d{4})",
    "27/09/2026",
)
print(fecha.groupdict())

# 5. Detectar palabras consecutivas repetidas.
print(re.findall(r"\b(?P<palabra>\w+)\s+(?P=palabra)\b", "muy muy bien"))

# 6. Separar etiquetas.
print(re.split(r"\s*[,;]\s*", "regex, Python ; datos"))
```

## 17. Hoja de referencia rápida

<center>

| Necesidad | Herramienta |
|---|---|
| Buscar primera coincidencia en el texto | `re.search(patron, texto)` |
| Comprobar desde el principio | `re.match(patron, texto)` |
| Validar la cadena completa | `re.fullmatch(patron, texto)` |
| Obtener todas las coincidencias | `re.findall(...)` o `re.finditer(...)` |
| Extraer campos nombrados | `(?P<nombre>...)` y `match.groupdict()` |
| Reemplazar | `re.sub(patron, reemplazo, texto)` |
| Separar | `re.split(patron, texto)` |
| Ignorar mayúsculas/minúsculas | `flags=re.IGNORECASE` |
| Aplicar anclas por línea | `flags=re.MULTILINE` |
| Hacer el punto cruzar líneas | `flags=re.DOTALL` |
| Mantener un patrón reutilizable | `re.compile(patron)` |
| Buscar una entrada literal | `re.escape(texto)` |
| Leer antes de buscar en un archivo | `Path.read_text(encoding="utf-8")` |

</center>

Una buena regex no es la más corta. Es la que expresa claramente una regla que sí corresponde a texto, tiene ejemplos de prueba y deja las reglas semánticas a la herramienta adecuada. Con ese criterio podés leer datos con menos improvisación y, sobre todo, escribir patrones que otra persona pueda mantener.

## 18. Patrones aplicados

Esta sección reúne ejemplos prácticos para aplicar lo que viste. Cada uno parte de un caso concreto y muestra cómo elegir la función o las banderas más adecuadas para ese objetivo.

### 18.1 Decimales: `match`, `search` y grupos

Fijate en este texto con números decimales: `match` no encuentra el primero porque la cadena empieza con una letra; `search` busca en cualquier lugar; `finditer` permite recorrer cada coincidencia y leer sus grupos.

```python
import re

texto = "a 3.14 hola aca voy 12.56"
patron = re.compile(r"(?P<entero>\d+)\.(?P<decimal>\d+)\b")

print(re.match(patron, texto))
print(re.search(patron, texto).groupdict())
for coincidencia in patron.finditer(texto):
    print(coincidencia.group(), coincidencia.span())
```

El punto decimal está escapado como `\.`. Sin la barra, `.` coincidiría con cualquier carácter salvo un salto de línea.

### 18.2 Correos y teléfonos en una sola pasada

La alternancia combina formatos de correo y teléfono. Los grupos con nombre permiten identificar de qué rama vino cada coincidencia.

```python
import re

datos = """Consultas: 4904-1859 / 15-6050-1859 / 11-4828-7186
Mail: graduadosfiuba@gmail.com
WhatsApp: 11 6050 1859"""

correo = r"[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}"
telefono = r"(?:\d{2,5}[\s-]\d{3,4}[\s-]\d{4}|\d{4}[\s-]\d{4})"
patron = re.compile(rf"(?P<correo>{correo})|(?P<telefono>{telefono})")

for coincidencia in patron.finditer(datos):
    tipo = "correo" if coincidencia.group("correo") else "teléfono"
    print(tipo, coincidencia.group())
```

Este patrón sirve para extraer esos formatos en este ejemplo; no pretende cubrir todos los casos posibles de correos o teléfonos.

### 18.3 Fechas: buscar y reordenar

Los grupos con nombre hacen visible qué parte de la fecha se está moviendo. La referencia `(?P=separador)` exige que ambos separadores sean iguales dentro de la misma fecha.

```python
import re

texto = "2012/01/12; 1997.04.02; 1815-07-26; 2020-09/10"
patron = re.compile(
    r"\b(?P<anio>\d{4})(?P<separador>[-/.])"
    r"(?P<mes>\d{2})(?P=separador)(?P<dia>\d{2})\b"
)
print([m.group() for m in patron.finditer(texto)])

fecha = "27/09/2026"
patron_dmy = r"(?P<dia>\d{2})/(?P<mes>\d{2})/(?P<anio>\d{4})"
print(re.sub(patron_dmy, r"\g<anio>-\g<mes>-\g<dia>", fecha))
```

La regex reconoce la forma, no comprueba el calendario. Para decidir si `29/02` existe en un año determinado, conviene convertir la captura con `datetime.strptime` y manejar `ValueError`.

### 18.4 Espacios y Unicode

`strip()` recorta los extremos; `re.sub(r"\s+", " ", texto)` colapsa secuencias de espacios, tabulaciones y saltos de línea. Fijate que esas decisiones son distintas: eliminar todos los espacios también uniría palabras.

```python
import re
import unicodedata

texto = "  Pýtĥón\t\f es genial\r que\r bueno    es aprender  "
limpio = re.sub(r"\s+", " ", texto).strip()
print(ascii(limpio))

def quitar_marcas_diacriticas(texto):
    normalizado = unicodedata.normalize("NFD", texto)
    return "".join(
        caracter for caracter in normalizado
        if not unicodedata.combining(caracter)
    )

print(quitar_marcas_diacriticas("Pýtĥón"))
print(quitar_marcas_diacriticas("niño"))  # nino: transformación con pérdida
```

El último ejemplo muestra por qué normalizar acentos no es una limpieza neutral: puede cambiar distinciones importantes de una palabra.

### 18.5 Extraer campos con grupos con nombre

Un patrón con nombre hace explícita la estructura de un registro y permite trabajar con nombres compuestos, sin depender de índices fijos.

```python
import re
from datetime import datetime

fila = "Juan_Pablo Ángel Colombia Colombia Delantero 24.10.1975"
patron = re.compile(
    r"(?P<nombre>.+?)\s+(?P<campo_1>\S+)\s+(?P<campo_2>\S+)\s+"
    r"(?P<posicion>Portero|Defensa|Centrocampista|Delantero)\s+"
    r"(?P<fecha>\d{2}\.\d{2}\.\d{4})"
)
jugador = patron.fullmatch(fila).groupdict()
jugador["fecha"] = datetime.strptime(
    jugador["fecha"], "%d.%m.%Y"
).date().isoformat()
print(jugador)
```

Fijate que una fecha con la forma correcta puede seguir siendo inválida en el calendario. Convertirla con `datetime` permite detectar ese caso y decidir cómo manejarlo.

### 18.6 De una expresión a sus tokens

Este ejemplo muestra cómo reconocer tokens con un único patrón. Al recorrer con `finditer()` se puede detectar si queda algún carácter sin reconocer.

```python
import re

tipos = [
    ("ESPACIO", r"\s+"),
    ("NUMERO", r"\d+(?:\.\d+)?"),
    ("VARIABLE", r"[A-Za-z_]\w*"),
    ("SUMA", r"\+"),
    ("PRODUCTO", r"\*"),
    ("IGUAL", r"="),
    ("DIVISION", r"/"),
]
patron = re.compile("|".join(f"(?P<{nombre}>{regex})" for nombre, regex in tipos))

expresion = "resul =13+6* 2/3"
posicion = 0
for coincidencia in patron.finditer(expresion):
    if coincidencia.start() != posicion:
        raise ValueError(f"carácter no reconocido en posición {posicion}")
    posicion = coincidencia.end()
    if coincidencia.lastgroup != "ESPACIO":
        print(coincidencia.lastgroup, coincidencia.group())
```

Este recorrido reconoce tokens; no evalúa precedencia ni construye un árbol sintáctico. Es un primer paso hacia un analizador, no un sustituto del mismo.

### 18.7 Comodines frente a regex y búsqueda literal

`fnmatch` tiene su propio lenguaje de comodines para nombres de archivo. Para una búsqueda literal repetida, `re.escape()` evita que los símbolos del término se conviertan en metacaracteres.

```python
import fnmatch
import re

print(fnmatch.fnmatch("producto.txt", "*.txt"))
print(bool(re.fullmatch(r".*\.txt", "producto.txt")))

texto = "River Plate; otro River, y River otra vez"
literal = "River"
print([m.start() for m in re.finditer(re.escape(literal), texto)])
```

Para coincidencias literales simples también están `str.find()` y `str.count()`. La regex aporta valor cuando necesitás posiciones de todas las apariciones o cuando el patrón ya no es un literal fijo.

## 19. `rf` y `re.escape()`: separar la estructura fija del dato variable

Hasta acá viste patrones escritos directamente en la cadena. Pero muchas veces el texto que buscás **no lo escribís vos**, sino que viene de una variable (un nombre, un número de expediente, una razón social...). Ahí aparece un detalle importante: hay que distinguir entre lo que es **estructura fija** del patrón y lo que es **dato variable**.

### 19.1 ¿Por qué `rf` (cadena cruda + cadena con formato)?

El prefijo `rf` combina dos cosas a la vez:

| Letra | Significado |
|---|---|
| `r` | *raw string* ("cadena cruda"): Python no interpreta `\n`, `\t` o `\b` como caracteres de control. Las barras invertidas llegan tal cual al módulo `re`. |
| `f` | *f-string* ("cadena con formato"): te permite interpolar `{expresión}` directamente dentro del patrón. |

Con `rf"..."` podés leer el patrón casi igual que el texto que querés buscar, y al mismo tiempo insertar valores dinámicos sin tener que concatenar cadenas.

### 19.2 Las llaves dobles `{{` y `}}`

Tanto las f-strings como las expresiones regulares usan `{` y `}` con significado especial:

- En una f-string, para escribir una `{` literal tenés que duplicarla: `{{`.
- En una regex, `{n,m}` indica repeticiones. Para buscar una `{` literal hay que escaparla como `\{` dentro del patrón.

Por eso, cuando la estructura fija lleva llaves literales (como en `server { ... }`), escribís `\{{` dentro de `rf""` para que Python transforme ese par en `{` y el patrón final reciba `\{`.

### 19.3 Proteger lo variable con `re.escape()`

Los metacaracteres de regex (`. + * ? ^ $ ( ) [ ] { } | \`) cambian lo que busca el motor. Si interpolás un dato tal cual, un punto (`.`) deja de buscar un punto literal para pasar a buscar **cualquier carácter**.

`re.escape(texto)` escapa todos esos símbolos y convierte ese valor en una **cadena literal segura** para usar dentro de un patrón.

> **Dato clave:** separás la **estructura fija** (lo que siempre aparece) del **dato variable** (lo que cambia). La estructura fija va escrita como parte del patrón. El dato variable **siempre** va protegido con `re.escape()` cuando lo interpolás en una expresión regular.

### 19.4 Ejemplo no informático: un contrato

Veamos un caso con texto jurídico. En un contrato aparecen siglas con puntos, como `S.A.` o `S.R.L.`. Si no los escapás, el punto coincidiría con cualquier carácter y podrías obtener un falso positivo.

```python
import re

contratante = "Estudios Jurídicos S.A."
prestatario = "Consultoría Técnica S.R.L."

texto = '''CONTRATO DE PRESTACIÓN DE SERVICIOS

Entre la razón social "Estudios Jurídicos S.A.", con domicilio en Av. Corrientes 1234,
en adelante "EL CONTRATANTE", y "Consultoría Técnica S.R.L.", con domicilio en Calle Falsa 123,
en adelante "EL PRESTATARIO", se acuerda lo siguiente:'''

patron = rf'Entre la razón social "{re.escape(contratante)}", .*? y "{re.escape(prestatario)}",'

coincidencia = re.search(patron, texto, flags=re.DOTALL)
if coincidencia:
    print(coincidencia.group())
```

Fijate en dos detalles importantes:

1. **No aparecen `{{` ni `}}` aquí.** Eso pasa porque este patrón no busca llaves literales, solo texto y comillas. Así ves cuándo hay que duplicar las llaves (cuando la estructura fija las lleva) y cuándo no hace falta.
2. **`re.escape()` protege los puntos.** `S.A.` se convierte en `S\.A\.` dentro del patrón, de modo que busca exactamente ese texto literal, no `SXA.` por error.

También podés acortar el patrón para buscar solo lo necesario:

```python
patron_corto = rf'"{re.escape(contratante)}".*?"{re.escape(prestatario)}"'
```

Funciona igual para este caso y deja aún más visible la idea: **la parte entre comillas es variable y va escapada; todo lo demás es la estructura fija del patrón**.

> **Dato clave:** `rf` + `re.escape()` funciona mejor cuando tratás la regex como una **plantilla**. Escribís el esqueleto legible (casi igual al texto que buscás), e interpolás solo los datos, **siempre protegidos** con `re.escape()`.

### 19.5 Una advertencia práctica

Un contrato es un texto lineal y este patrón funciona bien para localizar quiénes comparecen. Pero, como viste en otros ejemplos, si el texto cambia de orden o aparece dividido en párrafos distintos, cualquier patrón basado en `.*?` puede dejar de ajustarse. Ahí conviene preguntarte: ¿necesitás **localizar** ese fragmento, o necesitás **parsear** el documento completo? Para localizar alcanza con una regex razonable. Para analizar estructuras complejas (tablas, anexos con anidamientos), suele convenir otra herramienta.

### Resumen de la sección

- Usá `rf""` cuando querés combinar un patrón legible con valores variables.
- Duplicá `{{` y `}}` **solo** cuando la estructura fija necesita llaves literales para la regex.
- **Siempre** usá `re.escape()` sobre datos que vienen de fuera del patrón.
- Separar «estructura fija vs dato variable» reduce falsos positivos y hace que el patrón sea mucho más fácil de leer y mantener.
