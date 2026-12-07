---
tags:
  - diplomado
  - java
  - spring
  - unam
topic: Clase 8 — Colecciones, ArrayList, expresiones lambda e interfaces funcionales
last-reviewed: 2026-12-07
---

# Clase 8 — Colecciones, `ArrayList`, expresiones lambda e interfaces funcionales

> [!abstract] Introducción
> En esta clase se presenta el **Collections Framework** de Java: su jerarquía de interfaces (`Iterable`, `Collection`, `List`, `Set`, `Queue`, `Deque`), sus métodos más comunes y la clase **`ArrayList`** como primera colección de trabajo. Después se introducen las **expresiones lambda** y las **interfaces funcionales** más usadas de `java.util.function`: `Predicate`, `Function`, `Consumer` y `Supplier`. Ambos temas se apoyan en los **genéricos** y las **clases envolventes** de la [[Clase 7]].

## Temas de la clase

1. Colecciones y el Collections Framework
2. Jerarquía de colecciones
3. Recorrido de colecciones: `iterator()` y `forEach`
4. Métodos comunes de `Collection`
5. `ArrayList`
6. Expresiones lambda
7. Interfaces funcionales

---

# 1. Colecciones

Una **colección** es un objeto que **agrupa varios objetos** (sus *elementos*) para almacenarlos, recuperarlos y manipularlos.

El **Collections Framework** es el conjunto de **interfaces y clases** del paquete `java.util` que define y ofrece distintas formas de agrupar objetos:

- **Interfaces**: `Collection`, `List`, `Set`, `Queue`, `Deque`, entre otras. Definen **qué operaciones** ofrece cada tipo de colección.
- **Implementaciones (clases)**: `ArrayList`, `Vector`, `LinkedList`, `PriorityQueue`, `HashSet`, `LinkedHashSet`, `TreeSet`, entre otras. Definen **cómo** se almacenan los elementos.

Cada implementación organiza los elementos de una manera distinta: con o sin orden, con o sin duplicados, con acceso por posición, por prioridad, etc.

## 1.1 Colecciones y genéricos

Las interfaces y clases del framework son **genéricas**: el tipo de los elementos se indica entre `< >`, igual que en `ClaseGenerica<T, T2>` de la [[Clase 7]].

```java
ArrayList<String> nombres = new ArrayList<>();   // solo acepta String
// nombres.add(5);                               // error de compilación: int no es String
```

Esto trae las mismas ventajas vistas con los genéricos: verificación de tipos en compilación y sin *casts* al recuperar elementos.

> [!note] Precisión histórica
> Los apuntes decían que las colecciones son "una implementación de los genéricos". En realidad el Collections Framework apareció en **Java 1.2** (1998), antes que los genéricos (**Java 5**, 2004). Con Java 5 el framework se reescribió para ser genérico. Hoy es el **ejemplo más importante de uso de genéricos** en la biblioteca estándar.

Como los argumentos de tipo deben ser tipos de referencia, las colecciones **no almacenan primitivos**: se usan las clases envolventes y el *autoboxing* ([[Clase 7]], sección 5).

```java
ArrayList<Integer> numeros = new ArrayList<>();  // correcto
// ArrayList<int> numeros2;                      // error de compilación
numeros.add(7);                                  // autoboxing: int -> Integer
```

## 1.2 Arreglos frente a colecciones

Los **arreglos** forman parte del propio lenguaje; las colecciones son **clases de la biblioteca** (`java.util`). La comparación completa está en la [[Clase 3]] (sección *Arreglo y colección*). La diferencia práctica más importante: un arreglo tiene **tamaño fijo** desde su creación, mientras que una colección como `ArrayList` **crece y se reduce** según se agregan o eliminan elementos.

---

# 2. Jerarquía de colecciones

La mayoría de las colecciones descienden de dos interfaces raíz:

- **`Iterable<T>`** (en `java.lang`): cualquier objeto que se pueda **recorrer**. Es lo que permite usar el ciclo *for-each*.
- **`Collection<E>`** (en `java.util`): hereda de `Iterable` y define las operaciones comunes a todas las colecciones (`add`, `remove`, `size`, etc.).

De `Collection` se derivan las tres familias principales, que también son **interfaces**: `List`, `Set` y `Queue`. Las **clases** concretas implementan esas interfaces.

