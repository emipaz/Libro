# Anexo — Git y control de versiones: cómo se guarda la historia de un proyecto

Hay una carpeta que casi todos tuvimos. Adentro conviven `analisis.py`, `analisis_v2.py`, `analisis_v2_corregido.py`, `analisis_final.py`, `analisis_final_bueno.py` y ese que gana siempre: `analisis_final_ESTE.py`. Cada tanto aparece también una copia con la fecha en el nombre, guardada en un pendrive porque «por las dudas».

El problema nunca fue el espacio en disco. Era que ninguno de esos nombres respondía las tres preguntas que importan: **qué cambió, quién lo cambió y por qué**. Si el archivo se rompía, había que abrir dos o tres versiones a mano y comparar con la vista. Si dos personas trabajaban en paralelo, alguien terminaba pegando bloques de un archivo en otro y rezando. Y si había que volver a la versión que funcionaba el martes, la única pista era la fecha de modificación que el sistema operativo hubiera querido conservar.

La respuesta a ese problema tardó décadas en tomar la forma que hoy usas todos los días. Lo que sigue recorre esa historia y después la baja a tierra: primero el problema y las herramientas que lo resolvieron, después el modelo de Git, el trabajo con ramas, la colaboración y las alternativas que existen hoy, porque GitHub no es el único lugar donde vive un repositorio.

## 1. La época de los nombres: v1, v2, final_final

Vuelve a mirar esos nombres. `analisis_final.py` y `analisis_final_bueno.py` no dicen nada sobre el contenido: dicen algo sobre la **confianza** de quien los guardó. «Final» significa «creo que este es el bueno», y «bueno» significa «el anterior no lo era». Es una conversación con uno mismo, escrita en el nombre de un archivo.

El versionado manual tenía sus reglas no escritas. Se copiaba el archivo antes de tocarlo, se le agregaba la fecha o un número, y se dejaba el original intacto por si acaso. En los proyectos chicos funcionaba. En los grandes se rompía por tres motivos distintos:

- **No se podía comparar.** Dos archivos con nombres parecidos obligaban a abrirlos y buscar las diferencias a ojo. Un cambio de una línea en un archivo de mil era invisible.
- **No se podía volver atrás con certeza.** ¿Cuál era la versión que andaba antes del cambio del jueves? El nombre no lo dice, y la fecha del sistema se pisa cada vez que alguien abre y guarda.
- **No se podía trabajar en paralelo.** Si dos personas copiaban el mismo archivo y cada una lo mejoraba, no había forma de unir los dos resultados sin reescribir uno de los dos.

Ese último punto es el que duele más, porque es el que aparece justo cuando el proyecto empieza a importar. Una persona sola puede vivir con `v1` y `v2`. Un equipo de cinco, no.

Un programa de Python puede automatizar el renombrado, y vale la pena verlo para entender por qué no alcanza:

```python
from datetime import datetime
from pathlib import Path
import shutil


def guardar_copia(ruta: Path) -> Path:
    """Copia un archivo agregando fecha y hora al nombre."""
    sello = datetime.now().strftime("%Y%m%d_%H%M%S")
    destino = ruta.with_name(f"{ruta.stem}_{sello}{ruta.suffix}")
    shutil.copy2(ruta, destino)
    return destino


print(guardar_copia(Path("analisis.py")))
```

```text
analisis_20261111_153042.py
```

La función hace exactamente lo que hacía a mano, solo que más rápido. Y conserva el mismo defecto de fondo: el nombre guarda **cuándo** se copió, no **qué** cambió. A los cuarenta archivos, la carpeta es un museo sin catálogo.

> **Dato clave:** un nombre de archivo es una etiqueta, no un historial. Para que haya historial hace falta guardar, además del contenido, la relación entre una versión y la anterior: qué se agregó, qué se quitó y en qué orden.

Esa relación es la que inventó la herramienta de la que habla la próxima sección.

## 2. `diff`: el invento que convirtió dos archivos en una historia

La primera herramienta que atacó el problema no guardaba versiones. Guardaba **diferencias**. En lugar de conservar dos archivos completos, guardaba uno y una receta que decía cómo transformarlo en el otro. Si el archivo tenía diez mil líneas y el cambio era de tres, la receta ocupaba tres.

`diff` nació en los laboratorios Bell, el mismo lugar donde se estaba inventando el Unix moderno. Douglas McIlroy escribió la primera versión y James Hunt aportó el algoritmo que quedó en la versión 5 de Unix, en 1974. La idea era tan simple que hoy parece obvia: comparar dos archivos línea por línea y describir las diferencias con la menor cantidad de instrucciones posible.

Así se ve una comparación en el formato clásico. Supón que `analisis_v1.py` divide por la cantidad de datos sin preguntar si hay datos:

```bash
diff analisis_v1.py analisis_v2.py
```

```text
3c3
<     return total / len(datos)
---
>     return total / len(datos) if datos else 0.0
```

La notación se lee de arriba abajo. `3c3` significa «la línea 3 del primer archivo cambia por la línea 3 del segundo». El signo `<` marca lo que estaba y `>` lo que llegó. Con `a` se indica una línea agregada y con `d` una borrada. Es preciso, pero frágil: si alguien mueve una línea de lugar, los números cambian y el parche deja de aplicar.

Unos años después apareció el formato **unificado**, que resolvió ese problema agregando contexto. En vez de mostrar solo la línea que cambió, muestra tres líneas antes y tres después, y todo el bloque viaja junto:

```bash
diff -u analisis_v1.py analisis_v2.py
```

```text
--- analisis_v1.py
+++ analisis_v2.py
@@ -1,3 +1,5 @@
 def promedio(datos):
+    if not datos:
+        return 0.0
     total = sum(datos)
     return total / len(datos)
```

La cabecera `@@ -1,3 +1,5 @@` dice que el bloque empieza en la línea 1 del archivo viejo (tres líneas) y en la línea 1 del nuevo (cinco líneas). Las líneas que empiezan con un espacio no cambiaron, las que empiezan con `+` se agregaron y las que empiezan con `-` se quitaron. Ese formato lo propuso Wayne Davison en 1990 y GNU `diff` lo adoptó en la versión 1.15, a comienzos de 1991. Es el mismo que hoy ves en GitHub, en GitLab y en cualquier `git diff`.

Con un diff en la mano faltaba un paso: aplicarlo. Ese fue el trabajo de `patch`, la herramienta que Larry Wall publicó en 1984. `patch` lee un archivo de diferencias y lo aplica sobre otra copia del archivo original:

```bash
diff -u analisis_v1.py analisis_v2.py > division_por_cero.patch
patch analisis_v1.py < division_por_cero.patch
```

Durante los años ochenta y noventa, así viajaba el software. Un desarrollador cambiaba un archivo, generaba un parche y lo mandaba por correo a una lista. Otro lo descargaba, lo aplicaba sobre su copia y respondía con otro parche. El kernel de Linux se coordinó así durante años, y todavía hoy muchas listas de correo de proyectos grandes funcionan con ese mecanismo.

Python trae la misma idea en la biblioteca estándar. El módulo `difflib` genera diferencias sin depender de ningún programa externo:

```python
import difflib

antes = [
    "def promedio(datos):\n",
    "    total = sum(datos)\n",
    "    return total / len(datos)\n",
]
despues = [
    "def promedio(datos):\n",
    "    if not datos:\n",
    "        return 0.0\n",
    "    total = sum(datos)\n",
    "    return total / len(datos)\n",
]

for linea in difflib.unified_diff(antes, despues, fromfile="antes", tofile="despues"):
    print(linea, end="")
```

```text
--- antes
+++ despues
@@ -1,3 +1,5 @@
 def promedio(datos):
+    if not datos:
+        return 0.0
     total = sum(datos)
     return total / len(datos)
```

`difflib` también sirve para comparar cadenas sueltas, no solo archivos. `SequenceMatcher` devuelve una medida de parecido entre 0 y 1, y `get_close_matches` encuentra los candidatos más parecidos a un texto dentro de una lista. Es la misma herramienta que usan los editores para sugerir «quizás quisiste decir» y la que podría haber ordenado la carpeta de la primera sección: dado `analisis_final.py`, ¿cuál de los otros nombres se le parece más?

