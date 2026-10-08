# Capítulo 33: Patrones de comportamiento I

Los objetos ya saben crearse sin atarse a una clase concreta (capítulo 31) y ya saben ensamblarse sin soldarse entre sí (capítulo 32). Pero ensamblar no es coordinar. Falta lo que hace que un sistema de verdad funcione: que se hablen. Que cuando algo cambie, los que dependen de ese cambio se enteren solos. Que una acción se pueda guardar, repetir o deshacer. Que un objeto sepa qué hacer dependiendo de dónde está parado en su ciclo de vida.

A eso lo llamamos **comportamiento** (*behavior*). No se trata de qué objetos hay ni de cómo se conectan, sino de **quién le pide qué a quién, quién se entera de qué y quién decide el paso siguiente**. Los patrones de este capítulo — *Strategy*, *Template Method*, *Observer*, *Command* y *State* — atacan todos el mismo síntoma: código donde la lógica de coordinación quedó repartida en `if`, en llamadas directas y en el orden en que a alguien le tocó escribirlas. Lo atacan desde cinco ángulos distintos, y cada uno te ahorra un tipo de enredo diferente.

## 1. ¿Qué son los patrones de comportamiento?

Los patrones creacionales (capítulo 31) respondían a *cómo fabrico el objeto*; los estructurales (capítulo 32), a *cómo lo conecto con los demás*. Los **patrones de comportamiento** (*behavioral patterns*) nacen de una tercera pregunta: **¿cómo se reparten las decisiones y la información entre los objetos que ya existen?**

La respuesta a esa pregunta vive, en el código frágil, esparcida por todos lados: un `if` acá, una llamada directa allá, una lista de destinatarios escrita a mano, un estado guardado en tres variables que tienen que coincidir. Cada patrón de la familia propone un lugar ordenado donde poner esa lógica.

Los 23 patrones de la Banda de los Cuatro incluyen once de esta familia:

| Patrón | Qué resuelve |
|---|---|
| **Chain of Responsibility** (cadena de responsabilidad) | Pasa una petición por una cadena de receptores hasta que alguno puede atenderla. |
| **Command** (comando) | Convierte una petición en un objeto que se puede guardar, encolar o deshacer. |
| **Interpreter** (intérprete) | Evalúa sentencias de un lenguaje pequeño mediante una clase por regla. |
| **Iterator** (iterador) | Recorre una colección sin exponer su estructura interna. |
| **Mediator** (mediador) | Centraliza la comunicación entre objetos que de otro modo se hablarían todos entre sí. |
| **Memento** (recuerdo) | Guarda y restaura el estado de un objeto sin exponer sus detalles. |
| **Observer** (observador) | Avisa automáticamente a todos los que dependen de un cambio. |
| **State** (estado) | Cambia el comportamiento de un objeto según su estado interno. |
| **Strategy** (estrategia) | Intercambia algoritmos completos sin tocar al que los usa. |
| **Template Method** (método plantilla) | Fija el esqueleto de un algoritmo y deja que las subclases rellenen los huecos. |
| **Visitor** (visitante) | Permite operaciones nuevas sobre una jerarquía de clases sin tocarla. |

Cinco de ellos ocupan este capítulo; el resto sigue en el próximo.

> **Dato clave:** Los creacionales **crean**, los estructurales **ensamblan** y los de comportamiento **reparten decisiones**: quién ejecuta, quién avisa, quién elige el algoritmo, quién decide el estado siguiente. Si tu código funciona pero nadie sabe quién manda, el problema es de comportamiento.

> **Importante:** En Python muchos de estos patrones se simplifican mucho: las funciones son objetos de primera clase (*first-class*), los generadores resuelven el iterador y una lista de funciones alcanza para avisar a unos pocos curiosos. Aun así conviene conocer el principio de cada uno, porque el día que el código crezca vas a necesitar el nombre exacto del problema que tenés.

Con la pregunta en claro, entrá al primero: el que resuelve la variación más común de todas — hacer lo mismo de más de una manera.

## 2. Strategy (*Strategy*) — Estrategia

### Intención

