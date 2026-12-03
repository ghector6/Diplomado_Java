---
tags:
  - diplomado
  - java
  - spring
  - unam
topic: Clase 2 — Promoción, casting, operadores, control de flujo y métodos
last-reviewed: 2026-11-14
---


# Clase 2 — Promoción, casting, operadores, control de flujo y métodos

> [!info] Curso
> **Diplomado:** Programación Orientada a Objetos con Java  
> **Institución:** UNAM  
> **Profesor:** Carlos Eligio Ortiz  
> **Tema:** Expresiones, conversiones, entrada de datos, operadores, estructuras de control, ciclos y métodos

---

# 1. Repaso de la primera clase

## Punto de entrada del programa

En una aplicación Java tradicional, la JVM busca el método:

```java
public static void main(String[] args)
```

Este método funciona como punto de entrada. La ejecución comienza con la primera sentencia dentro de `main` y continúa en orden, salvo que una estructura de control, un ciclo o una llamada a otro método cambie el flujo.

```java
public class Aplicacion {
    public static void main(String[] args) {
        System.out.println("El programa comienza aquí");
    }
}
```

> [!note] Java moderno
> Las versiones recientes permiten formas simplificadas para programas pequeños. Sin embargo, durante el aprendizaje conviene dominar primero la forma clásica de `main`, porque sigue siendo común en proyectos, ejercicios, certificaciones y herramientas existentes.

---

# 2. `String` y los tipos por referencia

`String` **no es un tipo primitivo**. Es una clase de Java que representa una secuencia de caracteres.

```java
String nombre = "Héctor";
```

Los tipos primitivos se escriben con palabras reservadas en minúsculas:

```text
byte, short, int, long, float, double, char, boolean
```

Las clases, por convención, utilizan **PascalCase** y comienzan con mayúscula:

```java
String nombre;
Scanner teclado;
LocalDate fecha;
BigDecimal precio;
```

> [!warning] Es una convención, no una regla absoluta
> Ver un nombre que comienza con mayúscula es una buena pista de que se trata de una clase, interfaz, enumeración o record, pero el compilador no determina el tipo por la mayúscula. Además, los arreglos y variables de tipo genérico también son tipos por referencia aunque su escritura sea diferente.

## Clases relacionadas con texto

La clase más común para texto es `String`, pero existen otras clases útiles:

| Clase | Uso principal |
|---|---|
| `String` | Texto inmutable |
| `StringBuilder` | Construir o modificar texto eficientemente en un solo hilo |
| `StringBuffer` | Similar a `StringBuilder`, pero sincronizada |
| `Character` | Clase envolvente de `char` |
| `CharSequence` | Interfaz común para secuencias de caracteres |

```java
StringBuilder mensaje = new StringBuilder();
mensaje.append("Hola");
mensaje.append(" ");
mensaje.append("Java");

System.out.println(mensaje); // Hola Java
```

## Clases para representar fechas

Por medio de clases podemos tener tipos más complejos, por ejemplo:

```java
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.LocalTime;

public class Fechas {
    public static void main(String[] args) {
        LocalDate fecha = LocalDate.of(2026, 11, 14);
        LocalTime hora = LocalTime.of(18, 30);
        LocalDateTime momento = LocalDateTime.of(fecha, hora);

        System.out.println(fecha);
        System.out.println(hora);
        System.out.println(momento);
    }
}
```

---

# 3. Inferencia de tipos con `var`

Desde Java 10 se puede utilizar `var` para declarar ciertas variables locales. El compilador infiere el tipo a partir del valor inicial.

```java
var edad = 34;          // int
var promedio = 9.5;    // double
var nombre = "Héctor"; // String
var activo = true;     // boolean
```

`var` **no hace que Java sea dinámicamente tipado**. El tipo se determina durante la compilación y después no cambia.

```java
var ingreso = 2020F; // Se infiere float.
ingreso = 13.78F;    // Correcto.

// Incorrecto: 13.78 es double y la variable sigue siendo float.
// ingreso = 13.78;
```

## `var` requiere inicializador

El compilador necesita un valor para inferir el tipo:

```java
// Incorrecto:
// var edad;

// Correcto:
var edad = 34;
```

Tampoco puede inferirse únicamente desde `null`:

```java
// Incorrecto:
// var nombre = null;
```

## Dónde puede usarse

Principalmente en:

- Variables locales con inicializador.
- Variables de control de un `for`.
- Variables de un `for-each`.
- Recursos de `try-with-resources`.
- Parámetros de expresiones lambda, bajo reglas específicas.

No se utiliza para declarar atributos sin tipo explícito, parámetros normales o el tipo de retorno de un método.

> [!tip]
> Utiliza `var` cuando el tipo sea evidente y mejore la legibilidad. Evítalo cuando oculte información importante.

```java
var nombres = new java.util.ArrayList<String>(); // El tipo es evidente.
var resultado = servicio.procesar();             // El tipo podría no ser evidente.
```

---

# 4. Literales numéricos

Un literal es un valor escrito directamente en el código.

```java
int cantidad = 20;
long poblacion = 8_000_000_000L;
float ingreso = 2020F;
double precio = 123.45D;
```

