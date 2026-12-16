# Capítulo 36 — asyncio: esperar sin quedarse quieto

En el capítulo anterior quedó una escena: un programa que hace cien llamadas de red tarda ocho segundos aunque el procesador esté casi todo el tiempo sin hacer nada. Los hilos lo mejoran, pero cada hilo cuesta memoria y coordinación, y si hay miles de conexiones abiertas el remedio empieza a ser peor que la enfermedad. Hay una tercera estrategia, pensada exactamente para ese problema: un solo hilo que atiende muchas esperas a la vez.

Se llama `asyncio`, viene en la biblioteca estándar desde Python 3.4 y durante años tuvo fama de difícil. La fama era merecida a medias: la idea es simple, pero la sintaxis cambió dos veces y mucha documentación vieja explica cosas que ya no son ciertas. Hoy, con `async`/`await` y `TaskGroup`, escribir código asíncrono se parece bastante a escribir código normal.

La promesa de este capítulo es concreta: entender qué hace `await` por dentro, cuándo conviene `asyncio` y cuándo es un error elegirlo, y cómo se escribe un cliente que descarga cien cosas sin abrir cien hilos ni bloquearse en la primera que tarda.

---

## 1. La espera que no se puede paralelizar

Volvé por un momento a la distinción del capítulo 35. Una tarea limitada por CPU quiere más núcleos. Una tarea limitada por entrada/salida quiere, en realidad, algo mucho más barato: quiere **no quedarse esperando**.

Si el programa pasa el 99 % del tiempo esperando la respuesta de un servidor, el problema no es la velocidad del procesador. El problema es que el hilo está dormido y el programa entero está esperando con él. Los hilos resuelven eso dejando que otro hilo avance mientras el primero duerme, pero cada hilo sigue siendo una estructura del sistema operativo: unos megabytes de pila, un cambio de contexto, un planificador que lo tiene que administrar.

`asyncio` propone otra cosa: un solo hilo, muchas tareas. Cuando una tarea va a esperar, no se queda dormida ocupando un hilo: le devuelve el control al programa, que mientras tanto atiende otra cosa. Cuando la espera termina, la tarea retoma donde había quedado.

```text
hilos:      [hilo 1: espera.....]  (bloqueado, ocupa memoria)
            [hilo 2: espera.....]  (bloqueado, ocupa memoria)

asyncio:    [un hilo] -> tarea A pide esperar -> atiende B
                    -> B pide esperar -> atiende C
                    -> A está lista -> retoma A
```

La diferencia importante es que esta concurrencia es **cooperativa**: una tarea solo suelta el control cuando llega a un `await`. Nadie la interrumpe a la fuerza. Eso la hace más predecible que los hilos, y también más frágil: si una tarea se pone a calcular durante diez segundos sin `await`, las demás esperan diez segundos. No hay planificador que la desaloje.

> **Dato clave:** `asyncio` no reemplaza a los hilos ni a los procesos. Resuelve un problema específico, la espera de entrada/salida con muchísimas tareas a la vez, y lo resuelve con un solo hilo. Para calcular, sigue haciendo falta paralelismo de verdad.

---

## 2. Una función que se puede pausar

La pieza básica se llama **corrutina** (*coroutine*): una función que puede suspenderse en el medio y retomarse después. Se declara con `async def` y se suspende con `await`.

```python
import asyncio

async def preparar(nombre, demora):
    print(f"{nombre}: empiezo")
    await asyncio.sleep(demora)
    print(f"{nombre}: termino")
    return nombre.upper()

async def main():
    resultado = await preparar("café", 0.1)
    print("resultado:", resultado)

asyncio.run(main())
```

La salida es la esperable: empieza, termina, resultado. Lo interesante no es lo que muestra sino lo que **no** muestra: llamar a `preparar("café", 0.1)` sin `await` no ejecuta nada. Devuelve un objeto corrutina, una promesa de ejecución, parecida a un generador que todavía no arrancó.

```python
import asyncio

async def preparar():
    return "listo"

objeto = preparar()
print(type(objeto).__name__)
objeto.close()
```