> **Dato clave:** un diff es la unidad atómica del control de versiones. Git no guarda una copia completa del proyecto en cada commit: guarda objetos con el contenido de cada archivo y calcula las diferencias cuando se las pide. Por eso puede mostrar la historia de un archivo de mil líneas sin ocupar mil veces su tamaño.

Un diff resuelve el «qué cambió». Todavía falta el «en qué orden» y el «quién». Para eso hace falta un lugar donde guardar la secuencia de recetas, y ese lugar es el repositorio.

## 3. De los parches a los repositorios: SCCS, RCS, CVS, SVN

Un diff es una receta, pero alguien tiene que llevar el recetario. Si cada cambio vive en un archivo suelto en el escritorio, vuelves al problema de los nombres: sabes qué cambió entre dos versiones, pero no cuál es la versión vigente ni cómo llegaste hasta ella.

El primer sistema que resolvió eso fue **SCCS** (*Source Code Control System*), creado por Marc Rochkind en los laboratorios Bell hacia 1972 y distribuido con Unix un año después. SCCS guardaba todas las revisiones de un archivo en un único archivo especial, numeradas y con la posibilidad de recuperar cualquiera de ellas. Fue el antecesor directo de todo lo que vino después.

En 1982, Walter Tichy presentó **RCS** (*Revision Control System*) desde la Universidad de Purdue. Era más simple y más rápido que SCCS, y su interfaz de dos comandos se volvió una costumbre: `ci` (*check in*, confirmar) guardaba una revisión y `co` (*check out*, extraer) la recuperaba. Cada archivo versionado vivía en una carpeta `RCS/` con la extensión `,v`, y las revisiones se numeraban `1.1`, `1.2`, `1.3`. Las ramas aparecían como números más largos, `1.2.1.1`, un detalle que todavía sobrevive en la forma en que algunos sistemas numeran versiones.

RCS tenía un límite que hoy suena impensable: trabajaba sobre archivos locales. Para que dos personas no se pisaran, la segunda tenía que **bloquear** el archivo antes de editarlo. Mientras estaba bloqueado, nadie más podía tocarlo. Ese bloqueo es el ancestro directo del conflicto de merge: en vez de resolver qué hacer cuando dos cambios chocan, el sistema impedía que chocaran. Funcionaba, pero convertía el trabajo en equipo en una fila.

**CVS** (*Concurrent Versions System*) rompió esa fila. Nació en 1986 como un conjunto de scripts de Dick Grune y se reescribió en C hacia 1989; la versión que se popularizó es de 1990. CVS separó el repositorio del directorio de trabajo y lo puso en un servidor. Cada desarrollador tenía su **copia de trabajo** (*working copy*), hacía `cvs update` para traer los cambios de los demás y `cvs commit` para publicar los propios. Por primera vez, un equipo disperso compartía una historia común sin pasarse archivos por correo.

CVS tuvo defectos conocidos durante años: los commits no eran atómicos (si fallaba el número tres de cinco archivos, quedaban dos publicados y tres no), renombrar un archivo rompía su historia, y los binarios se manejaban mal. Aun así, durante la década de los noventa fue el estándar de facto en proyectos de código abierto.

**Subversion** apareció en octubre de 2000, impulsado por CollabNet, con la intención explícita de ser «un CVS mejor». Y lo consiguió en los puntos que más dolían: los commits se volvieron atómicos, las carpetas y los renombres pasaron a estar versionados, y las ramas se volvieron copias baratas dentro del mismo repositorio. Subversion sigue vivo en muchas empresas, sobre todo en aquellas que migraron tarde o que tienen procesos muy centralizados.

Todos estos sistemas comparten un mismo modelo: **centralizado**. Hay un servidor que guarda la única historia verdadera y cada persona tiene una copia de trabajo. Para confirmar un cambio hace falta conexión; para ver el historial completo, también. El servidor es el punto de coordinación y, a la vez, el punto único de falla.

| Año | Sistema | Modelo | La idea que aportó |
|---|---|---|---|
| 1972 | SCCS | Local | Revisiones numeradas de un archivo en un solo lugar |
| 1974 | `diff` | — | Describe un cambio como diferencias, no como copia completa |
| 1982 | RCS | Local | Revisiones y ramas por archivo, con bloqueo |
| 1984 | `patch` | — | Aplica un diff sobre otra copia |
| 1986 | CVS | Centralizado | Varios desarrolladores sobre un servidor |
| 1990 | diff unificado | — | Contexto y formato que `patch` puede aplicar sin ambigüedad |
| 2000 | Subversion | Centralizado | Commits atómicos, directorios y renombres versionados |
| 2005 | Git, Mercurial | Distribuido | Cada clon es el repositorio completo |
| 2008 | GitHub | Forge | Fork, pull request y revisión social |
| 2011 | GitLab | Forge | CI/CD integrado y edición comunitaria |
| 2016 | Gitea | Forge | Forge liviano para servidor propio |
| 2022 | Forgejo | Forge | Fork comunitario de Gitea |

> **Dato clave:** la diferencia entre centralizado y distribuido no es «viejo contra nuevo». Es dónde vive el historial. En un sistema centralizado hay una sola copia completa; en uno distribuido, cada clon tiene el historial entero y puede trabajar sin conexión.

Ese cambio de modelo es exactamente lo que ocurrió en 2005, y no fue una decisión de laboratorio: fue una emergencia.

## 4. 2005: la semana en que nació Git

En abril de 2005, el proyecto de software más grande del mundo se quedó sin su sistema de control de versiones de un día para otro. El kernel de Linux usaba BitKeeper, una herramienta comercial que la empresa desarrolladora había licenciado gratis para los desarrolladores del kernel. La convivencia se rompió, la licencia se revocó y el proyecto se quedó con miles de parches en el aire y sin una herramienta aceptada por todos.

Linus Torvalds, que coordinaba el kernel, decidió escribir una. Los objetivos eran concretos y salían de las necesidades del proyecto: tenía que ser **rápido**, porque el kernel recibe cientos de cambios por día; tenía que garantizar la **integridad** del contenido, para que nadie pudiera alterar un commit sin que se notara; tenía que ser **distribuido**, porque cada desarrollador trabaja en su máquina y no siempre tiene conexión; y tenía que soportar **miles de ramas** sin que el rendimiento se derrumbara.

La primera versión de Git apareció el 7 de abril de 2005, pocos días después de empezar. En unas semanas el proyecto ya se versionaba a sí mismo, y en pocos meses reemplazó a BitKeeper en el kernel. El nombre, según contó su propio autor, era una broma a costa suya: en el inglés británico, *git* es un despectivo para alguien necio o molesto.

La integridad se apoya en una idea simple: cada objeto se identifica por un hash criptográfico de su contenido. Si cambia un solo byte, cambia el identificador. Eso permite que dos repositorios separados comparen sus historias sin ambigüedad y que un commit sea, en la práctica, inmutable. Git empezó usando SHA-1 y hoy admite también SHA-256 como alternativa.

Mercurial nació casi al mismo tiempo y por el mismo motivo. Matt Mackall lo anunció en abril de 2005, con objetivos parecidos —distribuido, rápido, integridad por hash— y decisiones de diseño distintas. Durante unos años los dos compitieron de igual a igual. La diferencia la terminó haciendo el ecosistema, no la técnica.

GitHub apareció en 2008 y cambió la conversación. Hasta entonces, un repositorio distribuido resolvía el problema de guardar la historia, pero no el de **descubrir y colaborar**: para mandar un cambio a un proyecto ajeno había que generar un parche y enviarlo por correo. GitHub agregó una capa social encima de Git: cuentas, repositorios públicos gratuitos, bifurcaciones (*forks*), solicitudes de integración (*pull requests*), seguimiento de problemas y, más tarde, integración continua. En 2018 Microsoft compró la empresa. Esa capa social es la razón por la que hoy mucha gente confunde Git con GitHub.

> **Dato clave:** Git es el sistema de control de versiones; GitHub es una empresa que aloja repositorios Git y agrega herramientas encima. La relación es la misma que hay entre Python y PyPI: puedes escribir Python sin publicar nada en PyPI, y puedes usar Git sin abrir una cuenta en GitHub.