Definir una familia de algoritmos (*algorithms*), encapsular cada uno de ellos y hacerlos intercambiables, de modo que el objeto que los usa pueda cambiar de uno a otro sin modificar su propio código.

### Problema

Un carrito de compras debe aplicar un descuento sobre el total. Hoy el descuento es un monto fijo; la semana que viene, un porcentaje; y en una campaña especial, directamente no hay descuento. Si la decisión vive en un `if`/`elif` dentro de `total()`, cada variante nueva te obliga a editar la clase del carrito — aunque el carrito no tenga nada que ver con cómo se calcula un descuento.

Y si encima querés cambiar la regla mientras el programa corre (el usuario elige la promoción en la pantalla de pago), un `if` de carga ya no te alcanza: te queda un árbol de condiciones creciente, con una rama por variante y una fecha de vencimiento distinta para cada una.

### Solución

Separá el algoritmo de su uso. Creá una interfaz con un solo método — la **estrategia** — y una clase concreta por cada algoritmo. El carrito deja de calcular: guarda una referencia a su estrategia y le delega el trabajo.

### Ejemplo: un descuento que se cambia en vivo

Las tres estrategias posibles:

```python
from abc import ABC, abstractmethod


class EstrategiaDescuento(ABC):
    @abstractmethod
    def aplicar(self, total):
        pass


class DescuentoFijo(EstrategiaDescuento):
    def aplicar(self, total):
        return total - 10


class DescuentoPorcentaje(EstrategiaDescuento):
    def aplicar(self, total):
        return total * 0.9


class SinDescuento(EstrategiaDescuento):
    def aplicar(self, total):
        return total
```

Ahora el carrito — el **contexto** del patrón — que no sabe calcular nada por su cuenta:

```python
class Carrito:
    def __init__(self, estrategia):
        self.estrategia = estrategia
        self.productos = []

    def agregar(self, nombre, precio):
        self.productos.append((nombre, precio))

    def total(self):
        suma = sum(precio for _, precio in self.productos)
        return self.estrategia.aplicar(suma)
```

Uso, con cambio de estrategia en vivo:

```python
carrito = Carrito(DescuentoFijo())
carrito.agregar("Libro", 30)
carrito.agregar("Cuaderno", 20)

print(f"Con descuento fijo: {carrito.total()}")
carrito.estrategia = DescuentoPorcentaje()
print(f"Con 10 % de descuento: {carrito.total()}")
carrito.estrategia = SinDescuento()
print(f"Sin descuento: {carrito.total()}")
```

**Salida:**
```text
Con descuento fijo: 40
Con 10 % de descuento: 45.0
Sin descuento: 50
```

Fijate que el cambio de política ocurre sobre un objeto que ya estaba en uso: alcanza con reasignar `carrito.estrategia` y el cálculo siguiente ya aplica la regla nueva, sin reiniciar nada ni tocar la clase del carrito.

> **Dato clave:** El carrito **no sabe** cómo se calcula el descuento; solo sabe que su estrategia entiende `aplicar(total)`. Ese no-saber es el desacoplamiento: para sumar una promoción mañana, creás una clase y no cambiás una sola línea de `Carrito`.

> **Importante:** En Python, como las funciones son objetos de primera clase, muchas veces una estrategia ni siquiera necesita ser una clase: alcanza con que el contexto llame a un objeto invocable (`return self.estrategia(suma)`). Guardá la jerarquía de `ABC` para cuando la estrategia tenga estado propio, varios métodos o quieras que el IDE te obligue a implementarlas todas.

### Cuándo usarlo

Usá *Strategy* cuando tenés **varias formas de hacer la misma tarea** — validar, calcular, ordenar, comprimir, exportar — y querés poder cambiar de forma sin tocar el código que la pide. También cuando la regla depende de configuración, de usuario o de un archivo, y no querés un `if`/`elif` que crece con cada variante. No lo uses cuando hay una sola variante posible o dos ramas fijas que nunca cambian: ahí un simple `if` se lee mejor que tres clases.

Con la estrategia ya sabés intercambiar algoritmos completos. El patrón siguiente ataca el caso contrario: cuando el algoritmo **no** cambia, pero sus pasos sí.

