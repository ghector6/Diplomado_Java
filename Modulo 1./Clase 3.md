---
tags:
  - diplomado
  - java
  - spring
  - unam
---

# Clase 3 — Fundamentos de Java, métodos, recursividad, arreglos y POO

## Temas de la clase

Durante la clase se revisaron los siguientes temas:

- Variables y tipos de datos.
- Entrada y salida de información.
- Uso de `Scanner`.
- Sentencias y expresiones.
- Operadores.
- Estructuras de control de flujo.
- Ciclos.
- Uso de `switch`.
- Inferencia de tipos con `var`.
- Palabras reservadas.
- Métodos con y sin valor de retorno.
- Sobrecarga de métodos.
- Parámetros variables con `varargs`.
- Recursividad.
- Arreglos.
- Introducción a la programación orientada a objetos.
- Clases, objetos, instancias y referencias.

---

# 1. Variables

Una **variable** es un espacio identificado dentro de la memoria que permite almacenar un valor durante la ejecución del programa.

En Java, toda variable tiene:

- Un **tipo de dato**.
- Un **identificador o nombre**.
- Un **valor**.

```java
int edad = 25;
double precio = 99.50;
boolean activo = true;
String nombre = "Héctor";
```

En la siguiente declaración:

```java
int edad = 25;
```

- `int` es el tipo de dato.
- `edad` es el identificador.
- `=` es el operador de asignación.
- `25` es un literal entero y el valor asignado.

## Tipado estático

Java es un lenguaje de **tipado estático**. Esto significa que el tipo de una variable se determina durante la compilación y no puede cambiar posteriormente.

```java
int dato = 10;
dato = 20;
```

Esto es válido porque `20` también es un `int`.

Lo siguiente no es válido:

```java
int dato = 10;
dato = "Hola";
```

La variable `dato` fue declarada como `int`, por lo que no puede almacenar un `String`.

---

# 2. Inferencia de tipos con `var`

`var` permite que el compilador determine el tipo de una variable local a partir del valor con el que se inicializa.

```java
var edad = 25;
var precio = 99.50;
var nombre = "Héctor";
```

El compilador interpreta las declaraciones anteriores de esta manera:

```java
int edad = 25;
double precio = 99.50;
String nombre = "Héctor";
```

## Reglas importantes

- `var` se utiliza con variables locales.
- La variable debe inicializarse en la misma declaración.
- El tipo se determina durante la compilación.
- El tipo inferido no puede cambiar.
- Java continúa siendo un lenguaje de tipado estático.

Esto no es válido:

```java
var resultado;
```

El compilador no puede determinar el tipo porque no existe un valor inicial.

Tampoco es válido:

```java
var dato = 10;
dato = "Hola";
```

Aunque se utilizó `var`, el compilador determinó que `dato` es de tipo `int`.

> [!important]
> `var` no significa que la variable pueda cambiar de tipo. Solamente permite omitir el tipo cuando el compilador puede inferirlo.

---

# 3. Salida por pantalla

Para mostrar información en la consola se utiliza `System.out`.

## `println()`

Imprime un valor y posteriormente agrega un salto de línea:

```java
System.out.println("Hola, mundo");
System.out.println(25);
```

## `print()`

Imprime sin agregar automáticamente un salto de línea:

```java
System.out.print("Hola ");
System.out.print("Héctor");
```

La salida será:

```text
Hola Héctor
```

## `printf()`

Permite imprimir utilizando un formato:

```java
String nombre = "Héctor";
int edad = 25;

System.out.printf("Nombre: %s, edad: %d%n", nombre, edad);
```

| Método | Función |
|---|---|
| `print()` | Imprime sin agregar un salto de línea |
| `println()` | Imprime y agrega un salto de línea |
| `printf()` | Imprime utilizando un formato |

---

# 4. Entrada de datos con `Scanner`

La clase `Scanner` permite capturar información introducida por el usuario.

```java
import java.util.Scanner;

public class CapturaDatos {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Ingresa tu edad: ");
        int edad = scanner.nextInt();

        System.out.println("Tu edad es: " + edad);

        scanner.close();
    }
}
```

## Métodos comunes de `Scanner`

| Método | Tipo de dato capturado |
|---|---|
| `nextByte()` | `byte` |
| `nextShort()` | `short` |
| `nextInt()` | `int` |
| `nextLong()` | `long` |
| `nextFloat()` | `float` |
| `nextDouble()` | `double` |
| `nextBoolean()` | `boolean` |
| `next()` | Una palabra |
| `nextLine()` | Una línea completa |

## ¿Por qué existen diferentes métodos?

La sobrecarga de métodos se resuelve utilizando:

- El nombre del método.
- El número de parámetros.
- El tipo de los parámetros.
- El orden de los parámetros.

Java no puede diferenciar métodos utilizando únicamente el tipo de retorno.

Por ejemplo, esto no es válido:

```java
public static int siguiente() {
    return 10;
}

public static double siguiente() {
    return 10.5;
}
```

Los dos métodos tienen:

- El mismo nombre.
- La misma cantidad de parámetros.
- Los mismos tipos de parámetros.

Por eso `Scanner` necesita nombres diferentes:

```java
scanner.nextInt();
scanner.nextDouble();
scanner.nextBoolean();
```

---

# 5. Operadores

