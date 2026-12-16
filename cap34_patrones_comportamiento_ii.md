# Capítulo 34: Patrones de comportamiento II

> **Dato clave:** Los patrones de comportamiento (*behavioral patterns*, patrones de comportamiento) se enfocan en cómo se comunican y distribuyen las responsabilidades entre los objetos. En este capítulo, tú continuarás con los últimos patrones de este grupo para cerrar la Parte X.

## 34.1 Iterator (iterador)

### Intención

Tú necesitas recorrer los elementos de una colección sin exponer su estructura interna. El patrón *Iterator* (iterador) te permite hacerlo de manera uniforme.

### Problema

Supón que tienes diferentes tipos de colecciones (listas, árboles o conjuntos). Si accedes a sus elementos de forma directa, tu código quedará acoplado a su implementación. Cada vez que cambie la estructura, tendrás que modificar todas las partes que la recorren.

### Solución

Tú puedes separar el recorrido (*traversal*, recorrido) de la colección. Para ello, creas un objeto iterador que sabe cómo moverse entre sus elementos, mientras que la colección solo se encarga de devolver ese iterador.

> **Importante:** En Python, este patrón está integrado de forma nativa. Gracias a los métodos `__iter__()` y `__next__()`, tú puedes usar bucles `for` sin implementar nada extra en la mayoría de los casos.

### Ejemplo en Python (ejecutable + salida)

```python
class Libro:
    def __init__(self, titulo):
        self.titulo = titulo

class Estanteria:
    def __init__(self):
        self._libros = []
    
    def agregar(self, libro):
        self._libros.append(libro)
    
    def __iter__(self):
        self._indice = 0
        return self
    
    def __next__(self):
        if self._indice < len(self._libros):
            libro = self._libros[self._indice]
            self._indice += 1
            return libro
        else:
            raise StopIteration

# Código ejecutable
estanteria = Estanteria()
estanteria.agregar(Libro("Python básico"))
estanteria.agregar(Libro("Análisis de datos"))
estanteria.agregar(Libro("Visualización"))

for libro in estanteria:
    print(libro.titulo)
```

**Salida:**

```text
Python básico
Análisis de datos
Visualización
```

### Cuándo usarlo

- [ ] Cuando tú necesitas recorrer una colección sin conocer su estructura interna.
- [ ] Cuando deseas tener varios recorridos distintos sobre la misma colección.
- [ ] Cuando quieres mantener tu código desacoplado (*decoupled*, desacoplado) de la implementación de la colección.

> **Buenas prácticas:** Aprovecha la implementación nativa de Python siempre que puedas. Solo crea un iterador personalizado cuando el recorrido tenga una lógica especial.

## 34.2 Chain of Responsibility (cadena de responsabilidad)

### Intención

Tú deseas pasar una solicitud (*request*, solicitud) a lo largo de una cadena de objetos, de modo que cada uno pueda procesarla o pasarla al siguiente. De esta forma, el emisor no necesita conocer quién la atenderá.

### Problema

Imagina que tienes varias reglas para validar o procesar una solicitud. Si las conectas con `if/elif` encadenados, tu código se vuelve rígido. Cada nuevo paso obliga a modificar esa lógica central.

### Solución

Tú defines una interfaz para los manejadores (*handlers*, manejadores). Cada manejador tiene una referencia al siguiente. Cuando recibe una solicitud, decide si la procesa o la delega (*delegate*, delega) a su sucesor. Así, tú puedes agregar, quitar o reordenar pasos sin tocar el emisor.

> **Dato clave:** Este patrón sigue el principio de responsabilidad única (*single responsibility*, una sola responsabilidad), ya que cada manejador solo se ocupa de una condición.

### Ejemplo en Python (ejecutable + salida)