## 3. Template Method (*Template Method*) — Método plantilla

### Intención

Definir el **esqueleto** de un algoritmo en un método de la clase base, dejando que las subclases rellenen algunos pasos concretos sin alterar la estructura general.

### Problema

Un sistema de datos repite siempre el mismo proceso: conectarse con la fuente, leer los datos, procesarlos y liberar los recursos. El orden es idéntico en todos los casos; lo único que cambia es la fuente — un archivo hoy, un servicio remoto mañana, una base de datos pasado.

Si cada clase copia la secuencia completa, el proceso se desfasa con el tiempo: una clase nueva olvida liberar los recursos y el error aparece recién cuando la ejecución se cuelga. Si en cambio metés la secuencia entera en una sola clase gigante con `if` por origen, volvés al problema del patrón anterior, pero peor: ahora también controla el flujo.

### Solución

La clase base define el proceso — el **método plantilla** (*template method*) — como un método concreto que invoca a los pasos que varían. Esos pasos se declaran abstractos, y los que son iguales para todos quedan implementados una sola vez, en la base.

### Ejemplo: dos fuentes de datos, un mismo proceso

```python
from abc import ABC, abstractmethod


class ProcesoCarga(ABC):
    def ejecutar(self):
        print("-- Inicio de la carga --")
        self.conectar()
        datos = self.leer()
        self.procesar(datos)
        self.liberar()

    @abstractmethod
    def conectar(self):
        pass

    @abstractmethod
    def leer(self):
        pass

    @abstractmethod
    def procesar(self, datos):
        pass

    def liberar(self):
        print("Recursos liberados.")
```

Las subclases solo rellenan los huecos:

```python
class CargaDesdeArchivo(ProcesoCarga):
    def conectar(self):
        print("Abriendo ventas.csv...")

    def leer(self):
        print("Leyendo el archivo...")
        return ["enero", "febrero", "marzo"]

    def procesar(self, datos):
        print(f"Procesando {len(datos)} registros del archivo")


class CargaDesdeServicio(ProcesoCarga):
    def conectar(self):
        print("Conectando con el servicio...")

    def leer(self):
        print("Descargando datos...")
        return {"registros": 12}

    def procesar(self, datos):
        print(f"Procesando {datos['registros']} registros del servicio")
```

Ambos procesos, con el mismo esqueleto:

```python
CargaDesdeArchivo().ejecutar()
print()
CargaDesdeServicio().ejecutar()
```

**Salida:**
```text
-- Inicio de la carga --
Abriendo ventas.csv...
Leyendo el archivo...
Procesando 3 registros del archivo
Recursos liberados.

-- Inicio de la carga --
Conectando con el servicio...
Descargando datos...
Procesando 12 registros del servicio
Recursos liberados.
```

`liberar()` vive una sola vez, en la base, y las dos cargas la heredan sin escribirla. Si mañana aparece una carga desde una base de datos, la clase nueva implementa tres métodos y listo: el orden del proceso no depende de que alguien se acuerde de escribirlo.

> **Importante:** El flujo lo maneja la clase base: es `ejecutar()` el que llama a los métodos de la subclase cuando les toca. Esa vuelta de tuerca — el código de abajo invocando al de arriba — se llama **inversión de control** (*inversion of control*) y resume la regla de "no nos llames, te llamaremos". La base manda; las subclases colaboran.

> **Dato clave:** *Strategy* y *Template Method* son espejos. La estrategia **compone**: el algoritmo entero se reemplaza por otro y el contexto no hereda de nada. El método plantilla **hereda**: el esqueleto es fijo y solo se rellenan huecos. Si la variación es total, pensá estrategia; si es parcial y siempre en el mismo orden, pensá plantilla.

### Cuándo usarlo

Usá *Template Method* cuando varios procesos **compartan el mismo esqueleto** y varíen solo pasos sueltos, o cuando quieras centralizar un flujo y que las subclases solo completen detalles. Es el patrón típico de los marcos de trabajo (*frameworks*): la base llama a tu código en el momento que corresponde. No lo uses si no hay un esqueleto real en común: forzar la herencia para compartir dos líneas deja la jerarquía más frágil de lo que ahorra.