| Escritura | Tipo del literal |
|---|---|
| `20` | `int` |
| `20L` | `long` |
| `20.0` | `double` |
| `20.0D` | `double` |
| `20.0F` | `float` |

La `D` de `double` es válida, pero normalmente se omite porque un literal decimal ya es `double` por defecto.

---

# 5. Expresiones, sentencias y bloques

## Expresión

Una **expresión** combina literales, variables, operadores y llamadas a métodos para producir un valor o, en algunos casos definidos por el lenguaje, completar una operación.

```java
10 + 20
edad >= 18
numero * contador
calificacion > 5 ? "Aprobado" : "Reprobado"
```

## Sentencia

Una **sentencia** es una instrucción completa que controla o realiza una acción dentro del programa.

```java
int edad = 34;
System.out.println(edad);
edad++;
return;
```

No es correcto memorizar que “una sentencia nunca produce valor”. Algunas expresiones pueden usarse como sentencias, como una asignación, un incremento o una llamada a método. Lo importante es distinguir entre el **valor de una expresión** y la **instrucción completa** que termina normalmente con `;`.

## Bloque

Un bloque agrupa cero o más sentencias entre llaves:

```java
{
    int numero = 10;
    System.out.println(numero);
}
```

Las llaves también delimitan el ámbito de las variables locales.

---

# 6. Las asignaciones producen un valor

En Java, una expresión de asignación tiene como valor el valor asignado después de la conversión necesaria.

```java
int a;
int b;

a = b = 10;
```

La asignación se asocia de derecha a izquierda:

```text
b = 10

a = (resultado de b = 10)
```

Al terminar, ambas variables contienen `10`.

Otro ejemplo:

```java
int numero;
System.out.println(numero = 25); // Imprime 25.
```

> [!warning]
> Aunque sea válido, insertar asignaciones dentro de expresiones puede reducir la claridad. En código profesional suele preferirse separar las operaciones.

---

# 7. Promoción numérica

La **promoción numérica** es una conversión automática que Java aplica a los operandos de una expresión numérica para poder realizar la operación con un tipo compatible.

## Promoción binaria

En una expresión con dos operandos numéricos, de forma simplificada:

1. Si alguno es `double`, el otro se convierte a `double`.
2. En caso contrario, si alguno es `float`, el otro se convierte a `float`.
3. En caso contrario, si alguno es `long`, el otro se convierte a `long`.
4. En los demás casos, ambos se convierten a `int`.

```java
System.out.println(10 + 20.0);
```

- `10` es `int`.
- `20.0` es `double`.
- Java promociona `10` a `double`.
- La suma se realiza como `double`.
- El resultado es `30.0`.

## `byte`, `short` y `char` en operaciones

Normalmente se promocionan a `int` antes de la operación:

```java
byte a = 10;
byte b = 20;

// byte suma = a + b; // Error: a + b produce int.
int suma = a + b;     // Correcto.
```

## Tabla simplificada de promoción

| Si aparece este tipo | Tipo usado por la expresión |
|---|---|
| `double` | `double` |
| `float`, sin `double` | `float` |
| `long`, sin `float` ni `double` | `long` |
| `byte`, `short`, `char` o `int` | `int` |

> [!note]
> Esta tabla resume la promoción numérica binaria. Las reglas completas también dependen del operador y del contexto.

---

# 8. Promoción frente a casting

## Promoción o conversión implícita

Java la realiza automáticamente cuando la conversión está permitida y normalmente amplía el rango disponible.

```java
int cantidad = 100;
double total = cantidad; // int se convierte automáticamente a double.
```

## Casting o conversión explícita

El programador solicita convertir un valor a otro tipo mediante el nombre del tipo entre paréntesis.

```java
float numero = 78.3F;
System.out.println((int) numero); // 78
```

La conversión a `int` elimina la parte fraccionaria. **No redondea**.

```java
System.out.println((int) 78.9);  // 78
System.out.println((int) -78.9); // -78
```

Para redondear se utilizan métodos como:

```java
System.out.println(Math.round(78.9)); // 79
```

## Conversiones primitivas comunes

### Ampliación automática

```text
byte → short → int → long → float → double
          char → int → long → float → double
```

Las conversiones de ampliación no siempre conservan precisión matemática. Por ejemplo, un `long` muy grande puede perder precisión al convertirse a `float`.

### Reducción explícita

```java
double precio = 123.55;
int precioEntero = (int) precio;

long valorGrande = 300L;
byte valorPequeno = (byte) valorGrande;
```

Una conversión reductora puede:

- Perder decimales.
- Perder magnitud.
- Cambiar el valor por desbordamiento.

```java
int valor = 130;
byte reducido = (byte) valor;
System.out.println(reducido); // -126
```

---

# 9. Determinación del tipo y evaluación

El compilador determina el tipo de las expresiones usando el código fuente, los tipos declarados y las reglas del lenguaje.

```java
int a = 10;
double b = 20.0;
var resultado = a + b; // El compilador infiere double.
```

Durante la ejecución, la JVM evalúa la expresión con los valores existentes en ese momento.

> [!summary]
> - **Compilación:** se comprueban tipos, conversiones y compatibilidad.
> - **Ejecución:** se calculan los valores concretos y ocurren efectos como impresión, entrada de datos o excepciones.