```python
from abc import ABC, abstractmethod

class Manejador(ABC):
    def __init__(self, siguiente=None):
        self.siguiente = siguiente
    
    @abstractmethod
    def manejar(self, solicitud):
        pass

class ManejadorAutenticacion(Manejador):
    def manejar(self, solicitud):
        if solicitud.get("token") == "valido":
            print("Autenticación: exitosa")
            if self.siguiente:
                self.siguiente.manejar(solicitud)
        else:
            print("Autenticación: fallida. Se detiene la cadena.")

class ManejadorAutorizacion(Manejador):
    def manejar(self, solicitud):
        if solicitud.get("rol") == "admin":
            print("Autorización: permitida")
            if self.siguiente:
                self.siguiente.manejar(solicitud)
        else:
            print("Autorización: denegada. Se detiene la cadena.")

class ManejadorRegistro(Manejador):
    def manejar(self, solicitud):
        print(f"Registro: solicitud de {solicitud.get('usuario')} procesada.")
        if self.siguiente:
            self.siguiente.manejar(solicitud)

# Código ejecutable
cadena = ManejadorAutenticacion(
    ManejadorAutorizacion(
        ManejadorRegistro()
    )
)

solicitud_valida = {
    "token": "valido",
    "rol": "admin",
    "usuario": "tú"
}
cadena.manejar(solicitud_valida)
```

**Salida:**

```text
Autenticación: exitosa
Autorización: permitida
Registro: solicitud de tú procesada.
```

### Cuándo usarlo

- [ ] Cuando tú tienes múltiples pasos para procesar una solicitud y su orden puede cambiar.
- [ ] Cuando deseas evitar acoplar (*coupling*, acoplamiento) al emisor con sus receptores concretos.
- [ ] Cuando un conjunto de manejadores puede variar en tiempo de ejecución.

> **Buenas prácticas:** Tú puedes hacer que la cadena sea opcionalmente dinámica (agregar o eliminar manejadores). Ten cuidado de evitar cadenas infinitas o sin un final claro.

## 34.3 Mediator (mediador)

### Intención

Tú necesitas centralizar la comunicación entre varios objetos para evitar que se hablen directamente entre todos. El patrón *Mediator* (mediador) permite reducir el acoplamiento (*coupling*, acoplamiento) haciendo que cada objeto solo conozca al mediador, no al resto.

### Problema

Imagina una sala de chat con varios usuarios. Si cada usuario tuviera que conocer la lista completa del resto para enviar un mensaje, cualquier cambio obligaría a actualizar a todos. Además, la lógica de quién debe recibir qué quedaría repartida por toda la aplicación. Con el tiempo, tendrías una verdadera telaraña de dependencias.

### Solución

Tú creas un objeto mediador que centraliza toda la comunicación. Los objetos que interactúan, conocidos como *colleagues* (colegas), solo se comunican con el mediador. Cuando uno necesita notificar a los demás, le pide al mediador que se encargue de distribuir ese mensaje. De esta forma, los colegas dejan de conocerse entre sí.

> **Dato clave:** El mediador concentra la lógica de coordinación. Los colegas solo se preocupan de su propia tarea: enviar o recibir, pero nunca de decidir a quién avisar.

> **Importante:** No confundir con *Observer* (*observador*). En *Observer*, un publicador avisa a sus suscriptores sin controlar la lógica entre ellos. En *Mediator*, el mediador decide **cómo** y **a quién** se distribuye cada comunicación, centralizando esa regla en un solo lugar.

### Ejemplo en Python (ejecutable + salida)

```python
from abc import ABC, abstractmethod

class MediadorChat(ABC):
    @abstractmethod
    def enviar_mensaje(self, mensaje: str, emisor: 'Usuario'):
        pass
    
    @abstractmethod
    def registrar_usuario(self, usuario: 'Usuario'):
        pass


class ChatConcreto(MediadorChat):
    def __init__(self):
        self.usuarios = []
    
    def registrar_usuario(self, usuario: 'Usuario'):
        if usuario not in self.usuarios:
            self.usuarios.append(usuario)
            print(f"[SISTEMA] {usuario.nombre} se ha unido al chat.")
    
    def enviar_mensaje(self, mensaje: str, emisor: 'Usuario'):
        for usuario in self.usuarios:
            if usuario != emisor:
                usuario.recibir(mensaje, emisor)


class Usuario:
    def __init__(self, nombre: str, mediador: MediadorChat):
        self.nombre = nombre
        self.mediador = mediador
        self.mediador.registrar_usuario(self)
    
    def enviar(self, mensaje: str):
        print(f"[{self.nombre}] envía: {mensaje}")
        self.mediador.enviar_mensaje(mensaje, self)
    
    def recibir(self, mensaje: str, emisor: 'Usuario'):
        print(f"  -> [{self.nombre}] recibe de [{emisor.nombre}]: {mensaje}")


# Código ejecutable
chat = ChatConcreto()

ana = Usuario("Ana", chat)
luis = Usuario("Luis", chat)
marta = Usuario("Marta", chat)

print()
ana.enviar("¿Alguien listo para repasar patrones?")
print()
luis.enviar("Yo sí, empecemos con el Mediador.")
print()
marta.enviar("Perfecto, me viene genial.")
```

