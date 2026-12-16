# Capítulo 32: Patrones estructurales

Crear objetos ordenados no alcanza. En el capítulo anterior aprendiste a esconder la decisión de *qué* objeto se instancia detrás de una interfaz; pero una vez que los objetos existen, llega la pregunta que duele: **¿cómo los conecto para que trabajen juntos?**

Y ahí todo se complica otra vez. A veces recibís una clase de afuera cuyo método se llama distinto del que tu código espera. A veces querés que un montón de objetos chiquitos se manejen como uno solo. A veces necesitás sumarle una funcionalidad a un objeto sin tocar su clase, o esconder cinco módulos detrás de una sola puerta, o aguantar miles de objetos idénticos sin comerse toda la memoria.

Ahí entran los **patrones estructurales** (*structural patterns*), soluciones recurrentes para **componer** clases y objetos: definen cómo se enlazan, se agrupan, se envuelven y se exponen, para que la estructura total sea más simple y más maleable que la suma de sus partes. Son siete, los mismos que nombró la Banda de los Cuatro en el capítulo 30, y en este capítulo los vas a ver de a uno, con un ejemplo ejecutable cada uno.

## 1. ¿Qué son los patrones estructurales?

Los patrones creacionales (capítulo 31) respondían a la pregunta de la creación: *¿cómo fabrico este objeto sin atarlo a una clase concreta?* Los estructurales nacen de otra: *¿cómo hago para que estas piezas convivan sin quedar soldadas entre sí?*

El conflicto de fondo es siempre el mismo — querés que las piezas encajen, pero sin que un cambio en una las rompa a todas. Cada patrón de esta familia resuelve una variante de ese conflicto:

| Patrón | Qué resuelve |
|---|---|
| **Adapter** (adaptador) | Convierte la interfaz de una clase en la que tu cliente espera. |
| **Bridge** (puente) | Separa una abstracción de su implementación para que varíen por separado. |
| **Composite** (compuesto) | Trata objetos sueltos y grupos de objetos (jerarquías tipo árbol) de forma uniforme. |
| **Decorator** (decorador) | Agrega responsabilidades a un objeto envolviéndolo, sin modificar su clase. |
| **Facade** (fachada) | Ofrece una puerta simple a un subsistema complejo. |
| **Flyweight** (peso ligero) | Comparte el estado común entre miles de objetos para no agotar la memoria. |
| **Proxy** (intermediario) | Sustituye a un objeto para controlar su acceso. |

> **Dato clave:** Un patrón estructural no cambia **qué** hacen los objetos, sino **cómo se relacionan** entre sí. Los siete atacan la misma deuda: que las piezas queden ensambladas por interfaces cortas, no soldadas con herencia ni entrelazadas con `if`.

> **Buenas prácticas:** No te lleves los siete "por las dudas". Elegí el que responda al problema que tenés hoy; si el problema no se repite y no duele, la solución directa sigue siendo mejor — aquí sigue vigente el *YAGNI* del capítulo 30.

El primero de la lista ataca el choque más frecuente de todos: dos piezas que, tal como están, simplemente no encajan.

## 2. Adapter (*Adapter*) — Adaptador

### Intención

Convertir la interfaz (*interface*) de una clase en la interfaz que espera el cliente, para que dos clases incompatibles puedan trabajar juntas.

### Problema

Tu código ya está escrito contra una interfaz concreta: un cliente que recibe cualquier objeto y le llama `imprimir(texto)`. De golpe aparece una clase nueva — de una librería externa, de un proveedor, de un sistema que dejó de ser tuyo — que expone `print_text(text)` en vez de `imprimir(texto)`.

No la podés modificar (no es tuya, o renombrar el método rompería a todo el resto que la usa), y tampoco querés reescribir tu cliente. Si la metés a la fuerza, el programa se queja con un `AttributeError: 'NuevaImpresora' object has no attribute 'imprimir'`.

### Solución

Poné una pieza intermedia: el **adaptador** (*adapter*), una clase que implementa la interfaz que el cliente espera y que, por dentro, traduce cada llamada al método real de la clase ajena. El cliente le sigue hablando con `imprimir()` y no se entera de nada; el adaptador hace de traductor.