---

# 10. Representación de `float` y `double`

Java representa `float` y `double` mediante punto flotante binario basado en IEEE 754.

- `float`: 32 bits.
- `double`: 64 bits.

Muchos decimales finitos en base 10 no tienen una representación finita en base 2. Por eso se almacena la aproximación binaria más cercana.

```java
float precioFloat = 123.55F;
double precioConvertido = precioFloat;

System.out.println(precioFloat);
System.out.println(precioConvertido);
System.out.printf("%.17f%n", precioConvertido);
```

Salida aproximada:

```text
123.55
123.55000305175781
123.55000305175781000
```

¿Por qué aparecen más decimales al convertir de `float` a `double`?

1. `123.55F` se aproxima usando únicamente 32 bits.
2. Esa aproximación ya contiene un pequeño error.
3. Al convertirla a `double`, Java conserva exactamente el valor aproximado del `float`.
4. `double` tiene más precisión para mostrar esa aproximación, pero no recupera el valor decimal original.

Esta situación es distinta de declarar directamente:

```java
double precio = 123.55;
```

También es una aproximación binaria, pero suele ser mucho más cercana porque `double` utiliza 64 bits. `println` normalmente muestra la representación decimal más corta que vuelve al mismo valor, por lo que puede aparecer simplemente como `123.55`. Para observar la aproximación:

```java
System.out.printf("%.17f%n", precio);
```

Para cálculos monetarios exactos:

```java
import java.math.BigDecimal;

BigDecimal precio = new BigDecimal("123.55");
System.out.println(precio); // 123.55
```

> [!warning]
> No construyas un `BigDecimal` monetario con `new BigDecimal(123.55)`, porque capturaría la aproximación binaria del `double`. Utiliza texto o `BigDecimal.valueOf`.

---

# 11. Operadores aritméticos

| Operador | Operación | Ejemplo |
|---|---|---|
| `+` | Suma o concatenación | `10 + 5` |
| `-` | Resta | `10 - 5` |
| `-` | Negación unaria | `-numero` |
| `*` | Multiplicación | `10 * 5` |
| `/` | División | `10 / 5` |
| `%` | Residuo o módulo | `10 % 3` |

## División entera

Si ambos operandos son enteros, el resultado también es entero:

```java
System.out.println(1 / 3);          // 0
System.out.println((double) 1 / 3); // 0.3333333333333333
System.out.println(1.0 / 3);        // 0.3333333333333333
```

La posición del casting cambia el resultado:

```java
System.out.println((double) 1 / 3);
```

Primero se convierte `1` a `double`; luego se calcula `1.0 / 3`.

```java
System.out.println((double) (1 / 3));
```

Primero se calcula `1 / 3` como división entera y produce `0`. Después se convierte `0` a `0.0`.

## Módulo

Devuelve el residuo:

```java
System.out.println(10 % 3); // 1
System.out.println(8 % 2);  // 0
```

Es común para determinar si un número es par:

```java
boolean esPar = numero % 2 == 0;
```

---

# 12. Incremento y decremento

| Operador | Significado |
|---|---|
| `numero++` | Postincremento |
| `++numero` | Preincremento |
| `numero--` | Postdecremento |
| `--numero` | Predecremento |

Ambas formas modifican la variable, pero producen un valor diferente dentro de una expresión.

```java
int numero = 16;

System.out.println(numero++); // Imprime 16; después numero pasa a 17.
System.out.println(++numero); // Primero pasa a 18; después imprime 18.
```

Como sentencia aislada, ambas incrementan en uno:

```java
numero++;
++numero;
```

> [!tip]
> Utiliza incrementos como sentencias independientes cuando sea posible. Expresiones complejas con varios `++` son difíciles de leer y mantener.

---

# 13. Operadores de asignación compuesta

| Operador | Equivalencia aproximada |
|---|---|
| `x += y` | `x = x + y` |
| `x -= y` | `x = x - y` |
| `x *= y` | `x = x * y` |
| `x /= y` | `x = x / y` |
| `x %= y` | `x = x % y` |
| `x &= y` | `x = x & y` |
| `x ^= y` | `x = x ^ y` |
| `x \|= y` | `x = x \| y` |
| `x <<= y` | Desplazamiento izquierdo y asignación |
| `x >>= y` | Desplazamiento derecho y asignación |
| `x >>>= y` | Desplazamiento derecho sin signo y asignación |

```java
int numero = 5;
numero += 10; // 15
numero *= 2;  // 30
```

> [!note]
> Una asignación compuesta incluye una conversión implícita al tipo de la variable izquierda.

```java
byte numero = 10;
numero += 5; // Válido.

// numero = numero + 5; // Error: numero + 5 produce int.
```

---

# 14. Operadores de comparación

Devuelven un valor `boolean`.

| Operador | Significado |
|---|---|
| `==` | Igual a |
| `!=` | Diferente de |
| `>` | Mayor que |
| `<` | Menor que |
| `>=` | Mayor o igual que |
| `<=` | Menor o igual que |

```java
int edad = 19;
boolean mayorDeEdad = edad >= 18;
```