Hasta acá trabajamos con decisiones dentro de un mismo objeto. Los dos patrones siguientes abren el sistema: qué pasa cuando **un objeto tiene que enterar a otros** de lo que hizo.

## 4. Observer (*Observer*) — Observador

### Intención

Definir una relación de **uno a muchos** entre un sujeto y sus **observadores** (*observers*): cuando el primero cambia, los segundos se enteran automáticamente, sin que el emisor los conozca uno por uno. Se lo conoce también como patrón publicador-suscriptor (*publisher-subscriber*).

### Problema

Un canal de noticias publica avisos y varias piezas del sistema deben reaccionar: una pantalla imprime cada noticia en el momento, un panel la archiva para armar un resumen, un servicio de correo la reenvía. Si el método `publicar()` llama a cada destinatario por su nombre, el canal queda cosido a sus lectores: cada destinatario nuevo obliga a editar el canal, cada baja también, y si uno de ellos se cae, la publicación entera se complica.

La alternativa clásica tampoco ayuda: que cada interesado pregunte cada tanto si hay novedades — sondeo (*polling*) — que consume ciclos y llega tarde.

### Solución

Plantear una **suscripción** (*subscription*): un **sujeto** (*subject*) guarda una lista de observadores y, cuando publica, les pasa el aviso a todos por igual, llamando a un único método de la interfaz común. Suscribir y desuscribir son operaciones de más.

### Ejemplo: un canal y sus suscriptores

El sujeto y su interfaz de notificación:

```python
from abc import ABC, abstractmethod


class Observador(ABC):
    @abstractmethod
    def actualizar(self, nota):
        pass


class Canal:
    def __init__(self):
        self.suscriptores = []

    def suscribir(self, observador):
        if observador not in self.suscriptores:
            self.suscriptores.append(observador)

    def desuscribir(self, observador):
        self.suscriptores.remove(observador)

    def publicar(self, nota):
        print(f"Noticia: {nota}")
        for observador in list(self.suscriptores):
            observador.actualizar(nota)
```

Dos observadores con conductas distintas, que el canal no distingue:

```python
class Usuario(Observador):
    def __init__(self, nombre):
        self.nombre = nombre

    def actualizar(self, nota):
        print(f"  {self.nombre} recibió: {nota}")


class Panel(Observador):
    def __init__(self):
        self.noticias = []

    def actualizar(self, nota):
        self.noticias.append(nota)

    def resumen(self):
        print(f"  Panel: {len(self.noticias)} noticias guardadas")
```

Suscripciones que van y vienen entre noticia y noticia:

```python
canal = Canal()
ana = Usuario("Ana")
luis = Usuario("Luis")
panel = Panel()

canal.suscribir(ana)
canal.suscribir(luis)
canal.suscribir(panel)

canal.publicar("Aprobada la nueva ley de educación.")
canal.desuscribir(ana)
canal.publicar("Finalizó el torneo escolar.")
panel.resumen()
```

**Salida:**
```text
Noticia: Aprobada la nueva ley de educación.
  Ana recibió: Aprobada la nueva ley de educación.
  Luis recibió: Aprobada la nueva ley de educación.
Noticia: Finalizó el torneo escolar.
  Luis recibió: Finalizó el torneo escolar.
  Panel: 2 noticias guardadas
```

El canal recorre suscriptores y llama a `actualizar()`; no le importa si del otro lado hay alguien que imprime o alguien que archiva. Cada observador decide por su cuenta qué hacer con la noticia, y la baja de `ana` se resolvió con una línea, sin tocar la lógica de publicación.

> **Dato clave:** El desacoplamiento va en los dos sentidos: el canal **no conoce** a sus destinatarios y los destinatarios **no conocen** al canal — solo a la interfaz `Observador`. Por eso podés sumar y quitar observadores en plena ejecución, como pasó acá entre una noticia y otra.

