---
tags:
  - diplomado
  - java
  - spring
  - unam
last-reviewed: 2026-11-13
topic: Introducción
---
# Clase 1 — Introducción a Java, variables y tipos de datos

> [!info] Datos del curso
> **Diplomado:** Programación Orientada a Objetos con Java  
> **Institución:** UNAM  
> **Profesor:** Carlos Eligio Ortiz  
> **Correo:** carloseligio@ortizm.com  
> **Modalidad de trabajo:** Principalmente práctica

---

## Evaluación del curso

| Actividad | Porcentaje | Fecha o indicaciones |
|---|---:|---|
| Definición inicial del proyecto | 5 % | Planteamiento inicial del proyecto |
| Entregas de programas | 35 % | Dos entregas entre el **24 de noviembre y el 8 de diciembre** |
| Prácticas en clase | 30 % | Durante las sesiones del **27 de noviembre** y **5 de diciembre**; deben entregarse durante la sesión |
| Proyecto final | 30 % | Definición y desarrollo final del proyecto |
| **Total** | **100 %** | |

> [!warning] Importante
> Confirmar con el profesor las fechas exactas, el formato de entrega, la plataforma y los criterios de evaluación del proyecto final.

---

# 1. Introducción a Java

## ¿Qué es Java?

**Java** es un lenguaje de programación de propósito general, fuertemente tipado y basado principalmente en el paradigma de la **programación orientada a objetos**.

Fue diseñado para crear programas:

- Portables.
- Seguros.
- Robustos.
- Reutilizables.
- Multiplataforma.
- Capaces de trabajar con múltiples hilos de ejecución.

Aunque Java está fuertemente relacionado con la programación orientada a objetos, también incorpora programación imperativa, genérica, funcional y concurrente. Por ello, actualmente puede considerarse un lenguaje **multiparadigma**.

---

# 2. Historia y origen de Java

Java fue desarrollado durante la década de 1990 en **Sun Microsystems** por un equipo dirigido por **James Gosling**.

El proyecto comenzó aproximadamente en 1991 como parte del **Green Project**, cuyo objetivo era desarrollar software para dispositivos electrónicos de consumo. Inicialmente, el lenguaje recibió el nombre de **Oak**, pero posteriormente fue renombrado como **Java** porque Oak ya estaba registrado.

La presentación pública de Java ocurrió el **23 de mayo de 1995**. La primera versión oficial, **JDK 1.0**, se publicó en enero de 1996.

Java tomó elementos de otros lenguajes:

- De **C** heredó gran parte de su sintaxis.
- De **C++** adoptó conceptos de programación orientada a objetos.
- De **Smalltalk** y **Simula** recibió influencia en su modelo orientado a objetos.
- De **Lisp** tomó como referencia ideas relacionadas con la recolección automática de memoria.

En 2010, **Oracle Corporation** adquirió Sun Microsystems y se convirtió en la principal responsable comercial del desarrollo y mantenimiento de Java.

> [!note] Aclaración histórica
> Java no fue simplemente “liberado en 1994”. Su desarrollo comenzó antes, su presentación pública ocurrió en 1995 y JDK 1.0 apareció en 1996.

---

# 3. Objetivo original de Java

Uno de los objetivos de Java era permitir que un programa pudiera ejecutarse en diferentes computadoras sin recompilarse para cada sistema operativo.

> **Write Once, Run Anywhere — WORA**  
> **Escribir una vez, ejecutar en cualquier lugar.**

Esto es posible porque el código Java se convierte en un código intermedio llamado **bytecode**, ejecutado por una **Java Virtual Machine**.

---

# 4. Importancia de Java

- Sintaxis familiar para desarrolladores de C y C++.
- Evita operaciones de bajo nivel, como la manipulación directa de memoria mediante punteros.
- Administración automática de memoria.
- Multiplataforma.
- Biblioteca estándar extensa.
- Soporte para POO, concurrencia y multihilo.
- Amplio ecosistema empresarial.
- Uso en servidores, aplicaciones de escritorio, servicios web y automatización.
- Ecosistema con tecnologías como Spring, Spring Boot, Jakarta EE, Maven y Gradle.

> [!warning] Sobre la afirmación “Java es gratis”
> Existen implementaciones gratuitas y de código abierto, como **OpenJDK**, pero las condiciones de licencia y soporte pueden variar según la distribución, versión y tipo de uso.

---

# 5. Características principales

## Multiplataforma

El bytecode puede ejecutarse en cualquier sistema con una JVM compatible.

## Orientado a objetos