> [!warning] Comparación de objetos
> Para comparar normalmente el contenido de dos `String`, utiliza `equals`, no `==`.

```java
String nombre = "Héctor";
boolean coincide = nombre.equals("Héctor");
```

---

# 15. Operadores lógicos

## AND de cortocircuito: `&&`

El resultado es verdadero solamente cuando ambos operandos son verdaderos.

```java
int edad = 19;
char genero = 'M';

boolean necesitaSMN = genero == 'M' && edad >= 18;
```

Java evalúa primero la expresión izquierda. Si es `false`, ya sabe que todo el `&&` será `false` y **no evalúa la derecha**.

```java
String nombre = null;
boolean valido = nombre != null && nombre.length() > 0;
```

Gracias al cortocircuito, `nombre.length()` no se ejecuta cuando `nombre` es `null`.

## OR de cortocircuito: `||`

Es verdadero si al menos una expresión es verdadera. Si la izquierda es `true`, Java no evalúa la derecha.

```java
boolean tieneDescuento = edad < 12 || edad >= 65;
```

## Negación: `!`

Invierte un booleano:

```java
boolean activo = true;
System.out.println(!activo); // false
```

## Diferencia entre `&&` y `&`

Con booleanos:

- `&&` aplica AND con cortocircuito.
- `&` evalúa siempre ambos operandos.

```java
boolean resultado1 = expresion1() && expresion2();
boolean resultado2 = expresion1() & expresion2();
```

En la primera línea, `expresion2()` podría no ejecutarse. En la segunda siempre se ejecuta.

## Diferencia entre `||` y `|`

Con booleanos:

- `||` aplica OR con cortocircuito.
- `|` evalúa siempre ambos operandos.

> [!warning]
> Cuando los operandos son enteros, `&` y `|` son operadores a nivel de bit, no operadores lógicos de cortocircuito.

---

# 16. Operador ternario

Es una expresión condicional, similar a un `if-else` compacto:

```java
condicion ? valorSiEsVerdadera : valorSiEsFalsa
```

Ejemplo:

```java
double calificacion = 8.5;
String resultado = calificacion >= 6.0 ? "Aprobado" : "Reprobado";
```

Debe utilizarse para decisiones simples. Si la lógica es compleja, un `if-else` es más legible.

---

# 17. Operadores a nivel de bit

Trabajan con la representación binaria de valores enteros.

| Operador | Nombre |
|---|---|
| `&` | AND bit a bit |
| `\|` | OR bit a bit |
| `^` | XOR bit a bit |
| `~` | Complemento bit a bit |
| `<<` | Desplazamiento a la izquierda |
| `>>` | Desplazamiento a la derecha con signo |
| `>>>` | Desplazamiento a la derecha sin signo |

## Ejemplo con AND, OR y XOR

```text
5 = 0101
3 = 0011
```

```java
System.out.println(5 & 3); // 1  → 0001
System.out.println(5 | 3); // 7  → 0111
System.out.println(5 ^ 3); // 6  → 0110
```

## Desplazamiento izquierdo `<<`

Desplaza los bits hacia la izquierda y agrega ceros a la derecha.

```java
int numero = 5;             // 00000101
System.out.println(numero << 1); // 10: 00001010
```

Para valores positivos y sin desbordamiento, desplazar `n` posiciones equivale aproximadamente a multiplicar por `2ⁿ`.

## Desplazamiento derecho con signo `>>`

Conserva el bit de signo:

```java
System.out.println(20 >> 1); // 10
System.out.println(20 >> 2); // 5
```

Para valores positivos equivale aproximadamente a dividir entre `2ⁿ`.

## Desplazamiento derecho sin signo `>>>`

Inserta ceros por la izquierda, incluso si el número es negativo:

```java
int negativo = -8;
System.out.println(negativo >> 1);  // -4
System.out.println(negativo >>> 1); // 2147483644
```

> [!note]
> Estos operadores se utilizan en máscaras, protocolos, compresión, criptografía, colores RGB, permisos y programación de bajo nivel.

---

# 18. Entrada de datos con `Scanner`

`Scanner` se encuentra en el paquete `java.util`, por lo que debe importarse:

```java
import java.util.Scanner;
```

`import` permite utilizar el nombre corto `Scanner` en vez de escribir `java.util.Scanner` cada vez.

```java
Scanner teclado = new Scanner(System.in);
```

Análisis:

- `Scanner` es la clase o tipo.
- `teclado` es la variable de referencia.
- `new Scanner(...)` crea el objeto.
- `System.in` es el flujo de entrada estándar, normalmente conectado al teclado.

> [!warning]
> No conviene crear dos objetos `Scanner` sobre el mismo `System.in`. Pueden competir por la misma entrada y producir comportamiento confuso. Utiliza uno solo y compártelo.

## Métodos comunes

| Método | Lectura |
|---|---|
| `nextLine()` | Línea completa como `String` |
| `next()` | Siguiente token como `String` |
| `nextInt()` | Entero |
| `nextLong()` | Entero largo |
| `nextDouble()` | Decimal |
| `nextBoolean()` | Booleano |

No existe `nextChar()`. Para leer un carácter:

```java
char inicial = teclado.next().charAt(0);
```

