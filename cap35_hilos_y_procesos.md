# Capítulo 35 — Hilos y procesos: varios a la vez (o eso parece)

Son las nueve de la noche y la cocina del restaurante tiene tres pedidos: un café, una tostada y un jugo. Una sola persona puede hacerlos de a uno: primero el café, después la tostada, al final el jugo. También puede poner la pava, mientras espera que hierva cortar el pan, y mientras se tuesta servir el jugo. Y si hay tres personas en la cocina, cada una agarra un pedido y los tres salen casi al mismo tiempo. Las tres formas de trabajar existen en Python, se llaman *secuencial*, *concurrente* y *paralelo*, y elegir mal la que corresponde es una de las maneras más comunes de escribir un programa que funciona pero es lentísimo.

En el capítulo 22, el árbol quedó con una advertencia al pie: si viviera compartido entre hilos, dos inserciones simultáneas podrían pisarse y corromper la estructura, y la solución sería un bloqueo que dejara entrar a un hilo por vez. En el capítulo 23 pasó algo parecido con el grafo: la pregunta de qué ocurre cuando dos procesos tocan la red al mismo tiempo quedó anotada para más adelante. Este es el capítulo donde esas dos deudas se pagan, con código que ejecuta, se rompe y se arregla delante de vos.

La promesa de fondo es más ambiciosa: entender por qué un programa que hace muchas llamadas de red tarda ocho segundos cuando podría tardar dos, por qué agregar hilos a un cálculo lo puede hacer más lento, y qué significa exactamente esa frase que aparece en todos lados, el *GIL*, que durante treinta años limitó el paralelismo real en Python y que desde hace poco se puede apagar.

---

## 1. Tres palabras que se confunden todo el tiempo

Antes de tocar una sola línea de código conviene separar tres ideas que en la conversación diaria se usan como sinónimos y no lo son.

**Secuencial** es hacer una cosa después de otra. Es lo que hace un programa normal, sin nada especial, y para muchas tareas es la respuesta correcta: simple, predecible, fácil de depurar.

**Concurrente** es ocuparse de varias tareas a la vez, aunque sea de a una por vez. El cocinero que pone la pava y mientras espera corta el pan no está haciendo dos cosas al mismo tiempo con las manos: está administrando la espera. La concurrencia es una propiedad del diseño: el programa tiene varias tareas vivas y las va alternando.

**Paralelo** es ejecutar varias tareas exactamente al mismo tiempo, en distintos núcleos del procesador. Es una propiedad del hardware: hacen falta dos o más unidades de ejecución disponibles.

```text
secuencial:  [café][tostada][jugo]                    un cocinero, de a uno

concurrente: [café..][tostada..][jugo..]              un cocinero, se turna
             (mientras la pava hierve, corta el pan)

paralelo:    [café....]
             [tostada..]                              tres cocineros
             [jugo....]
```

La concurrencia puede existir en una máquina con un solo núcleo. El paralelismo, no. Y un programa puede ser paralelo sin tener nada que administrar: si cada núcleo se ocupa de un pedazo del mismo cálculo y nadie se coordina con nadie, hay velocidad pero no hay tareas que alternar.

> **Dato clave:** la concurrencia es una decisión de diseño del programa; el paralelismo depende del hardware. Python puede darte las dos cosas, pero con herramientas distintas: hilos para lo primero, procesos para lo segundo.

---

## 2. Primero, la tarea: esperar o calcular

Antes de elegir una herramienta hay que mirar la tarea, porque no todas las demoras son iguales. Hay tareas que tardan porque **esperan** algo del mundo exterior: la respuesta de un servidor, el disco, la red. Y hay tareas que tardan porque **calculan**: sumar, comparar, recorrer una estructura.

La diferencia no es filosófica, se puede medir. `time.perf_counter()` mide tiempo de reloj: cuánto tardó el mundo. `time.process_time()` mide tiempo de CPU: cuánto trabajó el procesador en este proceso.

```python
import time

def consultar_estado():
    time.sleep(0.2)
    return "en camino"

inicio_reloj = time.perf_counter()
inicio_cpu = time.process_time()
consultar_estado()
espera_reloj = time.perf_counter() - inicio_reloj
espera_cpu = time.process_time() - inicio_cpu

inicio_reloj = time.perf_counter()
inicio_cpu = time.process_time()
total = sum(i * i for i in range(3_000_000))
calcula_reloj = time.perf_counter() - inicio_reloj
calcula_cpu = time.process_time() - inicio_cpu

print(f"esperar: reloj {espera_reloj:.2f}s | cpu {espera_cpu:.3f}s")
print(f"calcular: reloj {calcula_reloj:.2f}s | cpu {calcula_cpu:.3f}s")
print(f"resultado: {total}")
```

La primera línea muestra una demora de dos décimas de reloj y prácticamente cero de CPU: durante ese tiempo el proceso no hizo nada, solo esperó. La segunda muestra reloj y CPU casi iguales: todo el tiempo transcurrido fue trabajo del procesador.

> **Dato clave:** si el tiempo se va esperando, el programa está *limitado por entrada/salida* (I/O-bound). Si el tiempo se va calculando, está *limitado por CPU* (CPU-bound). La respuesta a "¿hilos o procesos?" depende de cuál de las dos sea tu tarea.

Esta distinción no es un tecnicismo: es la que decide todo el resto del capítulo. Un programa que descarga cien páginas web pasa el 99 % del tiempo esperando; uno que comprime cien imágenes pasa el 99 % del tiempo calculando. El primero se acelera con hilos. El segundo, con procesos.

---

## 3. El GIL: el candado que vino de fábrica

CPython, la implementación de Python que usás todos los días, tiene un candado global que se llama *Global Interpreter Lock*, o GIL. La regla es simple: **un solo hilo puede ejecutar bytecode de Python a la vez**. Si tenés cuatro hilos y cuatro núcleos, no hay cuatro hilos ejecutando a la vez: hay uno ejecutando y tres esperando su turno, turnándose cada pocos milisegundos.

La razón histórica es la administración de memoria. CPython cuenta referencias para saber cuándo liberar un objeto, y ese contador es un número compartido que hay que actualizar cada vez que se crea o se destruye una referencia. Proteger ese contador con candados finos resultó, a fines de los ochenta, mucho más caro en rendimiento que un único candado grueso. El GIL también les simplificó la vida a los autores de extensiones en C, que podían escribir código sin preocuparse por la concurrencia.

Los números de este capítulo, salvo los de la sección 12, son los del Python que se instala por defecto: el que trae GIL. Si estás usando el build sin GIL, varios de los experimentos van a dar distinto, y eso también es parte de la historia.