Los operadores permiten realizar operaciones con valores y variables.

## Operadores aritméticos

| Operador | Operación |
|---|---|
| `+` | Suma |
| `-` | Resta |
| `*` | Multiplicación |
| `/` | División |
| `%` | Módulo o residuo |
| `++` | Incremento |
| `--` | Decremento |

```java
int suma = 10 + 5;
int resta = 10 - 5;
int residuo = 10 % 3;
```

## Operadores relacionales

Los operadores relacionales comparan dos valores y producen un `boolean`.

| Operador | Significado |
|---|---|
| `==` | Igual que |
| `!=` | Diferente de |
| `>` | Mayor que |
| `<` | Menor que |
| `>=` | Mayor o igual que |
| `<=` | Menor o igual que |

```java
boolean mayorDeEdad = edad >= 18;
```

## Operadores lógicos

| Operador | Significado |
|---|---|
| `&&` | AND lógico |
| `||` | OR lógico |
| `!` | Negación lógica |

```java
boolean puedeEntrar = edad >= 18 && tieneIdentificacion;
```

## Operadores de asignación

| Operador | Equivalencia |
|---|---|
| `=` | Asignación |
| `+=` | Suma y asignación |
| `-=` | Resta y asignación |
| `*=` | Multiplicación y asignación |
| `/=` | División y asignación |
| `%=` | Módulo y asignación |

```java
int numero = 10;

numero += 5; // Equivale a numero = numero + 5
```

---

# 6. Sentencias y expresiones

## Expresión

Una **expresión** es una combinación de valores, variables, operadores o llamadas a métodos que produce un resultado.

```java
5 + 3
edad >= 18
numero * 2
factorial(5)
```

Todas las expresiones anteriores producen un valor.

## Sentencia

Una **sentencia** es una instrucción completa que Java puede ejecutar.

Generalmente termina con punto y coma:

```java
int resultado = 5 + 3;
System.out.println(resultado);
saludar();
```

Una llamada a un método `void` puede escribirse como una sentencia:

```java
saludar();
```

Una llamada a un método que devuelve un valor puede utilizarse como parte de una expresión:

```java
int resultado = sumar(5, 3);
```

También puede utilizarse dentro de otra sentencia:

```java
System.out.println(sumar(5, 3));
```

> [!note]
> Una llamada a un método que devuelve un valor también puede escribirse como sentencia si se decide ignorar el resultado.

Por ejemplo:

```java
Math.random();
```

`Math.random()` devuelve un valor, pero en este caso se está ignorando.

---

# 7. Control de flujo

Las estructuras de control permiten decidir:

- Qué instrucciones ejecutar.
- Cuántas veces ejecutarlas.
- En qué orden ejecutarlas.

## Condicional `if`

```java
if (edad >= 18) {
    System.out.println("Es mayor de edad");
} else {
    System.out.println("Es menor de edad");
}
```

## Sentencia `switch`

`switch` permite seleccionar una opción entre varios casos.

```java
int opcion = 2;

switch (opcion) {
    case 1:
        System.out.println("Alta");
        break;
    case 2:
        System.out.println("Consulta");
        break;
    case 3:
        System.out.println("Baja");
        break;
    default:
        System.out.println("Opción no válida");
}
```

En versiones modernas también puede utilizarse como expresión:

```java
String mensaje = switch (opcion) {
    case 1 -> "Alta";
    case 2 -> "Consulta";
    case 3 -> "Baja";
    default -> "Opción no válida";
};
```

En este caso, `switch` produce un valor que se asigna a `mensaje`.

---

# 8. Ciclos

Los ciclos permiten repetir un conjunto de instrucciones.

## Ciclo `for`

Se utiliza comúnmente cuando se conoce la cantidad de iteraciones:

```java
for (int i = 0; i < 5; i++) {
    System.out.println(i);
}
```

## Ciclo `while`

Ejecuta un bloque mientras la condición sea verdadera:

```java
int contador = 0;

while (contador < 5) {
    System.out.println(contador);
    contador++;
}
```

## Ciclo `do-while`

Ejecuta el bloque al menos una vez y después evalúa la condición:

```java
int contador = 0;

do {
    System.out.println(contador);
    contador++;
} while (contador < 5);
```

## Ciclo `for-each`

Se utiliza para recorrer arreglos y colecciones:

```java
int[] numeros = {10, 20, 30};

for (int numero : numeros) {
    System.out.println(numero);
}
```

En cada iteración, `numero` recibe uno de los elementos del arreglo.

---

# 9. Palabras reservadas

Las palabras reservadas tienen un significado especial dentro del lenguaje y no pueden utilizarse libremente como nombres de clases, métodos o variables.

En Java moderno es importante distinguir entre:

- **51 palabras reservadas**.
- **Palabras contextuales**.
- Los literales `true`, `false` y `null`.

## Palabras reservadas

| | | | | |
|---|---|---|---|---|
| `abstract` | `assert` | `boolean` | `break` | `byte` |
| `case` | `catch` | `char` | `class` | `const` |
| `continue` | `default` | `do` | `double` | `else` |
| `enum` | `extends` | `final` | `finally` | `float` |
| `for` | `goto` | `if` | `implements` | `import` |
| `instanceof` | `int` | `interface` | `long` | `native` |
| `new` | `package` | `private` | `protected` | `public` |
| `return` | `short` | `static` | `strictfp` | `super` |
| `switch` | `synchronized` | `this` | `throw` | `throws` |
| `transient` | `try` | `void` | `volatile` | `while` |
| `_` |  |  |  |  |