```text
coroutine
```

Esto conecta con el capítulo 10: un generador también se pausa y se retoma, y también devuelve un objeto en lugar de un resultado. La diferencia es quién lleva el control. En un generador, el consumidor decide cuándo pedir el siguiente valor. En una corrutina, es el **bucle de eventos** el que decide cuándo retomarla, y la corrutina le avisa con `await` que puede ocuparse de otra cosa mientras tanto.

`await` tiene dos efectos a la vez: espera a que la operación termine y, mientras espera, le cede el turno al bucle. Por eso `await` solo puede aparecer dentro de una función `async`. En una función común es un error de sintaxis.

> **Buenas prácticas:** una corrutina que no tiene ningún `await` adentro es sospechosa. Si nunca se suspende, no hay concurrencia: es una función común disfrazada. En general, si no hay espera, no hace falta que sea `async`.

---

## 3. El bucle de eventos

El **bucle de eventos** (*event loop*) es el director de orquesta. Mantiene una lista de tareas listas para correr, las ejecuta de a una hasta que cada una se suspende, y cuando una espera termina la vuelve a poner en la lista. Todo ocurre en un solo hilo.

El bucle también se ocupa de las esperas de verdad: cuando una tarea hace `await asyncio.sleep(0.1)`, el bucle registra un temporizador y sigue con otra tarea. Cuando pasan los cien milisegundos, la despierta. Debajo, el sistema operativo hace lo mismo que haría con cualquier programa que espera: no gasta CPU mientras el temporizador corre.

Hay tres conceptos que conviene separar:

- una **corrutina** es la función `async def`, un objeto que se puede ejecutar;
- una **tarea** (*task*) es una corrutina ya programada en el bucle, que avanza por su cuenta;
- el **bucle** es quien las programa y las retoma.

La diferencia entre corrutina y tarea es la misma que entre una receta y un plato que ya está en el fuego. Mientras no la conviertas en tarea con `create_task()` o no la esperes con `await`, la receta está escrita pero nadie la cocinó.

---

## 4. `asyncio.run`: el primer programa

Para arrancar el bucle hay una función y una sola: `asyncio.run()`. Crea el bucle, corre la corrutina principal, espera a que termine y cierra todo con orden. Se llama una vez, en el nivel superior del programa, y no se llama nunca desde adentro de una corrutina.

```python
import asyncio

async def saludar(nombre):
    await asyncio.sleep(0.01)
    return f"hola, {nombre}"

async def main():
    mensaje = await saludar("Alma")
    print(mensaje)

asyncio.run(main())
```

```text
hola, Alma
```

El `main()` de asyncio no es especial: es una corrutina como cualquier otra. Lo que importa es que `asyncio.run()` se ocupa de crear y destruir el bucle, y de cancelar las tareas que quedaron colgadas si la principal falla. Antes de Python 3.7 esto se hacía a mano, con `get_event_loop()`, `run_until_complete()` y `close()`, y por eso hay tanto código viejo dando vueltas con esas llamadas.

> **Dato clave:** un programa, un `asyncio.run()`. Si te encontrás llamándolo en dos lugares, o desde adentro de una corrutina, el diseño está mal: el bucle es el contexto de todo el programa asíncrono, no una herramienta que se abre y se cierra por tarea.

---

## 5. `gather` y `create_task`

La primera versión de un programa asíncrono suele ser secuencial sin darse cuenta:

```python
import asyncio
import time

async def consultar(nombre, demora):
    await asyncio.sleep(demora)
    return f"{nombre}: listo"

async def main():
    pedidos = [("Alma", 0.1), ("Beto", 0.2), ("Cami", 0.15)]

    inicio = time.perf_counter()
    for nombre, demora in pedidos:
        print(await consultar(nombre, demora))
    print(f"secuencial: {time.perf_counter() - inicio:.2f}s")

    inicio = time.perf_counter()
    resultados = await asyncio.gather(*[consultar(nombre, demora) for nombre, demora in pedidos])
    print(resultados)
    print(f"gather: {time.perf_counter() - inicio:.2f}s")

asyncio.run(main())
```