El resultado práctico se ve en dos experimentos. Cuatro tareas de espera, primero de a una y después con hilos:

```python
import threading
import time

def esperar():
    time.sleep(0.2)

def calcular(n=6_000_000):
    total = 0
    for i in range(n):
        total += i * i
    return total

def medir(funcion, veces, con_hilos):
    inicio = time.perf_counter()
    if con_hilos:
        hilos = [threading.Thread(target=funcion) for _ in range(veces)]
        for hilo in hilos:
            hilo.start()
        for hilo in hilos:
            hilo.join()
    else:
        for _ in range(veces):
            funcion()
    return time.perf_counter() - inicio

print(f"esperar secuencial:  {medir(esperar, 4, False):.2f}s")
print(f"esperar con hilos:   {medir(esperar, 4, True):.2f}s")
print(f"calcular secuencial: {medir(calcular, 4, False):.2f}s")
print(f"calcular con hilos:  {medir(calcular, 4, True):.2f}s")
```

Las dos primeras líneas muestran la diferencia entre 0,80 y 0,20 segundos: con hilos, las cuatro esperas ocurrieron a la vez. Las dos últimas muestran dos números casi iguales, alrededor de 0,85 segundos cada uno: los hilos no aceleraron el cálculo ni un poco.

La explicación está en que `time.sleep()` **libera el GIL** mientras espera. Cuando un hilo se va a dormir, suelta el candado para que otro pueda avanzar. Lo mismo ocurre en cada operación de entrada/salida: leer un archivo, abrir un socket, esperar la respuesta de un servidor. En cambio, sumar en un bucle no libera nada: el hilo tiene el GIL, lo necesita, y los demás esperan.

> **Dato clave:** el GIL no impide la concurrencia, impide el paralelismo entre hilos de Python. Mientras una tarea espera, las demás avanzan. Mientras una tarea calcula, las demás miran.

El intérprete decide cuándo cambiar de hilo cada `sys.getswitchinterval()` segundos, que por defecto son cinco milésimas:

```python
import sys

print(sys.getswitchinterval())
```

```text
0.005
```

Ese valor se puede bajar, y durante años fue un truco para que ciertos programas con hilos respondieran mejor. Hoy casi nunca hace falta tocarlo, y tocarlo a la ligera empeora el rendimiento general porque multiplica los cambios de contexto.

Hay un detalle que suele sorprender: el GIL también protege al programador de sí mismo. Muchas operaciones que parecen atómicas lo son en la práctica, no porque el lenguaje lo garantice, sino porque el intérprete no cambia de hilo en el medio. Eso hace que las carreras de datos aparezcan solo a veces, en la máquina de otro, un martes a la noche. En la sección 5 vas a ver el fenómeno de cerca.

---

## 4. Un hilo es un hilo: `threading`

La herramienta para trabajar con hilos viene en la biblioteca estándar y se llama, sin sorpresas, `threading`. Un objeto `Thread` recibe una función y sus argumentos, arranca con `start()` y se espera con `join()`.

```python
import threading
import time

def repartir(nombre, demora):
    print(f"{nombre}: sale")
    time.sleep(demora)
    print(f"{nombre}: vuelve")

inicio = time.perf_counter()
alma = threading.Thread(target=repartir, args=("Alma", 0.10))
beto = threading.Thread(target=repartir, args=("Beto", 0.05))
alma.start()
beto.start()
alma.join()
beto.join()
print(f"total: {time.perf_counter() - inicio:.2f}s")
print("¿Alma sigue viva?", alma.is_alive())
```

El total es de una décima de segundo, no de quince centésimas: los dos repartidores salieron juntos. El orden de las primeras dos líneas puede cambiar de una corrida a otra, y eso ya es una advertencia: cuando hay hilos, el orden de las impresiones no está garantizado.

`join()` es el equivalente a "esperá a que termine". Sin él, el programa principal podría seguir y terminar antes que los hilos, y en CPython eso no pasa: el intérprete espera a los hilos no demonio antes de salir. Pero esperarlos explícitamente te deja medir, recolectar resultados y saber si algo falló.

Hay dos variantes que conviene conocer:

```python
import threading
import time

def vigilar():
    while True:
        time.sleep(0.05)

vigia = threading.Thread(target=vigilar, daemon=True, name="vigia")
vigia.start()
print("activos:", threading.active_count())
print("nombre:", vigia.name)
print("el programa puede terminar sin esperar al vigía")
```

La primera línea imprime dos: el hilo principal y el vigía. Un hilo *demonio* (`daemon=True`) no impide que el programa termine: cuando el principal sale, los demonios se cortan sin ceremonia. Es lo que querés para un vigilante de fondo, y lo que no querés para una tarea cuyos resultados vas a necesitar. El parámetro `name` solo sirve para leer los registros con más claridad, pero cuando hay veinte hilos y un error, agradecés haberlos bautizado.

> **Buenas prácticas:** todo hilo que crees debería tener un `join()` en algún lado, salvo que sea demonio a propósito. Un hilo sin esperar es una tarea de la que nadie sabe si terminó, y un programa que cierra mientras otro hilo escribe un archivo es una receta para archivos a medias.

Crear hilos a mano, uno por tarea, funciona para tres o cuatro. Para cien, no: cada hilo consume memoria y el sistema operativo tiene límites. Más adelante en el capítulo vas a ver `concurrent.futures` y las colas, que resuelven el problema de administrar muchos. Antes hace falta entender qué se rompe cuando dos hilos se pelean por el mismo dato.

---

## 5. La carrera: cuando dos leen lo mismo

Un hilo que solo lee no molesta a nadie. El problema aparece cuando dos hilos escriben sobre el mismo dato, y sobre todo cuando la escritura no es una sola operación atómica sino varias.

Mirá el contador más simple del mundo:

```python
import threading

class Contador:
    def __init__(self):
        self.valor = 0

    def sumar(self):
        self.valor += 1

def sumar_muchas(contador, veces):
    for _ in range(veces):
        contador.sumar()

contador = Contador()
hilos = [threading.Thread(target=sumar_muchas, args=(contador, 100_000)) for _ in range(4)]
for hilo in hilos:
    hilo.start()
for hilo in hilos:
    hilo.join()

print("esperado:", 400_000)
print("obtenido:", contador.valor)
```

Si lo corrés con el Python de fábrica, probablemente obtengas `400000` y `400000`. Y ese es justamente el problema: el resultado correcto no demuestra que el código sea correcto. La línea `self.valor += 1` no es una operación, son tres: leer el valor, sumarle uno, escribir el resultado. Si el intérprete cambia de hilo entre la lectura y la escritura, el segundo hilo lee el valor viejo y el primer incremento se pierde.