> **Buenas prácticas:** Recorré la lista de suscriptores sobre una **copia** (`list(self.suscriptores)`): si un observador se da de baja a sí mismo mientras llega el aviso, sin esa copia la lista se modifica debajo de los pies del bucle. Y vigilá los ciclos: si A observa a B y B observa a A, una noticia puede terminar disparando un bucle infinito de notificaciones.

### Cuándo usarlo

Usá *Observer* cuando **muchos objetos reaccionan al mismo cambio** — interfaces gráficas, sistemas de eventos, sensores, suscriptores de una publicación, paneles que se actualizan solos — y sobre todo cuando el que avisa **no debería saber** quién recibe. No lo uses para dos o tres reacciones fijas y siempre iguales: ahí una lista de funciones alcanza, sin ceremonia de clases.

El observador resuelve *cómo se enteran los demás*. El siguiente patrón resuelve algo más raro: *cómo hacer para que una orden se pueda guardar antes de ejecutarla*.

## 5. Command (*Command*) — Comando

### Intención

Encapsular una petición — una acción — en un objeto, para poder parametrizarla, encolarla, ejecutarla más tarde o deshacerla, tratándola como si fuera un dato más del programa.

### Problema

Un control remoto tiene botones que, en la versión más simple, llaman directo a los métodos de cada aparato: el botón A enciende la lámpara, el botón C prende la cafetera. Ese diseño tiene tres límites claros. Primero, el control queda soldado a sus aparatos: agregar un dispositivo obliga a tocar su código. Segundo, no hay manera de deshacer — una llamada directa ocurre y desaparece, sin dejar rastro. Y tercero, no se puede hacer nada con la acción *antes* de que suceda: ni registrarla, ni encolarla, ni autorizarla.

### Solución

Convertir cada petición en un objeto — un **comando** (*command*) — que sepa ejecutarse y, si hace falta, deshacerse. El control remoto, ahora **invocador** (*invoker*), deja de conocer aparatos: solo guarda comandos y los llama.

### Ejemplo: un control remoto con deshacer

La interfaz de comando y los receptores (*receivers*) — los aparatos que hacen el trabajo real:

```python
from abc import ABC, abstractmethod


class Comando(ABC):
    @abstractmethod
    def ejecutar(self):
        pass

    @abstractmethod
    def deshacer(self):
        pass


class Lampara:
    def encender(self):
        print("Lámpara encendida.")

    def apagar(self):
        print("Lámpara apagada.")


class Cafetera:
    def encender(self):
        print("Cafetera encendida.")

    def apagar(self):
        print("Cafetera apagada.")
```

Cada acción concreta envuelve a su aparato y lo llama al ejecutar o al deshacer:

```python
class EncenderLampara(Comando):
    def __init__(self, lampara):
        self.lampara = lampara

    def ejecutar(self):
        self.lampara.encender()

    def deshacer(self):
        self.lampara.apagar()


class ApagarLampara(Comando):
    def __init__(self, lampara):
        self.lampara = lampara

    def ejecutar(self):
        self.lampara.apagar()

    def deshacer(self):
        self.lampara.encender()


class EncenderCafetera(Comando):
    def __init__(self, cafetera):
        self.cafetera = cafetera

    def ejecutar(self):
        self.cafetera.encender()

    def deshacer(self):
        self.cafetera.apagar()


class ApagarCafetera(Comando):
    def __init__(self, cafetera):
        self.cafetera = cafetera

    def ejecutar(self):
        self.cafetera.apagar()

    def deshacer(self):
        self.cafetera.encender()
```

El invocador, que solo sabe de teclas e historial:

```python
class ControlRemoto:
    def __init__(self):
        self.teclas = {}
        self.historial = []

    def asignar(self, tecla, comando):
        self.teclas[tecla] = comando

    def presionar(self, tecla):
        comando = self.teclas.get(tecla)
        if comando is None:
            print(f"La tecla {tecla} no tiene comando asignado.")
            return
        comando.ejecutar()
        self.historial.append(comando)

    def deshacer(self):
        if not self.historial:
            print("No hay nada que deshacer.")
            return
        self.historial.pop().deshacer()
```

Y la puesta en marcha:

```python
lampara = Lampara()
cafetera = Cafetera()

control = ControlRemoto()
control.asignar("A", EncenderLampara(lampara))
control.asignar("B", ApagarLampara(lampara))
control.asignar("C", EncenderCafetera(cafetera))
control.asignar("D", ApagarCafetera(cafetera))

control.presionar("A")
control.presionar("C")
control.presionar("D")
control.deshacer()
control.presionar("Z")
```

**Salida:**
```text
Lámpara encendida.
Cafetera encendida.
Cafetera apagada.
Cafetera encendida.
La tecla Z no tiene comando asignado.
```

La cuarta línea es el `deshacer()`: retiró la última acción del historial — apagar la cafetera — y ejecutó su inversa. Fijate también en la tecla `Z`: el invocador responde con un mensaje en vez de estallar, porque su trabajo es manejar comandos, no conocer el mundo real.

> **Dato clave:** Un comando es una **acción convertida en dato**. Una llamada directa ocurre y desaparece; un objeto comando podés guardarlo en una lista, meterlo en una cola (*queue*), registrar quién lo pidió, cancelarlo o invertirlo. Ese es el salto: de algo que pasa a algo que tenés en la mano.

> **Importante:** El invocador no conoce al receptor ni el receptor al invocador — solo existe la interfaz `Comando` en el medio. Por eso las teclas se pueden reasignar sin tocar el control remoto, y un mismo aparato puede recibir órdenes de cualquier origen: un botón, un atajo de teclado o una tarea programada.

### Cuándo usarlo

Usá *Command* cuando necesites **deshacer o rehacer**, llevar un historial de acciones, poner órdenes en cola o programarlas para después, o cuando menús y botones tengan que ser configurables. También cuando quieras meter algo en el medio — registro, permisos, transacciones — antes de que la acción real ocurra. No lo uses para una acción única y directa que jamás vas a guardar: ahí una llamada de método es todo lo que necesitás.

El comando deja a los objetos ejecutando órdenes; el último patrón del capítulo se ocupa de lo que suele venir después: que el mismo objeto **se comporte distinto según dónde esté** en su ciclo de vida.

## 6. State (*State*) — Estado

### Intención

Permitir que un objeto modifique su comportamiento cuando cambie su estado interno, de manera que **parezca que cambió de clase** en tiempo de ejecución (*runtime*), sin tener clases distintas para cada etapa.

### Problema

Un semáforo muestra una señal distinta según dónde está: en rojo manda detenerse, en verde manda avanzar, en amarillo avisa que viene el cambio. Con una variable de estado y `if`, cada método nuevo — mostrar la señal, calcular cuánto dura, decidir qué sigue — arrastra su propia cadena de condiciones sobre esa variable. Con tres estados queda molesto; con estados extra (flecha, intermitente, apagado) la cadena se multiplica en cada método, y las transiciones — quién va después de quién — quedan escondidas dentro de los `if`, dispersas por la clase.

### Solución

Darle una clase a cada **estado** (*state*). El objeto principal — el **contexto** — guarda una referencia al estado actual y le delega el comportamiento; cada estado, además de hacer lo suyo, indica cuál viene después reemplazando esa referencia.

### Ejemplo: un semáforo que avanza solo

Los tres estados, cada uno con su señal y su transición:

```python
from abc import ABC, abstractmethod


class Estado(ABC):
    @abstractmethod
    def indicar(self, semaforo):
        pass


class Rojo(Estado):
    def indicar(self, semaforo):
        print("Rojo: detenerse")
        semaforo.estado = Verde()


class Verde(Estado):
    def indicar(self, semaforo):
        print("Verde: avanzar")
        semaforo.estado = Amarillo()


class Amarillo(Estado):
    def indicar(self, semaforo):
        print("Amarillo: prepararse para detenerse")
        semaforo.estado = Rojo()
```

El contexto, que no decide nada por su cuenta:

```python
class Semaforo:
    def __init__(self):
        self.estado = Rojo()

    def cambiar(self):
        self.estado.indicar(self)
```

Un ciclo completo:

```python
semaforo = Semaforo()
for _ in range(6):
    semaforo.cambiar()
```