```mermaid
classDiagram
    direction BT
    class Iterable {
        <<interface>>
    }
    class Collection {
        <<interface>>
    }
    class List {
        <<interface>>
    }
    class Set {
        <<interface>>
    }
    class Queue {
        <<interface>>
    }
    class Deque {
        <<interface>>
    }
    Collection --|> Iterable
    List --|> Collection
    Set --|> Collection
    Queue --|> Collection
    Deque --|> Queue
    ArrayList ..|> List
    Vector ..|> List
    LinkedList ..|> List
    LinkedList ..|> Deque
    PriorityQueue ..|> Queue
    HashSet ..|> Set
    LinkedHashSet --|> HashSet
    TreeSet ..|> Set
```

**Cómo leer el diagrama:**

- Los elementos marcados con `«interface»` son interfaces; el resto son clases concretas.
- **Flecha continua** (`—▷`): herencia con `extends` (una interfaz que extiende otra, o una clase que extiende otra).
- **Flecha punteada** (`┄▷`): una clase que **implementa** una interfaz con `implements`.
- Es una versión **simplificada**: se omiten las clases abstractas intermedias (`AbstractList`, `AbstractSet`...) y algunas interfaces (`TreeSet` implementa `Set` a través de `SortedSet` y `NavigableSet`).

## 2.1 Las familias principales

| Interfaz | Características | Implementaciones vistas |
|---|---|---|
| `List` | Secuencia **ordenada por posición** (índice desde 0); **admite duplicados** | `ArrayList`, `LinkedList`, `Vector` |
| `Set` | **No admite duplicados** (según `equals`) | `HashSet`, `LinkedHashSet`, `TreeSet` |
| `Queue` | Cola: elementos en espera de ser procesados; normalmente FIFO (primero en entrar, primero en salir) | `PriorityQueue`, `LinkedList` |
| `Deque` | Cola **doble**: se puede insertar y extraer por **ambos extremos** (sirve como cola o como pila) | `LinkedList` |

Detalles de las clases mencionadas en clase:

- **`ArrayList`**: lista respaldada por un arreglo redimensionable. Es la lista de uso general (sección 5).
- **`LinkedList`**: lista doblemente enlazada. Implementa **tanto `List` como `Deque`**.
- **`Vector`**: lista antigua (Java 1.0), anterior al framework, adaptada después para implementar `List`. Está **sincronizada**; la documentación oficial recomienda usar `ArrayList` cuando no se necesita seguridad entre hilos.
- **`PriorityQueue`**: cola que entrega los elementos según su **prioridad** (orden natural o un `Comparator`), no según el orden de inserción.
- **`HashSet`**: conjunto sin orden garantizado. Usa `hashCode()` y `equals()` de los elementos.
- **`LinkedHashSet`**: hereda de `HashSet` y **conserva el orden de inserción**.
- **`TreeSet`**: conjunto **ordenado** (orden natural o un `Comparator`).

> [!warning] `Map` no es una `Collection`
> Los mapas (`HashMap`, `TreeMap`...) forman parte del Collections Framework, pero la interfaz `Map` **no hereda** de `Collection` ni de `Iterable`: almacena pares **clave → valor**, no elementos sueltos. Por eso no aparece en el diagrama.

> [!tip] Relación con `equals` y `hashCode`
> Métodos como `contains` y `remove` deciden si un elemento "está" en la colección usando **`equals`**, y las colecciones *hash* (`HashSet`) usan además **`hashCode`**. Por eso es importante sobrescribirlos juntos, como se hizo en `Usuario` ([[Clase 7]], sección 1).

---

# 3. Recorrido de colecciones

Como todas las colecciones heredan de `Iterable`, todas ofrecen dos métodos para recorrerlas.

## 3.1 `iterator()`

`iterator()` devuelve un objeto **`Iterator`** que recorre la colección elemento por elemento. Sus métodos:

| Método | Qué hace |
|---|---|
| `hasNext()` | Devuelve `true` si quedan elementos por recorrer |
| `next()` | Devuelve el siguiente elemento y avanza |
| `remove()` | Elimina de la colección el **último elemento devuelto por `next()`** |

```mermaid
flowchart TD
    A["it = nombres.iterator()"] --> B{"¿it.hasNext()?"}
    B -- "true" --> C["n = it.next()"]
    C --> D["Procesar n<br/>(opcional: it.remove())"]
    D --> B
    B -- "false" --> E["Fin del recorrido"]
```