Entender esa distinción importa para el resto del anexo, porque la última sección justamente trata de las alternativas. Pero antes de comparar herramientas hay que entender el modelo, y el modelo de Git es más simple de lo que parece.

## 5. El modelo mental: tres espacios y un grafo

Git no guarda copias de carpetas. Guarda un **grafo de objetos**, y casi todo lo demás —ramas, merges, rebases— son formas de mover punteros dentro de ese grafo. Si esa imagen queda clara, los comandos dejan de ser recetas para memorizar y pasan a ser operaciones con sentido.

El primer paso es distinguir tres lugares donde puede estar un cambio:

1. **Directorio de trabajo**: los archivos tal como los ves en el explorador, con tus ediciones sin confirmar.
2. **Área de preparación** (*staging area*, también llamada índice): la lista de cambios que van a entrar en el próximo commit.
3. **Repositorio**: los commits que ya forman parte del historial, guardados dentro de la carpeta `.git`.

El ciclo diario mueve los cambios del primero al segundo y del segundo al tercero:

```bash
git status                 # qué cambió y en qué espacio está
git diff                   # diferencias entre el directorio de trabajo y el área de preparación
git add analisis.py        # prepara el archivo para el próximo commit
git diff --staged          # diferencias entre lo preparado y el último commit
git commit -m "Evita la división por cero en promedio"
git log --oneline
```

`git add` no significa «guardar para siempre». Prepara la versión actual del archivo para el próximo commit. Si vuelves a editarlo después de agregarlo, la nueva edición queda afuera hasta que repitas el `add`. Revisar `git diff --staged` antes de confirmar es la forma más barata de detectar un error.

Un **commit** es una instantánea del proyecto en un momento dado, con cuatro datos: el contenido de los archivos, el autor, el mensaje y una referencia a los commits que lo preceden. Ese último dato es el que arma el grafo: cada commit apunta hacia atrás, y el conjunto forma un recorrido dirigido sin ciclos.

Una **rama** es un puntero con nombre a un commit. No es una copia del proyecto ni una carpeta paralela: es una etiqueta que avanza cuando haces un commit sobre ella. `HEAD` es otro puntero, el que dice dónde estás parado; normalmente apunta a una rama, y la rama apunta a un commit.

La analogía con Python es más útil de lo que parece. Un commit se comporta como un objeto inmutable: una vez creado, no cambia. Una rama se comporta como un nombre que apunta a ese objeto. Mover una rama con `git reset` no modifica el commit; cambia a qué commit apunta el nombre. Y como el commit viejo sigue existiendo, todavía se puede recuperar:

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Commit:
    contenido: str
    padre: "Commit | None"
    mensaje: str


inicial = Commit("print('hola')", None, "Primera versión")
segundo = Commit("print('hola, mundo')", inicial, "Saluda mejor")

rama_main = segundo          # una rama es un nombre que apunta a un commit
print(rama_main.mensaje)     # Saluda mejor

rama_main = inicial          # esto se parece a un reset: cambia el nombre, no el commit
print(rama_main.mensaje)     # Primera versión
print(segundo.padre is inicial)  # True: el commit sigue ahí
```

Ese `frozen=True` no es decorativo: expresa la misma garantía que el hash de Git. Un commit no se edita; se crea otro que apunta al anterior. Cuando un comando parece «reescribir la historia», en realidad está creando commits nuevos y moviendo punteros, mientras los viejos quedan accesibles hasta que el recolector de basura los limpia.

> **Dato clave:** casi todos los comandos de Git son operaciones sobre punteros. `commit` crea un objeto y avanza la rama; `reset` mueve la rama; `switch` mueve `HEAD`; `merge` crea un commit con dos padres. Entender eso convierte el «me lo aprendí de memoria» en «sé lo que va a pasar».

Con el modelo en la cabeza, el día a día se vuelve corto.

## 6. El día a día: `status`, `add`, `commit`, `log`, `diff`

Un repositorio se crea una vez y después se trabaja en ciclos pequeños. El primer comando es siempre el mismo:

```bash
git init -b main
```

Eso crea la carpeta `.git`, que guarda todo el historial, y deja la rama principal llamada `main`. A partir de ahí, el ciclo es editar, revisar, preparar y confirmar.

El comando que más se usa no es el que uno imagina: es `git status`. Dice en qué rama estás, qué archivos cambiaron, cuáles están preparados y cuáles no. Leerlo con atención evita la mayoría de los sustos.

`git add` acepta un archivo, una carpeta o un patrón, pero también acepta **trozos**. Con `git add -p` Git te muestra cada bloque de cambios por separado y te pregunta si lo quieres incluir. Es la herramienta que separa un commit desordenado de tres commits limpios, y la que permite confirmar una corrección de estilo sin arrastrar un cambio de lógica que estaba en el mismo archivo:

```bash
git add -p analisis.py
```

En cada bloque puedes responder `y` (incluir), `n` (dejar afuera), `s` (partir el bloque en pedazos más chicos) o `q` (salir). Un commit que hace una sola cosa es más fácil de revisar, de revertir y de entender dentro de seis meses.

El mensaje del commit también importa. La convención más extendida pide un asunto corto, en modo imperativo, que complete la frase «este commit…»:

```text
Evita la división por cero en promedio

El cálculo fallaba con listas vacías. Ahora devuelve 0.0 y
el llamador puede distinguir ese caso del promedio real.
```

La primera línea es el asunto, idealmente de menos de 50 caracteres. Después va una línea en blanco y, si hace falta, un cuerpo que explique **por qué** se hizo el cambio. El código ya dice qué cambió; el mensaje tiene que decir qué problema había.

Muchos equipos adoptan **Conventional Commits**, una convención que agrega un prefijo al asunto para clasificar el cambio:

```text
feat: agrega exportación a CSV
fix: corrige el promedio de listas vacías
docs: documenta el formato de entrada
refactor: extrae la validación a una función
test: cubre el caso de lista vacía
chore: actualiza las dependencias
```

El prefijo no es decoración: permite generar changelogs automáticos, filtrar commits y decidir si un cambio merece una versión mayor o menor. Eso vuelve en la sección 13.

El último elemento del día a día es el archivo `.gitignore`. Git propone confirmar todo lo que no está ignorado, y en un proyecto de Python eso incluye cosas que nunca deberían viajar:

```gitignore
# Bytecode y cachés de Python
__pycache__/
*.py[cod]
*$py.class

# Entornos virtuales
.venv/
venv/

# Secretos y configuración local
.env
.env.local

# Herramientas
.pytest_cache/
.mypy_cache/
.ruff_cache/
.ipynb_checkpoints/

# Empaquetado
build/
dist/
*.egg-info/

# Datos que no deben viajar
datos/
*.sqlite3
```

Cada línea tiene un motivo. `__pycache__/` y `*.py[cod]` son bytecode que se regenera solo y cambia entre sistemas. `.venv/` contiene el intérprete y las dependencias instaladas, que se reconstruyen con el archivo de dependencias. `.env` guarda claves y contraseñas que no pueden terminar en un repositorio. Las carpetas de caché de herramientas se recrean. `datos/` y los archivos `.sqlite3` suelen ser demasiado grandes o demasiado privados para el historial.

El `.env.example` sí se confirma. Es un archivo con los nombres de las variables y valores ficticios, que le dice a quien clona el proyecto qué tiene que configurar:

```text
API_KEY=tu_clave_aqui
DATABASE_URL=postgresql://usuario:clave@localhost:5432/mi_base
DEBUG=true
```

> **Dato clave:** agregar un archivo a `.gitignore` no lo saca del historial si ya estaba confirmado. Git sigue rastreando lo que ya conoce. Para dejar de rastrearlo sin borrarlo del disco hay que ejecutar `git rm --cached archivo` y confirmar ese cambio.

Con el ciclo básico resuelto, el siguiente paso es dejar de trabajar siempre sobre `main`.

## 7. Ramas: líneas de tiempo paralelas

Una rama no es una copia del proyecto. Es una etiqueta que apunta a un commit y que avanza cuando confirmas trabajo sobre ella. Crear una rama es tan barato que casi no tiene sentido no hacerlo: se escribe una referencia de cuarenta bytes, no se duplica la carpeta.

```bash
git branch                       # listar ramas locales
git branch -vv                   # con el último commit y la rama remota asociada
git switch -c feature/exportar-csv   # crear y cambiar a la rama nueva
git switch main                  # volver a la rama principal
git switch -                     # volver a la rama anterior
git branch -d feature/exportar-csv   # borrar (solo si ya está fusionada)
git branch -D feature/exportar-csv   # borrar a la fuerza
```

El nombre de la rama es documentación gratis. Las convenciones más comunes agrupan por tipo de trabajo: `feature/` para funcionalidad nueva, `fix/` para correcciones, `docs/` para documentación, `chore/` para mantenimiento. Un nombre como `feature/exportar-csv` dice más que `prueba2`.

El valor de una rama aparece cuando hay dos líneas de trabajo en paralelo:

```text
main:      A---B-----------E
                 \         /