En el Python con GIL, el intérprete no cambió de hilo en el medio porque los cambios de hilo ocurren en puntos concretos, y el bucle del `for` es uno de ellos: el cambio cae entre dos llamadas a `sumar()`, nunca en el medio. Es una casualidad de la implementación, no una garantía del lenguaje. Y depende del código: si entre la lectura y la escritura hay una llamada que libera el GIL, la ventana se abre de par en par. En el build sin GIL, la misma versión suele dar bastante menos de cuatrocientos mil, sin que hayas tocado una línea.

Eso es exactamente lo que hace la siguiente versión. `time.sleep(0)` no duerme nada: le pide al intérprete que libere el GIL y vuelva a tomar el control, o sea, que le dé la oportunidad a otro hilo de entrar justo en el peor momento posible. Es lo mismo que provoca, en la vida real, una consulta a la base de datos o un `print` en el medio de una actualización.

```python
import threading
import time

class ContadorLento:
    def __init__(self):
        self.valor = 0

    def sumar(self):
        actual = self.valor        # leo
        time.sleep(0)              # cedo el turno (como una llamada de red)
        self.valor = actual + 1    # escribo lo que leí

def sumar_muchas(contador, veces):
    for _ in range(veces):
        contador.sumar()

contador = ContadorLento()
hilos = [threading.Thread(target=sumar_muchas, args=(contador, 2000)) for _ in range(4)]
for hilo in hilos:
    hilo.start()
for hilo in hilos:
    hilo.join()

print("esperado:", 8000)
print("obtenido:", contador.valor)
```

Ahora el resultado está por el suelo: muy por debajo de ocho mil. Se pierde la mayor parte de los incrementos, porque los cuatro hilos leyeron el mismo valor y escribieron el mismo resultado encima.

Esta es una **condición de carrera** (*race condition*): el resultado depende de en qué orden el planificador del sistema operativo decidió ejecutar los hilos. El programa no está roto de una manera visible: no hay excepción, no hay mensaje de error. Simplemente da mal.

> **Dato clave:** una carrera no se detecta leyendo la salida, porque la salida correcta es posible. Se detecta leyendo el código y preguntando qué pasa si otro hilo entra justo entre la lectura y la escritura de cualquier dato compartido.

---

## 6. El candado: `Lock`

La solución clásica es un candado: un objeto que un hilo puede tomar y que nadie más puede tomar hasta que lo suelte. Mientras un hilo está dentro de la sección crítica, los demás esperan. En Python se llama `threading.Lock` y se usa con `with`, que garantiza que el candado se libere aunque haya una excepción en el medio.

```python
import threading
import time

class ContadorSeguro:
    def __init__(self):
        self.valor = 0
        self.candado = threading.Lock()

    def sumar(self):
        with self.candado:
            actual = self.valor
            time.sleep(0)
            self.valor = actual + 1

def sumar_muchas(contador, veces):
    for _ in range(veces):
        contador.sumar()

contador = ContadorSeguro()
hilos = [threading.Thread(target=sumar_muchas, args=(contador, 2000)) for _ in range(4)]
for hilo in hilos:
    hilo.start()
for hilo in hilos:
    hilo.join()

print("obtenido:", contador.valor)
```

Ahora sí: `8000`, siempre, corrida tras corrida. El candado no hizo que el código fuera más rápido; lo hizo correcto, que es lo primero.

El objeto tiene tres operaciones que vale la pena conocer por separado, aunque en la práctica se use `with`:

```python
import threading

candado = threading.Lock()
print("libre:", not candado.locked())
candado.acquire()
print("tomado:", candado.locked())
print("segundo intento:", candado.acquire(timeout=0.1))
candado.release()
print("liberado:", not candado.locked())
```

La tercera línea es la interesante: `acquire(timeout=0.1)` devuelve `False` en lugar de quedarse esperando para siempre. Ese `timeout` es la diferencia entre un programa que se cuelga y uno que reporta que algo salió mal.

Hay dos trampas clásicas con los candados. La primera es el **interbloqueo** (*deadlock*): dos hilos, dos candados, cada uno toma uno y espera el otro. Ninguno suelta, nadie avanza, el programa queda congelado sin mensaje de error. La forma de evitarlo es acordar un orden global para tomar los candados, siempre el mismo en todo el programa.

La segunda es el **candado recursivo**. Si una función que ya tiene el candado llama a otra que intenta tomarlo de nuevo, con un `Lock` común el programa se bloquea contra sí mismo. Para esos casos existe `threading.RLock`, que deja que el mismo hilo lo tome varias veces y lleva la cuenta:

```python
import threading

recursivo = threading.RLock()
with recursivo:
    with recursivo:
        print("el mismo hilo puede entrar dos veces")
```

> **Buenas prácticas:** usá `Lock` y no `RLock` por defecto. El recursivo esconde un problema de diseño: si una función necesita tomar el mismo candado dos veces, probablemente la sección crítica esté mal delimitada. El `RLock` es un parche útil, no una mejora.

Un candado resuelve la exclusión, pero no resuelve la comunicación. Si un hilo produce datos y otro los consume, hacen falta otras herramientas: un evento para avisar que algo pasó, un semáforo para limitar cuántos entran a la vez, una cola para pasar objetos de un hilo a otro sin que se pisen. Esas son las que vienen ahora.

---

## 7. Las otras herramientas: `Event`, `Semaphore`, `Queue`

Un `Event` es una bandera compartida. Un hilo la espera con `wait()` y otro la levanta con `set()`. Sirve para decir "ya está listo" o "hay que parar".

```python
import threading
import time

terminado = threading.Event()

def trabajar():
    while not terminado.is_set():
        time.sleep(0.01)
    print("trabajador: me detengo")

hilo = threading.Thread(target=trabajar)
hilo.start()
time.sleep(0.05)
terminado.set()
hilo.join()
print("principal: listo")
```

La salida es ordenada: primero el trabajador avisa que se detiene, después el principal confirma que terminó. Sin el evento, el trabajador no tendría manera de enterarse de que había que parar, salvo consultando una variable global, que es lo mismo pero con más pasos.

Un `Semaphore` es un candado con contador: deja pasar hasta *n* hilos a la vez. Sirve para limitar el consumo de un recurso escaso, como las conexiones a una base de datos o las descargas simultáneas contra un servidor que no perdona.

```python
import threading
import time

permisos = threading.Semaphore(2)
activos = 0
maximo = 0
candado = threading.Lock()

def visitar():
    global activos, maximo
    with permisos:
        with candado:
            activos += 1
            maximo = max(maximo, activos)
        time.sleep(0.02)
        with candado:
            activos -= 1

hilos = [threading.Thread(target=visitar) for _ in range(6)]
for hilo in hilos:
    hilo.start()
for hilo in hilos:
    hilo.join()

print("máximo a la vez:", maximo)
```

