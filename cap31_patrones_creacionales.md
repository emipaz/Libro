# Capítulo 31: Patrones creacionales

Los patrones creacionales (*creational patterns*) se ocupan de **cómo crear objetos**. Su objetivo es encapsular el proceso de instanciación para que el código cliente no dependa del tipo concreto que se crea. Así podés cambiar qué objeto se instancia sin tener que cambiar todo el código que lo usa.

## 1. ¿Por qué usar patrones creacionales?

Hasta ahora, cuando necesitabas un objeto, lo creabas directamente con `Clase()`. Eso funciona bien para casos sencillos. El problema aparece cuando la creación se vuelve compleja: hay varias variantes posibles, depende de algún criterio o hay que controlar cuántas instancias existen.

Los patrones creacionales te ayudan a:

- **Desacoplar** el código cliente del tipo concreto que se crea.
- **Centralizar** la lógica de creación (ideal cuando cambia con el tiempo).
- **Controlar** la instanciación (por ejemplo, limitarla a una única instancia).
- **Reutilizar** y extender familias de objetos relacionados sin romper lo existente.

> **Dato clave:** Un patrón creacional no crea objetos por crear: crea objetos **allí donde conviene esconder la decisión de qué clase instanciar**.

## 2. Singleton (*Singleton*)

### Intención

Garantizar que una clase tenga **una única instancia** (*single instance*) en todo el programa y proporcionar un **punto de acceso único** (*global access point*) a esa instancia.

### Problema

Hay casos en los que no tiene sentido tener varias instancias del mismo objeto: un registro de eventos (*logger*), una configuración global, un gestor de recursos o una conexión a una base de datos. Si creás muchas instancias, podés terminar con estados duplicados o con un uso innecesario de recursos.

### Solución

La clase misma controla su instanciación: guarda la única instancia en un atributo de clase y, la primera vez que alguien la pide, la crea. Las siguientes veces, devuelve **siempre la misma instancia**.

> **Importante:** En Python, el *Singleton* se puede implementar de varias formas. La clave es que `a is b` sea `True` (ambas variables apunten al **mismo objeto** en memoria).

### Ejemplo 1: Singleton básico

Te acordás de `Unica` del capítulo 13 (sección 4). Ahí viste el núcleo del patrón. Ahora lo ves con su lógica explícita:

```python
class Singleton:
    _instancia = None  # Guarda la única instancia creada

    def __init__(self):
        if Singleton._instancia is not None:
            raise Exception("¡Esta clase es un Singleton!")
        else:
            Singleton._instancia = self

    @classmethod
    def obtener_instancia(cls):
        if cls._instancia is None:
            cls._instancia = cls()
        return cls._instancia
```

Probémoslo:

```python
s1 = Singleton.obtener_instancia()
s2 = Singleton.obtener_instancia()
print(s1 is s2)  # True
```

**Salida:**
```text
True
```

Fijate que, al intentar crear otra instancia directamente con `Singleton()`, el constructor detecta que ya existe una y lanza una excepción. Así **forzás** a usar el punto de acceso único (`obtener_instancia()`).

> **Dato clave:** El truco está en guardar la instancia en un **atributo de clase** (`_instancia`). Todos los objetos comparten ese atributo, por eso pueden saber si ya hay una instancia creada.

### Ejemplo 2: Singleton para un registro (*logger*)

Un caso práctico: un *logger* (registrador de mensajes) que debe escribir todos los mensajes en el mismo lugar.

```python
class Logger:
    _instancia = None

    def __init__(self):
        if Logger._instancia is not None:
            raise Exception("El Logger es un Singleton")
        else:
            Logger._instancia = self
            self.log_mensajes = []

    @classmethod
    def obtener_instancia(cls):
        if cls._instancia is None:
            cls._instancia = cls()
        return cls._instancia

    def registrar(self, mensaje):
        self.log_mensajes.append(mensaje)
        print(f"[LOG] {mensaje}")

logger1 = Logger.obtener_instancia()
logger2 = Logger.obtener_instancia()
logger1.registrar("Aplicación iniciada")
logger2.registrar("Usuario conectado")
print(logger1.log_mensajes)
```