feature:          C---D----
```

Mientras `main` sigue su camino, la rama `feature` avanza por su cuenta con los commits `C` y `D`. Ninguna de las dos ve el trabajo de la otra hasta que se integran. Eso permite terminar una funcionalidad sin romper lo que ya funciona, probar una idea descartable sin ensuciar la historia principal y revisar un cambio aislado antes de aceptarlo.

En Python, una rama cumple el papel que antes cumplía una copia del archivo: probar un cambio sin arruinar la versión que funciona. La diferencia es que la rama no ocupa espacio, no hay que acordarse de borrarla a mano y el historial de lo que se probó queda registrado.

## 8. Merge y conflictos

Tarde o temprano dos ramas tocan la misma línea. Ahí aparece el comando que integra el trabajo: `git merge`. Primero te ubicas en la rama que **recibe** y después fusionas la que **aporta**:

```bash
git switch main
git merge feature/exportar-csv
```

Hay dos resultados posibles. Si `main` no recibió commits desde que nació la rama, Git simplemente avanza el puntero hasta el último commit de la rama. Eso se llama **fast-forward** (avance rápido) y no crea ningún commit nuevo:

```text
Antes:   A---B        main
              \
               C---D  feature

Después: A---B---C---D   main
```

Si las dos ramas avanzaron, Git busca el ancestro común, compara los dos estados actuales y crea un **commit de fusión** con dos padres. Ese commit es el punto donde las dos líneas de tiempo se vuelven una:

```text
      C---D  feature
     /     \
A---B-------M  main
     \     /
      E---F
```

Cuando las dos ramas cambiaron la misma zona de un archivo, Git no puede decidir por ti y deja el archivo marcado como conflicto. No es un error ni una pérdida de trabajo: es Git diciendo «las dos versiones son válidas y no sé cuál querías». Dentro del archivo aparecen marcas como estas:

```text
<<<<<<< HEAD
return total / len(datos)
=======
return total / len(datos) if datos else 0.0
>>>>>>> feature/exportar-csv
```

La parte entre `<<<<<<<` y `=======` es lo que estaba en tu rama; la que sigue hasta `>>>>>>>` es lo que llega desde la otra. Resolver el conflicto es editar el archivo hasta que quede la versión correcta, sin ninguna de esas marcas. A veces gana un lado, a veces el otro y muchas veces la respuesta correcta es una tercera versión que combina las dos intenciones.

```bash
git status                    # ver qué archivos siguen en conflicto
# editar el archivo y dejarlo como debe quedar
git add analisis.py
git merge --continue
```

Si el resultado no te convence, `git merge --abort` vuelve todo al estado anterior al intento. Y si el mismo conflicto aparece una y otra vez —por ejemplo, al rebasear una rama larga—, `git rerere` (*reuse recorded resolution*, reutilizar resolución grabada) recuerda cómo lo resolviste la vez anterior y lo aplica solo:

```bash
git config --global rerere.enabled true
```

La política de fusión también se puede elegir. `git merge --no-ff` fuerza un commit de fusión aunque sea posible el avance rápido, para que quede registrado que existió una rama. `git merge --ff-only` hace lo contrario: falla si no puede avanzar el puntero, y así evita fusiones no lineales sin querer. `git merge --squash` junta todos los commits de la rama en un solo cambio sin crear el commit de fusión, útil cuando la historia intermedia no aporta nada.

> **Dato clave:** un conflicto no es un error. Es el punto donde Git te pide una decisión que no puede tomar solo. La única forma de resolverlo bien es entender qué querían hacer las dos ramas, y para eso el mensaje de cada commit ayuda más que el diff.

## 9. Rebase y cherry-pick: reescribir el orden

Si el merge conserva la historia tal como pasó, el rebase la reescribe como te habría gustado que pasara. Toma los commits de una rama, los levanta y los vuelve a aplicar sobre otra base. El contenido final puede ser idéntico, pero los commits son nuevos: cambian sus hashes y cambian sus padres.

```text
Antes:       A---B---C   main
                      \
                       D---E   feature

Después de git switch feature && git rebase main:

             A---B---C   main
                      \
                       D'---E'   feature