Seis hilos, pero nunca más de dos adentro: el máximo es `2`. Fijate que el contador `activos` también necesita su candado; el semáforo limita la entrada, pero no protege las cuentas que hacés adentro.

La herramienta más útil de las tres es `queue.Queue`: una cola segura para usar entre hilos. Tiene `put()` y `get()` con espera incorporada, y no hace falta candado porque ya lo tiene adentro. Es la manera estándar de pasar trabajo de un productor a varios consumidores.

```python
import queue
import threading

pedidos = queue.Queue()
resultados = []

def consumir():
    while True:
        pedido = pedidos.get()
        if pedido is None:
            return
        resultados.append(pedido * 2)
        pedidos.task_done()

trabajadores = [threading.Thread(target=consumir) for _ in range(3)]
for trabajador in trabajadores:
    trabajador.start()
for numero in range(6):
    pedidos.put(numero)
for _ in trabajadores:
    pedidos.put(None)
for trabajador in trabajadores:
    trabajador.join()

print("procesados:", len(resultados))
print("suma:", sum(resultados))
```

El `None` es la señal de cierre: cada trabajador lo lee, corta su bucle y termina. `task_done()` le avisa a la cola que ese ítem ya fue procesado, y sirve para que `join()` sobre la cola espere a que no quede trabajo pendiente. La suma es `30`, siempre, aunque el orden en que se procesaron los pedidos no se pueda predecir.

> **Dato clave:** `Queue` es la forma recomendada de comunicar hilos. Pasás mensajes, no referencias a estructuras compartidas. Si dos hilos solo se hablan por una cola, casi no hay carreras posibles.

Con esto ya están las piezas. Ahora toca la parte que quedó prometida en el capítulo 22: romper el árbol a propósito y arreglarlo con un candado.

---

## 8. La promesa del árbol

En el capítulo 22, `ArbolBinario` insertaba y buscaba sin preocuparse por nadie más. La advertencia decía que, compartido entre hilos, dos inserciones simultáneas podían pisarse. Para verlo alcanza con un árbol mínimo, el mismo de aquel capítulo, más una subclase que se toma su tiempo justo en el hueco peligroso: el momento en que descubrió que hay que crear un nodo nuevo y todavía no lo colgó.

```python
import threading
import time

class Nodo:
    def __init__(self, valor):
        self.valor = valor
        self.izquierdo = None
        self.derecho = None

class Arbol:
    def __init__(self):
        self.raiz = None

    def insertar(self, valor):
        self.raiz = self._insertar(self.raiz, valor)

    def _insertar(self, nodo, valor):
        if nodo is None:
            return Nodo(valor)
        if valor < nodo.valor:
            nodo.izquierdo = self._insertar(nodo.izquierdo, valor)
        else:
            nodo.derecho = self._insertar(nodo.derecho, valor)
        return nodo

    def inorden(self):
        salida = []
        self._inorden(self.raiz, salida)
        return salida

    def _inorden(self, nodo, salida):
        if nodo:
            self._inorden(nodo.izquierdo, salida)
            salida.append(nodo.valor)
            self._inorden(nodo.derecho, salida)

class ArbolLento(Arbol):
    def _insertar(self, nodo, valor):
        if nodo is None:
            time.sleep(0.05)
            return Nodo(valor)
        return super()._insertar(nodo, valor)

arbol = ArbolLento()
arbol.insertar(10)
hilos = [threading.Thread(target=arbol.insertar, args=(valor,)) for valor in (20, 30)]
for hilo in hilos:
    hilo.start()
for hilo in hilos:
    hilo.join()

print(arbol.inorden())
```

El árbol arranca con el `10`. Los dos hilos insertan `20` y `30`, valores distintos, en ramas distintas: en teoría el resultado debería ser `[10, 20, 30]`. En la práctica falta uno. Ambos hilos llegaron al hueco del nodo derecho del `10`, los dos vieron `None`, los dos crearon su nodo y el último en escribir ganó. El otro quedó flotando en la memoria, sin nadie que lo apunte.

Podés correrlo varias veces y ver las dos variantes: a veces sobrevive el `20`, a veces el `30`. Lo que no vas a ver es a los dos. La estructura no lanzó ninguna excepción: quedó silenciosamente incompleta, que es la peor clase de error.

La solución es la que anunciaba el capítulo: un candado que envuelva la operación completa.

```python
class ArbolSeguro(ArbolLento):
    def __init__(self):
        super().__init__()
        self.candado = threading.Lock()

    def insertar(self, valor):
        with self.candado:
            super().insertar(valor)

arbol = ArbolSeguro()
arbol.insertar(10)
hilos = [threading.Thread(target=arbol.insertar, args=(valor,)) for valor in (20, 30)]
for hilo in hilos:
    hilo.start()
for hilo in hilos:
    hilo.join()

print(arbol.inorden())
```

Ahora sí: `[10, 20, 30]`. El segundo hilo espera afuera mientras el primero recorre y cuelga su nodo, y cuando entra ya ve la estructura completa.

> **Buenas prácticas:** el candado va alrededor de la operación lógica completa, no alrededor de la línea que asigna. En el árbol, proteger solo `self.raiz = ...` no sirve de nada: la carrera está en el recorrido y en la decisión de crear el nodo. Si el candado no cubre toda la sección crítica, no cubre nada.

El precio es que las inserciones dejan de ser simultáneas: el árbol se vuelve un recurso de a uno por vez. Para un árbol que se consulta mucho y se modifica poco, eso es aceptable. Para uno que recibe millones de inserciones por segundo, hay estructuras concurrentes específicas, con candados por rama, que quedan fuera de este libro.

Y queda la otra promesa, la del capítulo 23: dos procesos tocando el mismo grafo. Ahí el problema es distinto, porque los procesos ni siquiera comparten la memoria donde vive el grafo. Antes de llegar a eso, falta la manera cómoda de manejar muchos hilos sin contar hilos a mano.

---

## 9. `concurrent.futures`: la misma idea, mejor API

Armar listas de hilos, arrancarlos y esperarlos funciona, pero es ruido. La biblioteca estándar trae una capa más alta, `concurrent.futures`, con dos ejecutores: `ThreadPoolExecutor` para hilos y `ProcessPoolExecutor` para procesos. La interfaz es la misma, y eso permite cambiar de uno a otro cambiando una palabra.

Un *pool* es un grupo de trabajadores reutilizables. En lugar de crear un hilo por tarea, se crean cuatro y se les va dando trabajo de una cola interna. `map()` reparte y devuelve los resultados en el orden de la entrada; `submit()` devuelve un *futuro*, un objeto que promete un resultado que todavía no existe.

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
import time