> **Importante:** El adaptador no arregla la clase ajena ni tampoco cambia al cliente: **envuelve** (*wrap*) a la primera y le habla a la segunda. Los dos quedan intactos y la traducción vive en una sola clase nueva.

### Ejemplo: dos impresoras con nombres distintos

Primero, el contrato que el cliente espera —escrito con `Protocol`, la herramienta del capítulo 30 para las clases que no podés modificar— y las clases tal como están: la impresora vieja que encaja y la nueva que no.

```python
from typing import Protocol, runtime_checkable


@runtime_checkable
class Impresora(Protocol):
    """El contrato que el cliente espera: imprimir(texto)."""

    def imprimir(self, texto: str) -> None: ...


class ImpresoraVieja:
    def imprimir(self, texto):
        print(f"Impresora vieja: {texto}")


class NuevaImpresora:
    def print_text(self, text):
        print(f"Impresora nueva: {text}")


class Cliente:
    def __init__(self, impresora: Impresora):
        self.impresora = impresora

    def imprimir_documento(self, texto):
        self.impresora.imprimir(texto)
```

Ahora el adaptador: una clase con la cara que el cliente conoce, y adentro el objeto real.

```python
class AdaptadorImpresora:
    def __init__(self, impresora):
        self.impresora = impresora

    def imprimir(self, texto):
        self.impresora.print_text(texto)
```

Probá las dos impresoras:

```python
cliente_viejo = Cliente(ImpresoraVieja())
cliente_viejo.imprimir_documento("Informe trimestral")

adaptador = AdaptadorImpresora(NuevaImpresora())
cliente_nuevo = Cliente(adaptador)
cliente_nuevo.imprimir_documento("Informe trimestral")
```

**Salida:**
```text
Impresora vieja: Informe trimestral
Impresora nueva: Informe trimestral
```

Y la prueba de que el contrato se cumple por forma, no por herencia:

```python
print(isinstance(ImpresoraVieja(), Impresora))                      # True
print(isinstance(NuevaImpresora(), Impresora))                      # False
print(isinstance(AdaptadorImpresora(NuevaImpresora()), Impresora))  # True
```

**Salida:**
```text
True
False
True
```

Fijate que la clase `Cliente` **no cambió su comportamiento**: sigue recibiendo un objeto con un método `imprimir()` y punto. En Python eso es posible gracias a la prueba del pato (*duck typing*) — el cliente nunca preguntó de qué clase es el objeto, solo qué método tiene. El adaptador cumple ese contrato traduciendo la llamada. Y el `Protocol` lo deja escrito: `Cliente` declara que espera un `Impresora`, y tanto la vieja como el adaptador lo cumplen sin heredar.

`NuevaImpresora` no cumple el `Protocol` porque su método se llama `print_text`, no `imprimir`; el adaptador es el que la hace encajar. Ahí está el valor de `Protocol` en este patrón: la clase ajena no puede heredar de tu contrato, pero el adaptador sí puede cumplirlo por forma. Ojo: `isinstance` solo mira que el método exista, no su firma; el type checker sí mira la firma.

> **Dato clave:** El adaptador traduce **forma**, no **contenido**: el método se llama distinto, pero la tarea es exactamente la misma. Si la tarea cambia, ya no estás adaptando, estás inventando una clase nueva.

### Cuándo usarlo

Usá *Adapter* cuando dependés de una clase que **no podés (o no debés) modificar** y tu cliente necesita hablarle con su propia interfaz: librerías de terceros, sistemas legados, formatos que usan nombres distintos para lo mismo. Cuando controlás las dos puntas, suele ser más barato alinear los nombres a mano que fabricar un adaptador. Cuando la clase viene de afuera, el `Protocol` del capítulo 30 es la forma natural de tipar el cliente sin obligarla a heredar.

## 3. Bridge (*Bridge*) — Puente

### Intención

Separar una **abstracción** (*abstraction*) de su **implementación** (*implementation*) para que ambas puedan evolucionar de forma independiente.

### Problema

Pensá en un sistema de formas que hay que dibujar en pantalla o en papel. Con herencia directa, cada combinación se vuelve una clase: `CirculoPantalla`, `CirculoImpresora`, `RectanguloPantalla`, `RectanguloImpresora`. Con dos formas y dos destinos ya son cuatro clases; agregás una tercera forma y un tercer destino y pasan a nueve.