**Salida:**

```text
[SISTEMA] Ana se ha unido al chat.
[SISTEMA] Luis se ha unido al chat.
[SISTEMA] Marta se ha unido al chat.

[Ana] envía: ¿Alguien listo para repasar patrones?
  -> [Luis] recibe de [Ana]: ¿Alguien listo para repasar patrones?
  -> [Marta] recibe de [Ana]: ¿Alguien listo para repasar patrones?

[Luis] envía: Yo sí, empecemos con el Mediador.
  -> [Ana] recibe de [Luis]: Yo sí, empecemos con el Mediador.
  -> [Marta] recibe de [Luis]: Yo sí, empecemos con el Mediador.

[Marta] envía: Perfecto, me viene genial.
  -> [Ana] recibe de [Marta]: Perfecto, me viene genial.
  -> [Luis] recibe de [Marta]: Perfecto, me viene genial.
```

### Cuándo usarlo

- [ ] Cuando tienes muchos objetos que se comunican entre sí y las dependencias cruzadas se vuelven difíciles de mantener.
- [ ] Cuando quieres centralizar la lógica de coordinación en un solo lugar, en lugar de repartirla entre varios objetos.
- [ ] Cuando reutilizar un objeto es complicado porque está demasiado acoplado a muchos otros.
- [ ] Cuando quieres poder cambiar las reglas de comunicación sin tocar los objetos que se comunican.

> **Buenas prácticas:** No conviertas el mediador en un "Dios" (*God Object*) que haga todo. Si la lógica del mediador empieza a crecer demasiado, es señal de que necesitas dividir responsabilidades o reconsiderar el diseño. Además, mantén a los colegas lo más simples posible: que sepan *qué* hacer, no *con quién* hablar.

## 34.4 Visitor (visitante)

### Intención

Tú necesitas agregar nuevas operaciones a una estructura de objetos sin modificar sus clases. El patrón *Visitor* (visitante) separa la lógica de la operación de la estructura sobre la que actúa.

### Problema

Supón que tienes una estructura fija (como nodos de un árbol). Si tú quieres realizar distintas operaciones sobre ellos (imprimir, calcular, exportar), tendrás que añadir métodos en cada clase de nodo. Esto rompe el principio de abrir/cerrar (*open/closed*, abierto/cerrado), ya que cada nueva operación modifica todas las clases.

### Solución

Tú defines un objeto visitante (*visitor*, visitante) con un método para cada tipo de elemento de la estructura. Cada elemento, a su vez, tiene un método `accept(visitor)` que llama al método correspondiente del visitante. De este modo, tú puedes crear nuevas operaciones creando nuevos visitantes, sin tocar las clases de la estructura.

> **Dato clave:** Este patrón es útil cuando la estructura cambia poco, pero las operaciones sobre ella cambian con frecuencia.

### Ejemplo en Python (ejecutable + salida)