def consultar(paquete):
    time.sleep(0.05)
    return f"{paquete}: entregado"

paquetes = [f"P-{numero:03d}" for numero in range(8)]

inicio = time.perf_counter()
with ThreadPoolExecutor(max_workers=4) as ejecutor:
    resultados = list(ejecutor.map(consultar, paquetes))
print(f"map: {time.perf_counter() - inicio:.2f}s")
print(resultados[0], "|", resultados[-1])

with ThreadPoolExecutor(max_workers=3) as ejecutor:
    futuros = [ejecutor.submit(consultar, paquete) for paquete in paquetes]
    completados = 0
    for futuro in as_completed(futuros):
        completados += 1
print("completados:", completados)
print("uno cualquiera:", futuros[3].result())
```

Ocho consultas de cincuenta milisegundos en cuatro trabajadores tardan alrededor de una décima de segundo, no cuatro. `map()` devuelve los resultados en el mismo orden en que entraron, aunque hayan terminado en otro. `as_completed()` hace lo contrario: te va entregando los futuros a medida que terminan, sin importar el orden original, que es lo que querés cuando cada resultado se puede procesar por separado.

Los futuros también transportan excepciones. Si la función falla, el error no se pierde ni se imprime en un hilo perdido: aparece cuando pedís el resultado.

```python
from concurrent.futures import ThreadPoolExecutor

def dividir(par):
    return par[0] / par[1]

with ThreadPoolExecutor(max_workers=2) as ejecutor:
    futuro = ejecutor.submit(dividir, (10, 0))
    try:
        futuro.result()
    except ZeroDivisionError as error:
        print("el futuro guardó el error:", error)
```

```text
el futuro guardó el error: division by zero
```

El `with` del ejecutor espera a que terminen todos los trabajadores al salir del bloque, así que no hace falta acordarse de nada. Es la misma comodidad que ya conocés de `with` con archivos, aplicada a la concurrencia.

> **Dato clave:** si tu problema es de espera, `ThreadPoolExecutor` es casi siempre la respuesta. La API es más corta que manejar hilos a mano y te evita los errores de libro: olvidarse un `join()`, crear cien hilos para cien tareas, perder una excepción en el camino.

Los mismos nombres existen para procesos, con una diferencia enorme en lo que pueden y no pueden compartir. Eso merece su propia sección.

---

## 10. Procesos: memoria separada, mundo aparte

Un proceso es un programa en ejecución con su propia memoria. Dos procesos no comparten variables, no comparten objetos, no comparten nada salvo lo que explícitamente se manden por un canal del sistema operativo. Cada uno tiene su propio intérprete de Python y su propio GIL, y por eso dos procesos sí pueden calcular al mismo tiempo en dos núcleos distintos.

La consecuencia buena es el paralelismo real. La consecuencia incómoda es que el estado no se comparte: si un proceso modifica una lista global, el padre no se entera.

```python
from multiprocessing import Process

paquetes = []

def trabajar(nombre):
    paquetes.append(nombre)
    print(nombre, "trabajó; ve", len(paquetes), "paquete(s)")

if __name__ == "__main__":
    procesos = [Process(target=trabajar, args=(f"repartidor_{i}",)) for i in range(2)]
    for proceso in procesos:
        proceso.start()
    for proceso in procesos:
        proceso.join()
    print("el padre ve", len(paquetes), "paquete(s)")
```

Cada hijo ve un paquete: el suyo. El padre ve cero. No es un error de sincronización ni una carrera: son memorias distintas. Lo que el hijo agregó a su lista murió con él.

Para compartir resultados hay que mandarlos. La herramienta más simple es `multiprocessing.Queue`, que funciona como la cola de hilos pero cruza la frontera entre procesos serializando los objetos con `pickle`.

```python
from multiprocessing import Process, Queue

def calcular_total(inicio, fin, cola):
    cola.put(sum(range(inicio, fin)))

if __name__ == "__main__":
    cola = Queue()
    proceso = Process(target=calcular_total, args=(1, 101, cola))
    proceso.start()
    proceso.join()
    print("total:", cola.get())
```

El hijo calcula y deja el resultado en la cola; el padre lo recoge. El total es `5050`, la suma de los números del 1 al 100.

Para muchos trabajos del mismo tipo, `Pool` reparte y recolecta sin que tengas que crear procesos a mano:

```python
from multiprocessing import Pool

def doble(numero):
    return numero * 2

if __name__ == "__main__":
    with Pool(2) as pool:
        print(pool.map(doble, [1, 2, 3, 4]))
```

```text
[2, 4, 6, 8]
```

Ahora bien, esa serialización con `pickle` tiene una consecuencia que sorprende a todo el mundo la primera vez: no todo se puede mandar. Una función definida con `lambda`, por ejemplo, no tiene nombre y `pickle` no sabe cómo reconstruirla en el otro proceso.

```python
from multiprocessing import Pool

if __name__ == "__main__":
    try:
        with Pool(2) as pool:
            print(pool.map(lambda x: x * 2, [1, 2, 3]))
    except Exception as error:
        print(type(error).__name__)
```

```text
PicklingError
```

Es el mismo `pickle` del capítulo 28, ahora en el papel de mensajero entre procesos. Todo lo que viaje de un proceso a otro tiene que ser serializable: funciones de nivel superior, clases definidas en un módulo importable, datos simples. Los objetos con conexiones abiertas, los generadores y los cierres no viajan.

Hay un detalle específico de Windows que ya apareció en todos los ejemplos: el `if __name__ == "__main__":`. En Windows, el método por defecto para arrancar un proceso es `spawn`, que crea un intérprete nuevo y **vuelve a importar el módulo principal**. Si el código que arranca procesos está en el nivel superior, el hijo lo vuelve a ejecutar, arranca otro hijo, y así hasta que el sistema se queda sin recursos. Python detecta el desastre y corta con un error:

```text
RuntimeError: An attempt has been made to start a new process before the
current process has finished its bootstrapping phase.
```

> **Dato clave:** en Windows, todo script que use `multiprocessing` tiene que proteger el arranque con `if __name__ == "__main__":`. No es una convención de estilo: sin esa guarda, el programa se llama a sí mismo en un bucle infinito.

En Linux el método histórico era `fork`, que clona el proceso y no vuelve a importar nada, y por eso muchos ejemplos de internet funcionan sin la guarda. macOS usa `spawn` desde Python 3.8, y desde Python 3.14 Linux también dejó atrás `fork`: el método por defecto pasó a ser `forkserver`. La guarda, entonces, ya no es un detalle de Windows: es la forma correcta de escribir cualquier programa que arranque procesos.

Y con esto se puede volver a la promesa del capítulo 23. ¿Dos procesos modificando el grafo? El problema no es que se pisen: es que no hay un solo grafo. Cada proceso tiene el suyo, y un grafo que, como el `GrafoProtegido` de aquel capítulo, lleva un candado adentro, ni siquiera se puede mandar de un proceso a otro:

```python
import pickle
import threading