El diagrama muestra el patrón de recorrido: se pregunta con `hasNext()` **antes** de cada `next()`. Llamar a `next()` cuando ya no hay elementos lanza `NoSuchElementException`.

> [!note] `remove()` es opcional
> La documentación de `Iterator` define `remove()` como una **operación opcional**: algunas colecciones (por ejemplo, las inmutables) lanzan `UnsupportedOperationException`. En `ArrayList` sí está implementada.

## 3.2 `forEach`

Desde **Java 8**, `Iterable` incluye el método `forEach`, que recibe la **acción** a ejecutar con cada elemento, normalmente escrita como una expresión lambda (sección 6):

```java
coleccion.forEach(elemento -> /* acción con elemento */);
```

En los apuntes aparecía como `forEach((elemento) -> (acciones))`. Es una notación de idea, no código literal: después de `->` debe ir **una expresión** o **un bloque `{ }`** con sentencias.

```java
nombres.forEach(n -> System.out.println(n));       // una expresión
nombres.forEach(n -> {                              // un bloque
    String saludo = "Hola, " + n;
    System.out.println(saludo);
});
```

El ciclo *for-each* (`for (String n : nombres)`), visto en la [[Clase 2]], también funciona con cualquier `Iterable`: internamente usa un `Iterator`.

## 3.3 Modificar una colección mientras se recorre

> [!warning] Error común
> Agregar o eliminar elementos **directamente en la colección** dentro de un ciclo *for-each* puede lanzar `ConcurrentModificationException`:
>
> ```java
> for (String n : nombres) {
>     if (n.startsWith("A")) {
>         nombres.remove(n);   // puede lanzar ConcurrentModificationException
>     }
> }
> ```
>
> La detección es de "mejor esfuerzo": en algunos casos el error **no aparece** y el código parece funcionar, lo que hace el fallo más difícil de encontrar. Para eliminar durante un recorrido se usa `it.remove()` (sección 5.2) o, desde Java 8, `nombres.removeIf(n -> n.startsWith("A"));`.

---

# 4. Métodos comunes de `Collection`

Toda colección (`List`, `Set`, `Queue`...) ofrece, al menos, estos métodos:

| Método | Qué hace | Devuelve |
|---|---|---|
| `add(e)` | Agrega el elemento | `boolean`: `true` si la colección cambió (un `Set` devuelve `false` si el elemento ya existía) |
| `clear()` | Elimina todos los elementos | nada (`void`) |
| `contains(o)` | Indica si el objeto está en la colección (usa `equals`) | `boolean` |
| `isEmpty()` | Indica si la colección no tiene elementos | `boolean` |
| `remove(o)` | Elimina **una** instancia del objeto, si existe | `boolean`: `true` si se eliminó |
| `size()` | Número de elementos | `int` |
| `toArray()` | Copia los elementos a un arreglo nuevo | `Object[]` |

> [!note] Correcciones respecto a las notas
> - El método es `contains`, no `contain`.
> - `remove(o)` **no** devuelve el número de elementos: devuelve un `boolean`. El número de elementos lo devuelve `size()`.

---

# 5. `ArrayList`

`ArrayList<E>` es la **implementación de `List` basada en un arreglo redimensionable**. Dentro de la jerarquía, implementa la interfaz `List`, que a su vez extiende `Collection` e `Iterable`.

Se parece mucho a un arreglo:

- Los elementos están **ordenados por posición** y se accede a ellos con un **índice** que empieza en 0.
- Admite **duplicados** y `null`.

Pero, a diferencia de un arreglo, su **tamaño es dinámico**: `add` agrega elementos sin necesidad de indicar un tamaño al crearla. Internamente guarda los elementos en un arreglo; cuando ese arreglo se llena, crea uno más grande y copia los elementos. Ese mecanismo es **transparente** para quien usa la clase, y la documentación oficial no especifica la política exacta de crecimiento.

Dominar `ArrayList` facilita el uso de las demás colecciones, porque comparten la mayoría de los métodos a través de `Collection` y `List`.

## 5.1 Métodos propios de `List`

Además de los métodos de `Collection`, `List` agrega operaciones **por posición**:

| Método | Qué hace |
|---|---|
| `get(i)` | Devuelve el elemento en la posición `i` |
| `set(i, e)` | Reemplaza el elemento en la posición `i` |
| `add(i, e)` | Inserta en la posición `i` y recorre los siguientes |
| `remove(i)` | Elimina el elemento en la posición `i` y lo devuelve |
| `indexOf(o)` | Posición de la primera aparición, o `-1` si no está |

Un índice fuera de rango (`< 0` o `>= size()`) lanza `IndexOutOfBoundsException` ([[Clase 7]], sección 2.1).

## 5.2 Ejemplo

Ejemplo adicional (no forma parte del material original):

```java
import java.util.ArrayList;
import java.util.Iterator;

public class PruebaColecciones {
    public static void main(String[] args) {
        ArrayList<String> nombres = new ArrayList<>();
        nombres.add("Ana");
        nombres.add("Luis");
        nombres.add("Ana");                              // List admite duplicados

        System.out.println(nombres);                     // [Ana, Luis, Ana]
        System.out.println(nombres.size());              // 3
        System.out.println(nombres.get(1));              // Luis  (índices desde 0)

        nombres.set(1, "Pedro");                         // reemplaza la posición 1
        System.out.println(nombres.contains("Pedro"));   // true
        System.out.println(nombres.remove("Ana"));       // true: elimina la PRIMERA "Ana"
        System.out.println(nombres);                     // [Pedro, Ana]

        // Recorrido con Iterator: permite eliminar de forma segura
        Iterator<String> it = nombres.iterator();
        while (it.hasNext()) {
            String n = it.next();
            if (n.startsWith("P")) {
                it.remove();                             // elimina el último elemento devuelto por next()
            }
        }

        // Recorrido con forEach y una lambda
        nombres.forEach(n -> System.out.println("Hola, " + n));   // Hola, Ana
    }
}
```

`System.out.println(nombres)` muestra los elementos entre corchetes porque `ArrayList` sobrescribe `toString()`.

## 5.3 Trampa: `remove(int)` frente a `remove(Object)`

`ArrayList` tiene dos métodos `remove` **sobrecargados** ([[Clase 3]], sobrecarga de métodos). Con una lista de `Integer` es fácil confundirlos:

```java
import java.util.ArrayList;

public class TrampaRemove {
    public static void main(String[] args) {
        ArrayList<Integer> numeros = new ArrayList<>();
        numeros.add(10);
        numeros.add(20);
        numeros.add(30);

        numeros.remove(1);                    // remove(int index): elimina la posición 1 (el 20)
        System.out.println(numeros);          // [10, 30]

        numeros.remove(Integer.valueOf(10));  // remove(Object o): elimina el valor 10
        System.out.println(numeros);          // [30]
    }
}
```

Con un argumento `int`, el compilador elige `remove(int index)` porque no necesita *autoboxing*. Para eliminar **por valor** hay que pasar un objeto `Integer`.

---

# 6. Expresiones lambda

Las **expresiones lambda** se incorporaron en **Java 8**. También se les llama *funciones lambda*, *funciones literales* o *funciones anónimas*.

Una lambda es una forma **concisa** de escribir un **comportamiento sin nombre** que se puede **asignar a una variable** o **pasar como argumento** a un método. Ejemplo ya visto: el argumento de `forEach`.

Su nombre viene del **cálculo lambda**, el modelo matemático de computación propuesto por **Alonzo Church** en la década de 1930.

## 6.1 Qué es una lambda en Java

> [!important] Precisión
> En Java, una lambda **no es una función independiente**: el valor de una expresión lambda es un **objeto** que implementa una **interfaz funcional** (sección 7). Por eso una lambda solo puede escribirse donde el compilador espera una interfaz funcional: una variable, un parámetro o un valor de retorno de ese tipo.
>
> Las lambdas dan a Java un **estilo de programación funcional**, pero Java sigue siendo un lenguaje orientado a objetos: no es cierto que "todo sea una función".

## 6.2 Sintaxis

```text
(parámetros) -> cuerpo
```

- **Parámetros**: entre paréntesis y separados por comas. Normalmente no se escribe su tipo porque el compilador lo **infiere**.
- **`->`**: separa los parámetros del cuerpo.
- **Cuerpo**: una **expresión** (su valor se devuelve automáticamente) o un **bloque `{ }`** con sentencias (si debe devolver un valor, usa `return`).

Las variantes vistas en clase:

| Variante | Ejemplo | Regla |
|---|---|---|
| Parámetro sin paréntesis, una expresión | `x -> 2 * x` | Solo con **un** parámetro y sin tipo declarado |
| Parámetro entre paréntesis, una expresión | `(x) -> x * x` | Siempre válido; obligatorio con 0 o con 2 o más parámetros |
| Bloque de código con valor de regreso | `(x) -> { ... return ...; }` | Necesita `return` si la lambda debe devolver un valor |

Otras formas posibles: sin parámetros `() -> "Hola"`, con dos parámetros `(a, b) -> a + b`.

Las tres variantes de clase, asignadas a una variable de tipo `Function` para que compilen (sección 7):

```java
Function<Integer, Integer> doble = x -> 2 * x;
Function<Integer, Integer> cuadrado = (x) -> x * x;
Function<Integer, Integer> triple = (x) -> {
    int resultado;
    resultado = 3 * x;
    return(resultado);   // (corregido) faltaba el ;
};

System.out.println(doble.apply(5));     // 10
System.out.println(cuadrado.apply(5));  // 25
System.out.println(triple.apply(5));    // 15
```

En `return(resultado);` los paréntesis son válidos pero innecesarios: `return resultado;` es la forma habitual.

## 6.3 Lambda frente a clase anónima

En la [[Clase 6]] se vio que una **clase anónima** implementa un tipo "en el momento". Cuando la interfaz tiene **un solo método abstracto**, una lambda puede sustituir a la clase anónima con mucho menos código.

Ejemplo adicional (no forma parte del material original):

```java
@FunctionalInterface
interface Operacion {
    int aplicar(int a, int b);   // único método abstracto
}

public class PruebaOperacion {
    public static void main(String[] args) {
        // Con clase anónima (Clase 6)
        Operacion suma1 = new Operacion() {
            @Override
            public int aplicar(int a, int b) {
                return a + b;
            }
        };

        // Con lambda: mismo resultado, menos código
        Operacion suma2 = (a, b) -> a + b;

        System.out.println(suma1.aplicar(2, 3));   // 5
        System.out.println(suma2.aplicar(2, 3));   // 5
    }
}
```

La lambda `(a, b) -> a + b` **es** la implementación de `aplicar`: sus parámetros corresponden a los del método y el valor de la expresión es el valor de retorno.

---

# 7. Interfaces funcionales

Una **interfaz funcional** es una interfaz que tiene **exactamente un método abstracto**. Ese método define la "forma" que debe tener la lambda: qué recibe y qué devuelve.

> [!note] Corrección respecto a las notas
> Los apuntes decían que una interfaz funcional "es una interfaz genérica que está en `java.util.function`". No es así:
> - **No necesita ser genérica**: `Operacion` (sección 6.3) es funcional y no es genérica. `Runnable` tampoco lo es.
> - **No necesita estar en `java.util.function`**: puede ser propia o de otro paquete (`Runnable`, `Comparator`).
> - Puede tener métodos `default` y `static` ([[Clase 6]]); lo que cuenta es que tenga **un solo método abstracto**.
>
> Lo correcto es que `java.util.function` contiene las interfaces funcionales **de uso general** que ofrece Java, y la mayoría de ellas son genéricas.

La anotación **`@FunctionalInterface`** es **opcional**: pide al compilador que verifique que la interfaz tenga exactamente un método abstracto, y marca error si no es así. Es análoga a `@Override`.

## 7.1 Las cuatro interfaces más comunes

Cada una tiene un método abstracto con un nombre fijo: **`test`**, **`apply`**, **`accept`** y **`get`**. Ese es el método que se llama para ejecutar la lambda.

Sus parámetros de tipo no significan lo mismo en todas: en algunas indican el tipo de **entrada**, en otras el de **salida**.

| Interfaz | Método abstracto | Recibe | Devuelve | Uso típico |
|---|---|---|---|---|
| `Predicate<T>` | `boolean test(T t)` | `T` | `boolean` | **Validar** o filtrar |
| `Function<T, R>` | `R apply(T t)` | `T` | `R` | **Transformar** un valor en otro |
| `Consumer<T>` | `void accept(T t)` | `T` | nada | **Ejecutar una acción** con el valor |
| `Supplier<T>` | `T get()` | nada | `T` | **Proporcionar** (generar) un valor |

Cómo leer los parámetros de tipo:

- En `Predicate<T>` y `Consumer<T>`, `T` es el tipo de **entrada**.
- En `Supplier<T>`, `T` es el tipo de **salida**.
- En `Function<T, R>`, `T` es la **entrada** y `R` (*result*) es la **salida**. Es la más general de las cuatro: las otras pueden verse como casos particulares en los que la salida es `boolean`, no hay salida o no hay entrada.

Ejemplo adicional (no forma parte del material original):

```java
import java.util.function.Consumer;
import java.util.function.Function;
import java.util.function.Predicate;
import java.util.function.Supplier;

Predicate<Integer> esMayorDeEdad = edad -> edad >= 18;
Function<String, Integer> longitud = texto -> texto.length();
Consumer<String> saludar = nombre -> System.out.println("Hola, " + nombre);
Supplier<String> correoPorDefecto = () -> "sin-correo@ejemplo.com";

System.out.println(esMayorDeEdad.test(15));    // false
System.out.println(longitud.apply("Java"));    // 4
saludar.accept("Ana");                         // Hola, Ana
System.out.println(correoPorDefecto.get());    // sin-correo@ejemplo.com
```

Relación con lo visto antes: `forEach` recibe un `Consumer` y `removeIf` recibe un `Predicate`. Por eso a `forEach` se le pasa una lambda que no devuelve nada y a `removeIf`, una que devuelve `boolean`.

## 7.2 Variantes

`java.util.function` incluye variantes de las cuatro anteriores. Las más comunes:

| Interfaz | Método | Descripción |
|---|---|---|
| `BiFunction<T, U, R>` | `R apply(T t, U u)` | Como `Function`, con **dos** entradas |
| `BiPredicate<T, U>` | `boolean test(T t, U u)` | Como `Predicate`, con dos entradas |
| `BiConsumer<T, U>` | `void accept(T t, U u)` | Como `Consumer`, con dos entradas |
| `UnaryOperator<T>` | `T apply(T t)` | `Function` cuya entrada y salida son del **mismo tipo** |
| `BinaryOperator<T>` | `T apply(T t1, T t2)` | `BiFunction` con entradas y salida del mismo tipo |
| `IntPredicate`, `IntFunction<R>`, `ToIntFunction<T>`... | — | Versiones para **primitivos**, que evitan el *autoboxing* |

Los ejemplos de la sección 6.2 (`Function<Integer, Integer>`) podrían escribirse también con `UnaryOperator<Integer>`, porque la entrada y la salida son del mismo tipo.

---

# Correcciones respecto a las notas de clase

| Nota original | Corrección | Motivo |
|---|---|---|
| Las colecciones son "una implementación de los genéricos" | El framework (Java 1.2) es anterior a los genéricos (Java 5); se volvió genérico después | Precisión histórica |
| `contain()` | `contains()` | Nombre real del método |
| `remove(obj)` "regresa número de elementos existentes" | Devuelve `boolean` | Firma de `Collection.remove(Object)` |
| `forEach((elemento) -> (acciones))` | El cuerpo debe ser una expresión o un bloque `{ }` | Sintaxis de lambda |
| `return(resultado)` | `return(resultado);` | Faltaba el `;` (error de compilación) |
| Lambdas: "todo es una función" | Una lambda produce un objeto que implementa una interfaz funcional | Java sigue siendo orientado a objetos |
| "Una interfaz funcional es una interfaz genérica que está en `java.util.function`" | Interfaz con **un solo método abstracto**, genérica o no, de cualquier paquete | Definición de la JLS (§9.8) |

---

# Resumen de conceptos clave