**Salida:**
```text
[LOG] Aplicación iniciada
[LOG] Usuario conectado
['Aplicación iniciada', 'Usuario conectado']
```

Ambos *loggers* son el **mismo objeto**: comparten la lista de mensajes. Ahí ves la utilidad de tener **una única instancia**.

### Cuándo usarlo

Usá *Singleton* cuando **exactamente una instancia** debe coordinar acciones en todo el sistema. Evitá abusar de él: si lo usás para guardar estado global sin control, podés dificultar las pruebas (*testing*).

## 3. Factory Method (*Factory Method*) — Método fábrica

### Intención

Definir una **interfaz para crear un objeto**, pero dejar que sean las **subclases** las que decidan qué clase concreta instanciar. Es decir: el método fábrica (*factory method*) **delega la creación** a las subclases.

### Problema

Imaginá que tenés un código que crea objetos concretos directamente (varios `if`/`elif` repartidos por el programa). Cada vez que aparece un nuevo tipo de objeto, tenés que modificar todos esos lugares. Eso rompe el principio de **abrir/cerrar** (*open/closed*): el código debería estar abierto a extensión, pero cerrado a modificación.

### Solución

Creás una clase base (o una interfaz) con un **método fábrica** abstracto. Ese método se encarga de crear el objeto. Las subclases lo sobrescriben y devuelven la instancia concreta que corresponde.

> **Dato clave:** Acá el punto clave es **separar lo que varía (qué crear) de lo que no varía (cómo usar ese objeto)**.

### Ejemplo: vehículos según tipo

Supongamos que necesitás crear distintos tipos de vehículos. En lugar de decidir con `if` en varios lugares, encapsulás esa decisión en un método fábrica.

```python
from abc import ABC, abstractmethod

class Vehiculo(ABC):
    @abstractmethod
    def conducir(self):
        pass

class Auto(Vehiculo):
    def conducir(self):
        print("Conduciendo un auto")

class Moto(Vehiculo):
    def conducir(self):
        print("Conduciendo una moto")

class Camion(Vehiculo):
    def conducir(self):
        print("Conduciendo un camión")
```

Ahora la fábrica: la clase base define el proceso (el "qué hacer"), y el método fábrica decide **qué instanciar**.

```python
class FabricaVehiculos(ABC):
    @abstractmethod
    def crear_vehiculo(self):
        pass

    def entregar_vehiculo(self):
        vehiculo = self.crear_vehiculo()
        print("Vehículo listo para usar")
        vehiculo.conducir()
        return vehiculo

class FabricaAuto(FabricaVehiculos):
    def crear_vehiculo(self):
        return Auto()

class FabricaMoto(FabricaVehiculos):
    def crear_vehiculo(self):
        return Moto()

class FabricaCamion(FabricaVehiculos):
    def crear_vehiculo(self):
        return Camion()
```

Usémoslo:

```python
fabrica = FabricaMoto()
fabrica.entregar_vehiculo()
```

**Salida:**
```text
Vehículo listo para usar
Conduciendo una moto
```

Fijate el encadenamiento: `entregar_vehiculo()` **no sabe qué clase concreta crea**. Solo llama al método fábrica (`crear_vehiculo()`) y trabaja con la interfaz común (`Vehiculo`). Ese es el desacoplamiento.

> **Importante:** Este patrón aparece de forma natural en Python. Muchas veces alcanza con una **función fábrica** (no hace falta toda la jerarquía de clases) para lograr el mismo objetivo. Lo importante es el **principio**: delegar la creación.

### Conexión con cap29

En el capítulo 29 (Configuración) construiste un cargador que mezclaba capas (argumento → entorno → archivo → valor por omisión) y decidía **de dónde sale cada valor**. Esa decisión de "qué construcción devolver según el estado de entrada" es justamente la idea del *Factory Method*: **una función que decide qué crear según el contexto**.

## 4. Abstract Factory (*Abstract Factory*) — Fábrica abstracta

### Intención

Proporcionar una **interfaz para crear familias de objetos relacionados o dependientes** (*families of related objects*), sin especificar sus clases concretas.