> [!note]
> `const` y `goto` están reservadas, pero Java no las utiliza actualmente. El carácter `_` por sí solo tampoco puede utilizarse como identificador.

## Palabras contextuales

Las palabras contextuales tienen un significado especial solamente en determinadas posiciones del código:

| | | |
|---|---|---|
| `exports` | `module` | `non-sealed` |
| `open` | `opens` | `permits` |
| `provides` | `record` | `requires` |
| `sealed` | `to` | `transitive` |
| `uses` | `var` | `when` |
| `with` | `yield` | |

> [!warning] Correcciones
> - La palabra correcta es `exports`, no `expoerts`.
> - La palabra correcta es `provides`, no `provided`.
> - Java diferencia entre mayúsculas y minúsculas, por lo que es `yield`, no `Yield`.
> - `var` aparecía repetida en los apuntes.

`var`, `record`, `yield` y `when`, entre otras, se reconocen según el contexto gramatical en el que aparecen.

## Literales especiales

Los siguientes elementos son literales, no palabras reservadas:

```java
true
false
null
```

- `true` representa el valor booleano verdadero.
- `false` representa el valor booleano falso.
- `null` representa la ausencia de una referencia a un objeto.

Aunque se clasifican como literales, tampoco pueden utilizarse como identificadores.

---

# 10. Métodos

Un **método** es un bloque de código que realiza una tarea específica.

Los métodos permiten:

- Dividir un problema en partes más pequeñas.
- Reutilizar código.
- Evitar instrucciones repetidas.
- Organizar las responsabilidades del programa.
- Facilitar el mantenimiento.

## Métodos `void`

`void` indica que un método no devuelve un valor.

```java
public static void saludar() {
    System.out.println("Hola");
}
```

La llamada puede escribirse como una sentencia:

```java
saludar();
```

Un método `void` puede recibir parámetros:

```java
public static void saludar(String nombre) {
    System.out.println("Hola, " + nombre);
}
```

También puede no recibirlos:

```java
public static void mostrarMenu() {
    System.out.println("1. Registrar");
    System.out.println("2. Consultar");
}
```

> [!important]
> `void` no es una subrutina. Es una palabra reservada que indica que el método no devuelve un valor.

## Métodos que devuelven un valor

Un método puede procesar información y devolver un resultado mediante `return`.

```java
public static int sumar(int a, int b) {
    return a + b;
}
```

En esta declaración:

- `public` es el modificador de acceso.
- `static` indica que el método pertenece a la clase.
- `int` es el tipo de retorno.
- `sumar` es el nombre del método.
- `a` y `b` son parámetros.
- `return` devuelve el resultado.

La llamada produce un valor:

```java
int resultado = sumar(5, 3);
```

También puede utilizarse dentro de otra expresión:

```java
System.out.println(sumar(5, 3));
```

## Funciones y métodos

En programación general, una función es una subrutina que produce un valor.

En Java, las funciones se declaran dentro de clases, por lo que técnicamente se llaman **métodos**.

En Java tenemos:

- Métodos `void`, que no devuelven un valor.
- Métodos con un tipo de retorno, que sí devuelven un valor.

---

# 11. Parámetros y argumentos

Un **parámetro** es una variable declarada en la definición de un método.

```java
public static int cuadrado(int numero) {
    return numero * numero;
}
```

`numero` es un parámetro.

Un **argumento** es el valor enviado durante la llamada:

```java
int resultado = cuadrado(5);
```

`5` es el argumento.

El argumento debe ser compatible con el tipo esperado por el parámetro.

---

# 12. Sobrecarga de métodos

La **sobrecarga**, u *overloading*, consiste en declarar varios métodos con el mismo nombre, pero con diferentes listas de parámetros.

```java
public static int sumar(int a, int b) {
    return a + b;
}

public static double sumar(double a, double b) {
    return a + b;
}
```

Java selecciona el método apropiado de acuerdo con los argumentos:

```java
int resultadoEntero = sumar(5, 3);
double resultadoDecimal = sumar(5.5, 3.2);
```

## Reglas de la sobrecarga

Los métodos sobrecargados:

1. Deben tener el mismo nombre.
2. Deben variar en la cantidad de parámetros, sus tipos o su orden.
3. Pueden tener tipos de retorno diferentes.
4. No pueden diferenciarse solamente por el tipo de retorno.

## Sobrecarga por cantidad

```java
public static int sumar(int a, int b) {
    return a + b;
}

public static int sumar(int a, int b, int c) {
    return a + b + c;
}
```

## Sobrecarga por tipo

```java
public static int sumar(int a, int b) {
    return a + b;
}

public static double sumar(double a, double b) {
    return a + b;
}
```

## Sobrecarga por orden

```java
public static void mostrar(String texto, int numero) {
    System.out.println(texto + numero);
}

public static void mostrar(int numero, String texto) {
    System.out.println(numero + texto);
}
```

## El retorno no es suficiente

Esto no es válido:

```java
public static int obtenerValor() {
    return 10;
}

public static double obtenerValor() {
    return 10.5;
}
```