Ese es el síntoma clásico: **dos ejes de variación multiplicándose entre sí**. La abstracción (qué forma es) y la implementación (dónde se dibuja) quedaron enredadas en la misma jerarquía, así que cada cambio en un eje obliga a tocar el otro.

### Solución

Rompé la jerarquía en dos y unilas con **composición**: la abstracción guarda una referencia a un objeto de implementación y le delega el trabajo pesado. Las formas (una jerarquía) y los destinos de dibujo (otra jerarquía) crecen cada una por su lado.

> **Dato clave:** El puente cambia una **explosión multiplicativa** por una **suma**: con N formas y M destinos necesitás N × M clases sin puente, y solo N + M con puente.

### Ejemplo: formas que se dibujan en cualquier lado

Primero, la jerarquía de implementación — cada destino sabe dibujar las primitivas:

```python
from abc import ABC, abstractmethod


class Dibujo(ABC):
    @abstractmethod
    def dibujar_circulo(self, x, y, radio):
        pass

    @abstractmethod
    def dibujar_rectangulo(self, x, y, ancho, alto):
        pass


class DibujoPantalla(Dibujo):
    def dibujar_circulo(self, x, y, radio):
        print(f"Pantalla: circulo ({x}, {y}) radio {radio}")

    def dibujar_rectangulo(self, x, y, ancho, alto):
        print(f"Pantalla: rectangulo ({x}, {y}) {ancho}x{alto}")


class DibujoImpresora(Dibujo):
    def dibujar_circulo(self, x, y, radio):
        print(f"Papel: circulo ({x}, {y}) radio {radio}")

    def dibujar_rectangulo(self, x, y, ancho, alto):
        print(f"Papel: rectangulo ({x}, {y}) {ancho}x{alto}")
```

Ahora la abstracción, que **no dibuja nada por sí misma**: delega en el objeto que le pasaron.

```python
class Forma(ABC):
    def __init__(self, dibujo: Dibujo):
        self.dibujo = dibujo


class Circulo(Forma):
    def __init__(self, x, y, radio, dibujo):
        super().__init__(dibujo)
        self.x = x
        self.y = y
        self.radio = radio

    def dibujar(self):
        self.dibujo.dibujar_circulo(self.x, self.y, self.radio)


class Rectangulo(Forma):
    def __init__(self, x, y, ancho, alto, dibujo):
        super().__init__(dibujo)
        self.x = x
        self.y = y
        self.ancho = ancho
        self.alto = alto

    def dibujar(self):
        self.dibujo.dibujar_rectangulo(self.x, self.y, self.ancho, self.alto)
```

Las cuatro combinaciones posibles, sin una sola clase híbrida:

```python
pantalla = DibujoPantalla()
papel = DibujoImpresora()

formas = [
    Circulo(5, 10, 3, pantalla),
    Circulo(0, 0, 10, papel),
    Rectangulo(2, 4, 30, 15, pantalla),
    Rectangulo(1, 1, 21, 29, papel),
]

for forma in formas:
    forma.dibujar()
```

**Salida:**
```text
Pantalla: circulo (5, 10) radio 3
Papel: circulo (0, 0) radio 10
Pantalla: rectangulo (2, 4) 30x15
Papel: rectangulo (1, 1) 21x29
```

Lo importante no es que el código sea más corto — es que las dos familias crecen **sin enterarse la una de la otra**. Para sumar un destino nuevo alcanza con una clase `Dibujo` extra; ninguna forma se entera.

> **Importante:** El puente es composición en estado puro: la abstracción no hereda del implementador, lo **guarda**. Si estás tentado con la herencia ("¿y si `Circulo` *es un* `DibujoPantalla`?"), es señal de que los dos ejes volvieron a enredarse.

### Cuándo usarlo

Usá *Bridge* cuando una clase tenga **dos o más ejes de variación independientes** que se combinan entre sí, o cuando la abstracción y la implementación tienen que cambiar por caminos separados. Si solo hay un eje, una herencia simple rinde más y cuesta menos.

## 4. Composite (*Composite*) — Compuesto

### Intención