La primera parte tarda la suma de las tres esperas, alrededor de 0,46 segundos, porque cada `await` bloquea el `for` hasta que termina. La segunda tarda lo que tarda la más lenta, 0,20 segundos, porque `gather()` convierte las tres corrutinas en tareas y las pone a correr juntas. Los resultados llegan en el orden en que se pidieron, aunque hayan terminado en otro orden.

`gather()` es la herramienta para "quiero todos estos resultados y no me importa el orden en que lleguen". Si en cambio necesitás lanzar algo y seguir haciendo otras cosas antes de esperarlo, se usa `create_task()`:

```python
import asyncio

async def preparar(nombre, demora):
    await asyncio.sleep(demora)
    print(f"{nombre}: listo")
    return nombre.upper()

async def main():
    tarea = asyncio.create_task(preparar("café", 0.2))
    print("¿ya terminó?", tarea.done())
    print("mientras tanto, el principal sigue con lo suyo")
    resultado = await tarea
    print("resultado:", resultado, "| ¿terminó?", tarea.done())

asyncio.run(main())
```

La tarea queda programada en el momento en que se crea, no cuando la esperás: el bucle la empieza a mover apenas el principal le cede el turno. La primera impresión dice `False` porque todavía no pasó ni un milisegundo. Después el principal hace lo suyo y recién al final espera el resultado.

> **Dato clave:** `await corrutina(...)` ejecuta y espera en el mismo paso. `create_task(corrutina(...))` la programa y te devuelve el control. Si querés concurrencia, en algún momento hace falta una de las dos cosas; si solo escribís `corrutina(...)`, no pasa nada.

`gather()` tiene una limitación importante: si una de las tareas falla, la excepción se propaga, pero **las demás siguen corriendo**. El programa se entera del error y las otras tareas quedan huérfanas, gastando recursos hasta que terminen. Para la mayoría de los casos eso no es lo que querés, y por eso en Python 3.11 apareció una herramienta mejor.

---

## 6. `TaskGroup`: concurrencia estructurada

Un `TaskGroup` es un grupo de tareas con una regla: si una falla, las demás se cancelan. El grupo no se cierra hasta que todas terminaron, y si hubo errores los junta en un `ExceptionGroup`, que se captura con la sintaxis `except*`.

```python
import asyncio

async def romper():
    await asyncio.sleep(0.05)
    raise ValueError("pedido inválido")

async def esperar():
    await asyncio.sleep(1)
    print("no debería llegar")

async def main():
    try:
        async with asyncio.TaskGroup() as grupo:
            grupo.create_task(romper())
            grupo.create_task(esperar())
    except* ValueError as errores:
        print("capturado:", [str(error) for error in errores.exceptions])

asyncio.run(main())
```

La tarea `esperar()` nunca imprime su mensaje: cuando `romper()` falla, el grupo cancela a las demás y espera a que se cierren. Esa es la diferencia con `gather()`: no quedan tareas sueltas, y el error no se pierde entre las que sí terminaron.

El `ExceptionGroup` y el `except*` vienen del PEP 654 y son la manera estándar de manejar varios errores a la vez. Si todas las tareas fallan, el grupo junta todas las excepciones; si una sola falla, igual envuelve el error en un grupo, y por eso el `except*` es obligatorio.

> **Buenas prácticas:** usá `TaskGroup` como opción por defecto cuando lanzás varias tareas que dependen entre sí. `gather()` queda para casos donde cada tarea es independiente y querés todos los resultados aunque alguna falle, con `return_exceptions=True`.

La concurrencia estructurada tiene una consecuencia de diseño: las tareas nacen y mueren dentro de un bloque. No hay tareas que se escapen del `with` ni que sobrevivan al error que las creó. Es el mismo principio que ya usás con `with` para archivos, aplicado a la concurrencia: si abriste algo, cerrarlo es responsabilidad del bloque, no de tu memoria.

---

## 7. Cancelar y poner límites