### Problema

A veces no necesitás crear un solo objeto, sino **un conjunto completo de objetos que deben funcionar juntos** (una familia). Por ejemplo: una interfaz gráfica con tema claro u oscuro. El tema claro necesita botones claros, cuadros de texto claros, etc. El tema oscuro necesita sus equivalentes oscuros. Si mezclás componentes de familias distintas, el sistema queda inconsistente.

### Solución

Definís una **fábrica abstracta** (*abstract factory*) que declara métodos para crear cada tipo de objeto de la familia. Luego creás **fábricas concretas** (una por familia). El código cliente trabaja con la fábrica abstracta y con las interfaces de los productos, sin saber qué familia concreta está usando.

> **Dato clave:** *Factory Method* crea **un objeto**. *Abstract Factory* crea **una familia de objetos relacionados**.

### Ejemplo: muebles (moderno vs. victoriano)

Vamos a crear dos familias de muebles: **Moderno** y **Victoriano**. Cada familia tiene un **Sillón** (*Chair*) y una **Mesa** (*Table*).

Primero, definimos las interfaces de los productos:

```python
from abc import ABC, abstractmethod

class Sillon(ABC):
    @abstractmethod
    def describir(self):
        pass

class Mesa(ABC):
    @abstractmethod
    def describir(self):
        pass
```

Ahora los productos concretos de cada familia:

```python
# Familia Moderna
class SillonModerno(Sillon):
    def describir(self):
        print("Sillón moderno: líneas limpias y minimalistas")

class MesaModerna(Mesa):
    def describir(self):
        print("Mesa moderna: vidrio y metal")

# Familia Victoriana
class SillonVictoriano(Sillon):
    def describir(self):
        print("Sillón victoriano: tapizado de terciopelo y madera tallada")

class MesaVictoriana(Mesa):
    def describir(self):
        print("Mesa victoriana: madera maciza con detalles ornamentados")
```

La **fábrica abstracta** declara los métodos para crear cada producto de la familia:

```python
class FabricaMuebles(ABC):
    @abstractmethod
    def crear_sillon(self):
        pass

    @abstractmethod
    def crear_mesa(self):
        pass
```

Las **fábricas concretas**, una por familia:

```python
class FabricaModerna(FabricaMuebles):
    def crear_sillon(self):
        return SillonModerno()
    def crear_mesa(self):
        return MesaModerna()

class FabricaVictoriana(FabricaMuebles):
    def crear_sillon(self):
        return SillonVictoriano()
    def crear_mesa(self):
        return MesaVictoriana()
```

El código cliente trabaja con la fábrica abstracta y los productos abstractos. No sabe qué familia está usando:

```python
def decorar_ambiente(fabrica: FabricaMuebles):
    sillon = fabrica.crear_sillon()
    mesa = fabrica.crear_mesa()
    sillon.describir()
    mesa.describir()

decorar_ambiente(FabricaModerna())
print("---")
decorar_ambiente(FabricaVictoriana())
```

**Salida:**
```text
Sillón moderno: líneas limpias y minimalistas
Mesa moderna: vidrio y metal
---
Sillón victoriano: tapizado de terciopelo y madera tallada
Mesa victoriana: madera maciza con detalles ornamentados
```

Fijate que `decorar_ambiente()` **nunca menciona** clases concretas. Solo usa la interfaz de la fábrica y la de los productos. Así garantizas que **todos los muebles de un ambiente pertenezcan a la misma familia** y sean consistentes entre sí.

> **Dato clave:** *Abstract Factory* garantiza **consistencia entre productos relacionados**. Cambiar toda la familia es tan simple como cambiar una única fábrica concreta.

## 5. Builder (*Builder*) — Constructor

### Intención

Separar la **construcción de un objeto complejo** (*complex object construction*) de su representación, para que el mismo proceso de construcción pueda crear diferentes representaciones.

### Problema

Algunos objetos tienen **muchos parámetros** opcionales o configuraciones posibles. Si los pasás todos por `__init__`, terminás con constructores enormes, difíciles de leer y propensos a errores (sobre todo cuando hay muchos parámetros del mismo tipo).