1. `next()` obtiene un `String`.
2. `charAt(0)` obtiene el primer carácter.

## Problema de `nextInt()` seguido por `nextLine()`

`nextInt()` consume el número, pero deja pendiente el salto de línea. Por eso se consume antes de leer otra línea:

```java
int edad = teclado.nextInt();
teclado.nextLine(); // Consume el salto de línea pendiente.
String nombre = teclado.nextLine();
```

Una estrategia más uniforme es leer todo con `nextLine()` y convertir:

```java
int edad = Integer.parseInt(teclado.nextLine());
double calificacion = Double.parseDouble(teclado.nextLine());
```

---

# 19. Entrada simplificada con `IO.readln` en Java 25

Java 25 incorpora la clase `java.lang.IO`, con métodos estáticos como:

```java
String nombre = IO.readln("¿Cómo te llamas? ");
int edad = Integer.parseInt(IO.readln("¿Qué edad tienes? "));
```

`IO.readln` devuelve un `String`. Para obtener otro tipo se realiza una conversión:

```java
int edad = Integer.parseInt(texto);
double promedio = Double.parseDouble(texto);
boolean activo = Boolean.parseBoolean(texto);
```

Como `IO` pertenece a `java.lang`, no requiere un `import` normal.

> [!warning]
> No mezcles `IO.readln()` con otras formas de lectura de `System.in` dentro del mismo programa. La documentación de Java 25 indica que, después de utilizar `readln`, el uso posterior directo de `System.in` tiene comportamiento no especificado.

> [!note]
> Si el curso trabaja con Java 17 o Java 21, utiliza `Scanner`, `BufferedReader` o `Console`. `IO.readln` requiere Java 25.

---

# 20. Estructuras de control

Las estructuras de control modifican el orden normal de ejecución. Permiten:

- Tomar decisiones.
- Repetir instrucciones.
- Salir o continuar desde determinadas partes del programa.

---

# 21. `if`, `else if` y `else`

```java
if (condicion) {
    // Se ejecuta si la condición es true.
} else {
    // Se ejecuta si la condición es false.
}
```

Ejemplo:

```java
if (edad >= 18) {
    System.out.println("Eres una persona adulta");
} else {
    System.out.println("Eres menor de edad");
}
```

Varias alternativas:

```java
if (calificacion >= 9) {
    System.out.println("Excelente");
} else if (calificacion >= 6) {
    System.out.println("Aprobado");
} else {
    System.out.println("Reprobado");
}
```

---

# 22. Sentencia frente a bloque

Sin llaves, un `if`, `while` o `for` controla únicamente la siguiente sentencia:

```java
if (edad >= 18)
    System.out.println("Adulto");
```

Con llaves controla un bloque completo:

```java
if (edad >= 18) {
    System.out.println("Adulto");
    System.out.println("Puede continuar");
}
```

> [!tip]
> Utiliza llaves incluso cuando exista una sola sentencia. Reduce errores cuando el código se modifica posteriormente.

---

# 23. `switch`

Compara una expresión con distintas alternativas.

```java
switch (opcion) {
    case 1:
        System.out.println("Alta");
        break;
    case 2:
        System.out.println("Consulta");
        break;
    default:
        System.out.println("Opción no válida");
        break;
}
```

`break` evita que la ejecución continúe en el siguiente `case`.

## Expresión `switch` moderna

```java
String beca = switch (promedioEntero) {
    case 8 -> "50 % de beca";
    case 10 -> "100 % de beca";
    default -> "Sin beca";
};
```

Esta forma devuelve un valor y no necesita `break` con las reglas de flecha.

> [!note]
> Un `switch` no es literalmente un conjunto de `if-else`, aunque puede resolver problemas similares. Su sintaxis y reglas de evaluación son propias.

---

# 24. Ciclo `while`

Repite una sentencia o bloque mientras la condición sea verdadera. La condición se evalúa **antes** de cada vuelta, por lo que podría no ejecutarse ninguna vez.

```java
int numero = 1;

while (numero <= 10) {
    System.out.println(numero);
    numero++;
}
```

## Ciclo infinito

```java
int numero = 1;

while (numero <= 10) {
    System.out.println(numero);
    // Falta modificar numero.
}
```

La condición siempre seguirá siendo verdadera.

---

# 25. Ciclo `do-while`

Evalúa la condición después del cuerpo, por lo que se ejecuta al menos una vez.

```java
int numero = 1;

do {
    System.out.println(numero);
    numero++;
} while (numero <= 10);
```

> [!warning]
> El `do-while` termina con `;` después del paréntesis.

---

# 26. Ciclo `for`

Es común cuando se conoce el número aproximado de repeticiones.

```java
for (inicializacion; condicion; actualizacion) {
    // Cuerpo del ciclo.
}
```

Ejemplo del 1 al 10 inclusive:

```java
for (int i = 1; i <= 10; i++) {
    System.out.println(i);
}
```

Si se utiliza `i < 10`, se imprimen únicamente los números del 1 al 9.

## Equivalencia conceptual con `while`

```java
int i = 1;
while (i <= 10) {
    System.out.println(i);
    i++;
}
```

## `for-each`

Se utiliza para recorrer arreglos y colecciones:

```java
String[] nombres = {"Ana", "Héctor", "Luis"};

for (String nombre : nombres) {
    System.out.println(nombre);
}
```

---

# 27. Cómo elegir un ciclo

| Situación | Ciclo habitual |
|---|---|
| Se conoce el número de vueltas | `for` |
| Se repite mientras una condición sea verdadera | `while` |
| El cuerpo debe ejecutarse al menos una vez | `do-while` |
| Se recorre un arreglo o colección completa | `for-each` |

El problema fundamental de todo ciclo es definir correctamente **cuándo debe terminar**.

---

# 28. Métodos en Java

En Java, las rutinas se declaran como **métodos** asociados a una clase u objeto.

De manera conceptual:

- Una función devuelve un valor.
- Un procedimiento realiza una acción y no devuelve un valor.
- En Java, ambos se implementan como métodos.

## Método `void`

```java
public static void saludar() {
    System.out.println("Hola mundo");
}
```

- `public`: accesible desde otras clases.
- `static`: pertenece a la clase.
- `void`: no devuelve un valor.
- `saludar`: nombre del método.
- `()`: lista de parámetros, vacía en este caso.

## Llamada al método

```java
saludar();
```

Los paréntesis forman parte de la invocación, incluso cuando no existen argumentos.

## Método que devuelve un valor

```java
public static int sumar(int a, int b) {
    return a + b;
}
```

Llamada:

```java
int resultado = sumar(10, 20);
System.out.println(resultado);
```

## Parámetros y argumentos

```java
public static void saludar(String nombre) {
    System.out.println("Hola " + nombre);
}
```

- `nombre` es un parámetro dentro de la declaración.
- `"Héctor"` es el argumento enviado durante la llamada.

```java
saludar("Héctor");
```

> [!note]
> `main` es un método `void`: recibe un arreglo de argumentos y no devuelve un valor al llamador. Una aplicación puede indicar un código de salida al sistema mediante `System.exit(codigo)`.

---

# 29. Código corregido: métodos

```java
public class Subrutinas {

    /**
     * Método estático que imprime un saludo.
     * No recibe parámetros y no devuelve un valor.
     */
    public static void saludar() {
        System.out.println("Hola mundo");
    }

    /**
     * Punto de entrada del programa.
     */
    public static void main(String[] args) {
        System.out.println("Métodos");

        // Invocación o llamada al método.
        saludar();
    }
}
```

---

# 30. Código corregido: operadores

```java
public class Operadores {

    public static void main(String[] args) {
        System.out.println("Operadores aritméticos");

        // El casting ocurre antes de la división.
        System.out.println((double) 1 / 3); // 0.3333333333333333

        // La división entera ocurre primero: 1 / 3 produce 0.
        // Después, el 0 se convierte a double.
        System.out.println((double) (1 / 3)); // 0.0

        int numero = 5;
        numero += 10; // 15
        numero++;     // 16

        // Postincremento: imprime 16 y después numero cambia a 17.
        System.out.println(numero++);

        // Preincremento: primero cambia de 17 a 18 y después imprime 18.
        System.out.println(++numero);
    }
}
```

---

# 31. Código corregido: entrada de datos y decisiones

```java
import java.util.Scanner;

public class EntradaDeDatos {

    public static void main(String[] args) {
        System.out.println("Entrada de datos con Scanner");

        /*
         * Scanner pertenece al paquete java.util.
         * System.in representa la entrada estándar.
         * Se crea un solo Scanner para evitar conflictos sobre System.in.
         */
        Scanner teclado = new Scanner(System.in);

        System.out.print("¿Cuál es tu nombre? ");
        String nombre = teclado.nextLine();
        System.out.println("Hola, " + nombre);

        /*
         * Se lee la línea completa y después se convierte a int.
         * Esto evita el salto de línea pendiente que puede ocurrir
         * al mezclar nextInt() con nextLine().
         */
        System.out.print("¿Cuántos años tienes? ");
        int edad = Integer.parseInt(teclado.nextLine());
        System.out.println("Veo que tu edad es: " + edad + " años");

        System.out.print("¿Qué calificación tienes? ");
        double calificacion = Double.parseDouble(teclado.nextLine());

        // Normalmente una calificación aprobatoria en escala de 0 a 10 es 6.
        String resultado = calificacion >= 6.0
                ? "Aprobado"
                : "Reprobado";

        System.out.println("Resultado: " + resultado);

        if (edad >= 18) {
            System.out.println("Eres una persona adulta");
        } else {
            System.out.println("Eres menor de edad");
        }

        /*
         * Este switch compara la edad con valores exactos.
         * Se conserva como ejercicio, aunque en un sistema real una beca
         * probablemente dependería de promedio, nivel o porcentaje.
         */
        switch (edad) {
            case 8:
                System.out.println("50 % de beca");
                break;
            case 10:
                System.out.println("100 % de beca");
                break;
            default:
                System.out.println("No tienes beca por este criterio");
                break;
        }

        teclado.close();
    }
}
```

> [!note] Entrada inválida
> `Integer.parseInt` y `Double.parseDouble` lanzan `NumberFormatException` si el texto no representa un número válido. El manejo de excepciones se estudiará más adelante.