Una espera puede no terminar nunca. Un servidor que no responde, una conexión que quedó a medias, un archivo en una unidad de red que se desconectó. `asyncio` trae dos mecanismos para eso: el tiempo límite y la cancelación.

El tiempo límite se pone con `asyncio.timeout()`, un gestor de contexto asíncrono que corta lo que esté adentro cuando se cumple el plazo:

```python
import asyncio

async def lenta():
    await asyncio.sleep(1)
    print("no debería llegar")

async def main():
    try:
        async with asyncio.timeout(0.1):
            await lenta()
    except TimeoutError:
        print("tardó demasiado: la espera se cortó")

asyncio.run(main())
```

Cuando se cumple el plazo, lo que está adentro recibe una cancelación, que en Python se representa con la excepción `asyncio.CancelledError`. Esa excepción hereda de `BaseException`, no de `Exception`, justamente para que un `except Exception` distraído no la trague.

Cancelar una tarea a mano es igual de directo: se llama a `cancel()` y se espera el resultado. La tarea tiene la oportunidad de limpiar lo que estaba haciendo antes de morir.

```python
import asyncio

async def tarea_larga():
    try:
        await asyncio.sleep(5)
        print("terminó")
    except asyncio.CancelledError:
        print("cancelada: limpio y salgo")
        raise

async def main():
    tarea = asyncio.create_task(tarea_larga())
    await asyncio.sleep(0.05)
    tarea.cancel()
    try:
        await tarea
    except asyncio.CancelledError:
        print("el principal confirmó la cancelación")

asyncio.run(main())
```

Hay un detalle que se pasa por alto y rompe programas: dentro del `except CancelledError` hay que **volver a lanzar** la excepción. Si no, la tarea se da por terminada normalmente y el bucle cree que la cancelación se completó, cuando en realidad la tarea siguió un camino que nadie autorizó. El `raise` del ejemplo no es decorativo.

> **Dato clave:** cancelar no es matar. `cancel()` solo pide; la tarea se entera en el próximo `await` y decide qué hacer. Si está calculando sin `await`, la cancelación espera. Y si atrapa `CancelledError` y no lo relanza, la cancelación se pierde.

El plazo y la cancelación se combinan todo el tiempo: un cliente con `timeout` es, por dentro, un cliente que cancela la descarga que se demoró. En la sección 12 vas a ver el patrón completo, con reintentos.

---

## 8. Las primitivas de asyncio

Como todo corre en un solo hilo, uno podría pensar que no hacen falta candados. Es cierto a medias: entre dos `await` no hay otro código que pueda ejecutarse, así que muchas operaciones son atómicas por construcción. Pero en cuanto una tarea hace `await` en el medio de una actualización, la ventana se abre, igual que con los hilos.

Por eso `asyncio` trae sus propias primitivas, que se usan con `async with` y `await`. Un `Semaphore` limita cuántas tareas entran a la vez:

```python
import asyncio

limite = asyncio.Semaphore(2)
activos = 0
maximo = 0

async def visitar():
    global activos, maximo
    async with limite:
        activos += 1
        maximo = max(maximo, activos)
        await asyncio.sleep(0.02)
        activos -= 1

async def main():
    await asyncio.gather(*[visitar() for _ in range(6)])
    print("máximo a la vez:", maximo)

asyncio.run(main())
```

Seis tareas, nunca más de dos adentro: el máximo es `2`. El contador no necesita candado porque no hay `await` entre el incremento y el cálculo del máximo; si lo hubiera, haría falta un `asyncio.Lock`, que funciona igual que el de `threading` pero se toma con `async with`.

`asyncio.Queue` es la versión asíncrona de la cola del capítulo anterior, con `await` en `put()` y `get()`, y es la manera estándar de repartir trabajo entre tareas:

```python
import asyncio

pedidos = asyncio.Queue()
resultados = []

async def consumir(nombre):
    while True:
        pedido = await pedidos.get()
        if pedido is None:
            return
        await asyncio.sleep(0.01)
        resultados.append(pedido * 2)
        pedidos.task_done()
        print(f"{nombre} procesó {pedido}")

async def main():
    trabajadores = [asyncio.create_task(consumir(f"trabajador {i}")) for i in range(3)]
    for numero in range(6):
        await pedidos.put(numero)
    for _ in trabajadores:
        await pedidos.put(None)
    await asyncio.gather(*trabajadores)
    print("procesados:", len(resultados), "| suma:", sum(resultados))

asyncio.run(main())
```

