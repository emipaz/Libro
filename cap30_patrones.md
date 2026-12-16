# Capítulo 30: Patrones — el idioma de la arquitectura

Hasta ahora has ido armando piezas sueltas: variables, funciones, clases, excepciones y validaciones. Cada problema lo resolviste a tu manera, paso a paso. Pero hay problemas que no son nuevos: otros programadores ya los han resuelto muchas veces antes que tú.

En este capítulo vas a aprender a nombrar esas soluciones y a reconocer cuándo conviene usarlas. Vas a descubrir los **patrones de diseño** (*design patterns*), es decir, un vocabulario común para hablar de arquitectura de código sin tener que volver a dibujar cada detalle.

## 1. Un problema que se repite

Imaginá que estás armando un sistema que necesita crear distintos objetos según el contexto. La primera vez resolvés ese caso con un par de `if`/`elif`. La segunda vez aparece otra variante y copiás esa lógica. A la tercera, ya tenés tres lugares parecidos y cualquier cambio te obliga a corregirlos todos.

Ese momento es justo donde conviene preguntarte: ¿no hay una manera más ordenada de organizar esta decisión?

Un **patrón de diseño** (*design pattern*) es una descripción de una solución que se repite una y otra vez para un problema concreto, en un contexto determinado. No es código listo para copiar y pegar, sino una plantilla que te ayuda a pensar cómo organizar tus clases y objetos para que el código sea más fácil de entender, mantener y extender.

> **Dato clave:** Un patrón no es código, es una solución recurrente a un problema en un contexto determinado. Lo que escribís en Python es la **implementación** (*implementation*) de ese patrón, no el patrón mismo.

## 2. De dónde vienen los patrones

A principios de la década de 1990, cuatro autores —Erich Gamma, Richard Helm, Ralph Johnson y John Vlissides— reunieron soluciones que aparecían una y otra vez en distintos proyectos de software. Publicaron ese trabajo con el título *Design Patterns: Elements of Reusable Object-Oriented Software* (1994). Desde entonces, se los conoce como la **Banda de los Cuatro** (*Gang of Four*, o *GoF* para abreviar).

El aporte más importante no fue inventar esas soluciones, sino **darles un nombre**. Cuando decís "acá uso un *Factory Method* (método fábrica)", estás diciendo mucho con pocas palabras. Estás usando un idioma compartido entre programadores.

> **Importante:** Los patrones nacieron en el mundo de la programación orientada a objetos. En Python, muchos de ellos se pueden simplificar gracias a las funciones de primera clase, a los decoradores, a las comprensiones o a los tipos nativos. Eso no los hace menos útiles: te ayudan a pensar con claridad sobre la estructura de tu código.

## 3. La plantilla para describir un patrón

Para hablar de cualquier patrón de manera uniforme, conviene tener en claro cuatro elementos:

- **Intención** (*intent*): ¿qué quiere resolver este patrón? ¿Qué problema busca solucionar?
- **Problema** (*problem*): ¿en qué situación aparece ese problema?
- **Solución** (*solution*): ¿cómo organiza las clases y los objetos para resolverlo?
- **Participantes** (*participants*): ¿qué elementos intervienen (clases, funciones u objetos) y qué rol cumple cada uno?

Esta plantilla te va a servir para leer y entender cada patrón de la misma manera a lo largo de los próximos capítulos.

## 4. Las tres familias de patrones

Los 23 patrones del *GoF* se dividen en **tres familias** (*categories*), según el tipo de problema que resuelven.

| Familia | Qué resuelve | Algunos ejemplos |
|---|---|---|
| **Creacionales** (*creational*) | Se ocupan de **cómo crear objetos**. Buscan que la creación sea flexible, reutilizable y que esconda los detalles de qué clase concreta se instancia. | *Singleton*, *Factory Method* (método fábrica), *Abstract Factory* (fábrica abstracta), *Builder* (constructor), *Prototype* (prototipo) |
| **Estructurales** (*structural*) | Se ocupan de **cómo componer clases y objetos** para formar estructuras más grandes. Buscan simplificar relaciones complejas entre componentes. | *Adapter* (adaptador), *Bridge* (puente), *Composite* (compuesto), *Decorator* (decorador), *Facade* (fachada), *Flyweight* (peso ligero), *Proxy* (intermediario) |
| **De comportamiento** (*behavioral*) | Se ocupan de **cómo se comunican y distribuyen responsabilidades** entre objetos. Definen algoritmos, flujos de decisión o cómo reaccionar a eventos. | *Strategy* (estrategia), *Template Method* (método plantilla), *Observer* (observador), *Command* (comando), *State* (estado), *Iterator* (iterador), *Chain of Responsibility* (cadena de responsabilidad), *Visitor* (visitante), *Memento* (recuerdo) |