---

# 32. Versión equivalente con `IO.readln` en Java 25

```java
public class EntradaConIO {

    public static void main(String[] args) {
        String nombre = IO.readln("¿Cuál es tu nombre? ");
        int edad = Integer.parseInt(IO.readln("¿Cuántos años tienes? "));
        double calificacion = Double.parseDouble(
                IO.readln("¿Qué calificación tienes? ")
        );

        String resultado = calificacion >= 6.0
                ? "Aprobado"
                : "Reprobado";

        IO.println("Hola, " + nombre);
        IO.println("Edad: " + edad);
        IO.println("Resultado: " + resultado);
    }
}
```

---

# 33. Código corregido: ciclos

```java
import java.util.Scanner;

public class Ciclos {

    public static void main(String[] args) {
        System.out.println("Ciclos");

        // while: imprime los números del 1 al 10.
        int numeroDeVuelta = 1;

        while (numeroDeVuelta <= 10) {
            System.out.println("Vuelta: " + numeroDeVuelta);
            numeroDeVuelta++;
        }

        Scanner teclado = new Scanner(System.in);

        // Scanner no tiene nextChar().
        // next() obtiene texto y charAt(0) extrae el primer carácter.
        char inicialIngresada = '-';
        char inicialEsperada = 'H';

        while (inicialIngresada != inicialEsperada) {
            System.out.print("¿Con qué letra comienza mi nombre? ");
            inicialIngresada = teclado.next().charAt(0);
        }

        System.out.println("¡Respuesta correcta!");

        /*
         * Tabla de multiplicar de un número proporcionado por el usuario.
         */
        System.out.print("Ingresa el número para la tabla: ");
        int numeroIngresado = teclado.nextInt();

        int contador = 1;

        while (contador <= 10) {
            int resultado = numeroIngresado * contador;

            System.out.println(
                    numeroIngresado + " x " + contador + " = " + resultado
            );

            contador++;
        }

        // Imprime del 1 al 10. Con i < 10 solamente llegaría al 9.
        for (int i = 1; i <= 10; i++) {
            System.out.println(i);
        }

        teclado.close();
    }
}
```

> [!warning]
> En un proyecto real, cada clase pública debe guardarse en su propio archivo: `EntradaDeDatos.java`, `Operadores.java`, `Ciclos.java` y `Subrutinas.java`.

---

# 34. Ejemplo integrado de la clase

```java
import java.util.Scanner;

public class EvaluacionEstudiante {

    public static void main(String[] args) {
        Scanner teclado = new Scanner(System.in);

        System.out.print("Nombre: ");
        String nombre = teclado.nextLine();

        System.out.print("Edad: ");
        int edad = Integer.parseInt(teclado.nextLine());

        System.out.print("Calificación: ");
        double calificacion = Double.parseDouble(teclado.nextLine());

        String resultado = obtenerResultado(calificacion);

        System.out.println("\n--- Resultado ---");
        System.out.println("Estudiante: " + nombre);
        System.out.println("Edad: " + edad);
        System.out.println("Estado: " + resultado);

        imprimirCuentaRegresiva(3);

        teclado.close();
    }

    public static String obtenerResultado(double calificacion) {
        if (calificacion >= 6.0) {
            return "Aprobado";
        }

        return "Reprobado";
    }

    public static void imprimirCuentaRegresiva(int inicio) {
        for (int numero = inicio; numero >= 1; numero--) {
            System.out.println(numero);
        }

        System.out.println("Fin");
    }
}
```

---

# 35. Errores y correcciones importantes

| Idea original | Corrección o precisión |
|---|---|
| Todo lo que empieza con mayúscula es clase | Es una convención útil, pero también puede ser interfaz, enum o record |
| `var` permite no tener tipo | El tipo existe y el compilador lo infiere; no puede cambiar después |
| Toda sentencia no regresa valor | Hay expresiones usadas como sentencias; conviene distinguir expresión, sentencia y bloque |
| El casting de decimal a entero redondea | Elimina la parte fraccionaria; para redondear se usa `Math.round` |
| `float` a `double` mejora el valor | Solo conserva con más precisión la aproximación que ya tenía el `float` |
| `&` y `|` son iguales que `&&` y `||` | Con booleanos, los primeros evalúan ambos lados; los segundos usan cortocircuito |
| `nextChar()` existe | Se usa `next().charAt(0)` |
| Se pueden usar dos `Scanner` sobre `System.in` | Debe preferirse un solo `Scanner` |
| `for (i = 1; i < 10; i++)` llega a 10 | Llega a 9; para incluir 10 se usa `i <= 10` |
| `calificacion > 5` es siempre la regla | En un ejemplo con escala 0–10 normalmente se expresa `>= 6.0`; la regla real depende del curso |
| `RSAOtherPrimeInfo` era necesario | Era una importación no utilizada y debe eliminarse |

---

# 36. Resumen rápido