El patrón es idéntico al de los hilos: productor, consumidores, píldoras `None` para cerrar, `task_done()` para llevar la cuenta. Lo que cambia es el costo: acá los tres trabajadores son tres tareas en un hilo, no tres hilos del sistema operativo.

> **Dato clave:** `asyncio.Lock` no protege de otros hilos ni de otros procesos. Protege de otras tareas del mismo bucle, y solo hace falta cuando hay un `await` entre la lectura y la escritura de un dato compartido.

---

## 9. Cuando la biblioteca es bloqueante: `to_thread`

El mundo no es asíncrono. La mitad de las bibliotecas que vas a usar están escritas para bloquear el hilo, desde `requests` hasta `pandas.read_csv`. Si las llamás dentro de una corrutina, bloqueás el bucle entero y la concurrencia desaparece.

La solución es `asyncio.to_thread()`, que corre una función común en un hilo aparte y te devuelve el control:

```python
import asyncio
import time

def bloqueante(demora):
    time.sleep(demora)
    return demora

async def main():
    inicio = time.perf_counter()
    await asyncio.gather(*[asyncio.to_thread(bloqueante, 0.2) for _ in range(4)])
    print(f"to_thread: {time.perf_counter() - inicio:.2f}s")

asyncio.run(main())
```

Cuatro llamadas de dos décimas tardan dos décimas en total, no ocho décimas. Cada `to_thread` usa un hilo del pool interno, que por defecto tiene un límite; no es magia, es la misma idea del capítulo 35 puesta al servicio del bucle.

La diferencia con bloquear el bucle se ve midiendo:

```python
import asyncio
import time

async def mala():
    time.sleep(0.2)

async def buena():
    await asyncio.sleep(0.2)

async def main():
    inicio = time.perf_counter()
    await asyncio.gather(mala(), mala())
    print(f"con time.sleep:    {time.perf_counter() - inicio:.2f}s")

    inicio = time.perf_counter()
    await asyncio.gather(buena(), buena())
    print(f"con asyncio.sleep: {time.perf_counter() - inicio:.2f}s")

asyncio.run(main())
```

Con `time.sleep`, las dos tareas tardan el doble de lo que deberían: la primera duerme el hilo y la segunda no puede avanzar. Con `asyncio.sleep`, tardan lo que tarda una sola. La lección es que `gather()` no vuelve mágicamente asíncrona una función: si adentro hay una llamada bloqueante, el bucle se detiene ahí.

> **Buenas prácticas:** si la biblioteca tiene una versión asíncrona, usala. Si no la tiene, envolvé la llamada en `to_thread` y no la llames directo desde una corrutina. Y si el trabajo es de cálculo pesado, `to_thread` no alcanza: para eso están los procesos del capítulo 35.

---

## 10. Los errores que se pagan caro

Hay cuatro errores que aparecen una y otra vez cuando alguien empieza con `asyncio`. Casi ninguno lanza un error claro en el momento en que se comete, y los que lo lanzan lo hacen en un lugar que no explica nada.

El primero es **olvidarse el `await`**. La corrutina se crea y nunca se ejecuta; el intérprete avisa con un `RuntimeWarning` cuando el objeto se destruye, que puede ser mucho después y en un lugar sin relación.

```python
import asyncio
import gc
import warnings

async def tarea():
    await asyncio.sleep(0.01)
    return "hecho"

with warnings.catch_warnings(record=True) as avisos:
    warnings.simplefilter("always")
    resultado = tarea()
    print("tipo:", type(resultado).__name__)
    del resultado
    gc.collect()
    print("avisos:", [str(aviso.message) for aviso in avisos])
```

```text
tipo: coroutine
avisos: ["coroutine 'tarea' was never awaited"]
```