Java no podría decidir cuál método ejecutar porque ambos tienen el mismo nombre y la misma lista de parámetros.

## `println()` como ejemplo de sobrecarga

`println()` puede recibir distintos tipos:

```java
System.out.println(10);
System.out.println(10.5);
System.out.println(true);
System.out.println("Hola");
System.out.println('A');
```

Esto es posible porque existen diversas versiones sobrecargadas de `println()`.

---

# 13. Parámetros variables: `varargs`

Los parámetros variables permiten que un método reciba cero, uno o varios argumentos del mismo tipo.

Se declaran colocando tres puntos después del tipo:

```java
public static void saludar(String saludo, String... personas) {
    for (String persona : personas) {
        System.out.println(saludo + " " + persona);
    }
}
```

El método puede llamarse con distintas cantidades de argumentos:

```java
saludar("Hola");
saludar("Hola", "Ana");
saludar("Hola", "Ana", "Carlos", "Héctor");
```

## Funcionamiento interno

Dentro del método, el parámetro variable se recibe como un arreglo:

```java
String... personas
```

Se comporta internamente como:

```java
String[] personas
```

Por eso puede recorrerse con `for-each`.

## Reglas de `varargs`

- Los argumentos deben ser compatibles con el mismo tipo.
- Solo puede existir un parámetro `varargs` por método.
- Debe ser el último parámetro.
- Puede combinarse con parámetros normales.
- Puede recibir cero argumentos.

Correcto:

```java
public static void registrar(String grupo, int... calificaciones) {
    // Código
}
```

Incorrecto:

```java
public static void registrar(int... calificaciones, String grupo) {
    // No compila
}
```

No compila porque `varargs` no es el último parámetro.

---

# 14. Recursividad

La **recursividad** ocurre cuando un método se llama a sí mismo para resolver una versión más pequeña del mismo problema.

Todo método recursivo debe tener:

1. Un **caso base**, que detiene la recursividad.
2. Un **caso recursivo**, que vuelve a llamar al método.

Sin un caso base correcto, las llamadas continuarían hasta producir un `StackOverflowError`.

## Ejemplo del factorial

El factorial de un número se define como:

\[
n! = n \times (n-1) \times (n-2) \times \ldots \times 1
\]

Por definición:

\[
0! = 1
\]

Implementación recursiva:

```java
public class Recursividad {

    public static long factorial(int n) {
        if (n < 0) {
            throw new IllegalArgumentException(
                    "El factorial no está definido para números negativos"
            );
        }

        if (n == 0 || n == 1) {
            return 1;
        }

        return n * factorial(n - 1);
    }

    public static void main(String[] args) {
        System.out.println("Recursividad");
        System.out.println("5! = " + factorial(5));
    }
}
```

La salida es:

```text
Recursividad
5! = 120
```

> [!note] Correcciones al ejemplo original
> - Se utiliza `long` porque el factorial de un entero produce valores enteros.
> - Se validan números negativos.
> - El caso base contempla `0` y `1`.
> - No es necesario crear una variable `result`.

---

# 15. Recursividad y pila de ejecución

Sí, el ejemplo del factorial utiliza la **pila de llamadas** o *call stack*.

Cada vez que se llama a un método, Java crea un nuevo **marco de pila**, también conocido como *stack frame*.

Cada marco almacena información como:

- Los parámetros recibidos.
- Las variables locales.
- Los resultados temporales.
- El punto al que debe regresar la ejecución.
- La información necesaria para terminar el método.

## Ejecución de `factorial(5)`

La primera llamada es:

```java
factorial(5)
```

Como `5` no es el caso base, debe calcularse:

```text
5 × factorial(4)
```

Para conocer `factorial(4)`, se crea otra llamada.

Las llamadas se apilan:

```text
factorial(5)
└── factorial(4)
    └── factorial(3)
        └── factorial(2)
            └── factorial(1)
```

Cada llamada queda suspendida esperando el resultado de la siguiente.

Cuando se alcanza el caso base:

```text
factorial(1) = 1
```

Los resultados regresan en orden inverso:

```text
factorial(1) = 1
factorial(2) = 2 × 1   = 2
factorial(3) = 3 × 2   = 6
factorial(4) = 4 × 6   = 24
factorial(5) = 5 × 24  = 120
```

## Contexto de ejecución

Cada llamada tiene su propio contexto de ejecución.

En:

```java
factorial(5)
```

el parámetro `n` vale `5`.

En la siguiente llamada:

```java
factorial(4)
```

existe otro contexto donde `n` vale `4`.

Aunque todas las llamadas ejecutan el mismo método, cada una conserva sus propios parámetros y variables locales.

| Llamada | Valor de `n` | Estado |
|---|---:|---|
| `factorial(5)` | 5 | Espera `factorial(4)` |
| `factorial(4)` | 4 | Espera `factorial(3)` |
| `factorial(3)` | 3 | Espera `factorial(2)` |
| `factorial(2)` | 2 | Espera `factorial(1)` |
| `factorial(1)` | 1 | Devuelve 1 |

> [!important]
> La recursividad puede consumir mucha memoria porque cada llamada pendiente ocupa espacio en la pila.

---

# 16. Ejemplo recursivo de sucesión

En clase se utilizó una estructura parecida a esta:

```java
for (int i = 1; i <= 10; i++) {
    System.out.println("Término_" + i + " = " + termino(i));
}
```

El ciclo `for` no es recursivo. Solamente solicita e imprime los primeros diez términos.

La recursividad se encuentra dentro del método `termino()`.

Por ejemplo, en la sucesión de Fibonacci:

\[
t_n = t_{n-1} + t_{n-2}
\]

```java
public static long termino(int n) {
    if (n == 1 || n == 2) {
        return 1;
    }

    return termino(n - 1) + termino(n - 2);
}
```

Programa completo:

```java
public class Sucesion {

    public static long termino(int n) {
        if (n == 1 || n == 2) {
            return 1;
        }

        return termino(n - 1) + termino(n - 2);
    }

    public static void main(String[] args) {
        for (int i = 1; i <= 10; i++) {
            System.out.println(
                    "Término_" + i + " = " + termino(i)
            );
        }
    }
}
```

> [!warning]
> Esta implementación sirve para entender la recursividad, pero no es eficiente para números grandes porque calcula varias veces los mismos términos.

---

# 17. Arreglos

Un **arreglo** es una colección ordenada y de tamaño fijo que agrupa elementos del mismo tipo bajo un nombre común.

Los arreglos pueden almacenar:

- Datos primitivos.
- Referencias a objetos.
- Otros arreglos.

```java
int[] edades;
double[] precios;
String[] nombres;
Casa[] casas;
int[][] matriz;
```

## Declaración de un arreglo

La forma recomendada es colocar los corchetes junto al tipo:

```java
int[] miArreglo;
```

Java también permite:

```java
int miArreglo[];
```

La primera forma se considera más clara porque muestra que `int[]` es el tipo completo.

---

# 18. Declaración, creación y referencia de un arreglo

## Declaración

```java
int[] asistencias;
```

Aquí se declara una variable capaz de almacenar la referencia de un arreglo de enteros.

Todavía no se ha creado el arreglo.

## Creación y asignación

```java
asistencias = new int[5];
```

`new int[5]` crea un objeto arreglo con espacio para cinco enteros.

La referencia de ese objeto se asigna a `asistencias`.

## Declaración y creación en una línea

```java
int[] asistencias = new int[5];
```

En esta instrucción:

- `int[]` es el tipo.
- `asistencias` es la variable de referencia.
- `new int[5]` crea el objeto arreglo.
- El objeto se crea en el **heap**.
- `asistencias` permite acceder al objeto.

Representación conceptual:

```text
Variable de referencia             Objeto arreglo en el heap

asistencias ─────────────────────> [0][0][0][0][0]
```

> [!important]
> La variable `asistencias` no contiene todos los elementos directamente. Contiene una referencia que permite localizar y utilizar el objeto arreglo.

---

# 19. Índices de los arreglos

Java numera las posiciones comenzando desde cero.

En un arreglo de tamaño cinco:

```java
int[] asistencias = new int[5];
```

Los índices válidos son:

```text
0, 1, 2, 3, 4
```

| Índice | Posición lógica |
|---:|---|
| `0` | Primera |
| `1` | Segunda |
| `2` | Tercera |
| `3` | Cuarta |
| `4` | Quinta |

El índice `5` no existe.

```java
asistencias[5] = 500;
```

La instrucción anterior genera:

```text
ArrayIndexOutOfBoundsException
```

## Propiedad `length`

La cantidad de elementos se consulta con:

```java
asistencias.length
```

Un arreglo debe recorrerse así:

```java
for (int i = 0; i < asistencias.length; i++) {
    System.out.println(asistencias[i]);
}
```

> [!warning]
> Se utiliza `<`, no `<=`, porque `length` es la cantidad de elementos, no el último índice.

Si el tamaño es cinco:

```text
length = 5
último índice = 4
```

---

# 20. Asignación de elementos

Para modificar una posición:

```java
asistencias[1] = 100;
asistencias[4] = 400;
```

El arreglo quedaría conceptualmente así:

```text
Índice:       0    1    2    3    4
Contenido:   [0] [100] [0]  [0] [400]
```

Programa completo:

```java
public class EjemploArreglo {

    public static void main(String[] args) {
        int[] asistencias = new int[5];

        asistencias[1] = 100;
        asistencias[4] = 400;

        for (int i = 0; i < asistencias.length; i++) {
            System.out.println(asistencias[i]);
        }
    }
}
```

Salida:

```text
0
100
0
0
400
```

## Corrección del ciclo original

El ciclo original era:

```java
for (i = 0; i <= 5; i++) {
    System.out.println(asistencias[i]);
}
```

Este ciclo intenta acceder al índice `5`, que no existe.

La forma correcta es:

```java
for (i = 0; i < asistencias.length; i++) {
    System.out.println(asistencias[i]);
}
```

---

# 21. Valores predeterminados de los arreglos

Cuando se crea un arreglo con `new`, Java inicializa automáticamente sus elementos.

| Tipo | Valor predeterminado |
|---|---|
| `byte` | `0` |
| `short` | `0` |
| `int` | `0` |
| `long` | `0L` |
| `float` | `0.0F` |
| `double` | `0.0` |
| `char` | `'\u0000'` |
| `boolean` | `false` |
| Referencias | `null` |

Ejemplo:

```java
boolean[] respuestas = new boolean[3];
String[] nombres = new String[3];
```

Contenido inicial:

```text
respuestas = [false, false, false]
nombres    = [null, null, null]
```

> [!important]
> Esto aplica a los elementos de los arreglos y a los atributos de los objetos. Una variable local normal debe inicializarse antes de utilizarse.

---

# 22. Tamaño fijo de los arreglos

Después de crear un arreglo, su tamaño no puede cambiar.

```java
int[] numeros = new int[5];
```

El objeto creado siempre tendrá cinco posiciones.

Es posible crear otro arreglo y cambiar la referencia:

```java
numeros = new int[10];
```

Sin embargo, no se amplió el arreglo original. Se creó un arreglo diferente y `numeros` ahora apunta al nuevo objeto.

> [!note]
> Es más preciso decir que los arreglos tienen **tamaño fijo**, no que son completamente inmutables. Sus elementos sí pueden modificarse.

Esto es válido:

```java
numeros[0] = 100;
```

---

# 23. Inicialización directa de arreglos

Se puede crear un arreglo proporcionando directamente sus elementos:

```java
int[] numeros = {10, 20, 30, 40, 50};
```

Java determina automáticamente que su tamaño es cinco.

También puede escribirse:

```java
int[] numeros = new int[]{10, 20, 30, 40, 50};
```

---

# 24. Arreglos de arreglos

Java permite almacenar arreglos dentro de otros arreglos:

```java
int[][] matriz = new int[3][4];
```

`matriz` es un arreglo que contiene referencias a otros arreglos de enteros.

Representación lógica:

```text
[0][0][0][0]
[0][0][0][0]
[0][0][0][0]
```

Aunque puede utilizarse como una estructura bidimensional, técnicamente es un **arreglo de arreglos**.

## Arreglos irregulares

Los arreglos internos pueden tener tamaños diferentes:

```java
int[][] datos = new int[3][];

datos[0] = new int[2];
datos[1] = new int[4];
datos[2] = new int[1];
```

Representación:

```text
[0][0]
[0][0][0][0]
[0]
```

Esta estructura se conoce como:

- Arreglo irregular.
- Arreglo escalonado.
- *Jagged array*.

> [!note]
> Los arreglos de arreglos pueden representar información de varias dimensiones desde el punto de vista lógico, pero técnicamente cada nivel sigue siendo un objeto arreglo.

---

# 25. Programación orientada a objetos

La **programación orientada a objetos**, o POO, es un paradigma que organiza un sistema alrededor de objetos, en lugar de estructurarlo solamente alrededor de funciones o procesos.

El diseño comienza identificando:

- Los objetos del problema.
- Los datos que posee cada objeto.
- Las acciones que puede realizar.
- Las relaciones entre los objetos.
- Las responsabilidades de cada clase.

Ejemplos de elementos que pueden modelarse:

- `Libro`
- `Estudiante`
- `Empleado`
- `Casa`
- `Producto`
- `Pedido`
- `Cliente`

Con POO podemos definir nuevos tipos de datos mediante clases.

---

# 26. Objeto

Un **objeto** es una entidad que representa:

- Algo del mundo real.
- Un concepto.
- Una abstracción.
- Un elemento dentro del sistema.

Un objeto tiene tres aspectos principales.

## Identidad

Permite distinguir un objeto de otro, aunque tengan atributos iguales.

## Estado

Está formado por los datos o atributos del objeto.

Una casa podría tener:

- Dirección.
- Color.
- Número de habitaciones.
- Superficie.
- Estado de ocupación.

## Comportamiento

Está formado por las acciones que el objeto puede realizar mediante métodos.

Una casa podría:

- Mostrar su información.
- Abrir una puerta.
- Encender una luz.
- Calcular su superficie.

---

# 27. Clase

Una **clase** es la definición de un nuevo tipo de objeto.

Establece:

- Los atributos que tendrán sus objetos.
- Los métodos que podrán ejecutar.
- La forma de inicializarlos.
- Las reglas que deberán cumplir.
- La manera en que interactuarán.

```java
public class Casa {

    String direccion;
    String color;
    int numeroHabitaciones;

    void mostrarInformacion() {
        System.out.println("Dirección: " + direccion);
        System.out.println("Color: " + color);
        System.out.println("Habitaciones: " + numeroHabitaciones);
    }
}
```

La clase `Casa` define la estructura y el comportamiento de los objetos de tipo `Casa`.

> [!important]
> Una clase no es un objeto concreto. Es una plantilla, definición o plano con el que se crean objetos.

---

# 28. Instancia e instanciación

Una **instancia** es un objeto concreto creado a partir de una clase.

El proceso de crear el objeto se llama **instanciación**.

```java
Casa miCasa = new Casa();
```

| Fragmento | Significado |
|---|---|
| `Casa` | Tipo de la variable |
| `miCasa` | Variable de referencia |
| `new` | Operador que crea el objeto |
| `Casa()` | Llamada al constructor |
| `=` | Asigna la referencia |

Representación conceptual:

```text
Variable de referencia             Objeto creado en el heap

miCasa ──────────────────────────> Casa
                                  direccion = null
                                  color = null
                                  numeroHabitaciones = 0
```

## Declaración y creación por separado

Primero se puede declarar la referencia:

```java
Casa miCasa;
```