```

```bash
git switch feature/exportar-csv
git fetch origin
git rebase origin/main
```

La ventaja es un historial lineal, fácil de leer de arriba abajo, sin cruces innecesarios. La desventaja es que reescribe commits, y eso tiene una regla que conviene tatuarse: **no rebasees historia que otras personas ya están usando**. Si alguien tiene esos commits en su máquina y tú los reemplazas por otros, su historia y la tuya dejan de coincidir, y la solución suele ser un dolor de cabeza.

El rebase interactivo es la herramienta de limpieza. Con `git rebase -i HEAD~4` Git abre una lista con los últimos cuatro commits y te deja decidir qué hacer con cada uno:

```text
pick   a1b2c3d Agrega función de exportación
squash 4d5e6f7 Corrige un typo
reword 7a8b9c0 Ajusta el nombre de la columna
drop   0d1e2f3 Prueba que no va
```

- `pick` deja el commit como está.
- `squash` lo une al anterior y te deja editar el mensaje combinado.
- `fixup` lo une al anterior y descarta su mensaje.
- `reword` deja el cambio pero te pide un mensaje nuevo.
- `edit` frena para que modifiques el contenido.
- `drop` lo elimina.

También existe el atajo de los commits de corrección. Si confirmas un arreglo con el prefijo `fixup!` seguido del asunto del commit que corrige, el rebase interactivo lo acomoda solo:

```bash
git commit -m "fixup! Agrega función de exportación"
git rebase -i --autosquash HEAD~5
```

**Cherry-pick** es el primo del rebase para un caso puntual: tomar un commit suelto de otra rama y aplicarlo sobre la actual, sin traer todo lo demás.

```bash
git switch main
git cherry-pick a1b2c3d
```

Sirve para rescatar una corrección urgente que quedó en una rama de trabajo, o para llevar un cambio a una rama de mantenimiento. No sirve para integrar una funcionalidad completa: para eso está el merge.

Hay una trampa clásica del rebase que conviene conocer antes de caer en ella. Durante un merge, `ours` se refiere a tu rama actual y `theirs` a la que llega. Durante un rebase, Git aplica **tus** commits sobre la base, así que los papeles se invierten: lo que era tuyo aparece como `theirs` y la base aparece como `ours`. Si resuelves un conflicto de rebase pensando en «lo mío», puedes quedarte con el lado equivocado.

```bash
git checkout --ours archivo     # durante un rebase: el lado de la base
git checkout --theirs archivo   # durante un rebase: tu commit
```

Y si después de reescribir una rama el `push` es rechazado porque la historia remota ya no coincide, la forma segura de actualizarla es:

```bash
git push --force-with-lease
```

`--force-with-lease` reemplaza la historia remota **solo si** el remoto sigue en el estado que tú conocías. Si alguien más publicó algo mientras tanto, el comando falla y te avisa. `git push --force` a secas no hace esa comprobación y puede borrar el trabajo de otra persona.

> **Dato clave:** el rebase no cambia el contenido de tus cambios, cambia su lugar en la historia. Por eso sirve para ordenar una rama propia antes de compartirla, y por eso es peligroso sobre una rama que ya está publicada y en uso.

## 10. Deshacer sin perder la cabeza

La pregunta correcta no es «¿cómo deshago?», sino «¿en qué estado está lo que quiero deshacer?». Un cambio puede estar sin preparar, preparado, confirmado o publicado, y cada estado tiene su herramienta. Usar la equivocada es la forma más común de perder trabajo.

| Situación | Comando | Efecto |
|---|---|---|
| Sacar un archivo del área de preparación | `git restore --staged archivo` | Conserva los cambios en el directorio de trabajo |
| Descartar cambios locales de un archivo | `git restore archivo` | Vuelve a la versión del último commit; se pierden esos cambios |
| Corregir el mensaje del último commit | `git commit --amend -m "Nuevo mensaje"` | Reemplaza el último commit por uno nuevo |
| Agregar un archivo olvidado al último commit | `git add archivo && git commit --amend --no-edit` | Mantiene el mensaje y suma el archivo |
| Deshacer el último commit y conservar todo preparado | `git reset --soft HEAD~1` | Mueve la rama; los cambios quedan en el área de preparación |
| Deshacer el último commit y conservar todo sin preparar | `git reset HEAD~1` | Equivale a `--mixed`, que es el modo por defecto |
| Deshacer el último commit y borrar los cambios | `git reset --hard HEAD~1` | Mueve rama, índice y directorio de trabajo; **destructivo** |
| Deshacer un commit ya publicado | `git revert <hash>` | Crea un commit nuevo que invierte el anterior |
| Recuperar un estado que ya no está en ninguna rama | `git reflog` | Muestra los movimientos recientes de `HEAD` |

La diferencia entre `reset` y `revert` es la que más confunde. `reset` mueve la rama hacia atrás y hace como si los commits posteriores no hubieran existido. `revert` no borra nada: agrega un commit nuevo que deshace los cambios del anterior. Para historia local, `reset` está bien. Para historia compartida, `revert` es la opción que no obliga a nadie a reconciliar nada.

`git reset --hard` merece una advertencia aparte. Mueve la rama, el índice y el directorio de trabajo al commit que le indiques. Todo cambio rastreado que no esté confirmado se pierde. No es un comando para probar: es un comando para cuando ya sabes exactamente qué quieres tirar.

El `reflog` es la red de seguridad. Git registra cada movimiento de `HEAD` en un archivo local, incluso los que ya no están en ninguna rama. Si borraste una rama por error o hiciste un `reset --hard` de más, ahí está la salida:

```bash
git reflog
git show a1b2c3d
git branch recuperada a1b2c3d
```

La primera línea lista los movimientos con sus hashes; la segunda te muestra qué había en ese commit; la tercera crea una rama nueva apuntando a él. El `reflog` es local y no se comparte, así que no sirve para recuperar algo que nunca llegó a tu máquina. Pero para el 90 % de los «borré sin querer», alcanza y sobra.

> **Dato clave:** si lo confirmaste, casi seguro se puede recuperar. Lo único realmente en riesgo son los cambios que nunca pasaron por un commit: los que están en el directorio de trabajo y no llegaron ni al área de preparación. Confirmar seguido es la mejor política de respaldo que existe.

## 11. Remotos y colaboración

Hasta acá todo pasó en tu máquina. Un **remoto** es otra copia del repositorio, identificada por un nombre y una URL. El nombre `origin` es solo una convención: es el que `git clone` le asigna al repositorio del que clonaste.

```bash
git remote -v                              # ver remotos y URLs
git remote add origin https://...          # agregar uno
git remote add upstream https://...        # el original, cuando trabajas sobre un fork
git remote show origin                     # ramas, seguimiento y qué haría un push o un pull
git fetch --prune                          # traer novedades y limpiar ramas remotas borradas
```

La diferencia entre `fetch` y `pull` es una fuente inagotable de confusiones. `fetch` descarga los commits y actualiza las referencias remotas, pero no toca tu rama actual. `pull` hace un `fetch` y además integra los cambios con un merge o un rebase, según la configuración. Si quieres mirar antes de actuar, usa `fetch` y revisa:

```bash
git fetch origin
git log --oneline --graph --decorate --all
```

Las referencias como `origin/main` son **ramas de seguimiento remoto**: una foto de lo último que tu repositorio sabe de la rama remota. No son la rama remota en vivo; se actualizan cuando haces `fetch` o `pull`.

Publicar una rama nueva se hace una vez con `-u`, que deja asociada la rama local con la remota:

```bash
git push -u origin feature/exportar-csv
```

A partir de ahí, `git push` y `git pull` saben con quién hablar. En un proyecto ajeno, el flujo típico es bifurcar (*fork*) el repositorio, clonar tu copia, agregar el original como `upstream` y mantener las dos referencias separadas.

Las **etiquetas** (*tags*) marcan commits con un nombre fijo, generalmente para señalar versiones. Hay dos clases: las livianas, que son solo un puntero, y las anotadas, que guardan autor, fecha y mensaje. Para una release conviene la anotada:

```bash
git tag -a v1.0.0 -m "Primera versión estable"
git push origin v1.0.0
git push origin --tags        # todas las etiquetas
```

La colaboración en una plataforma como GitHub o GitLab se organiza alrededor de la **solicitud de integración**: *pull request* en GitHub y en Bitbucket, *merge request* en GitLab. No es un comando de Git: es una propuesta para comparar una rama con otra, discutirla y decidir si se integra.

Un flujo de equipo razonable se ve así:

1. Actualizar `main` y crear una rama corta para el cambio.
2. Hacer commits pequeños, con mensajes que expliquen el porqué.
3. Ejecutar las pruebas y revisar `git diff` antes de publicar.
4. Publicar la rama con `git push -u origin nombre-rama`.
5. Abrir la solicitud de integración explicando qué problema resuelve y cómo probarla.
6. Recibir comentarios, responder y sumar commits a la misma rama.
7. Esperar las comprobaciones automáticas y resolver los conflictos.
8. Integrar según la política del repositorio y sincronizar el clon local.

Una revisión útil se concentra en la intención y el impacto, no en el estilo: ¿resuelve el problema?, ¿contempla los casos límite?, ¿tiene pruebas?, ¿expone credenciales?, ¿la documentación sigue siendo cierta? Una solicitud chica facilita responder esas preguntas. Una de dos mil líneas las vuelve imposibles.

Las ramas protegidas y las comprobaciones obligatorias agregan una red de seguridad: impiden publicar directo sobre `main` y exigen que las pruebas pasen antes de integrar. La configuración depende de cada plataforma y de cada plan, pero el concepto es el mismo en todas.

> **Dato clave:** `pull` es `fetch` más una integración. Por eso a veces sorprende con un merge que no pediste. Si quieres control, haz `fetch` primero, mira el grafo y después decide si integras con merge o con rebase.

## 12. El cinturón de herramientas

Hay un grupo de comandos que no se usan todos los días, pero que cuando hacen falta ahorran horas. Vale la pena conocerlos aunque no los memorices.

**`git stash`** guarda los cambios sin confirmar en un cajón temporal y deja el directorio limpio. Es lo que necesitas cuando estás a mitad de algo y aparece una urgencia en otra rama:

```bash
git stash push -m "mitad de la exportación"   # guardar con nombre
git stash -u                                  # incluir archivos nuevos sin rastrear
git stash list                                # ver la lista
git stash show -p stash@{0}                   # ver el contenido
git stash pop                                 # aplicar el último y borrarlo de la lista
git stash apply stash@{1}                     # aplicar sin borrar
```

**`git bisect`** convierte «¿en qué commit se rompió?» en una búsqueda binaria. Le dices un commit donde todo funcionaba y otro donde está roto, y Git te va llevando por el medio; en cada paso le contestas si anda o no. Con cien commits, encuentra el culpable en unos siete pasos.

```bash
git bisect start
git bisect bad                 # el estado actual está roto
git bisect good v1.4.0         # esta etiqueta funcionaba
# Git te lleva a un commit intermedio; pruebas y respondes:
git bisect good                # o: git bisect bad
git bisect reset               # volver a donde estabas
```

Si la prueba se puede automatizar, `git bisect run` hace todo solo. El comando que le pasas tiene que devolver 0 si el commit está bien y distinto de 0 si está mal, que es exactamente lo que hace `pytest`:

```bash
git bisect start HEAD v1.4.0
git bisect run python -m pytest tests/test_promedio.py
```

**`git worktree`** permite tener dos ramas desplegadas al mismo tiempo en carpetas distintas, compartiendo el mismo repositorio. Sirve para revisar una solicitud de integración sin abandonar lo que estabas haciendo:

```bash
git worktree add ../proyecto-revision feature/exportar-csv
git worktree list
git worktree remove ../proyecto-revision
```

**`git blame`** muestra, línea por línea, qué commit y qué autor tocaron cada parte de un archivo. No es para buscar culpables: es para encontrar el contexto de una decisión.

```bash
git blame -L 10,30 analisis.py
```

**`git log -S`** busca commits que agregaron o quitaron un texto determinado, y `git log -L` sigue la historia de una función o de un rango de líneas:

```bash
git log -S "promedio" --oneline
git log -L :promedio:analisis.py
```

**Los hooks** son scripts que Git ejecuta en momentos fijos: antes de confirmar, antes de publicar, al recibir un push en el servidor. El hook `pre-commit` es el más usado, porque permite correr formato y pruebas antes de que el commit exista. En Python, la forma práctica de manejarlos es el framework `pre-commit`, que se instala con `pip` y se configura en un archivo:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.6.9
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.6.0
    hooks:
      - id: end-of-file-fixer
      - id: trailing-whitespace
      - id: check-added-large-files
```