Java permite modelar programas mediante:

- Clases.
- Objetos.
- Atributos.
- Métodos.
- Interfaces.
- Herencia.
- Encapsulamiento.
- Polimorfismo.
- Abstracción.

## Fuertemente tipado

Toda variable debe tener un tipo conocido por el compilador.

```java
int edad = 34;
double precio = 199.99;
boolean activo = true;
```

## Administración automática de memoria

Java utiliza un **Garbage Collector** para identificar objetos que ya no pueden utilizarse y recuperar la memoria que ocupaban.

> [!note]
> El Garbage Collector no sustituye el cierre apropiado de archivos, conexiones de red o conexiones con bases de datos.

## Multihilo

Un **hilo** es una secuencia de instrucciones que puede ejecutarse dentro de un proceso. Java permite atender varias solicitudes, ejecutar procesos en segundo plano y dividir tareas.

> [!note]
> Que Java sea multihilo no significa que todos los programas ejecuten varias tareas automáticamente. El programador debe diseñar y coordinar los hilos.

---

# 6. Paradigma orientado a objetos

La **programación orientada a objetos** organiza los programas mediante objetos.

Un objeto reúne:

- **Estado:** datos almacenados.
- **Comportamiento:** operaciones que puede realizar.
- **Identidad:** aquello que lo distingue de otros objetos.

```java
public class Automovil {
    String marca;
    String modelo;
    int velocidad;

    void acelerar() {
        velocidad++;
    }
}
```

La clase es el modelo o plantilla. El objeto es una instancia concreta:

```java
Automovil miAuto = new Automovil();
miAuto.marca = "Toyota";
miAuto.modelo = "Corolla";
miAuto.acelerar();
```

---

# 7. Ediciones y plataformas relacionadas

## Java SE

**Java Platform, Standard Edition** es la plataforma base. Incluye el lenguaje, la JVM, herramientas del JDK y bibliotecas para colecciones, archivos, redes, concurrencia, fechas y bases de datos mediante JDBC.

## Jakarta EE

Anteriormente se conocía como **J2EE** y **Java EE**. Actualmente se llama **Jakarta EE** y define especificaciones para aplicaciones empresariales, web, distribuidas y orientadas a servicios.

## Java ME

Diseñada para dispositivos con recursos limitados y sistemas embebidos.

## JavaFX

Plataforma para aplicaciones gráficas de escritorio. Permite crear ventanas, formularios, tablas, gráficas, animaciones y controles visuales.

---

# 8. Versiones de Java

Desde 2017, Java sigue un ciclo regular de lanzamientos de aproximadamente **seis meses**, normalmente en marzo y septiembre.

## Versiones LTS

Las versiones **Long-Term Support** reciben soporte durante periodos más amplios. Entre ellas están:

- Java 8.
- Java 11.
- Java 17.
- Java 21.
- Java 25.

Para consultar la versión instalada:

```bash
java -version
javac -version
```

---

# 9. JDK, JRE y JVM

## JVM — Java Virtual Machine

Ejecuta el bytecode, carga clases, verifica instrucciones, administra memoria, ejecuta el Garbage Collector y realiza optimizaciones.

## JRE — Java Runtime Environment

Representa el ambiente necesario para ejecutar aplicaciones ya compiladas. Tradicionalmente incluía la JVM y las bibliotecas de ejecución.

> [!note]
> En Java moderno no siempre se descarga un JRE independiente. Es común instalar un JDK completo o crear una imagen mediante `jlink`.

## JDK — Java Development Kit

Incluye las herramientas para desarrollar programas:

- `javac`: compilador.
- `java`: ejecutor.
- `jar`: empaquetador.
- `javadoc`: documentación.
- `jshell`: intérprete interactivo.

| Componente | Función | ¿Compila? | ¿Ejecuta? |
|---|---|---:|---:|
| JVM | Ejecuta bytecode | No | Sí |
| JRE | Ambiente de ejecución | No | Sí |
| JDK | Herramientas de desarrollo | Sí | Sí |

---

# 10. Compilación y ejecución

```text
HolaMundo.java --javac--> HolaMundo.class --JVM--> Resultado
```

Compilar:

```bash
javac HolaMundo.java
```

Ejecutar:

```bash
java HolaMundo
```

La JVM puede interpretar instrucciones y utilizar compilación **JIT**, o **Just-In-Time**, para transformar secciones utilizadas frecuentemente en código máquina nativo.

---

# 11. Primer programa: Hola Mundo