En este momento no se ha creado ningún objeto.

Después se crea y asigna el objeto:

```java
miCasa = new Casa();
```

También puede realizarse en una sola instrucción:

```java
Casa miCasa = new Casa();
```

> [!important]
> `miCasa` no es directamente el objeto. Es una variable de referencia que permite localizar y utilizar el objeto alojado en el heap.

---

# 29. Uso del objeto

Una vez creado, se puede acceder a sus atributos y métodos mediante el operador punto:

```java
Casa miCasa = new Casa();

miCasa.direccion = "Ciudad de México";
miCasa.color = "Azul";
miCasa.numeroHabitaciones = 3;

miCasa.mostrarInformacion();
```

Aquí:

1. `Casa` define el tipo.
2. `new Casa()` crea el objeto.
3. `miCasa` guarda la referencia.
4. Los atributos representan su estado.
5. `mostrarInformacion()` representa un comportamiento.

---

# 30. Compatibilidad de tipos

Una variable solamente puede almacenar una referencia compatible con su tipo.

Esto es válido:

```java
Casa casa = new Casa();
Alumno alumno = new Alumno();
```

Esto no es compatible normalmente:

```java
Casa casa = new Alumno();
```

Solo podría ser válido si `Alumno` fuera una subclase de `Casa`, lo cual no tendría sentido en un modelo normal.

Un ejemplo correcto de compatibilidad mediante herencia sería:

```java
Animal animal = new Perro();
```

Esto es válido si `Perro` hereda de `Animal`.

La regla general es:

> El objeto asignado debe ser del tipo declarado o de un subtipo compatible.

---

# 31. Clase, objeto, instancia y referencia

| Concepto | Definición | Ejemplo |
|---|---|---|
| Clase | Definición de un tipo | `Casa` |
| Objeto | Entidad concreta creada en memoria | Una casa específica |
| Instancia | Objeto creado a partir de una clase | `new Casa()` |
| Referencia | Variable utilizada para acceder al objeto | `miCasa` |
| Instanciación | Proceso de crear el objeto | `new Casa()` |

---

# 32. Reutilización en POO

La programación orientada a objetos permite reutilizar:

- Clases.
- Métodos.
- Comportamientos.
- Componentes.
- Relaciones entre tipos.

Esto no significa que las funciones o métodos dejen de reutilizarse.

La POO agrupa dentro de una misma estructura:

- Los datos.
- Los comportamientos relacionados.
- Las reglas del objeto.

Ejemplo:

```java
public class CuentaBancaria {

    double saldo;

    void depositar(double cantidad) {
        saldo += cantidad;
    }

    boolean retirar(double cantidad) {
        if (cantidad <= saldo) {
            saldo -= cantidad;
            return true;
        }

        return false;
    }
}
```

La clase reúne el estado `saldo` y los comportamientos que lo modifican.

---

# 33. Diferencias importantes

## Método `void` y método con retorno

| Método `void` | Método con retorno |
|---|---|
| No devuelve un valor | Devuelve un valor |
| Puede producir un efecto | Puede utilizarse como expresión |
| Puede usar `return;` sin valor | Debe devolver un valor compatible |
| Ejemplo: `mostrarMenu()` | Ejemplo: `sumar(5, 3)` |

## Parámetro y argumento

| Parámetro | Argumento |
|---|---|
| Se declara en el método | Se proporciona en la llamada |
| Funciona como variable local | Es el valor enviado |
| Ejemplo: `int numero` | Ejemplo: `5` |

## Clase y objeto

| Clase | Objeto |
|---|---|
| Es una definición | Es una instancia concreta |
| Define atributos y métodos | Contiene valores concretos |
| Representa un tipo | Existe en memoria |
| Ejemplo: `Casa` | Ejemplo: `new Casa()` |

## Arreglo y colección

| Arreglo | Colección |
|---|---|
| Tiene tamaño fijo | Generalmente puede cambiar de tamaño |
| Utiliza índices | Depende del tipo de colección |
| Puede contener primitivos | Normalmente contiene objetos |
| Forma parte del lenguaje | Pertenece al Collections Framework |
| Ejemplo: `int[]` | Ejemplo: `ArrayList<Integer>` |

> [!note]
> Las colecciones se revisarán en la siguiente clase correspondiente.

---

# 34. Correcciones importantes

## `void` no es una subrutina

Incorrecto:

> `void` es una subrutina.

Correcto:

> `void` indica que un método no devuelve ningún valor.

## No toda llamada a método es solamente una sentencia

- La llamada a un método `void` se utiliza como sentencia.
- La llamada a un método con retorno produce un valor y puede utilizarse como expresión.
- También se puede ignorar el valor de retorno y usar la llamada como sentencia.

## La sobrecarga no depende del retorno

Incorrecto:

> Dos métodos pueden sobrecargarse cambiando solamente el retorno.

Correcto:

> Deben diferenciarse por la cantidad, el tipo o el orden de sus parámetros.

## Los arreglos no son completamente inmutables

Incorrecto:

> Los arreglos son inmutables.

Correcto:

> Los arreglos tienen tamaño fijo, pero sus elementos pueden modificarse.

## Declarar no es lo mismo que crear

```java
Casa miCasa;
```

Esta instrucción solo declara una referencia.