```bash
pip install pre-commit
pre-commit install          # activa el hook en este repositorio
pre-commit autoupdate       # actualiza las versiones de las herramientas
```

**Los alias** acortan los comandos que escribes todo el tiempo. Un alias bien elegido vale más que diez notas:

```bash
git config --global alias.lg "log --oneline --graph --decorate --all"
git config --global alias.st "status --short --branch"
git config --global alias.undo "reset --soft HEAD~1"
```

Hay dos herramientas más que conviene tener en el radar aunque no se usen a diario. `git sparse-checkout` permite trabajar con una parte del repositorio sin descargar todo, útil en monorepos enormes. Y los **submódulos** (`git submodule`) y los **subárboles** (`git subtree`) permiten incluir otro repositorio dentro del tuyo, con la advertencia de que ambos agregan complejidad: si puedes evitarlos con un archivo de dependencias, mejor.

> **Dato clave:** `git bisect` es la herramienta que más tiempo ahorra y la que menos se usa. Con un comando de prueba automatizado, encontrar el commit que rompió algo deja de ser una tarde de lectura de historial y pasa a ser una espera de dos minutos.

## 13. Flujos de trabajo y versionado

Git no impone una forma de trabajar. Define un conjunto de operaciones y deja que cada equipo arme su política. Con los años se consolidaron tres flujos, cada uno con su público.

**GitHub Flow** es el más simple y el más común en proyectos web. `main` siempre está en un estado desplegable. Para cada cambio se crea una rama corta, se abre una solicitud de integración, se revisa, pasa las pruebas y se fusiona. Después se borra la rama. Funciona bien con equipos chicos y despliegue continuo.

**Trunk-based development** (desarrollo sobre el tronco) lleva la idea al extremo: todos integran a `main` muy seguido, al menos una vez por día, y las ramas duran horas o un par de días. Lo que está incompleto se esconde detrás de una bandera de funcionalidad (*feature flag*), no detrás de una rama larga. Exige pruebas automáticas y una integración continua madura, pero evita el infierno de fusiones.

**Git Flow** es el más pesado y el que más ramas permanentes usa: `main` para producción y `develop` para integración, con ramas de funcionalidad, de release y de corrección que salen y vuelven. Tiene sentido en software con versiones planificadas y ciclos de release largos. En una aplicación web que despliega varias veces por día, suele ser burocracia.

| Flujo | Ramas permanentes | Ciclo de vida de una rama | Cuándo conviene |
|---|---|---|---|
| GitHub Flow | `main` | Horas o días | Web, despliegue continuo, equipos chicos |
| Trunk-based | `main` | Horas | CI/CD maduro, equipos que integran a diario |
| Git Flow | `main` y `develop` | Semanas | Software con releases planificados |

El versionado del producto es otro tema, relacionado pero distinto. **SemVer** (*Semantic Versioning*, versionado semántico) propone tres números: `MAYOR.MENOR.PARCHE`. Se sube el mayor cuando hay un cambio incompatible, el menor cuando se agrega funcionalidad compatible y el parche cuando solo se corrigen errores. Una etiqueta `v2.1.0` dice mucho más que `v2`.

Con Conventional Commits, el changelog se puede generar solo: los `feat:` alimentan la sección de novedades, los `fix:` la de correcciones y un `BREAKING CHANGE:` en el cuerpo obliga a subir el número mayor. Herramientas como `commitizen` o `semantic-release` automatizan esa relación.

En Python, la versión del paquete vive en `pyproject.toml` y las dependencias exactas en un archivo de bloqueo (*lock file*), como `uv.lock` o `poetry.lock`. Ese archivo sí se confirma: es lo que permite que otra persona instale exactamente las mismas versiones que tú.

## 14. Git en un proyecto de Python

Un repositorio de Python tiene problemas que un repositorio de C no tiene. Los archivos se regeneran, las dependencias cambian, los notebooks esconden imágenes en base64 y las claves aparecen donde nadie las busca. Vale la pena repasar los puntos que más dolores de cabeza causan.

**Qué confirmar y qué no.** El criterio es simple: se confirma lo que hace falta para reconstruir el proyecto, no lo que se puede regenerar. Eso significa confirmar el código, las pruebas, la configuración de ejemplo, `pyproject.toml` y el archivo de bloqueo. No se confirman `.venv/`, `__pycache__/`, las carpetas de caché de herramientas ni los archivos de datos pesados.

**Los notebooks.** Un `.ipynb` es un archivo JSON que guarda el código, las salidas, los contadores de ejecución y, si hay gráficos, imágenes en base64. Dos ejecuciones del mismo archivo producen diferencias enormes aunque el código no haya cambiado. Hay dos soluciones. `nbstripout` limpia las salidas antes de confirmar, con un filtro que se instala una vez:

```bash
pip install nbstripout
nbstripout --install
```

Y Jupytext permite guardar el archivo `.ipynb` como un `.py` o un `.md` paralelo, que se lee y se compara como texto normal. Cualquiera de las dos sirve; lo importante es elegir una y usarla en todo el equipo.

**Los datos.** Un repositorio no es un disco de respaldo. Los datasets grandes, las bases SQLite y los archivos binarios de resultados no van al historial, porque cada cambio en un archivo grande queda guardado y el repositorio crece sin control. Si necesitas versionar datos, hay herramientas específicas como DVC, que guarda punteros en Git y los archivos en un almacenamiento aparte. Para un proyecto de estudio, alcanza con ignorar la carpeta `datos/` y documentar de dónde se obtienen los archivos.

**Los secretos.** Una clave que llegó a un commit está comprometida, aunque después la borres. Git guarda la historia, y cualquiera que clone el repositorio puede recuperarla. La respuesta correcta tiene dos partes: primero **revocar o rotar** la credencial, y después limpiar la historia si hace falta. Para lo segundo, `git filter-repo` reescribe el historial eliminando un archivo o un patrón:

```bash
git filter-repo --path .env --invert-paths
```

Es una operación destructiva que reescribe todos los hashes; hay que coordinarla con todo el equipo. Mucho mejor es no llegar ahí: un hook que detecte secretos antes del commit, como `detect-secrets` o `gitleaks`, cuesta cinco minutos de configuración y evita el incidente.

**La reproducibilidad.** Un proyecto de Python sin archivo de bloqueo no es reproducible: mañana una dependencia publica una versión nueva y el código deja de funcionar igual. Confirma `pyproject.toml` con las versiones declaradas, confirma `uv.lock` o `poetry.lock` con las versiones exactas y, si usas varias versiones de Python, agrega un `.python-version` para que las herramientas sepan cuál corresponde.

**La integración continua.** Un flujo mínimo de GitHub Actions corre las pruebas en cada `push` y en cada solicitud de integración:

```yaml
# .github/workflows/pruebas.yml
name: pruebas

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: python -m pip install -e ".[dev]"
      - run: python -m pytest -q
```