class GrafoConCandado:
    def __init__(self):
        self.adyacencias = {}
        self.candado = threading.Lock()

red = GrafoConCandado()
try:
    pickle.dumps(red)
except Exception as error:
    print(type(error).__name__, "|", error)
```

```text
TypeError | cannot pickle '_thread.lock' object
```

El candado que protegía la estructura es, justamente, lo que impide compartirla: los candados viven en el sistema operativo y no se serializan. Si querés que la red sea una sola, hay dos caminos honestos: mandar las aristas por una cola y que un proceso central las aplique, o usar `multiprocessing.Manager`, que crea objetos vivos en un proceso servidor y los expone a los demás por *proxy*. Lo que no podés hacer es pretender que una variable global cruce la frontera.

---

## 11. Hilos contra procesos: la tabla que decide

Ya están las dos herramientas y sus límites. La elección se reduce a una pregunta: ¿la tarea espera o calcula?

| | Hilos (`threading`) | Procesos (`multiprocessing`) |
|---|---|---|
| Memoria | compartida | separada |
| Costo de arranque | bajo (microsegundos) | alto (decenas de milisegundos) |
| Aprovecha varios núcleos | no, por el GIL | sí |
| Ideal para | esperar red, disco, usuarios | calcular, comprimir, procesar imágenes |
| Comunicación | variables, `Queue`, `Event` | `Queue`, `Pipe`, `Manager` |
| Riesgo principal | carreras de datos | serialización y arranque |
| En Windows | funciona directo | necesita la guarda `__main__` |

La tabla se puede comprobar con el mismo experimento de la sección 3, ahora con las tres variantes. Cuatro tareas de espera:

```python
import time
from concurrent.futures import ProcessPoolExecutor, ThreadPoolExecutor

def esperar():
    time.sleep(0.2)

def trabajo(_):
    esperar()

if __name__ == "__main__":
    inicio = time.perf_counter()
    for _ in range(4):
        esperar()
    print(f"secuencial: {time.perf_counter() - inicio:.2f}s")

    inicio = time.perf_counter()
    with ThreadPoolExecutor(max_workers=4) as ejecutor:
        list(ejecutor.map(trabajo, range(4)))
    print(f"hilos:      {time.perf_counter() - inicio:.2f}s")

    inicio = time.perf_counter()
    with ProcessPoolExecutor(max_workers=4) as ejecutor:
        list(ejecutor.map(trabajo, range(4)))
    print(f"procesos:   {time.perf_counter() - inicio:.2f}s")
```

Los hilos bajan de 0,80 a 0,20 segundos. Los procesos también se superponen, pero el arranque se lleva buena parte de la ganancia: alrededor de medio segundo contra dos décimas, porque en Windows crear cuatro intérpretes nuevos cuesta más que las esperas mismas.

Ahora el mismo experimento con cálculo puro, cuatro bloques de seis millones de iteraciones:

```python
import threading
import time
from concurrent.futures import ProcessPoolExecutor

def calcular(n=6_000_000):
    total = 0
    for i in range(n):
        total += i * i
    return total

def trabajo(_):
    return calcular()

if __name__ == "__main__":
    inicio = time.perf_counter()
    for _ in range(4):
        calcular()
    print(f"secuencial: {time.perf_counter() - inicio:.2f}s")

    inicio = time.perf_counter()
    hilos = [threading.Thread(target=calcular) for _ in range(4)]
    for hilo in hilos:
        hilo.start()
    for hilo in hilos:
        hilo.join()
    print(f"hilos:      {time.perf_counter() - inicio:.2f}s")

    inicio = time.perf_counter()
    with ProcessPoolExecutor(max_workers=4) as ejecutor:
        list(ejecutor.map(trabajo, range(4)))
    print(f"procesos:   {time.perf_counter() - inicio:.2f}s")
```

Con el Python de fábrica, los hilos casi no ganan nada: quedan en el mismo orden que la versión secuencial. Los procesos bajan a la mitad o menos, aun pagando el arranque. Con más núcleos y tareas más largas, la diferencia crece. En el build sin GIL, este mismo bloque da vuelta el resultado de los hilos, y eso es exactamente lo que mide la sección siguiente.

> **Dato clave:** la regla de oro tiene dos renglones. Si la tarea espera, usá hilos. Si la tarea calcula y el resultado importa, usá procesos. Si la tarea hace las dos cosas, probablemente quieras procesos que a su vez usen hilos, o `asyncio`, que es el tema del próximo capítulo.

Hay una tercera opción que no aparece en la tabla porque todavía no existe para la mayoría: apagar el GIL y usar hilos de verdad para calcular. Eso es lo que viene en la sección siguiente.

---

## 12. Free-threading: el GIL se puede apagar

Durante treinta años, la respuesta a "¿por qué Python no paraleliza con hilos?" fue el GIL. Desde Python 3.13 existe una compilación alternativa, llamada *free-threaded* (sin GIL), en la que varios hilos ejecutan bytecode al mismo tiempo. No es el Python que se instala por defecto: es un binario aparte que hay que bajar a propósito.

El plan tiene tres fases. En la 3.13 el modo era experimental y solo para probar. En la 3.14 quedó oficialmente soportado (PEP 779), aunque sigue sin ser el predeterminado. En la 3.15, publicada en octubre de 2026, se sumó la ABI estable para las extensiones compiladas (PEP 803), que era el último gran obstáculo para que el ecosistema pudiera distribuir paquetes compatibles sin recompilar para cada versión. Lo que todavía no pasó es la fase final: que el modo sin GIL sea el que viene de fábrica.

Reconocer la compilación es fácil:

```python
import sys
import sysconfig

print("versión:", sys.version.split()[0])
print("compilado sin GIL:", sysconfig.get_config_var("Py_GIL_DISABLED"))
print("¿GIL activo?:", sys._is_gil_enabled())
```

En un Python normal, la segunda línea imprime `0` y la tercera `True`. En un build free-threaded, `1` y `False`. La función `sys._is_gil_enabled()` existe también en el Python común, donde siempre dice `True`, y sirve para escribir código que se adapte sin preguntar por la versión.

El mismo experimento de cálculo de la sección 3, corrido en las dos compilaciones, cuenta la historia completa:

```text
# Python 3.13.3, con GIL
secuencial  0.85
4 hilos     0.85