Componer objetos en **estructuras tipo árbol** y permitir que el cliente trate por igual a un objeto individual y a un grupo de objetos.

### Problema

Un sistema de archivos tiene carpetas que contienen archivos… y otras carpetas, a su vez llenas de archivos. Si modelás `Archivo` y `Carpeta` como clases desconectadas, cada operación nueva (mostrar, contar, buscar, borrar) obliga a preguntar `¿es una carpeta?` antes de actuar, y a repetir la lógica recursiva por todos lados.

Ese `isinstance()` repartido por el código es la marca de que la jerarquía está mal presentada. Ya manejaste árboles en el capítulo 22, donde cada nodo guardaba un par izquierda/derecha; acá los hijos son una lista de elementos, pero la idea recursiva es la misma.

### Solución

Definí una **interfaz común** para todos los elementos. Las **hojas** (*leaves*) — los archivos — implementan las operaciones con trabajo propio. Los **compuestos** — las carpetas — implementan las mismas operaciones delegando en sus hijos. El cliente llama al mismo método sin importar con qué se encontró.

> **Importante:** El truco del compuesto es que la carpeta **hace lo mismo que el archivo**: también tiene `mostrar()` y `contar_archivos()`. Por eso el cliente puede empezar por donde quiera y la recursión se ocupa del resto.

### Ejemplo: una estructura que se recorre sola

```python
from abc import ABC, abstractmethod


class Elemento(ABC):
    @abstractmethod
    def mostrar(self, nivel=0):
        pass

    @abstractmethod
    def contar_archivos(self):
        pass


class Archivo(Elemento):
    def __init__(self, nombre):
        self.nombre = nombre

    def mostrar(self, nivel=0):
        print("  " * nivel + f"Archivo: {self.nombre}")

    def contar_archivos(self):
        return 1


class Carpeta(Elemento):
    def __init__(self, nombre):
        self.nombre = nombre
        self.contenido = []

    def agregar(self, elemento):
        self.contenido.append(elemento)

    def mostrar(self, nivel=0):
        print("  " * nivel + f"Carpeta: {self.nombre}")
        for elemento in self.contenido:
            elemento.mostrar(nivel + 1)

    def contar_archivos(self):
        return sum(elemento.contar_archivos() for elemento in self.contenido)
```

Armá la estructura y recorrela desde la raíz:

```python
raiz = Carpeta("usuario")

documentos = Carpeta("documentos")
documentos.agregar(Archivo("informe.txt"))
documentos.agregar(Archivo("presupuesto.xlsx"))

fotos = Carpeta("fotos")
fotos.agregar(Archivo("playa.jpg"))

raiz.agregar(documentos)
raiz.agregar(fotos)

raiz.mostrar()
print(f"Archivos totales: {raiz.contar_archivos()}")
print(f"Archivos en 'fotos': {fotos.contar_archivos()}")
```

**Salida:**
```text
Carpeta: usuario
  Carpeta: documentos
    Archivo: informe.txt
    Archivo: presupuesto.xlsx
  Carpeta: fotos
    Archivo: playa.jpg
Archivos totales: 3
Archivos en 'fotos': 1
```

`raiz.contar_archivos()` y `fotos.contar_archivos()` son la misma llamada con el mismo significado; lo único que cambia es cuánta recursión hay por debajo. Eso es lo que ganás: **una sola operación, cualquier nivel de anidamiento**.

> **Dato clave:** En un compuesto, la recursión vive **adentro** de cada clase. El cliente nunca itera listas ni baja niveles: le habla a la raíz y la estructura se despliega sola.

### Cuándo usarlo

Usá *Composite* cuando tengas jerarquías parte-todo reales — carpetas, menús, organizaciones, componentes de interfaz, árboles de cualquier tipo — y quieras que el cliente trate por igual al elemento simple y al grupo. No lo uses para estructuras planas, ni cuando las operaciones de hoja y de grupo sean tan distintas que la interfaz común quede forzada.

## 5. Decorator (*Decorator*) — Decorador

### Intención

Agregar **responsabilidades adicionales** a un objeto de forma dinámica, envolviéndolo con otros objetos de la misma interfaz, sin modificar su clase.

### Problema