El segundo es **bloquear el bucle** con una llamada que no es asíncrona. Ya lo viste en la sección anterior: un `time.sleep`, un `requests.get`, una consulta a la base de datos sin driver asíncrono. El programa funciona, pero pierde toda la concurrencia y encima el síntoma es silencioso: solo se nota cuando algo tarda.

El tercero es **llamar a `asyncio.run()` desde adentro de una corrutina**. El bucle ya está corriendo, y no se puede anidar:

```text
RuntimeError: asyncio.run() cannot be called from a running event loop
```

El cuarto es **crear tareas y no guardar la referencia**. El bucle mantiene una referencia débil a las tareas; si nadie más las referencia, el recolector de basura puede llevárselas en el medio y la tarea desaparece sin error. La forma de evitarlo es guardarlas en una lista, o usar `TaskGroup`, que las mantiene vivas hasta que el bloque termina.

> **Dato clave:** en `asyncio`, un error de diseño no se ve en la salida: se ve en el tiempo. Si el programa da los resultados correctos pero tarda lo mismo que la versión secuencial, casi siempre hay un `await` faltante o una llamada bloqueante escondida.

---

## 11. asyncio, hilos y procesos: la tabla final

Con las tres herramientas sobre la mesa, la elección se puede resumir en una tabla.

| | `asyncio` | Hilos | Procesos |
|---|---|---|---|
| Unidades | tareas en un hilo | hilos del sistema | procesos |
| Paralelismo de CPU | no | no (con GIL) | sí |
| Costo por unidad | muy bajo | medio | alto |
| Cambio de contexto | lo decide el programa | lo decide el sistema | lo decide el sistema |
| Ideal para | miles de esperas | unas pocas esperas | cálculo pesado |
| Riesgo principal | bloquear el bucle | carreras de datos | serialización |
| Cancelación | cooperativa y limpia | no existe de fábrica | se mata el proceso |

La regla práctica queda así: si tenés cientos o miles de operaciones de red, `asyncio` les gana a los hilos por goleada, porque no paga el costo de crear un hilo por conexión. Si tenés diez tareas de espera y una biblioteca bloqueante, los hilos son más simples y no te obligan a reescribir nada. Si tenés que calcular, procesos, sin discusión.

Y hay combinaciones que funcionan: un programa `asyncio` que usa `to_thread` para las bibliotecas bloqueantes, o un proceso de cálculo que adentro usa `asyncio` para hablar con la red. La tabla no es un menú de uno solo.

---

## 12. En producción: cliente con semáforo, timeout y reintentos

El patrón que se usa de verdad junta todo: un límite de concurrencia, un plazo por intento, reintentos y un resultado por pedido. Es el mismo esqueleto del capítulo 35, con las piezas de este.

```python
import asyncio

limite = asyncio.Semaphore(3)
demoras = {
    "P-000": 0.05,
    "P-001": 0.08,
    "P-002": 0.30,
    "P-003": 0.05,
    "P-004": 0.10,
    "P-005": 0.06,
}

async def descargar(nombre, intentos=2):
    for intento in range(1, intentos + 1):
        try:
            async with limite:
                async with asyncio.timeout(0.2):
                    await asyncio.sleep(demoras[nombre])
            return f"{nombre}: ok (intento {intento})"
        except TimeoutError:
            if intento == intentos:
                return f"{nombre}: agotó los intentos"

async def main():
    resultados = await asyncio.gather(*[descargar(nombre) for nombre in demoras])
    for resultado in resultados:
        print(resultado)

asyncio.run(main())
```

```text
P-000: ok (intento 1)
P-001: ok (intento 1)
P-002: agotó los intentos
P-003: ok (intento 1)
P-004: ok (intento 1)
P-005: ok (intento 1)
```

Tres piezas hacen el trabajo. El semáforo limita a tres descargas simultáneas, para no saturar al servidor ni abrir más conexiones de las que el sistema aguanta. El `timeout` corta cada intento a los doscientos milisegundos, y el `except TimeoutError` decide si vale la pena reintentar. El `gather` devuelve un resultado por pedido, en el orden original, aunque `P-002` haya tenido que reintentar y los demás no.