```python
from abc import ABC, abstractmethod

class Elemento(ABC):
    @abstractmethod
    def aceptar(self, visitante):
        pass

class Archivo(Elemento):
    def __init__(self, nombre, tamano):
        self.nombre = nombre
        self.tamano = tamano
    
    def aceptar(self, visitante):
        visitante.visitar_archivo(self)

class Carpeta(Elemento):
    def __init__(self, nombre):
        self.nombre = nombre
        self.elementos = []
    
    def agregar(self, elemento):
        self.elementos.append(elemento)
    
    def aceptar(self, visitante):
        visitante.visitar_carpeta(self)
        for elemento in self.elementos:
            elemento.aceptar(visitante)

class Visitante(ABC):
    @abstractmethod
    def visitar_archivo(self, archivo):
        pass
    
    @abstractmethod
    def visitar_carpeta(self, carpeta):
        pass

class VisitanteTamanos(Visitante):
    def __init__(self):
        self.total = 0
    
    def visitar_archivo(self, archivo):
        self.total += archivo.tamano
        print(f"Archivo: {archivo.nombre} -> {archivo.tamano} unidades")
    
    def visitar_carpeta(self, carpeta):
        print(f"Carpeta: {carpeta.nombre}")

# Código ejecutable
raiz = Carpeta("proyecto")
raiz.agregar(Archivo("datos.csv", 150))
raiz.agregar(Archivo("lectura.txt", 50))

src = Carpeta("codigo")
src.agregar(Archivo("main.py", 80))
raiz.agregar(src)

visitante = VisitanteTamanos()
raiz.aceptar(visitante)
print(f"Total: {visitante.total} unidades")
```

**Salida:**

```text
Carpeta: proyecto
Archivo: datos.csv -> 150 unidades
Archivo: lectura.txt -> 50 unidades
Carpeta: codigo
Archivo: main.py -> 80 unidades
Total: 280 unidades
```

### Cuándo usarlo

- [ ] Cuando tú necesitas realizar muchas operaciones distintas sobre una estructura de objetos estable.
- [ ] Cuando deseas evitar polucionar (*pollute*, añadir lógica extra) las clases de la estructura con operaciones específicas.
- [ ] Cuando las operaciones dependen del tipo concreto de cada elemento.

> **Importante:** Ten en cuenta que, al agregar un nuevo tipo de elemento, tú deberás actualizar todas las implementaciones de tus visitantes.

## 34.5 Memento (recuerdo)

### Intención

Tú deseas guardar y restaurar el estado (*state*, estado) de un objeto sin romper su encapsulamiento (*encapsulation*, encapsulamiento). El patrón *Memento* (recuerdo) te permite implementar deshacer (*undo*, deshacer) o rehacer (*redo*, rehacer) de forma segura.

### Problema

Para regresar un objeto a un estado anterior, podrías copiar sus atributos públicamente. Sin embargo, esto rompe el encapsulamiento y expone sus detalles internos. También es difícil mantenerlo cuando el objeto cambia.

### Solución

Tú divides la responsabilidad en tres partes: el *Originator* (originador), que crea y restaura recuerdos; el *Memento* (recuerdo), que almacena el estado interno; y el *Caretaker* (cuidador), que guarda y recupera esos recuerdos sin acceder a su contenido interno.

> **Dato clave:** Solo el originador puede leer y escribir dentro del recuerdo. El cuidador solo lo almacena, protegiendo así la información privada.

### Ejemplo en Python (ejecutable + salida)

```python
class Memento:
    def __init__(self, estado):
        self._estado = estado
    
    def obtener_estado(self):
        return self._estado

class EditorTexto:
    def __init__(self):
        self._texto = ""
    
    def escribir(self, nuevo_texto):
        self._texto += nuevo_texto
    
    def mostrar(self):
        print(f"Texto actual: '{self._texto}'")
    
    def guardar(self):
        return Memento(self._texto)
    
    def restaurar(self, memento):
        self._texto = memento.obtener_estado()

class Historial:
    def __init__(self):
        self._historial = []
    
    def guardar_estado(self, editor):
        self._historial.append(editor.guardar())
        print("Estado guardado.")
    
    def deshacer(self, editor):
        if not self._historial:
            print("No hay estados para deshacer.")
            return
        memento = self._historial.pop()
        editor.restaurar(memento)
        print("Estado restaurado.")

# Código ejecutable
editor = EditorTexto()
historial = Historial()

editor.escribir("Hola, ")
editor.mostrar()

historial.guardar_estado(editor)

editor.escribir("mundo.")
editor.mostrar()

historial.deshacer(editor)
editor.mostrar()
```

**Salida:**

```text
Texto actual: 'Hola, '
Estado guardado.
Texto actual: 'Hola, mundo.'
Estado restaurado.
Texto actual: 'Hola, '
```

### Cuándo usarlo