Un sistema de mensajes debe poder enviar mensajes encriptados, comprimidos y firmados — con combinaciones distintas según el caso. Con herencia, cada combinación es una clase: `MensajeEncriptado`, `MensajeEncriptadoComprimido`, `MensajeEncriptadoComprimidoFirmado`… La cuenta crece rápido y, peor todavía: si mañana aparece una combinación nueva, volvés a escribir lógica que ya tenés repartida en otras clases.

### Solución

Creá una clase que **implemente la misma interfaz** que el objeto decorado y que guarde una referencia a él. Cada decorador concreto delega en ese objeto interno y agrega lo suyo antes o después de la llamada. Como todos hablan la misma interfaz, un decorador acepta a otro decorador y las capas se apilan como cebollas.

> **Dato clave:** Mientras el decorador y el objeto decorado compartan la interfaz, **podés apilarlos en cualquier orden y cantidad**. Cada capa es una responsabilidad y ninguna clase nueva nace de combinarlas.

### Ejemplo: mensajes que se envuelven solos

```python
from abc import ABC, abstractmethod


class Mensaje(ABC):
    @abstractmethod
    def enviar(self):
        pass


class MensajeTexto(Mensaje):
    def __init__(self, contenido):
        self.contenido = contenido

    def enviar(self):
        return f"Mensaje: {self.contenido}"


class DecoradorMensaje(Mensaje):
    def __init__(self, mensaje: Mensaje):
        self.mensaje = mensaje

    def enviar(self):
        return self.mensaje.enviar()


class Encriptado(DecoradorMensaje):
    def enviar(self):
        return f"[encriptado] {super().enviar()}"


class Comprimido(DecoradorMensaje):
    def enviar(self):
        return f"[comprimido] {super().enviar()}"


class Firmado(DecoradorMensaje):
    def __init__(self, mensaje: Mensaje, clave):
        super().__init__(mensaje)
        self.clave = clave

    def enviar(self):
        return f"{super().enviar()} (firma: {self.clave})"
```

Y ahora la prueba de fuego: combinarlos como haga falta, sin crear una sola subclase nueva.

```python
simple = MensajeTexto("La reunion es a las 10")
print(simple.enviar())

seguro = Firmado(Comprimido(Encriptado(simple)), clave="A1B2")
print(seguro.enviar())

rapido = Comprimido(Encriptado(simple))
print(rapido.enviar())
```

**Salida:**
```text
Mensaje: La reunion es a las 10
[comprimido] [encriptado] Mensaje: La reunion es a las 10 (firma: A1B2)
[comprimido] [encriptado] Mensaje: La reunion es a las 10
```

`seguro` y `rapido` comparten las mismas capas; cambia quién envuelve a quién. El orden importa y queda a la vista en la construcción del objeto: `Firmado(Comprimido(Encriptado(simple)))` se lee de adentro hacia afuera.

En el capítulo 8 viste que un decorador de funciones es una orden superior con azúcar sintáctico (`@`). Este es el mismo truco aplicado a **objetos**: en vez de envolver funciones, envolvés instancias que se mandan mensajes entre sí.

> **Buenas prácticas:** Cadenas muy largas de decoradores son difíciles de leer y de depurar. Si las capas son siempre las mismas y en el mismo orden, una sola clase que las llame en secuencia es más legible — guardá el apilado para cuando de verdad cambie de caso en caso. Y si escribís decoradores de **funciones**, acordate de `functools.wraps`, que conserva el nombre y la documentación de la función original.

### Cuándo usarlo

Usá *Decorator* cuando las responsabilidades se **agregan y combinan sobre la marcha**, de caso en caso, y la herencia te obligaría a crear una subclase por cada combinación. No lo uses cuando la combinación sea fija y conocida: ahí un método simple o un parámetro de configuración rinden más y se leen mejor.

## 6. Facade (*Facade*) — Fachada

### Intención

Ofrecer una **interfaz simplificada y unificada** a un conjunto de interfaces de un subsistema (*subsystem*), para que el cliente no tenga que conocer su complejidad interna.

### Problema

Para producir un informe hace falta leer un CSV, convertir los tipos de cada columna y recién entonces calcular totales. Los tres pasos existen como clases independientes y funcionan bien… pero el cliente tiene que instanciar las tres, conocer el orden exacto y repetir la coreografía en cada lugar donde quiera un informe.