Ese archivo hace que el repositorio se pruebe solo. Si una rama rompe algo, la solicitud de integración lo muestra antes de que el cambio llegue a `main`. El mismo concepto existe en GitLab (`.gitlab-ci.yml`), en Bitbucket (Pipelines) y en casi cualquier plataforma de alojamiento.

> **Dato clave:** en un proyecto de Python, el `.gitignore` y el archivo de bloqueo son parte del código. El primero decide qué no viaja; el segundo garantiza que lo que viaja se reconstruya igual en otra máquina.

## 15. No todo es GitHub: alternativas

Git ganó la discusión, pero no la ganó solo, y sobre todo no la ganó para siempre. Para elegir con criterio conviene separar dos cosas que suelen ir juntas en la conversación: el **sistema de control de versiones**, que guarda la historia, y la **plataforma de alojamiento** (*forge*), que pone una interfaz web, revisión, issues y automatizaciones encima de esa historia.

Git es el sistema. GitHub es una plataforma. Cambiar de plataforma no cambia el sistema: tus repositorios siguen siendo Git y tus comandos siguen funcionando igual.

### Plataformas de alojamiento

| Plataforma | Quién la mantiene | Licencia | Dónde corre | Qué la distingue |
|---|---|---|---|---|
| GitHub | Microsoft | Propietaria | Nube | El ecosistema más grande; Actions, Codespaces, comunidad |
| GitLab | GitLab Inc. | Community (MIT) y Enterprise propietaria | Nube o servidor propio | CI/CD muy completo; se instala en tu infraestructura |
| Bitbucket | Atlassian | Propietaria | Nube o servidor propio | Integración con Jira y Confluence |
| Gitea | Comunidad | MIT | Servidor propio | Un binario liviano, fácil de instalar |
| Forgejo | Codeberg e. V. | GPL | Servidor propio | Fork comunitario de Gitea, con gobernanza abierta |
| Codeberg | Codeberg e. V. (sin fines de lucro, Alemania) | — | Nube | Alojamiento gratuito, sin publicidad, con Forgejo |
| SourceHut | SourceHut | AGPL | Nube o servidor propio | Sin JavaScript; flujo por correo y parches |
| Git por SSH | — | GPL (Git) | Servidor propio | Un servidor y `git init --bare`; sin interfaz |

GitHub sigue siendo la opción con más proyectos, más documentación y más integraciones. Es difícil de evitar si buscas trabajo o si quieres que otros encuentren tu código. Pero tiene dos costos que conviene tener presentes: es propietario y depende de una sola empresa, que ya cambió de dueño una vez.

GitLab es la alternativa más directa para equipos. Su edición comunitaria es software libre, se puede instalar en un servidor propio y trae integración continua incluida. Bitbucket tiene sentido si tu equipo ya vive en el ecosistema de Atlassian. Gitea y Forgejo son la opción cuando quieres algo liviano y autocontrolado: un servidor modesto alcanza para un equipo chico.

Codeberg es la opción de quienes buscan una plataforma sin fines de lucro y sin publicidad, pensada para proyectos de software libre. SourceHut va un paso más allá: funciona sin JavaScript, se usa desde el correo y está pensado para quien prefiere la terminal. Y en el extremo mínimo, cualquier servidor con SSH y un repositorio *bare* alcanza:

```bash
# en el servidor
git init --bare proyecto.git

# en tu máquina
git remote add origin usuario@servidor:/ruta/proyecto.git
git push -u origin main
```

### Sistemas de control de versiones

| Sistema | Modelo | Año | Qué lo hace distinto |
|---|---|---|---|
| Git | Distribuido | 2005 | Ramas baratas, velocidad, estándar de facto |
| Mercurial | Distribuido | 2005 | Interfaz más simple, historial inmutable por defecto |
| Fossil | Distribuido | 2006 | Todo en un archivo: repositorio, wiki, tickets y foro |
| Subversion | Centralizado | 2000 | Una sola historia en el servidor; todavía vivo en empresas |
| Perforce Helix | Centralizado | 1995 | Archivos enormes y binarios; industria de videojuegos |
| Jujutsu | Distribuido | 2019 | Capa sobre Git con historial mutable y deshacer universal |
| Radicle | Distribuido, punto a punto | 2019 | Repositorios sin servidor central, con identidad criptográfica |

Mercurial es el pariente más cercano de Git: resuelve el mismo problema con una interfaz más amable y un modelo de historial más estricto. Fossil, creado por el autor de SQLite, guarda el repositorio, el wiki, los tickets y un foro en un solo archivo, lo que lo vuelve ideal para proyectos chicos que quieren todo junto. Subversion sigue siendo común en empresas grandes con procesos centralizados, y Perforce domina donde hay que versionar archivos de varios gigabytes, como modelos 3D o assets de videojuegos.

Jujutsu es una de las propuestas más interesantes de los últimos años: funciona sobre repositorios Git, pero cambia la interfaz para que el historial sea mutable y cualquier operación se pueda deshacer. Radicle propone algo distinto: repositorios que se replican entre pares, sin depender de un servidor central, con identidad basada en criptografía.

> **Dato clave:** lo que aprendiste en este anexo no pertenece a GitHub. Commit, rama, merge, conflicto, historial y revisión son conceptos del modelo de control de versiones. Cambiar de plataforma cambia la interfaz; cambiar de sistema cambia los comandos, pero no la idea.

Si algún día quieres migrar un repositorio, el camino es más simple de lo que parece: `git clone --mirror` trae todo el historial con sus ramas y etiquetas, y `git push --mirror` lo publica en el destino. Las plataformas suelen ofrecer importadores que hacen ese trabajo por ti.

## 16. Práctica guiada

Llegó el momento de ensuciarse las manos. Haz estas prácticas en una carpeta nueva y vacía, nunca dentro de un proyecto que ya tenga historial. Si el directorio está dentro de otro repositorio, `git init` crea un repositorio anidado y las cosas se complican.

### Ejercicio 1: el primer repositorio y el `.gitignore`

1. Crea una carpeta `practica-git` y entra en ella.
2. Ejecuta `git init -b main`.
3. Crea un archivo `analisis.py` con una función `promedio(datos)`.
4. Crea un `.gitignore` con las líneas de la sección 6.
5. Ejecuta `git status` y confirma que `analisis.py` aparece como archivo nuevo.
6. Ejecuta `git add .` y `git commit -m "Agrega cálculo de promedio"`.

**Verificación:** `git log --oneline` muestra un commit. Crea un archivo `__pycache__/prueba.pyc` y ejecuta `git status`: no debe aparecer.

### Ejercicio 2: un conflicto a propósito

1. Crea una rama `feature/validacion` con `git switch -c feature/validacion`.
2. En esa rama, cambia la línea del `return` de `promedio` para que devuelva `0.0` si la lista está vacía. Confirma.
3. Vuelve a `main` con `git switch main`.
4. En `main`, cambia la misma línea de otra forma, por ejemplo lanzando una excepción. Confirma.
5. Ejecuta `git merge feature/validacion`.

**Verificación:** Git reporta un conflicto. Abre el archivo, mira los marcadores, elige una solución, ejecuta `git add analisis.py` y `git merge --continue`. Después prueba `git log --graph --oneline` y localiza el commit de fusión.

### Ejercicio 3: limpiar la historia con rebase

1. En una rama nueva, haz tres commits pequeños sobre el mismo archivo, uno de ellos con un mensaje poco claro.
2. Ejecuta `git rebase -i HEAD~3`.
3. Marca el segundo commit como `squash` y reescribe el mensaje combinado.
4. Guarda y cierra el editor.

**Verificación:** `git log --oneline` muestra dos commits en lugar de tres, con un mensaje que explica el cambio completo. Compara el resultado con `git reflog` y observa que los commits viejos siguen ahí, accesibles por hash.

### Ejercicio 4: recuperar lo perdido

1. Crea una rama `experimento`, haz un commit y bórrala con `git branch -D experimento`.
2. Ejecuta `git reflog` y localiza el hash del commit.
3. Crea una rama nueva apuntando a ese hash con `git branch recuperada <hash>`.
4. Cambia a ella con `git switch recuperada`.

**Verificación:** el archivo y el commit vuelven a estar disponibles. Este es el mismo procedimiento que se usa para recuperar un `reset --hard` accidental.