- [ ] Cuando tú necesitas implementar la funcionalidad de deshacer y rehacer (*undo/redo*, deshacer/rehacer).
- [ ] Cuando deseas guardar instantáneas (*snapshots*, instantáneas) del estado de un objeto.
- [ ] Cuando no quieres exponer los detalles internos del objeto para proteger su encapsulamiento.

> **Buenas prácticas:** Tú debes tener cuidado con el uso de memoria si guardas muchos recuerdos. Para ello, puedes limitar el tamaño del historial o guardar solo los cambios necesarios.

## 34.6 Mini-laboratorio integrador: combinando Singleton + Factory Method + Strategy

> **Dato clave:** Para cerrar esta parte, tú pondrás en práctica lo aprendido al combinar tres patrones en un solo ejemplo. Esta integración te permitirá ver cómo trabajan juntos para crear una solución flexible y fácil de mantener.

### Objetivo

Tú crearás un pequeño sistema para procesar notificaciones. Para ello, combinarás:

- **Singleton** (único): para tener un registrador (*logger*, registrador) central de eventos.
- **Factory Method** (método de fábrica): para crear el tipo de notificación que tú necesitas (correo o mensaje corto).
- **Strategy** (estrategia): para definir cómo se envía esa notificación (estrategia de envío).

### Problema a resolver

Tú necesitas enviar notificaciones a través de distintos canales, pero quieres mantener un registro único de todas las acciones. Además, deseas poder agregar nuevos canales sin modificar el código existente, siguiendo el principio de abrir/cerrar (*open/closed*, abierto/cerrado).

### Solución

1. Tú usarás un registrador `Singleton` para garantizar que todas las notificaciones se registren en el mismo lugar.
2. Tú aplicarás `Factory Method` para crear instancias de notificadores según el canal solicitado.
3. Tú implementarás `Strategy` para separar la lógica de envío de cada canal.

### Ejemplo en Python (ejecutable + salida)

```python
from abc import ABC, abstractmethod

# 1. Singleton (Registrador único)
class RegistradorNotificaciones:
    _instancia = None
    
    def __new__(cls):
        if cls._instancia is None:
            cls._instancia = super().__new__(cls)
            cls._instancia._eventos = []
        return cls._instancia
    
    def registrar(self, mensaje):
        self._eventos.append(mensaje)
        print(f"[REGISTRO] {mensaje}")
    
    def mostrar_eventos(self):
        print("\n--- Historial de eventos ---")
        for evento in self._eventos:
            print(f"- {evento}")
        print("----------------------------")

# 2. Strategy (Estrategias de envío)
class EstrategiaEnvio(ABC):
    @abstractmethod
    def enviar(self, destino, contenido):
        pass

class EstrategiaCorreo(EstrategiaEnvio):
    def enviar(self, destino, contenido):
        print(f"Enviando CORREO a {destino}: {contenido}")

class EstrategiaMensajeCorto(EstrategiaEnvio):
    def enviar(self, destino, contenido):
        print(f"Enviando MENSAJE CORTO a {destino}: {contenido}")

# 3. Factory Method (Creación de notificadores)
class Notificador(ABC):
    def __init__(self, estrategia: EstrategiaEnvio):
        self.estrategia = estrategia
        self.registrador = RegistradorNotificaciones()
    
    @abstractmethod
    def notificar(self, destino, contenido):
        pass

class NotificadorCorreo(Notificador):
    def notificar(self, destino, contenido):
        self.registrador.registrar("Notificación por correo preparada.")
        self.estrategia.enviar(destino, contenido)

class NotificadorMensajeCorto(Notificador):
    def notificar(self, destino, contenido):
        self.registrador.registrar("Notificación por mensaje corto preparada.")
        self.estrategia.enviar(destino, contenido)

class FabricaNotificadores:
    @staticmethod
    def crear_notificador(canal):
        canal = canal.lower()
        if canal == "correo":
            return NotificadorCorreo(EstrategiaCorreo())
        elif canal == "mensaje_corto":
            return NotificadorMensajeCorto(EstrategiaMensajeCorto())
        else:
            raise ValueError(f"Canal no soportado: {canal}")

# Código ejecutable
if __name__ == "__main__":
    registrador = RegistradorNotificaciones()
    registrador.registrar("Sistema de notificaciones iniciado.")
    
    notificador_1 = FabricaNotificadores.crear_notificador("correo")
    notificador_1.notificar("ejemplo@correo.local", "Tu proceso ha finalizado.")
    
    notificador_2 = FabricaNotificadores.crear_notificador("mensaje_corto")
    notificador_2.notificar("+123456789", "Código de verificación: 1234")
    
    registrador.mostrar_eventos()
```