Fijate que el error no se propaga: cada pedido resuelve su propio destino con un texto. Eso es una decisión de diseño, no una regla: en un sistema donde un pedido fallido tiene que abortar todo, conviene dejar que la excepción suba y usar `TaskGroup` para que las demás se cancelen.

> **Buenas prácticas:** limitá la concurrencia siempre, incluso cuando el cliente sea asíncrono. Diez mil tareas lanzadas de golpe no son más rápidas que diez mil tareas con un techo de cincuenta: son una forma elegante de tumbar el servidor y quedarse sin memoria.

Con una biblioteca HTTP real, el cambio es menor: `asyncio.sleep` se reemplaza por la llamada del cliente, y el `async with` del timeout envuelve la petición. Con `httpx` o `aiohttp`, la sesión se abre con `async with` y se reutiliza entre pedidos, que es la versión asíncrona de abrir un archivo con `with`.

---

## 13. Resumen y conceptos clave

- `asyncio` es concurrencia cooperativa en un solo hilo: muchas tareas, un bucle, ningún paralelismo de CPU.
- Una **corrutina** se declara con `async def` y se suspende con `await`. Llamarla sin `await` no ejecuta nada.
- El **bucle de eventos** decide cuándo retoma cada tarea. `asyncio.run()` lo crea una vez, en el nivel superior.
- `await corrutina()` espera; `create_task()` programa y devuelve el control; `gather()` espera a todas y respeta el orden.
- `TaskGroup` cancela las demás tareas cuando una falla y junta los errores en un `ExceptionGroup`, que se captura con `except*`.
- `asyncio.timeout()` corta una espera; `cancel()` la pide; `CancelledError` hereda de `BaseException` y hay que relanzarlo después de limpiar.
- `asyncio.Semaphore`, `asyncio.Lock` y `asyncio.Queue` son las primitivas del bucle. Solo hacen falta cuando hay un `await` entre lectura y escritura.
- `asyncio.to_thread()` es el puente para las bibliotecas bloqueantes. Sin él, una llamada bloqueante detiene todo el bucle.
- Los cuatro errores caros: olvidar `await`, bloquear el bucle, anidar `asyncio.run()` y perder las referencias a las tareas.
- El síntoma de un error asíncrono casi nunca es un resultado incorrecto: es un tiempo que no baja.

La idea que hay que llevarse es que `asyncio` no hace que las cosas sean más rápidas: hace que la espera sea más barata. Un programa asíncrono bien escrito no calcula más rápido; simplemente deja de regalar el tiempo que pasa esperando.

---

## 14. Ejercicios

**1. Tres consultas.** Simulá tres consultas con `asyncio.sleep` de 0,1, 0,2 y 0,15 segundos. Medí la versión secuencial y la versión con `gather()`. ¿Cuánto tarda cada una?

**2. Grupo que falla.** Armá un `TaskGroup` con tres tareas: una que falla a los 0,05 segundos y dos que tardan un segundo. Capturá el `ExceptionGroup` con `except*` y verificá que las tareas lentas no imprimen su mensaje final.

**3. Timeout con reintento.** Escribí una corrutina que simule una descarga de 0,3 segundos y la llame con un plazo de 0,1. Reintentá una vez y, si vuelve a fallar, devolvé un mensaje de error en lugar de lanzar la excepción.

**4. Semáforo.** Lanzá ocho tareas que duerman 0,02 segundos, con un semáforo de dos permisos. Comprobá que el máximo de tareas simultáneas es siempre dos.

**5. Cola asíncrona.** Armá dos consumidores y un productor que encola diez números. Cada consumidor duplica el número y lo guarda. Al final, verificá que se procesaron los diez y que la suma es la esperada.

**6. Biblioteca bloqueante.** Tomá una función que usa `time.sleep(0.2)` y llamala cuatro veces con `asyncio.gather` de dos maneras: directo y con `to_thread`. Compará los tiempos y explicá la diferencia.