El problema no es que el sistema sea complejo — es que **la complejidad se filtra hacia afuera**, a cada llamador.

### Solución

Creá una **fachada** (*facade*): una clase con los métodos típicos que el cliente necesita, que por dentro orquesta al subsistema. El cliente habla con la fachada; la fachada habla con los tres módulos.

> **Importante:** La fachada **no reemplaza** al subsistema ni lo esconde para siempre: los módulos siguen existiendo y podés usarlos directamente cuando necesites el control fino. Lo que hacés es ponerles una puerta principal.

### Ejemplo: un informe en una sola llamada

```python
import csv
import io


class LectorCSV:
    def leer(self, texto):
        return list(csv.DictReader(io.StringIO(texto)))


class Normalizador:
    def preparar(self, filas):
        for fila in filas:
            fila["monto"] = float(fila["monto"])
        return filas


class Calculadora:
    def total(self, filas):
        return sum(fila["monto"] for fila in filas)

    def producto_estrella(self, filas):
        return max(filas, key=lambda fila: fila["monto"])["producto"]
```

La fachada que da la cara al cliente:

```python
class Informe:
    def __init__(self):
        self.lector = LectorCSV()
        self.normalizador = Normalizador()
        self.calculadora = Calculadora()

    def resumen(self, texto):
        filas = self.normalizador.preparar(self.lector.leer(texto))
        return {
            "registros": len(filas),
            "total": self.calculadora.total(filas),
            "producto_estrella": self.calculadora.producto_estrella(filas),
        }
```

El cliente, ajeno a todo lo anterior:

```python
datos = """producto,monto
Notebook,950
Monitor,320
Teclado,45
"""

informe = Informe()
print(informe.resumen(datos))
```

**Salida:**
```text
{'registros': 3, 'total': 1315.0, 'producto_estrella': 'Notebook'}
```

Fijate lo que **no** sabe el cliente: que hay tres clases, que el orden importa (normalizar antes de sumar), ni que los montos llegan como texto. Si mañana cambiás el lector por otro formato o agregás una validación extra, el cliente sigue llamando a `resumen()`.

> **Dato clave:** Una buena fachada también **le pone nombre a un flujo típico**. `informe.resumen(datos)` dice qué se quiere lograr; las tres llamadas sueltas solo dicen qué pasos hay.

### Cuándo usarlo

Usá *Facade* cuando tus clientes usan siempre el mismo subconjunto ordenado de un subsistema, o cuando querés darle un punto de entrada simple a una capa completa. No lo conviertas en una clase que hace todo el trabajo pesado por su cuenta — ahí dejas de tener una fachada y empezás a tener un cajón de sastre.

## 7. Flyweight (*Flyweight*) — Peso ligero

### Intención

Soportar **grandes cantidades de objetos de grano fino** compartiendo el estado común entre todos, en lugar de crear una instancia por cada uno.

### Problema

Imaginá un editor de texto o un juego con letras en pantalla: miles de posiciones, cada una con su carácter, su fuente y su color. Si creás un objeto por cada letra en cada posición, la memoria se va de gira — y casi todo lo que guardás está duplicado, porque la misma combinación de carácter, fuente y color se repite todo el tiempo.

Antes de aplicar el patrón hay que partir el estado en dos:

- **Estado intrínseco** (*intrinsic state*): lo que es propio del objeto y **se puede compartir** — el carácter, la fuente, el color.
- **Estado extrínseco** (*extrinsic state*): lo que **depende del contexto** y cambia en cada uso — la posición en pantalla.

### Solución

Hacé que los objetos compartidos vivan en una **fábrica de pesos ligeros** (*flyweight factory*) que los guarda en caché según su estado intrínseco: si alguien pide la letra "a" en Arial negro, devuelve la misma instancia de siempre. El estado extrínseco queda fuera del objeto y se pasa como argumento en cada llamada.

> **Dato clave:** La fábrica no es más que un diccionario — la misma tabla hash del capítulo 26. La clave es el estado intrínseco; el extrínseco viaja en los parámetros.

### Ejemplo: ocho letras, cuatro objetos