```java
miCasa = new Casa();
```

Esta instrucción crea el objeto y asigna su referencia.

## Forma correcta de recorrer un arreglo

Incorrecto:

```java
for (int i = 0; i <= asistencias.length; i++) {
    System.out.println(asistencias[i]);
}
```

Correcto:

```java
for (int i = 0; i < asistencias.length; i++) {
    System.out.println(asistencias[i]);
}
```

## Forma correcta del `for-each`

Incorrecto:

```java
for (persona : personas) {
    System.out.println(persona);
}
```

Correcto:

```java
for (String persona : personas) {
    System.out.println(persona);
}
```

---

# 35. Resumen rápido

> [!summary]
> Una variable almacena un valor o una referencia y tiene un tipo determinado. `var` permite que el compilador infiera el tipo de una variable local, pero no convierte a Java en un lenguaje de tipado dinámico.
>
> Una expresión produce un valor, mientras que una sentencia representa una instrucción completa. Los métodos `void` no devuelven valores y los métodos que tienen un tipo de retorno utilizan `return`.
>
> La sobrecarga permite declarar métodos con el mismo nombre y diferentes parámetros. El tipo de retorno no puede utilizarse por sí solo para sobrecargar un método. `println()` es un ejemplo de un método sobrecargado.
>
> `varargs` permite que un método reciba cero, uno o varios argumentos compatibles con un mismo tipo. Internamente, los argumentos se reciben como un arreglo.
>
> La recursividad ocurre cuando un método se llama a sí mismo. Cada llamada genera un nuevo marco en la pila. El caso base detiene la recursión y permite que las llamadas regresen en orden inverso.
>
> Un arreglo agrupa elementos del mismo tipo. Es un objeto, utiliza índices que comienzan en cero y tiene un tamaño fijo. Sin embargo, sus elementos sí pueden modificarse.
>
> La POO organiza los sistemas alrededor de objetos. Una clase define un tipo, mientras que un objeto es una instancia concreta. La variable de referencia permite acceder al objeto creado en el heap.

---

# 36. Preguntas de repaso

1. ¿Qué es una variable?
2. ¿Qué significa que Java tenga tipado estático?
3. ¿Qué hace `var`?
4. ¿Puede una variable declarada con `var` cambiar de tipo?
5. ¿Cuál es la diferencia entre `next()` y `nextLine()`?
6. ¿Qué es una sentencia?
7. ¿Qué es una expresión?
8. ¿Qué diferencia existe entre un método `void` y un método con retorno?
9. ¿Para qué se utiliza `return`?
10. ¿Cuál es la diferencia entre un parámetro y un argumento?
11. ¿Qué es la sobrecarga?
12. ¿Se puede sobrecargar un método cambiando solamente el retorno?
13. ¿Por qué `println()` está sobrecargado?
14. ¿Por qué `Scanner` tiene métodos como `nextInt()` y `nextDouble()`?
15. ¿Qué es `varargs`?
16. ¿Cómo recibe internamente Java los argumentos de un `varargs`?
17. ¿Qué es la recursividad?
18. ¿Cuál es la función del caso base?
19. ¿Qué es un marco de pila?
20. ¿Cómo se ejecuta `factorial(5)`?
21. ¿Qué sucede si la recursión no alcanza el caso base?
22. ¿Qué es un arreglo?
23. ¿En qué índice comienza un arreglo?
24. ¿Cuál es el último índice de un arreglo de tamaño cinco?
25. ¿Cuál es la diferencia entre `length` y el último índice?
26. ¿Cuáles son los valores predeterminados de un arreglo?
27. ¿Puede cambiarse el tamaño de un arreglo?
28. ¿Pueden modificarse sus elementos?
29. ¿Qué es un arreglo irregular?
30. ¿Qué es la programación orientada a objetos?
31. ¿Qué es una clase?
32. ¿Qué es un objeto?
33. ¿Qué es una instancia?
34. ¿Qué es una referencia?
35. ¿Qué ocurre cuando se ejecuta `new Casa()`?
36. ¿Cuál es la diferencia entre el stack y el heap?
37. ¿Cuál es la diferencia entre declarar una referencia y crear un objeto?

---

# 37. Pendientes

- [ ] Realizar los ejercicios de arreglos compartidos por el profesor.
- [ ] Practicar el recorrido de arreglos con `for`.
- [ ] Practicar el recorrido de arreglos con `for-each`.
- [ ] Repasar los valores predeterminados de los arreglos.
- [ ] Practicar métodos `void`.
- [ ] Practicar métodos que devuelvan valores.
- [ ] Crear métodos sobrecargados para distintos tipos.
- [ ] Crear un método con `varargs`.
- [ ] Dibujar la pila de ejecución de `factorial(5)`.
- [ ] Revisar el ejemplo recursivo de la sucesión.
- [ ] Practicar la creación de clases.
- [ ] Distinguir entre clase, objeto, instancia y referencia.
- [ ] Prepararse para el tema de colecciones.

**Cambios principales:** corregí la clasificación de palabras reservadas, contextuales y literales; aclaré las diferencias entre una sentencia y una expresión; corregí las reglas de sobrecarga; expliqué cómo funciona la recursividad en la pila; corregí el recorrido de arreglos y desarrollé la relación entre clase, objeto, instancia, referencia, stack y heap.