# Python 3.13.6 free-threaded
secuencial  1.18
4 hilos     0.39
```

En el build con GIL, los hilos no aportan nada. En el build sin GIL, cuatro hilos tardan un tercio de lo que tarda la versión secuencial, cerca del ideal de cuatro núcleos. El precio es que la ejecución de un solo hilo es más lenta: sin el candado global, cada operación sobre objetos compartidos necesita sincronización fina, y eso se paga aunque no haya concurrencia. Las mediciones oficiales hablan de un 10 % a un 15 % de sobrecosto; en un microbenchmark como este se ve más, y en una aplicación real depende de cuánto tiempo pase dentro del intérprete.

> **Dato clave:** el free-threading no reemplaza a los procesos ni vuelve obsoleto el GIL. Cambia el costo de las decisiones: si tu carga es de cálculo y querés compartir estructuras grandes entre hilos, el build sin GIL te evita serializar todo con `pickle`. Si tu carga es de espera, el GIL nunca fue el problema.

El modo también se puede desactivar al arrancar, con `python -X gil=1`, y esa bandera es la que usan las bibliotecas para probar que funcionan en los dos mundos. No es un interruptor que convenga usar en producción; es una herramienta de diagnóstico.

Hay una advertencia importante: sin GIL, las carreras de datos que antes quedaban escondidas por casualidad empiezan a aparecer. Todo lo que aprendiste en las secciones 5 y 6 vale el doble. Un contador protegido con `Lock` sigue funcionando; uno sin candado que "andaba" en el Python común puede empezar a perder incrementos de verdad.

---

## 13. En producción: la cola acotada

El patrón que más se usa en el mundo real combina todo lo anterior: un productor que genera trabajo, varios consumidores que lo procesan, una cola acotada que amortigua las diferencias de velocidad y un cierre ordenado. La cola acotada es la parte que casi nadie pone y la que evita que el programa se coma la memoria cuando el productor es más rápido que los consumidores.

```python
import queue
import threading
import time

class Reparto:
    def __init__(self, trabajadores):
        self.pedidos = queue.Queue(maxsize=3)
        self.trabajadores = trabajadores
        self.entregados = []
        self.fallidos = []
        self.candado = threading.Lock()

    def producir(self, lista):
        for pedido in lista:
            self.pedidos.put(pedido)          # se frena si hay tres esperando
        for _ in range(self.trabajadores):
            self.pedidos.put(None)            # una píldora por trabajador

    def consumir(self):
        while True:
            pedido = self.pedidos.get()
            try:
                if pedido is None:
                    return
                if pedido == "P-004":
                    raise ValueError(f"sin dirección: {pedido}")
                time.sleep(0.01)
                with self.candado:
                    self.entregados.append(pedido)
            except ValueError as error:
                with self.candado:
                    self.fallidos.append(str(error))
            finally:
                self.pedidos.task_done()

if __name__ == "__main__":
    reparto = Reparto(trabajadores=3)
    hilos = [threading.Thread(target=reparto.consumir) for _ in range(reparto.trabajadores)]
    for hilo in hilos:
        hilo.start()
    reparto.producir([f"P-{numero:03d}" for numero in range(10)])
    for hilo in hilos:
        hilo.join()
    print("entregados:", len(reparto.entregados))
    print("fallidos:", reparto.fallidos)
    print("cola vacía:", reparto.pedidos.empty())
```

```text
entregados: 9
fallidos: ['sin dirección: P-004']
cola vacía: True
```

Tres cosas hacen que esto funcione. `maxsize=3` obliga al productor a esperar si los consumidores se atrasan, y así la memoria no crece sin control. El `try`/`except`/`finally` garantiza que un pedido roto no mate al trabajador ni deje la cola contando trabajo pendiente. Las píldoras `None`, una por trabajador, cierran el sistema sin necesidad de matar hilos a la fuerza.

> **Buenas prácticas:** nunca uses una cola sin límite para trabajo que viene de afuera. Si el productor recibe de la red más rápido de lo que los consumidores procesan, una `Queue()` sin `maxsize` es una fuga de memoria con forma de programa sano.

El patrón tiene variantes: se puede limitar la cantidad de reintentos, mandar el error a una cola de descartes, o reemplazar los hilos por procesos si el trabajo es de cálculo. La estructura no cambia: productor, cola acotada, consumidores, cierre ordenado.

---

## 14. Resumen y conceptos clave

- **Secuencial**, **concurrente** y **paralelo** no son sinónimos. Lo concurrente alterna; lo paralelo ejecuta a la vez y depende del hardware.
- **I/O-bound** y **CPU-bound** se distinguen midiendo reloj contra CPU. La primera cifra cuenta el mundo; la segunda, tu trabajo.
- El **GIL** deja que un solo hilo ejecute bytecode a la vez. Se libera en las esperas, por eso los hilos aceleran la entrada/salida y no el cálculo.
- `threading.Thread` con `start()` y `join()` es la base. Los demonios no se esperan; los demás sí.
- Una **condición de carrera** aparece cuando dos hilos leen y escriben el mismo dato sin coordinarse. El resultado correcto de una corrida no demuestra nada.
- `Lock` protege una sección crítica; `RLock` permite la reentrada; el **interbloqueo** se evita tomando candados siempre en el mismo orden.
- `Event` avisa, `Semaphore` limita la entrada, `Queue` transporta trabajo y es la forma recomendada de comunicar hilos.
- `concurrent.futures` reemplaza el manejo manual: `ThreadPoolExecutor` para espera, `ProcessPoolExecutor` para cálculo.
- Los **procesos** no comparten memoria. Se comunican con `Queue` o `Pipe` y todo lo que cruza se serializa con `pickle`.
- En Windows, `multiprocessing` exige `if __name__ == "__main__":` o el programa se relanza a sí mismo.
- El build **free-threaded** existe desde 3.13, está soportado desde 3.14 y desde 3.15 tiene ABI estable para extensiones. Sigue sin ser el predeterminado.
- Para trabajo que llega de afuera, **cola acotada** más cierre ordenado. Sin límite, la cola es una fuga de memoria.

La idea que hay que llevarse es que la concurrencia no es una propiedad que se agrega al final: es una decisión de diseño que cambia qué puede fallar. Un programa secuencial falla de una manera; uno concurrente falla de cinco, y cuatro de esas cinco no dejan rastro.

---

## 15. Ejercicios

**1. Descargas con hilos.** Escribí una función `descargar(nombre)` que simule una descarga de 0,15 segundos con `time.sleep` y devuelva el nombre. Medí el tiempo de descargar seis archivos de a uno y con `ThreadPoolExecutor(max_workers=3)`. ¿Cuánto tarda cada versión y por qué?

**2. El contador, otra vez.** Usá la clase `ContadorLento` de la sección 5 y agregale un `Lock` para que el resultado sea siempre el esperado. Verificá con cuatro hilos y dos mil incrementos cada uno.

**3. Cancelar con `Event`.** Escribí dos hilos que cuenten hasta un número grande en un bucle, pero que revisen un `Event` en cada vuelta. Desde el principal, después de 0,05 segundos, levantá el evento y esperá a que ambos terminen. Imprimí cuántas vueltas dio cada uno.

**4. Cola acotada.** Modificá el `Reparto` de la sección 13 para que, si la cola está llena, el productor no se quede esperando sino que descarte el pedido y lo cuente. Usá `put_nowait()` y capturá `queue.Full`.

**5. Errores en futuros.** Creá un `ThreadPoolExecutor` con cuatro tareas donde dos fallen con excepciones distintas. Recorré los futuros con `as_completed()` y reuní los mensajes de error en una lista.

**6. Procesos y `pickle`.** Escribí un programa que use `ProcessPoolExecutor` para calcular el cuadrado de una lista de números. Después intentá pasarle una `lambda` y explicá qué pasa. Acordate de la guarda `__main__`.

**7. ¿Tenés GIL?** Escribí un script que imprima si el intérprete actual es free-threaded y, si lo es, que corra el experimento de la sección 3 para mostrar la mejora. Ejecutalo con el Python normal y, si lo tenés, con el build sin GIL.

```python
# Soluciones