```java
/*
 * La clase pública debe coincidir con el nombre del archivo.
 * Este archivo debe llamarse HolaMundo.java.
 */
public class HolaMundo {

    /*
     * public: la JVM puede acceder al método.
     * static: no es necesario crear un objeto.
     * void: no devuelve un valor.
     * String[] args: recibe argumentos de línea de comandos.
     */
    public static void main(String[] args) {
        System.out.println("¡Hola, mundo!");
    }
}
```

Java distingue entre mayúsculas y minúsculas, por lo que `HolaMundo`, `holamundo` y `Holamundo` son identificadores diferentes.

---

# 12. Métodos básicos de salida

```java
System.out.println("Texto con salto de línea");
System.out.print("Texto sin salto de línea");
System.out.printf("Nombre: %s | Edad: %d%n", "Héctor", 34);
```

| Especificador | Uso |
|---|---|
| `%s` | Cadena |
| `%d` | Entero decimal |
| `%f` | Punto flotante |
| `%.2f` | Decimal con dos posiciones |
| `%c` | Carácter |
| `%b` | Booleano |
| `%n` | Salto de línea |

---

# 13. Análisis del primer ejemplo

```java
public class HolaMundo {
    public static void main(String[] args) {
        System.out.println("Hola Mundo!");
        System.out.println(2026);
        System.out.println(2026 / 11 / 13);
        System.out.println("2026/11/13");
    }
}
```

Salida:

```text
Hola Mundo!
2026
14
2026/11/13
```

`2026 / 11 / 13` se evalúa de izquierda a derecha usando división entera:

```text
2026 / 11 = 184
184 / 13 = 14
```

Para obtener decimales:

```java
System.out.println(2026.0 / 11 / 13);
```

Para representar fechas resulta preferible utilizar `LocalDate`:

```java
import java.time.LocalDate;

public class EjemploFecha {
    public static void main(String[] args) {
        LocalDate fecha = LocalDate.of(2026, 11, 13);
        System.out.println(fecha);
    }
}
```

---

# 14. Variables

Una **variable** es un identificador asociado con un espacio de almacenamiento cuyo contenido puede cambiar.

Toda variable tiene:

- Nombre.
- Tipo.
- Valor.
- Ámbito.
- Tiempo de vida.

Sintaxis:

```java
tipo nombreVariable = valorInicial;
```

Ejemplo:

```java
int numero = 10;
```

- `int`: tipo.
- `numero`: identificador.
- `10`: valor inicial.
- `=`: operador de asignación.

Declaración, inicialización, uso y reasignación:

```java
int numero;
numero = 10;
System.out.println(numero);
numero = 20;
```

---

# 15. Variables locales y valores predeterminados

Las variables locales deben inicializarse antes de utilizarse.

```java
int numero;
// System.out.println(numero); // Error
numero = 10;
System.out.println(numero);
```

Los atributos sí reciben valores predeterminados:

| Tipo | Valor predeterminado |
|---|---|
| `byte`, `short`, `int`, `long` | `0` |
| `float`, `double` | `0.0` |
| `char` | `'\u0000'` |
| `boolean` | `false` |
| Referencias | `null` |

---

# 16. Identificadores

Un identificador puede representar clases, variables, atributos, métodos, constantes, paquetes y parámetros.

Reglas:

- Puede comenzar con letra, `_` o `$`.
- Después del primer carácter puede contener números.
- No puede contener espacios.
- No puede ser una palabra reservada.
- Distingue mayúsculas y minúsculas.

Convenciones:

```java
public class CuentaBancaria { } // PascalCase
int numeroDeEmpleados;          // camelCase
final double IVA = 0.16;        // MAYÚSCULAS_CON_GUION_BAJO
```

---

# 17. Tipos de datos primitivos

Java tiene exactamente ocho tipos primitivos:

```text
boolean, byte, short, int, long, float, double, char
```

> [!warning]
> `String` no es primitivo; es una clase.

| Tipo | Categoría | Tamaño | Valores aproximados |
|---|---|---:|---|
| `boolean` | Lógico | Depende de JVM | `true` o `false` |
| `byte` | Entero | 8 bits | -128 a 127 |
| `short` | Entero | 16 bits | -32,768 a 32,767 |
| `int` | Entero | 32 bits | -2,147,483,648 a 2,147,483,647 |
| `long` | Entero | 64 bits | ±9.22 × 10¹⁸ aproximadamente |
| `float` | Real | 32 bits | 6 a 7 dígitos de precisión |
| `double` | Real | 64 bits | 15 a 16 dígitos de precisión |
| `char` | UTF-16 | 16 bits | `\u0000` a `\uFFFF` |