Otro problema: a veces querés construir el mismo objeto **paso a paso**, validando o ajustando entre pasos, en lugar de crearlo de una sola vez.

### Solución

El patrón *Builder* divide la construcción en **pasos** (*steps*). Un **Director** (*director*) conoce el orden de esos pasos y un **Builder** concreto se encarga de construir y ensamblar las partes. Así podés obtener distintas configuraciones del mismo objeto usando el mismo proceso de construcción.

> **Dato clave:** *Builder* te permite construir objetos **complejos paso a paso**, dejando claro qué partes son obligatorias y qué partes son opcionales.

### Ejemplo: construir una computadora

Vamos a construir una computadora paso a paso: podés elegir procesador, memoria, disco y tarjeta gráfica (algunos opcionales).

Primero, el producto (el objeto que vamos a construir):

```python
class Computadora:
    def __init__(self):
        self.procesador = None
        self.memoria = None
        self.disco = None
        self.gpu = None

    def __str__(self):
        gpu = self.gpu if self.gpu else "Sin GPU dedicada"
        return (f"Computadora: {self.procesador}, "
                f"{self.memoria} RAM, {self.disco}, {gpu}")
```

El **Builder** abstracto define los pasos de construcción:

```python
class BuilderComputadora(ABC):
    @abstractmethod
    def agregar_procesador(self):
        pass
    @abstractmethod
    def agregar_memoria(self):
        pass
    @abstractmethod
    def agregar_disco(self):
        pass
    @abstractmethod
    def agregar_gpu(self):
        pass
    @abstractmethod
    def obtener_computadora(self):
        pass
```

Los **Builders concretos** definen cómo construir cada variante:

```python
class BuilderGamer(BuilderComputadora):
    def __init__(self):
        self.computadora = Computadora()

    def agregar_procesador(self):
        self.computadora.procesador = "Intel i9"
        return self

    def agregar_memoria(self):
        self.computadora.memoria = "32 GB"
        return self

    def agregar_disco(self):
        self.computadora.disco = "1 TB SSD"
        return self

    def agregar_gpu(self):
        self.computadora.gpu = "RTX 4080"
        return self

    def obtener_computadora(self):
        return self.computadora

class BuilderOficina(BuilderComputadora):
    def __init__(self):
        self.computadora = Computadora()

    def agregar_procesador(self):
        self.computadora.procesador = "Intel i5"
        return self

    def agregar_memoria(self):
        self.computadora.memoria = "16 GB"
        return self

    def agregar_disco(self):
        self.computadora.disco = "512 GB SSD"
        return self

    def agregar_gpu(self):
        # Oficina no necesita GPU dedicada
        self.computadora.gpu = None
        return self

    def obtener_computadora(self):
        return self.computadora
```

El **Director** (*director*) conoce el **orden** de los pasos. Así garantizas que cualquier computadora se construya siempre de la misma forma lógica:

```python
class Director:
    def __init__(self, builder: BuilderComputadora):
        self.builder = builder

    def construir_computadora(self):
        self.builder.agregar_procesador()
        self.builder.agregar_memoria()
        self.builder.agregar_disco()
        self.builder.agregar_gpu()
        return self.builder.obtener_computadora()
```

Usémoslo:

```python
director = Director(BuilderGamer())
pc_gamer = director.construir_computadora()
print(pc_gamer)

director = Director(BuilderOficina())
pc_oficina = director.construir_computadora()
print(pc_oficina)
```

**Salida:**
```text
Computadora: Intel i9, 32 GB RAM, 1 TB SSD, RTX 4080
Computadora: Intel i5, 16 GB RAM, 512 GB SSD, Sin GPU dedicada
```

Un detalle práctico: muchas implementaciones devuelven `self` en cada paso (*method chaining*, encadenamiento de métodos). Eso te permite construir de forma más fluida si querés omitir el Director en casos muy sencillos.

> **Dato clave:** *Builder* brilla cuando el objeto tiene **muchas partes opcionales** o cuando querés **separar el proceso de construcción de la representación final**.

## 6. Prototype (*Prototype*) — Prototipo

### Intención