### Ejercicio 5: cazar un bug con `bisect`

1. En un repositorio con varios commits, introduce a propósito un error en un commit intermedio: por ejemplo, cambia `promedio` para que divida por `len(datos) - 1`.
2. Escribe una prueba con `pytest` que falle con ese error y pase con el código correcto.
3. Ejecuta `git bisect start`, marca el commit actual como `bad` y el primero como `good`.
4. Ejecuta `git bisect run python -m pytest -q`.

**Verificación:** Git identifica el commit que introdujo el error sin que tengas que revisar uno por uno. Al terminar, `git bisect reset` te devuelve a la rama original.

### Ejercicio 6: colaborar sin plataforma

1. Crea un repositorio *bare* en otra carpeta: `git init --bare ../remoto.git`.
2. Agrégalo como remoto: `git remote add origin ../remoto.git`.
3. Publica `main` con `git push -u origin main`.
4. Clona el repositorio en una carpeta distinta con `git clone ../remoto.git copia`.
5. En la copia, crea una rama, haz un commit y publícala.
6. En el original, ejecuta `git fetch` y revisa `git log --all --oneline --graph`.

**Verificación:** las dos carpetas comparten la misma historia. Este ejercicio reproduce, sin ninguna plataforma, lo que hace GitHub por debajo: un repositorio central y varios clones que se sincronizan con `fetch` y `push`.

## 17. Chuleta de rescate

Esta tabla es para el día en que algo salió mal y no quieres leer seis secciones. Busca tu situación y copia el comando. La marca ⚠️ significa «lee antes de ejecutar».

| Me pasó esto | Qué hago |
|---|---|
| Me equivoqué en el mensaje del último commit | `git commit --amend -m "Mensaje nuevo"` |
| Me olvidé un archivo en el último commit | `git add archivo && git commit --amend --no-edit` |
| Quiero deshacer el último commit y conservar los cambios | `git reset HEAD~1` |
| Quiero deshacer y borrar todo lo del último commit | `git reset --hard HEAD~1` ⚠️ |
| Quiero sacar un archivo del área de preparación | `git restore --staged archivo` |
| Quiero descartar los cambios de un archivo | `git restore archivo` ⚠️ |
| Confirmé en la rama equivocada y todavía no publiqué | `git switch -c rama-correcta`, luego `git switch main` y `git reset --hard origin/main` ⚠️ |
| Borré una rama sin fusionar | `git reflog` y después `git branch recuperada <hash>` |
| Hice un `reset --hard` y perdí commits | `git reflog` y después `git reset --hard <hash>` |
| Quiero juntar los últimos tres commits en uno | `git rebase -i HEAD~3` y marcar `squash` |
| Quiero mover un commit a otra rama | `git cherry-pick <hash>` en la rama destino |
| Necesito guardar cambios para cambiar de rama | `git stash -u` y después `git stash pop` |
| El `push` fue rechazado | `git fetch`, luego `git rebase origin/main` o `git merge origin/main` |
| Reescribí mi rama y el `push` falla | `git push --force-with-lease` |
| Quiero ver qué cambió un commit | `git show <hash>` |
| Quiero ver quién tocó una línea | `git blame archivo` |
| Quiero saber cuándo apareció un texto | `git log -S "texto" --oneline` |
| Quiero seguir la historia de una función | `git log -L :funcion:archivo.py` |
| Algo se rompió y no sé en qué commit | `git bisect start`, `git bisect bad`, `git bisect good <tag>` |
| Quiero trabajar en dos ramas a la vez | `git worktree add ../otra-rama rama` |
| El merge dejó conflictos y me arrepiento | `git merge --abort` |
| El rebase se complicó | `git rebase --abort` |
| Quiero recuperar un archivo de otra rama | `git restore --source=otra-rama -- archivo` |
| Confirmé un secreto | Rotar la credencial y después `git filter-repo` ⚠️ |
| Quiero dejar de rastrear un archivo que ya está confirmado | `git rm --cached archivo` y agregarlo a `.gitignore` |

## 18. Cierre y conceptos clave

El recorrido empezó con una carpeta llena de `v1`, `v2` y `final_final`, y terminó en un grafo de commits que se puede clonar, comparar y fusionar desde cualquier lugar del mundo. En el medio aparecieron `diff`, que convirtió dos archivos en una receta; `patch`, que hizo viajar esa receta por correo; SCCS, RCS, CVS y Subversion, que aprendieron a guardar el recetario; y Git, que en 2005 repartió el recetario completo en cada máquina. GitHub y las demás plataformas agregaron la capa social, pero no cambiaron el modelo.

**La idea central: un repositorio no es una carpeta con copias, es un historial de decisiones.**

Cada commit guarda un estado y una intención. Cada rama es una línea de tiempo paralela. Cada merge es una decisión sobre cómo se encuentran dos líneas. Y cada conflicto es el momento en que esa decisión no se puede delegar a la herramienta.

Antes de cerrar, repasa esta lista y asegúrate de que cada punto te resulte familiar:

- [ ] `diff` describe un cambio como diferencias, no como copia completa; el formato unificado agrega contexto y es el que usa Git.
- [ ] `patch` aplica un diff sobre otra copia; así viajó el software antes de los repositorios distribuidos.
- [ ] SCCS, RCS, CVS y Subversion son centralizados: hay una sola historia en un servidor.
- [ ] Git es distribuido: cada clon tiene el historial completo y puede trabajar sin conexión.
- [ ] Git y GitHub no son lo mismo: Git es el sistema, GitHub es una plataforma que lo aloja.
- [ ] Un commit es inmutable y se identifica por un hash; una rama es un puntero que avanza.
- [ ] `git add` prepara; `git commit` confirma; `git push` publica. Son tres pasos distintos.
- [ ] `.gitignore` evita que archivos regenerables o secretos entren al historial, pero no saca lo que ya está confirmado.
- [ ] Un merge conserva la historia; un rebase la reescribe. No rebasees historia compartida.
- [ ] `reset` mueve la rama y puede borrar trabajo; `revert` agrega un commit que deshace. Para historia publicada, `revert`.
- [ ] `reflog` recupera commits y ramas que ya no están en ninguna referencia.
- [ ] `bisect` encuentra el commit que rompió algo con una búsqueda binaria.
- [ ] En Python, `.venv/`, `__pycache__/`, `.env` y los datos pesados no van al repositorio; el archivo de bloqueo sí.
- [ ] Los notebooks se limpian con `nbstripout` o se versionan como texto con Jupytext.
- [ ] Los secretos se rotan primero y se limpian después; un hook de detección evita el problema.
- [ ] Las alternativas existen: GitLab, Bitbucket, Gitea, Forgejo, Codeberg, SourceHut, y también Mercurial, Fossil, Subversion, Perforce, Jujutsu y Radicle.

### Para seguir leyendo

- [Pro Git](https://git-scm.com/book/es/v2), el libro oficial y gratuito, en español.
- [Documentación de Git](https://git-scm.com/docs), la referencia de cada comando.
- [Learn Git Branching](https://learngitbranching.js.org/?locale=es_ES), un entorno interactivo para practicar ramas y merges.
- [Oh Shit, Git!?!](https://ohshitgit.com/es), recetas para salir de los errores más comunes.
- [Think Like (a) Git](https://think-like-a-git.net/), una explicación del grafo que hay debajo de los comandos.
- [Documentación de `difflib`](https://docs.python.org/es/3/library/difflib.html), el módulo de diferencias de la biblioteca estándar.
- [pre-commit](https://pre-commit.com/), el framework de hooks para Python.
- [nbstripout](https://github.com/kynan/nbstripout), el filtro que limpia las salidas de los notebooks.
- [DVC](https://dvc.org/), versionado de datos y modelos.
- [Conventional Commits](https://www.conventionalcommits.org/es/v1.0.0/), la convención de mensajes que habilita changelogs automáticos.
- [Semantic Versioning](https://semver.org/lang/es/), la especificación de versiones `MAYOR.MENOR.PARCHE`.
- [Historia de `diff`](https://en.wikipedia.org/wiki/Diff) y [historia de Git](https://en.wikipedia.org/wiki/Git), para quien quiera seguir tirando del hilo.