# 1.
import time
from concurrent.futures import ThreadPoolExecutor

def descargar(nombre):
    time.sleep(0.15)
    return nombre

archivos = [f"archivo_{i}.txt" for i in range(6)]

inicio = time.perf_counter()
for archivo in archivos:
    descargar(archivo)
print(f"secuencial: {time.perf_counter() - inicio:.2f}s")   # ≈0.90

inicio = time.perf_counter()
with ThreadPoolExecutor(max_workers=3) as ejecutor:
    list(ejecutor.map(descargar, archivos))
print(f"hilos:      {time.perf_counter() - inicio:.2f}s")   # ≈0.30

# La tarea es de espera, así que los hilos se superponen. Con tres
# trabajadores y seis tareas hay dos rondas de 0,15 s.

# 2.
import threading
import time

class ContadorSeguro:
    def __init__(self):
        self.valor = 0
        self.candado = threading.Lock()

    def sumar(self):
        with self.candado:
            actual = self.valor
            time.sleep(0)
            self.valor = actual + 1

contador = ContadorSeguro()
hilos = [threading.Thread(target=lambda: [contador.sumar() for _ in range(2000)])
         for _ in range(4)]
for hilo in hilos:
    hilo.start()
for hilo in hilos:
    hilo.join()
print(contador.valor)   # 8000

# 3.
import threading
import time

parar = threading.Event()
vueltas = [0, 0]

def contar(indice):
    while not parar.is_set():
        vueltas[indice] += 1

hilos = [threading.Thread(target=contar, args=(i,)) for i in range(2)]
for hilo in hilos:
    hilo.start()
time.sleep(0.05)
parar.set()
for hilo in hilos:
    hilo.join()
print("vueltas:", vueltas)   # dos números grandes, no deterministas

# 4.
import queue
import threading
import time

pedidos = queue.Queue(maxsize=3)
procesados = []
descartados = []
candado = threading.Lock()

def consumir():
    while True:
        pedido = pedidos.get()
        if pedido is None:
            return
        time.sleep(0.005)
        with candado:
            procesados.append(pedido)

def producir():
    for numero in range(100):
        try:
            pedidos.put_nowait(numero)
        except queue.Full:
            with candado:
                descartados.append(numero)
    for _ in range(2):
        pedidos.put(None)

hilos = [threading.Thread(target=consumir) for _ in range(2)]
for hilo in hilos:
    hilo.start()
productor = threading.Thread(target=producir)
productor.start()
productor.join()
for hilo in hilos:
    hilo.join()
print("procesados:", len(procesados))
print("descartados:", len(descartados))
print("total contabilizado:", len(procesados) + len(descartados))
# El total siempre da 100: ningún pedido se pierde ni se duplica.
# El reparto entre procesados y descartados depende de la velocidad
# del productor, por eso no se comenta.

# 5.
from concurrent.futures import ThreadPoolExecutor, as_completed

def tarea(numero):
    if numero == 2:
        raise ValueError("falla de validación")
    if numero == 3:
        raise KeyError("dato ausente")
    return numero * 10

errores = []
with ThreadPoolExecutor(max_workers=4) as ejecutor:
    futuros = [ejecutor.submit(tarea, numero) for numero in range(4)]
    for futuro in as_completed(futuros):
        try:
            futuro.result()
        except Exception as error:
            errores.append(f"{type(error).__name__}: {error}")
print(sorted(errores))

```

La solución 6 va en su propio bloque. Solo el arranque queda dentro de la guarda: la función tiene que estar definida en el nivel superior para que `pickle` la encuentre en el proceso hijo, y el bloque no tiene otro código con efectos que los hijos puedan repetir al reimportarlo:

```python
# 6.
from concurrent.futures import ProcessPoolExecutor

def cuadrado(numero):
    return numero * numero

if __name__ == "__main__":
    with ProcessPoolExecutor(max_workers=2) as ejecutor:
        print(list(ejecutor.map(cuadrado, range(5))))

    with ProcessPoolExecutor(max_workers=2) as ejecutor:
        try:
            list(ejecutor.map(lambda numero: numero * numero, range(5)))
        except Exception as error:
            print(type(error).__name__)
```

```text
[0, 1, 4, 9, 16]
PicklingError
```

Una lambda no tiene nombre estable: `pickle` no puede reconstruirla en el proceso hijo. Se resuelve con una función de nivel superior, como `cuadrado`.

```python
# 7.
import sys
import sysconfig

if sysconfig.get_config_var("Py_GIL_DISABLED"):
    print("build sin GIL, versión", sys.version.split()[0])
    import threading
    import time

    def calcular(n=8_000_000):
        total = 0
        for i in range(n):
            total += i * i
        return total

    inicio = time.perf_counter()
    calcular()
    print(f"uno:     {time.perf_counter() - inicio:.2f}s")

    inicio = time.perf_counter()
    hilos = [threading.Thread(target=calcular) for _ in range(4)]
    for hilo in hilos:
        hilo.start()
    for hilo in hilos:
        hilo.join()
    print(f"cuatro:  {time.perf_counter() - inicio:.2f}s")
else:
    print("build con GIL: los hilos no paralelizan cálculo")
```

```text
build con GIL: los hilos no paralelizan cálculo
```