> **Dato clave:** Esta división no es rígida. Muchos patrones se complementan entre sí. Lo importante es entender **qué problema querés resolver**, no clasificar por obligación.

## 5. La interfaz que los patrones necesitan: `ABC` o `Protocol`

Fijate un detalle que se repite en los cinco capítulos que vienen: en todos, el cliente le habla a un **contrato**, no a una clase concreta. El carrito no sabe si el descuento es fijo o porcentual; el control remoto no sabe si del otro lado hay una lámpara o una cafetera. Ese contrato es la **interfaz**, y es la pieza que hace que un patrón funcione.

En la mayoría de los ejemplos la vas a ver escrita con `ABC` y `@abstractmethod`, la forma **nominal**: la clase declara que hereda del contrato y el runtime la obliga a cumplirlo. Pero Python tiene una segunda forma de escribir el mismo contrato, más rebelde y más moderna: **`Protocol`**. No es un patrón más de la lista; es la herramienta con la que se declara la interfaz que el patrón usa.

### El mismo contrato, dos veces

Empezá por la versión nominal, la que vas a encontrar en los ejemplos. Una estrategia de descuento, con su método `aplicar()`:

```python
from abc import ABC, abstractmethod


class EstrategiaDescuento(ABC):
    @abstractmethod
    def aplicar(self, total: float) -> float:
        """Devuelve el total con el descuento aplicado."""


class DescuentoFijo(EstrategiaDescuento):
    def aplicar(self, total: float) -> float:
        return total - 10


print(DescuentoFijo().aplicar(50))   # 40
```

Ahora el mismo contrato con `Protocol`. La diferencia salta a la vista: `DescuentoFijo` **no hereda de nada**, solo tiene el método con la forma correcta:

```python
from typing import Protocol


class EstrategiaDescuento(Protocol):
    def aplicar(self, total: float) -> float:
        """Devuelve el total con el descuento aplicado."""


class DescuentoFijo:
    def aplicar(self, total: float) -> float:
        return total - 10


def total_con(estrategia: EstrategiaDescuento, total: float) -> float:
    return estrategia.aplicar(total)


print(total_con(DescuentoFijo(), 50))   # 40
```

Las dos versiones corren igual. La diferencia no está en el resultado, sino en **quién controla el cumplimiento**: en la primera, si una subclase se olvida de implementar `aplicar()`, el `TypeError` aparece al instanciarla; en la segunda, el aviso lo da el *type checker* (el verificador de tipos, capítulo 9), que acepta `DescuentoFijo` porque tiene la forma, herede o no.

### Qué cambia y qué no

| | `ABC` + `@abstractmethod` | `Protocol` |
|---|---|---|
| **Quién cumple** | quien hereda del contrato | quien tiene los métodos |
| **Cuándo avisa** | al instanciar (`TypeError`) | al type checker |
| **En runtime** | siempre | solo con `@runtime_checkable` |
| **Clases ajenas** | no pueden cumplir sin heredar | cumplen por forma |
| **Costo** | acopla a la jerarquía | no acopla, pero el runtime no obliga |

> **Dato clave:** `Protocol` no reemplaza a `ABC` ni suma un patrón: es la otra forma de escribir la misma promesa. Elegí `ABC` cuando querés que el runtime te obligue; elegí `Protocol` cuando querés aceptar cualquier objeto que tenga la forma — sobre todo si la clase no es tuya.

### Cuándo cada una

- **`ABC`** es para los contratos que vos controlás y querés que el runtime haga cumplir. Es la forma de los ejemplos de esta parte: la nómina del capítulo 16, la fábrica del 31, el observador del 33.
- **`Protocol`** es para las clases que no podés modificar —librerías de terceros, sistemas legados— o cuando querés desacoplar sin obligar a heredar. El caso perfecto es el **Adapter** del capítulo 32: la clase ajena no puede heredar de tu contrato, pero el adaptador sí puede cumplirlo por forma.

Las dos expresan el mismo principio, el que la Banda de los Cuatro puso en el centro de todo: **programá contra la interfaz, no contra la implementación**. `ABC` lo hace por decreto; `Protocol`, por forma. El rebelde te deja elegir.