```python
class Letra:
    def __init__(self, caracter, fuente, color):
        self.caracter = caracter
        self.fuente = fuente
        self.color = color

    def dibujar(self, x, y):
        print(f"'{self.caracter}' en ({x}, {y}) — {self.fuente}, {self.color}")


class FabricaLetras:
    _cache = {}

    @classmethod
    def obtener(cls, caracter, fuente, color):
        clave = (caracter, fuente, color)
        if clave not in cls._cache:
            cls._cache[clave] = Letra(caracter, fuente, color)
        return cls._cache[clave]
```

Ahora dibujá dos renglones con la misma fuente y el mismo color:

```python
posiciones = [
    ("H", 0, 0), ("o", 1, 0), ("l", 2, 0), ("a", 3, 0),
    ("H", 0, 1), ("o", 1, 1), ("l", 2, 1), ("a", 3, 1),
]

for caracter, x, y in posiciones:
    letra = FabricaLetras.obtener(caracter, "Arial", "negro")
    letra.dibujar(x, y)

print(f"Ocupaciones dibujadas: {len(posiciones)}")
print(f"Objetos Letra creados: {len(FabricaLetras._cache)}")
```

**Salida:**
```text
'H' en (0, 0) — Arial, negro
'o' en (1, 0) — Arial, negro
'l' en (2, 0) — Arial, negro
'a' en (3, 0) — Arial, negro
'H' en (0, 1) — Arial, negro
'o' en (1, 1) — Arial, negro
'l' en (2, 1) — Arial, negro
'a' en (3, 1) — Arial, negro
Ocupaciones dibujadas: 8
Objetos Letra creados: 4
```

Ocho ocupaciones, cuatro objetos. Las posiciones (extrínsecas) se pasaron como argumentos a `dibujar()` y nunca se guardaron dentro de la letra, por eso el resto del estado pudo compartirse sin miedo.

> **Importante:** El patrón funciona **solo si podés separar el estado**. Si cada objeto tiene datos propios e inmutables que no se repiten, no hay nada que compartir y la fábrica es complejidad de más.

### Cuándo usarlo

Usá *Flyweight* cuando tengas **una cantidad enorme de objetos** con mucho estado en común y la memoria sea el cuello de botella: caracteres de texto, partículas de un juego, filas de un conjunto de datos (*dataset*) que repiten país o categoría. Si los objetos se cuentan con una mano, la caché cuesta más de lo que ahorra.

## 8. Proxy (*Proxy*) — Intermediario

### Intención

Proporcionar un **sustituto** (*surrogate*) que controle el acceso a otro objeto, ocultando que el trabajo real lo hace otro.

### Problema

Una galería de imágenes arma al arrancar veinte archivos de alta resolución que pesan megas y tardan segundos en leerse del disco. El usuario todavía no abrió ninguna: cargarlas todas de entrada es tiempo y memoria tirados a la basura. En otros casos el motivo es distinto — querés registrar cada acceso, limitar permisos o guardar en caché respuestas caras — pero el problema de fondo es el mismo: **el cliente no debería decidir cómo se accede al objeto real**.

### Solución

Creá un **proxy** (*proxy*, intermediario): una clase que implementa la misma interfaz que el objeto real, lo guarda adentro y decide cuándo (y si) lo usa. El cliente le habla al proxy como si fuera el objeto original.

> **Importante:** El proxy **finge ser** el objeto real: misma interfaz, mismo nombre de métodos. Por eso el cliente no nota el sustituto — y por eso el proxy puede decidir no crear el objeto hasta que haga falta.

### Ejemplo: carga diferida de imágenes

```python
from abc import ABC, abstractmethod


class Imagen(ABC):
    @abstractmethod
    def mostrar(self):
        pass


class ImagenPesada(Imagen):
    def __init__(self, archivo):
        self.archivo = archivo
        self.cargar()

    def cargar(self):
        print(f"Cargando {self.archivo} desde el disco...")

    def mostrar(self):
        print(f"Mostrando {self.archivo}")


class ProxyImagen(Imagen):
    def __init__(self, archivo):
        self.archivo = archivo
        self._imagen = None

    def mostrar(self):
        if self._imagen is None:
            self._imagen = ImagenPesada(self.archivo)
        self._imagen.mostrar()
```