> [!summary] Puntos principales
> - La ejecución tradicional comienza en `main`.
> - `String` es una clase, no un primitivo.
> - Los nombres de clases suelen comenzar con mayúscula por convención.
> - `var` infiere el tipo durante la compilación y requiere un inicializador.
> - Los literales decimales son `double` por defecto; `F` crea un `float`.
> - La promoción es automática; el casting es explícito.
> - `byte`, `short` y `char` suelen promocionarse a `int` en operaciones.
> - Un casting de punto flotante a entero trunca, no redondea.
> - `float` y `double` almacenan aproximaciones binarias IEEE 754.
> - Las asignaciones son expresiones y producen el valor asignado.
> - `&&` y `||` utilizan cortocircuito; `&` y `|` siempre evalúan ambos booleanos.
> - `&`, `|`, `^`, `~`, `<<`, `>>` y `>>>` también operan a nivel de bit.
> - `Scanner` permite leer entrada y no tiene `nextChar()`.
> - Java 25 ofrece `IO.readln()` para lectura sencilla de líneas.
> - `if`, `switch`, `while`, `do-while` y `for` controlan el flujo.
> - `while` puede ejecutarse cero veces; `do-while`, al menos una.
> - En Java, las rutinas asociadas a clases se llaman métodos.
> - Un método `void` no devuelve valor; otros métodos utilizan `return`.

---

# 37. Preguntas de repaso

1. ¿Dónde comienza la ejecución de una aplicación Java tradicional?
2. ¿Por qué `String` no es un tipo primitivo?
3. ¿La mayúscula inicial garantiza que un nombre sea una clase?
4. ¿En qué versión se introdujo la inferencia local con `var`?
5. ¿Por qué `var edad;` no compila?
6. ¿Puede una variable declarada con `var` cambiar de tipo?
7. ¿Qué tipo tiene el literal `13.78`?
8. ¿Qué tipo tiene `13.78F`?
9. ¿Qué es una expresión?
10. ¿Qué es una sentencia?
11. ¿Qué es un bloque?
12. ¿Qué valor produce una asignación?
13. ¿Qué es la promoción numérica?
14. ¿Qué tipo produce `10 + 20.0`?
15. ¿Por qué `byte + byte` produce normalmente `int`?
16. ¿Qué diferencia existe entre promoción y casting?
17. ¿Qué produce `(int) 78.9`?
18. ¿Por qué `float` convertido a `double` puede mostrar más decimales?
19. ¿Cuál es la diferencia entre `(double) 1 / 3` y `(double) (1 / 3)`?
20. ¿Cuál es la diferencia entre `numero++` y `++numero` dentro de una expresión?
21. ¿Qué diferencia existe entre `&&` y `&` con booleanos?
22. ¿Qué diferencia existe entre `||` y `|` con booleanos?
23. ¿Qué hacen `>>` y `>>>` con un número negativo?
24. ¿Cómo se lee un `char` mediante `Scanner`?
25. ¿Por qué puede fallar la combinación de `nextInt()` y `nextLine()`?
26. ¿Qué devuelve `IO.readln()`?
27. ¿Qué ciclo garantiza al menos una ejecución?
28. ¿Qué ciclo es habitual cuando se conoce el número de vueltas?
29. ¿Qué diferencia existe entre parámetro y argumento?
30. ¿Qué significa `void` en un método?

---

# 38. Ejercicios sugeridos

## Ejercicio 1 — Conversión de temperatura

Solicitar grados Celsius y calcular Fahrenheit:

```text
fahrenheit = celsius * 9.0 / 5.0 + 32
```

## Ejercicio 2 — Par o impar

Leer un entero y utilizar `%` para decidir si es par.

## Ejercicio 3 — Mayor de tres números

Leer tres valores y encontrar el mayor mediante `if`.

## Ejercicio 4 — Menú con `switch`

Crear un menú con opciones para sumar, restar, multiplicar y dividir.

## Ejercicio 5 — Tabla de multiplicar

Leer un entero y mostrar su tabla del 1 al 10 con `for`.

## Ejercicio 6 — Validación con `while`

Seguir solicitando una calificación hasta que esté entre 0 y 10.

## Ejercicio 7 — Métodos

Separar un programa en estos métodos:

```java
public static double leerCalificacion(Scanner teclado)
public static boolean estaAprobado(double calificacion)
public static void imprimirResultado(boolean aprobado)
```

---

# 39. Recursos oficiales

- [Especificación del lenguaje Java](https://docs.oracle.com/javase/specs/)
- [Clase `IO` de Java 25](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/IO.html)
- [Inferencia de tipos de variables locales](https://docs.oracle.com/en/java/javase/26/language/local-variable-type-inference.html)
- [Conversiones y promociones](https://docs.oracle.com/javase/specs/jls/se7/html/jls-5.html)
- [Operadores en Java](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/operators.html)
- [Estructuras de control](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/flow.html)
- [Lectura con `Scanner`](https://docs.oracle.com/javase/tutorial/essential/io/scanning.html)

---

## Cambios realizados

Se organizaron y corrigieron los apuntes de la segunda clase; se explicó la inferencia con `var`, la promoción numérica, el casting, las expresiones de asignación y la representación IEEE 754 de `float` y `double`. También se diferenciaron los operadores lógicos de cortocircuito y los operadores de bits, se corrigió el uso de `Scanner`, se documentó `IO.readln` de Java 25, se completaron las estructuras de control y se separaron los ejemplos en clases Java compilables.