> **Para curiosear:** la decisión completa entre duck typing, `ABC`, mixins y `Protocol` vive en el capítulo 16, sección 8. Acá alcanza con retener lo que la Parte X necesita: todo patrón tiene una interfaz, y esa interfaz se puede escribir de dos maneras.

## 6. Cuándo usar un patrón (y cuándo no)

Un patrón es una herramienta, no una regla para aplicar a toda costa. Lo mejor es usarlo cuando resuelve un problema real, no para "parecer más elegante".

**Conviene usarlo cuando:**

- Te encontrás con un problema **recurrente** que ya tiene una solución probada.
- Necesitás **separar lo que varía de lo que no varía**. Muchos patrones apuntan justo a eso.
- Querés que tu código sea más fácil de **extender** sin romper lo que ya funciona.
- Buscás darle un **nombre claro** a una estructura compleja para que el equipo (o vos en el futuro) la entienda rápido.

**Conviene NO usarlo cuando:**

- El problema es **muy simple**. Aplicar un patrón puede añadir complejidad innecesaria.
- Todavía no sabés si esa parte del código **va a cambiar**. Es mejor esperar hasta tener un motivo real para generalizarlo (*YAGNI*: *You Aren't Gonna Need It*, "no vas a necesitarlo todavía").
- Podés resolverlo de manera más **sencilla y directa** con las herramientas nativas de Python.

> **Importante:** En Python, la sencillez pesa más que aplicar el patrón tal cual aparece en otros lenguajes. Lo que importa es el **principio** del patrón, no copiar su estructura al pie de la letra.

## 7. Las semillas que ya sembramos

Este capítulo no empieza desde cero. Ya dejaste dos semillas importantes para la Parte X:

1. **Factory Method (método fábrica)**. En el capítulo 29, cuando construiste el cargador de configuración que decidía **de qué capa sale cada valor** (argumento → entorno → archivo → valor por omisión), estabas tomando una decisión de creación según el estado de entrada. Ese es, sin decirlo, un *Factory Method*: una función o método que decide **qué objeto o qué construcción devolver** según el contexto.
2. **Singleton (instancia única)**. En el capítulo 13, sección 4, viste la clase `Unica`: dos variables distintas apuntaban a **la misma instancia** (`a is b` era `True`). Ese es el núcleo del patrón *Singleton* (*singleton*, "instancia única"): garantizar que una clase tenga **una única instancia** y un punto de acceso global a ella.

A lo largo de los próximos capítulos vas a retomar esas semillas y darle forma explícita al lenguaje de los patrones.

## 8. Resumen y conceptos clave

Los patrones de diseño son un **idioma de arquitectura**. No sirven para resolver cualquier cosa, pero sí para nombrar soluciones probadas cuando un problema se repite.

En pocas palabras: **un patrón te ahorra tener que reinventar la rueda y, sobre todo, te ahorra tener que explicarla desde cero**.

- [ ] Un **patrón de diseño** (*design pattern*) es una descripción de una solución recurrente a un problema en un contexto determinado, no código listo para usar.
- [ ] La **Banda de los Cuatro** (*GoF*) dio nombre y forma a 23 patrones en *Design Patterns* (1994).
- [ ] Todo patrón se puede describir con: **intención**, **problema**, **solución** y **participantes**.
- [ ] Los patrones se dividen en **tres familias**: creacionales (cómo crear objetos), estructurales (cómo componerlos) y de comportamiento (cómo se comunican).
- [ ] Lo importante es el **principio** del patrón, no copiarlo al pie de la letra. En Python conviene priorizar la **sencillez**.
- [ ] Usalos cuando resuelven un problema real. Evitalos cuando añaden complejidad innecesaria (*YAGNI*).
- [ ] Ya tenés dos semillas para esta parte: **Factory Method** (cap29) y **Singleton** (`Unica`, cap13).
- [ ] Todo patrón de la Parte X declara una **interfaz**; en Python podés escribirla con **`ABC`** (nominal, obliga en runtime) o **`Protocol`** (estructural, la chequea el type checker).
- [ ] **`Protocol`** no es un patrón de la lista: es una herramienta de tipos que expresa el mismo contrato sin herencia.

> **Dato clave:** Aprender patrones no es aprender recetas. Es aprender a **reconocer estructuras** y a ponerles un nombre para hablarlas con claridad.

El capítulo siguiente empieza con los patrones **creacionales**. Allí vas a ver, de a uno, cómo organizar la creación de objetos para que tu código decida *qué* crear, *cuándo* crear y *cómo* crear, sin atarlo a clases concretas.