|Concepto|Definición|Ejemplo|
|---|---|---|
|Colección|Objeto que agrupa otros objetos|`ArrayList<String>`|
|Collections Framework|Interfaces y clases de `java.util` para manejar colecciones|`List`, `Set`, `Queue`|
|`Iterable`|Interfaz raíz: objetos que se pueden recorrer|`iterator()`, `forEach`|
|`Collection`|Operaciones comunes a todas las colecciones|`add`, `remove`, `size`|
|`List`|Secuencia ordenada por índice, admite duplicados|`ArrayList`, `LinkedList`|
|`Set`|Colección sin duplicados|`HashSet`, `TreeSet`|
|`Queue` / `Deque`|Cola / cola con dos extremos|`PriorityQueue`, `LinkedList`|
|`Iterator`|Objeto para recorrer una colección|`hasNext()`, `next()`, `remove()`|
|`ArrayList`|Lista basada en un arreglo redimensionable|`nombres.add("Ana")`|
|Expresión lambda|Comportamiento sin nombre que implementa una interfaz funcional|`x -> 2 * x`|
|Interfaz funcional|Interfaz con exactamente un método abstracto|`Predicate<T>`, `Runnable`|
|`@FunctionalInterface`|Anotación opcional que verifica que la interfaz sea funcional|`@FunctionalInterface interface Operacion`|
|`Predicate<T>`|`T` → `boolean` (`test`)|`edad -> edad >= 18`|
|`Function<T, R>`|`T` → `R` (`apply`)|`texto -> texto.length()`|
|`Consumer<T>`|`T` → nada (`accept`)|`n -> System.out.println(n)`|
|`Supplier<T>`|nada → `T` (`get`)|`() -> "Hola"`|

---

# Preguntas de repaso

1. ¿Qué diferencia hay entre una interfaz y una implementación dentro del Collections Framework? Da un ejemplo de cada una.
2. ¿Por qué no se puede declarar `ArrayList<int>`? ¿Qué se usa en su lugar?
3. ¿Qué diferencia hay entre `List` y `Set`?
4. ¿Qué dos interfaces implementa `LinkedList`?
5. ¿`Map` hereda de `Collection`? ¿Por qué?
6. ¿Qué devuelve `remove(Object o)` en una colección? ¿Y `remove(int index)` en una `List`?
7. Con `ArrayList<Integer> numeros` que contiene `[10, 20, 30]`, ¿qué queda después de `numeros.remove(1)`? ¿Por qué?
8. ¿Por qué no conviene eliminar elementos de una lista dentro de un ciclo *for-each*? ¿Qué alternativas hay?
9. ¿Qué significa que una lambda "implementa" una interfaz funcional?
10. ¿Cuándo se pueden omitir los paréntesis de los parámetros de una lambda?
11. ¿Una interfaz funcional tiene que ser genérica? ¿Tiene que estar en `java.util.function`?
12. ¿Qué método abstracto tienen `Predicate`, `Function`, `Consumer` y `Supplier`, y qué recibe y devuelve cada uno?
13. ¿Qué tipo de interfaz funcional recibe `forEach`? ¿Y `removeIf`?

---

# Recursos oficiales

**Colecciones**

- [Dev.java: The Collections Framework](https://dev.java/learn/api/collections-framework/) — introducción actualizada a la jerarquía y las implementaciones.
- [The Java Tutorials: Collections](https://docs.oracle.com/javase/tutorial/collections/index.html) — interfaces, implementaciones y recorrido con `Iterator`.
- [API Java SE 25: `Collection`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collection.html) — firmas de `add`, `remove`, `contains`, `toArray`.
- [API Java SE 25: `Iterator`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Iterator.html) — `remove()` como operación opcional.
- [API Java SE 25: `ArrayList`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayList.html) — arreglo redimensionable y comportamiento *fail-fast* de sus iteradores.

**Lambdas e interfaces funcionales**

- [Dev.java: Lambda Expressions](https://dev.java/learn/lambdas/) — sintaxis y uso de las interfaces de `java.util.function`.
- [The Java Tutorials: Lambda Expressions](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html) — de la clase anónima a la lambda.
- [API Java SE 25: paquete `java.util.function`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/function/package-summary.html) — lista completa de interfaces funcionales.
- [JLS Java SE 25, §9.8: Functional Interfaces](https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.8) — definición formal.
- [JLS Java SE 25, §15.27: Lambda Expressions](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.27) — reglas de sintaxis de parámetros y cuerpo.

> [!note] Sobre las versiones
> Todo el contenido de esta clase está disponible desde Java 8 y no cambió en versiones posteriores. Los ejemplos se compilaron y ejecutaron con JDK 17.

---

> [!tip] Idea clave
> Las colecciones reemplazan a los arreglos cuando el número de elementos cambia: las **interfaces** (`List`, `Set`, `Queue`) dicen qué se puede hacer y las **clases** (`ArrayList`, `HashSet`...) cómo se hace. Las **lambdas** permiten pasar comportamiento como argumento (qué hacer con cada elemento, qué condición validar), y siempre implementan una **interfaz funcional**: una interfaz con un único método abstracto.