**Salida:**

```text
[REGISTRO] Sistema de notificaciones iniciado.
[REGISTRO] Notificación por correo preparada.
Enviando CORREO a ejemplo@correo.local: Tu proceso ha finalizado.
[REGISTRO] Notificación por mensaje corto preparada.
Enviando MENSAJE CORTO a +123456789: Código de verificación: 1234

--- Historial de eventos ---
- Sistema de notificaciones iniciado.
- Notificación por correo preparada.
- Notificación por mensaje corto preparada.
----------------------------
```

### Cuándo usarlo

- [ ] Cuando tú necesitas centralizar información (como logs o eventos) con una única instancia.
- [ ] Cuando deseas crear objetos según un criterio, sin acoplarte a sus clases concretas.
- [ ] Cuando quieres intercambiar algoritmos (*algorithms*, algoritmos) de forma dinámica, manteniendo el código abierto a extensión.

> **Buenas prácticas:** Al combinar patrones, tú debes mantener cada responsabilidad clara. Esto evita que tu solución se complique, a la vez que aprovechas la flexibilidad de cada uno.

## 34.7 Cierre de la Parte X: Patrones de diseño

A lo largo de esta parte, tú has recorrido los tres grandes grupos de patrones de diseño:

1. **Patrones creacionales** (*creational patterns*, patrones creacionales): en ellos, tú aprendiste a crear objetos de manera flexible y controlada. Estos patrones te ayudaron a separar la construcción de su uso.
2. **Patrones estructurales** (*structural patterns*, patrones estructurales): con ellos, tú organizaste clases y objetos para formar estructuras más grandes, simplificando las relaciones entre ellos.
3. **Patrones de comportamiento** (*behavioral patterns*, patrones de comportamiento): por último, tú definiste cómo se comunican y distribuyen las responsabilidades entre objetos, dando dinamismo a tu lógica.

> **Dato clave:** Esta transición (creacionales → estructurales → comportamiento) te permite pasar desde la creación, hacia la composición, hasta la interacción. Al aplicarlos de forma consciente, tú podrás escribir código que sea reutilizable (*reusable*, reutilizable), mantenible (*maintainable*, mantenible) y abierto a cambios (*extensible*, extensible).

Con este capítulo, tú cierras la Parte X. A partir de aquí, podrás elegir el patrón adecuado para cada problema, aplicando solo lo necesario y siguiendo siempre las buenas prácticas.

## 34.8 Resumen

- [ ] **Iterator (iterador):** te permite recorrer colecciones sin exponer su estructura interna.
- [ ] **Chain of Responsibility (cadena de responsabilidad):** pasa solicitudes a lo largo de una cadena, delegando su procesamiento hasta que alguno la atienda.
- [ ] **Mediator (mediador):** centraliza la comunicación entre objetos, evitando que se acoplen directamente entre sí.
- [ ] **Visitor (visitante):** añade nuevas operaciones a una estructura sin modificar sus clases.
- [ ] **Memento (recuerdo):** guarda y restaura estados, protegiendo el encapsulamiento (ideal para deshacer/rehacer).
- [ ] **Integración de patrones:** la combinación de Singleton, Factory Method y Strategy te muestra cómo resolver problemas complejos de forma modular.

## 34.9 Conceptos clave

- [ ] **Desacoplamiento (*decoupling*, desacoplamiento):** separar responsabilidades para reducir el acoplamiento entre componentes.
- [ ] **Delegación (*delegation*, delegación):** transferir una tarea a otro objeto para mantener el código simple.
- [ ] **Encapsulamiento (*encapsulation*, encapsulamiento):** ocultar detalles internos para proteger la integridad del objeto.
- [ ] **Principio abierto/cerrado (*open/closed principle*, principio abierto/cerrado):** abierto a extensión, cerrado a modificación.
- [ ] **Instantánea (*snapshot*, instantánea):** una copia del estado en un momento determinado, usada para restauraciones.