Uso: creás la galería entera sin leer un solo byte, y la carga ocurre recién cuando alguien mira una foto:

```python
galeria = [ProxyImagen("paisaje.png"), ProxyImagen("ciudad.png")]
print("Miniaturas listas, nada cargado todavía")

galeria[0].mostrar()
print("El usuario vuelve a abrirla:")
galeria[0].mostrar()
```

**Salida:**
```text
Miniaturas listas, nada cargado todavía
Cargando paisaje.png desde el disco...
Mostrando paisaje.png
El usuario vuelve a abrirla:
Mostrando paisaje.png
```

La segunda mirada **no vuelve a cargar**: el proxy ya guardó el objeto real. Ahí se ve el doble rol del patrón — puede diferir la creación y, encima, guardar en caché lo que ya creó.

Dos confusiones clásicas, para que las reconozcas:

> **Dato clave:** *Adapter* y *Proxy* se parecen por fuera y son opuestos por dentro. El adaptador **cambia la interfaz** porque las dos piezas son distintas; el proxy **conserva la misma interfaz** porque finge ser el mismo objeto. Adaptar es traducir; intermediar es custodiar.

> **Dato clave:** *Facade* y *Proxy* también se cruzan. La fachada **simplifica** varios subsistemas para el cliente; el proxy **controla el acceso** a un único objeto. Si tu motivo es "que sea más fácil de usar", pensá fachada; si es "que se haga algo antes o después de entrar", pensá proxy.

### Cuándo usarlo

Usá *Proxy* cuando necesites **controlar el acceso** a un objeto: carga diferida (*lazy loading*), caché, permisos, registro de llamadas, o el acceso a un objeto en otra máquina. No lo uses si no hay nada que controlar — una capa que solo delega es ruido.

## 9. Resumen y conceptos clave

Los patrones estructurales responden a una sola pregunta desde siete ángulos: **¿cómo se ensamblan las piezas para que el conjunto sea más simple que la suma de sus partes?** El adaptador une lo que no encaja, el puente separa lo que estaba enredado, el compuesto uniformiza lo que se anida, el decorador suma comportamiento por capas, la fachada pone una puerta a lo complejo, el peso ligero comparte lo que se repite y el intermediario custodia lo que es caro de usar. Ninguno toca lo que los objetos hacen: solo cambian cómo se conectan.

- [ ] **Adapter**: convierte una interfaz ajena en la que tu cliente espera. Usalo cuando no podés modificar la clase que llega de afuera.
- [ ] **Bridge**: separa abstracción e implementación para que varíen por separado. Evita la explosión de clases por combinaciones (N × M → N + M).
- [ ] **Composite**: trata hojas y grupos de forma uniforme con una interfaz común. Ideal para jerarquías tipo árbol con operaciones recursivas.
- [ ] **Decorator**: agrega responsabilidades envolviendo objetos, sin herencia ni subclases nuevas. Se apila porque todos hablan la misma interfaz.
- [ ] **Facade**: da una puerta simple a un subsistema complejo y pone nombre a un flujo típico, sin esconder para siempre los módulos internos.
- [ ] **Flyweight**: separa estado intrínseco (compartido) y extrínseco (del contexto) y guarda el primero en caché con una fábrica-diccionario.
- [ ] **Proxy**: sustituye a un objeto con la misma interfaz para controlar su acceso: carga diferida, caché, permisos o registro.
- [ ] Los siete comparten una idea: **componer con interfaces compartidas** en vez de soldar clases entre sí.
- [ ] En Python muchos aparecen casi solos — duck typing, `@decorador`, diccionarios como caché. Lo que vale es el **principio**, no copiar la estructura de clases de otro lenguaje.

> **Dato clave:** Si tuvieses que retener una sola distinción: **adaptar cambia la cara, decorar suma capas, el intermediario custodia la puerta y la fachada simplifica la entrada**. Nombrar bien el problema es la mitad de elegir el patrón.

Con esto cerrás la segunda familia. Los objetos ya saben crearse y ya saben convivir; falta lo último: entender **cómo se comportan entre sí** — quién decide, quién avisa, quién encadena. De eso se ocupan los patrones de comportamiento (*behavioral patterns*), que abren el próximo capítulo.