**Salida:**
```text
Rojo: detenerse
Verde: avanzar
Amarillo: prepararse para detenerse
Rojo: detenerse
Verde: avanzar
Amarillo: prepararse para detenerse
```

Cada llamada a `cambiar()` muestra la señal del estado actual y deja preparado el siguiente. El ciclo completo del semáforo no está en ninguna función: está **dibujado entre las tres clases de estado**, cada una con su conducta y su transición a la vista.

> **Dato clave:** La **máquina de estados** (*state machine*) queda escrita en el código, repartida entre las clases que representan cada etapa. Para sumar un estado nuevo — el apagado, por ejemplo — creás una clase y conectás dos transiciones; ninguna cadena de `if` existente se entera.

> **Dato clave:** *State* y *Strategy* comparten la misma estructura — una interfaz, varias implementaciones, un contexto que delega — y se distinguen por **quién decide**. En la estrategia elige el cliente, la elige al construir el objeto y rara vez cambia a mitad de camino. En el estado el propio objeto va cambiando de implementación según su evolución interna: nadie de afuera decide el próximo paso.

### Cuándo usarlo

Usá *State* cuando la conducta del objeto **dependa de un estado interno con transiciones definidas** y esas condiciones aparezcan como `if self.estado == ...` repartidos en varios métodos, o cuando los estados y sus transiciones vayan a crecer con el tiempo. No lo uses cuando haya dos estados y una sola pregunta: un par de `if` se entiende más rápido que cinco clases con un `ABC` de por medio.

## 7. Resumen y conceptos clave

Los cinco patrones de este capítulo responden a la misma pregunta desde cinco posiciones: **cómo hacen los objetos para decidir, avisar y cambiar sin que el código se convierta en un enredo de `if` y llamadas directas**. La estrategia intercambia algoritmos completos; el método plantilla fija un esqueleto y deja huecos; el observador reparte avisos sin que el emisor sepa de quiénes; el comando convierte acciones en objetos guardables; y el estado deja que cada etapa defina su propia conducta. Ninguno toca cómo se crean ni cómo se ensamblan los objetos: todos trabajan sobre lo que los objetos **hacen entre sí**.

- [ ] **Strategy** (estrategia): familia de algoritmos encapsulados e intercambiables; el contexto delega y puede cambiar de estrategia en vivo.
- [ ] **Template Method** (método plantilla): esqueleto fijo en la clase base, pasos variables en las subclases; ejerce inversión de control ("no nos llames, te llamaremos").
- [ ] **Observer** (observador / publicador-suscriptor): relación de uno a muchos con suscripción, desuscripción y notificación automática; desacopla emisor y receptores en los dos sentidos.
- [ ] **Command** (comando): encapsula una petición como objeto, con `ejecutar()` y `deshacer()`; permite parametrizar, encolar, registrar y deshacer acciones.
- [ ] **State** (estado): cada estado es una clase que define su conducta y su transición; el contexto aparenta cambiar de clase al cambiar de estado.
- [ ] *Strategy* y *Template Method* son espejos: **composición** contra **herencia**, algoritmo entero contra pasos sueltos.
- [ ] *State* y *Strategy* se parecen por fuera y se distinguen por **quién decide**: el cliente (estrategia) o el propio objeto (estado).
- [ ] En Python varios de estos patrones se resuelven con funciones, listas y decoradores; el valor está en el **principio**, no en la ceremonia de clases.

> **Dato clave:** Si tuvieses que retener una sola distinción: **la estrategia cambia *qué* algoritmo se usa, la plantilla cambia *un paso* del mismo algoritmo, el observador cambia *quién se entera*, el comando convierte el *qué hacer* en un objeto y el estado deja que el *cómo* dependa de dónde estás parado**. Nombrar bien el problema es la mitad de elegir el patrón.

Con estos cinco ya sabés hacer que los objetos decidan, que se enteren los demás, que las órdenes se guarden y que el comportamiento cambie con el estado. El próximo capítulo completa la familia con los patrones que organizan lo que queda suelto: la cadena de responsabilidad, el iterador, el mediador, el memento, el visitante y el intérprete — y con ellos cerrás los 23 de la Banda de los Cuatro.