Crear nuevos objetos **copiando un objeto existente** (*cloning an existing object*), en lugar de crearlos desde cero.

### Problema

A veces crear un objeto desde cero es costoso (hay que leer archivos, hacer cálculos, consultar una base de datos, etc.). Otras veces querés crear muchas instancias muy parecidas entre sí, cambiando solo unos pocos atributos.

### Solución

Definís un **prototipo** (*prototype*): un objeto de ejemplo. Cuando necesitás uno nuevo, **lo clonás** (*clone*) y modificás solo lo necesario. Así evitás repetir la lógica de inicialización costosa.

> **Dato clave:** En lugar de "construir", acá **copiás**. El prototipo actúa como plantilla para generar nuevas instancias.

### Ejemplo: documentos

Supongamos que tenés un documento base y querés crear variantes con pequeños cambios (título distinto, autor distinto, etc.).

```python
import copy

class Documento:
    def __init__(self, titulo, contenido, autor):
        self.titulo = titulo
        self.contenido = contenido
        self.autor = autor

    def clonar(self):
        # Copia profunda para evitar compartir objetos internos
        return copy.deepcopy(self)

    def __str__(self):
        return f'"{self.titulo}" por {self.autor}'
```

Usamos `copy.deepcopy()` (*copia profunda*) para asegurarnos de que, si el objeto tuviera listas o diccionarios anidados, **no se comparten** entre el original y la copia. Así cada clon tiene su propio estado independiente.

Probémoslo:

```python
plantilla = Documento("Plantilla", "Contenido base...", "Sistema")
informe = plantilla.clonar()
informe.titulo = "Informe Trimestral"
informe.autor = "Ana"

contrato = plantilla.clonar()
contrato.titulo = "Contrato de Servicios"
contrato.autor = "Marcos"

print(plantilla)
print(informe)
print(contrato)
```

**Salida:**
```text
"Plantilla" por Sistema
"Informe Trimestral" por Ana
"Contrato de Servicios" por Marcos
```

Fijate que los tres objetos comparten el `contenido` base, pero cada uno tiene su propio `titulo` y `autor`. No tuvimos que reconstruir el documento desde cero: **lo clonamos y ajustamos lo que varía**.

> **Importante:** Cuando uses *Prototype*, pensá si necesitás una **copia superficial** (*shallow copy*) o una **copia profunda** (*deep copy*). Si los atributos son inmutables (números, cadenas, tuplas), alcanza con una copia superficial. Si hay estructuras mutables anidadas, lo más seguro es usar `copy.deepcopy()`.

### Cuándo usarlo

Usá *Prototype* cuando crear un objeto es **costoso** o cuando necesitás muchas instancias con pequeñas variaciones a partir de un modelo base.

## 7. Resumen y conceptos clave

Los patrones creacionales resuelven el problema de **cómo crear objetos** de manera flexible y ordenada. Cada uno apunta a una necesidad distinta:

- [ ] **Singleton**: garantiza **una única instancia** y un punto de acceso único. Úsalo cuando un recurso debe estar centralizado (logger, configuración).
- [ ] **Factory Method**: delega la **creación de un objeto** a subclases (o a una función). Separa lo que varía (qué crear) de lo que no varía (cómo usarlo).
- [ ] **Abstract Factory**: crea **familias de objetos relacionados** de forma consistente. Garantiza que los componentes de una misma familia funcionen juntos.
- [ ] **Builder**: construye objetos **complejos paso a paso**. Ideal cuando hay muchas partes opcionales o distintas representaciones del mismo objeto.
- [ ] **Prototype**: crea nuevos objetos **clonando un prototipo existente**. Útil cuando la creación es costosa o hay muchas variantes pequeñas.

> **Dato clave:** Los cinco patrones creacionales comparten un objetivo: **ocultar los detalles de la instanciación**. Así el código cliente depende de interfaces, no de clases concretas. Eso te da flexibilidad para extender sin modificar lo que ya funciona.

En el próximo capítulo vas a pasar a los **patrones estructurales** (*structural patterns*): verás cómo componer clases y objetos para formar estructuras más grandes, simplificando las relaciones entre ellos.