**7. El error escondido.** Escribí un programa con dos corrutinas que llaman a `time.sleep(0.1)` y medí cuánto tarda con `gather`. Después corregilo con `asyncio.sleep` y volvé a medir. ¿Por qué la primera versión tarda el doble?

```python
# Soluciones

# 1.
import asyncio
import time

async def consultar(nombre, demora):
    await asyncio.sleep(demora)
    return nombre

async def main():
    pedidos = [("A", 0.1), ("B", 0.2), ("C", 0.15)]

    inicio = time.perf_counter()
    for nombre, demora in pedidos:
        await consultar(nombre, demora)
    print(f"secuencial: {time.perf_counter() - inicio:.2f}s")   # ≈0.45

    inicio = time.perf_counter()
    await asyncio.gather(*[consultar(nombre, demora) for nombre, demora in pedidos])
    print(f"gather:     {time.perf_counter() - inicio:.2f}s")   # ≈0.20

asyncio.run(main())

# 2.
async def falla():
    await asyncio.sleep(0.05)
    raise ValueError("no se pudo")

async def lenta(nombre):
    await asyncio.sleep(1)
    print(f"{nombre}: terminé")

async def main():
    try:
        async with asyncio.TaskGroup() as grupo:
            grupo.create_task(falla())
            grupo.create_task(lenta("una"))
            grupo.create_task(lenta("otra"))
    except* ValueError as errores:
        print("errores:", [str(error) for error in errores.exceptions])

asyncio.run(main())

# 3.
async def descargar():
    await asyncio.sleep(0.3)
    return "contenido"

async def intentar(nombre, intentos=2):
    for intento in range(1, intentos + 1):
        try:
            async with asyncio.timeout(0.1):
                return await descargar()
        except TimeoutError:
            print(f"{nombre}: intento {intento} agotado")
    return "sin respuesta"

print(asyncio.run(intentar("P-001")))

# 4.
async def main():
    limite = asyncio.Semaphore(2)
    activos = 0
    maximo = 0

    async def visitar():
        nonlocal activos, maximo
        async with limite:
            activos += 1
            maximo = max(maximo, activos)
            await asyncio.sleep(0.02)
            activos -= 1

    await asyncio.gather(*[visitar() for _ in range(8)])
    print("máximo:", maximo)   # 2

asyncio.run(main())

# 5.
async def main():
    pedidos = asyncio.Queue()
    resultados = []

    async def consumir():
        while True:
            numero = await pedidos.get()
            if numero is None:
                return
            resultados.append(numero * 2)
            pedidos.task_done()

    trabajadores = [asyncio.create_task(consumir()) for _ in range(2)]
    for numero in range(10):
        await pedidos.put(numero)
    for _ in trabajadores:
        await pedidos.put(None)
    await asyncio.gather(*trabajadores)
    print("procesados:", len(resultados), "| suma:", sum(resultados))

asyncio.run(main())

# 6.
def bloqueante():
    time.sleep(0.2)

async def directo():
    bloqueante()

async def main():
    inicio = time.perf_counter()
    await asyncio.gather(*[directo() for _ in range(4)])
    print(f"directo:   {time.perf_counter() - inicio:.2f}s")

    inicio = time.perf_counter()
    await asyncio.gather(*[asyncio.to_thread(bloqueante) for _ in range(4)])
    print(f"to_thread: {time.perf_counter() - inicio:.2f}s")

asyncio.run(main())

# La versión directa no cede el turno: cada llamada duerme el único hilo.
# to_thread manda cada llamada a un hilo del pool y el bucle sigue libre.

# 7.
async def dormir_mal():
    time.sleep(0.1)

async def dormir_bien():
    await asyncio.sleep(0.1)

async def main():
    inicio = time.perf_counter()
    await asyncio.gather(dormir_mal(), dormir_mal())
    print(f"mal:  {time.perf_counter() - inicio:.2f}s")   # ≈0.20

    inicio = time.perf_counter()
    await asyncio.gather(dormir_bien(), dormir_bien())
    print(f"bien: {time.perf_counter() - inicio:.2f}s")   # ≈0.10

asyncio.run(main())
```