---

# 18. Ejemplos por tipo

## `boolean`

```java
boolean asistio = true;
boolean aprobo = false;
```

## Enteros

```java
byte edad = 99;
short cantidadDeAsientos = 200;
int numero = 50_000;
long poblacion = 8_000_000_000L;
```

Los teléfonos deben tratarse como texto:

```java
String telefono = "+52 55 1278 3255";
```

## Punto flotante

```java
float temperaturaFloat = 55.5F;
double temperaturaDouble = 55.5;
```

`float` y `double` no representan exactamente todos los decimales. Para dinero suele utilizarse `BigDecimal`:

```java
import java.math.BigDecimal;

BigDecimal precio1 = new BigDecimal("0.1");
BigDecimal precio2 = new BigDecimal("0.2");
BigDecimal total = precio1.add(precio2);
```

## `char`

```java
char inicial = 'a';
System.out.println(inicial + 1);          // 98
System.out.println((char) (inicial + 1)); // b
```

`'a'` tiene valor decimal 97. Al sumarle 1, la expresión produce un `int` con valor 98.

```java
char caracter = 12353;
System.out.println(caracter); // ぁ
```

---

# 19. `String` no es primitivo

```java
String nombre = "Héctor";
String mensaje = "Bienvenido al diplomado";
String telefono = "+52 55 1278 3255";
```

Una referencia `String` puede contener `null`:

```java
String nombre = null;
```

---

# 20. Literales

```java
int edad = 34;                       // int
long poblacion = 8_000_000_000L;     // long
float temperatura = 22.5F;           // float
double promedio = 9.7;               // double
char inicial = 'H';                  // char
String nombre = "Héctor";            // String
boolean activo = true;               // boolean
```

Reglas importantes:

- Los enteros son `int` por defecto.
- Los enteros con `L` son `long`.
- Los decimales son `double` por defecto.
- Los decimales con `F` son `float`.
- Comillas simples para `char`.
- Comillas dobles para `String`.

---

# 21. Código de variables corregido y complementado

```java
public class Variables {

    public static void main(String[] args) {

        // boolean solo acepta true o false.
        boolean asistio = true;
        boolean aprobo = false;

        System.out.println("¿Asistió? " + asistio);
        System.out.println("¿Aprobó? " + aprobo);

        // Tipos enteros: byte, short, int y long.
        byte edad = 99;                    // 8 bits: -128 a 127.
        short cantidadDeAsientos = 200;    // 16 bits.
        int numero = 50_000;               // 32 bits; entero por defecto.
        long numeroGrande = 500_000L;      // 64 bits; se recomienda L.

        // Un teléfono es un identificador, no una cantidad matemática.
        String telefono = "+52 55 1278 3255";

        System.out.println("Edad: " + edad);
        System.out.println("Cantidad de asientos: " + cantidadDeAsientos);
        System.out.println("Número: " + numero);
        System.out.println("Número grande: " + numeroGrande);
        System.out.println("Teléfono: " + telefono);

        // Los literales float requieren F; los decimales son double por defecto.
        float temperaturaFloat = 55.5F;
        double temperaturaDouble = 55.5;

        System.out.println("Temperatura float: " + temperaturaFloat);
        System.out.println("Temperatura double: " + temperaturaDouble);

        // char representa una unidad de código UTF-16.
        char inicial = 'a';
        System.out.println("Inicial: " + inicial);

        // 'a' vale 97; al sumarle 1 se obtiene el int 98.
        System.out.println("Valor numérico: " + (inicial + 1));

        // Casting explícito para obtener el carácter siguiente.
        char siguiente = (char) (inicial + 1);
        System.out.println("Carácter siguiente: " + siguiente);

        // 12353 equivale a Unicode U+3041.
        inicial = 12353;
        System.out.println("Carácter Unicode: " + inicial);
    }
}
```

---

# 22. Importación innecesaria

La línea siguiente debe eliminarse:

```java
import jdk.jshell.spi.ExecutionEnv;
```

No se utiliza, no es necesaria para imprimir texto y pertenece a una API relacionada con la implementación de JShell.

---

# 23. API de Java

Una **API** es un conjunto de clases, métodos e interfaces que permiten utilizar funcionalidades ya desarrolladas.

Ejemplos:

```text
String, System, Math, LocalDate, ArrayList, Scanner, BigDecimal
```

```java
import java.time.LocalDate;

public class FechaActual {
    public static void main(String[] args) {
        LocalDate fechaActual = LocalDate.now();
        System.out.println(fechaActual);
    }
}
```

---

# 24. Errores comunes

- Confundir JDK, JRE y JVM.
- Considerar `String` como primitivo.
- Omitir `L` en un literal `long` grande.
- Omitir `F` en un `float`.
- Usar `long` para teléfonos.
- Esperar decimales en una división entera.
- Creer que `char + 1` devuelve automáticamente otro `char`.
- No hacer coincidir el nombre del archivo con la clase pública.

```java
System.out.println(10 / 4);    // 2
System.out.println(10.0 / 4);  // 2.5
```

---

# 25. Resumen rápido

> [!summary] Puntos principales
> - Java fue desarrollado en Sun Microsystems bajo el liderazgo de James Gosling.
> - Se presentó públicamente en 1995; JDK 1.0 apareció en 1996.
> - Oracle adquirió Sun Microsystems en 2010.
> - Java es de propósito general, fuertemente tipado y principalmente orientado a objetos.
> - El código `.java` se compila a bytecode `.class`.
> - La JVM ejecuta el bytecode.
> - El JDK contiene herramientas para desarrollar, compilar y ejecutar.
> - El JRE representa el entorno tradicional de ejecución.
> - Java utiliza Garbage Collector y permite programación multihilo.
> - Java tiene ocho tipos primitivos.
> - `String` es una clase.
> - Los enteros son `int` por defecto y los decimales son `double`.
> - `long` utiliza `L`; `float` utiliza `F`.
> - `char` usa comillas simples y `String` comillas dobles.
> - La división entre enteros descarta la parte decimal.
> - Java distingue mayúsculas y minúsculas.

---

# 26. Preguntas de repaso

1. ¿Quién dirigió el desarrollo inicial de Java?
2. ¿En qué empresa se desarrolló?
3. ¿Cuál era su nombre original?
4. ¿Qué significa “Write Once, Run Anywhere”?
5. ¿Qué diferencia existe entre JDK, JRE y JVM?
6. ¿Qué archivo genera `javac`?
7. ¿Qué contiene un archivo `.class`?
8. ¿Por qué Java es multiplataforma?
9. ¿Qué función cumple el Garbage Collector?
10. ¿Qué significa que Java sea fuertemente tipado?
11. ¿Cuáles son los ocho tipos primitivos?
12. ¿Por qué `String` no es primitivo?
13. ¿Cuál es el rango de `byte`?
14. ¿Cuál es el rango de `short`?
15. ¿Por qué un literal `long` puede requerir `L`?
16. ¿Por qué un literal `float` necesita `F`?
17. ¿Qué diferencia existe entre `print` y `println`?
18. ¿Qué sucede al dividir dos valores `int`?
19. ¿Por qué `'a' + 1` produce `98`?
20. ¿Qué relación debe existir entre una clase pública y el archivo?

---

# 27. Ejercicio práctico: perfil del estudiante

```java
public class PerfilEstudiante {

    public static void main(String[] args) {

        String nombre = "Héctor García Rosales";
        byte edad = 34;
        boolean inscrito = true;
        double promedio = 9.2;
        char inicialApellido = 'G';
        short numeroMaterias = 1;
        String telefono = "+52 55 0000 0000";
        String diplomado = "Programación Orientada a Objetos con Java";

        System.out.println("=== Perfil del estudiante ===");
        System.out.printf("Nombre: %s%n", nombre);
        System.out.printf("Edad: %d años%n", edad);
        System.out.printf("Inscrito: %b%n", inscrito);
        System.out.printf("Promedio: %.2f%n", promedio);
        System.out.printf("Inicial del apellido: %c%n", inicialApellido);
        System.out.printf("Número de materias: %d%n", numeroMaterias);
        System.out.printf("Teléfono: %s%n", telefono);
        System.out.printf("Diplomado: %s%n", diplomado);
    }
}
```

---

# 28. Recursos oficiales recomendados

- [Especificaciones oficiales de Java SE](https://docs.oracle.com/javase/specs/)
- [Notas oficiales de las versiones del JDK](https://www.oracle.com/java/technologies/javase/jdk-relnotes-index.html)
- [Cambios del lenguaje Java por versión](https://docs.oracle.com/en/java/javase/25/language/java-language-changes-release.html)
- [Hoja de ruta de soporte de Java SE](https://www.oracle.com/java/technologies/java-se-support-roadmap.html)
- [Documentación oficial de Jakarta EE](https://jakarta.ee/)

---


