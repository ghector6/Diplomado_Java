---
tags:
  - diplomado
  - java
  - spring
  - unam
---

# Clase 6 — Clases abstractas, interfaces, `static`, `final` y excepciones

> [!abstract] Introducción
> Los conceptos principales de los apuntes son correctos, pero todavía existen algunas imprecisiones técnicas y errores en el código. A continuación se presentan las correcciones necesarias sobre clases abstractas, interfaces, miembros `static`, herencia y manejo de excepciones.

---

# Clases y métodos abstractos

## Clase abstracta

Una **clase abstracta** es una clase que no puede instanciarse directamente.

```java
public abstract class Usuario {
}
```

Por lo tanto, esto no es válido:

```java
Usuario usuario = new Usuario();
```

Sin embargo, una clase abstracta sí puede:

- Tener atributos.
- Tener constructores.
- Tener métodos normales.
- Tener métodos abstractos.
- Implementar interfaces.
- Servir como tipo de referencia.
- Servir como tipo para un arreglo.
- Tener clases hijas.

Por ejemplo:

```java
Cliente cliente = new Cliente();
Conductor conductor = new Conductor();

Usuario[] usuarios = new Usuario[3];

usuarios[0] = cliente;
usuarios[1] = conductor;
```

Esto funciona porque `Cliente` y `Conductor` son clases hijas de `Usuario`.

> [!important]
> `new Usuario[3]` no crea tres objetos de tipo `Usuario`.
>
> Solamente crea un arreglo con tres espacios capaces de guardar referencias compatibles con `Usuario`. Inicialmente, los tres espacios contienen `null`.

---

## Método abstracto

Un **método abstracto** declara el comportamiento que las clases hijas deberán completar, pero no define un cuerpo.

```java
public abstract boolean altaEnBDD();
```

Una clase concreta que herede de `Usuario` deberá implementar el método:

```java
@Override
public boolean altaEnBDD() {
    return true;
}
```

Si una clase contiene al menos un método abstracto, también debe declararse como abstracta:

```java
public abstract class Usuario {

    public abstract boolean altaEnBDD();
}
```

---

## La implementación debe tener parámetros compatibles

Si la clase padre declara:

```java
public abstract boolean altaEnBDD();
```

la implementación correcta es:

```java
@Override
public boolean altaEnBDD() {
    return true;
}
```

Esto no lo implementa:

```java
public boolean altaEnBDD(String cadenaDeConexion) {
    return true;
}
```

El segundo método es una **sobrecarga**, porque recibe un parámetro diferente.

Para sobrescribir un método deben coincidir:

- El nombre del método.
- La cantidad de parámetros.
- Los tipos de los parámetros.
- El orden de los parámetros.
- Un tipo de retorno compatible.

Los nombres de los parámetros sí pueden cambiar.

```java
public abstract void registrar(String conexion);
```

Puede implementarse como:

```java
@Override
public void registrar(String cadenaDeConexion) {
}
```

`conexion` y `cadenaDeConexion` pueden tener nombres diferentes porque el nombre del parámetro no forma parte de la firma.

> [!note]
> En Java, el tipo de retorno tampoco forma parte de la firma utilizada para distinguir métodos sobrecargados. No se puede sobrecargar un método cambiando únicamente su tipo de retorno.

---

# Clases anónimas

El siguiente código es válido:

```java
Usuario usuario = new Usuario() {

    @Override
    public boolean altaEnBDD() {
        return false;
    }

    @Override
    public boolean create() {
        return false;
    }

    @Override
    public void read() {
    }

    @Override
    public boolean update() {
        return false;
    }

    @Override
    public boolean delete() {
        return false;
    }
};
```

Esto no significa que se esté instanciando directamente la clase abstracta `Usuario`.

Java crea una **clase anónima concreta** que hereda de `Usuario`, implementa los métodos pendientes y después crea un objeto de esa clase anónima.

Si falta la implementación de alguno de los métodos abstractos pendientes, el código no compila.

---

# Corrección sobre los constructores

En los apuntes aparece una idea similar a:

```java
// Los constructores son públicos void y se llaman como la clase
```

Esto es incorrecto.

Un constructor:

- Tiene el mismo nombre que la clase.
- No declara ningún tipo de retorno.
- No utiliza `void`.

Constructor correcto:

```java
public Usuario() {
}
```

Esto no es un constructor:

```java
public void Usuario() {
}
```

El código anterior es un método normal llamado `Usuario`.

> [!important]
> Un constructor no devuelve un valor, pero eso no significa que lleve `void`. Simplemente no declara ningún tipo de retorno.

---

# Problema con los constructores de `Usuario`

El constructor sin parámetros inicializa todos los atributos:

```java
public Usuario() {
    this.nombre = "";
    this.contrasena = "";
    this.correo = "";
    this.tipoUsuario = 0;
    this.edad = 0;
    this.nombreCompleto = "";
    this.activo = false;
}
```

Pero el segundo constructor únicamente inicializa algunos atributos:

```java
public Usuario(String user) {
    this.setNombre(user);
    this.setContrasena("12345");
    this.setCorreo("gmail.com");
}
```

Cuando se utiliza el segundo constructor, `nombreCompleto` conserva su valor predeterminado, que es `null`.

Por eso este método puede lanzar una `NullPointerException`:

```java
public final String getNombreCompleto() {
    return nombreCompleto.toUpperCase();
}
```

La mejor solución es reutilizar el constructor sin parámetros mediante `this()`:

```java
public Usuario(String user) {
    this();

    this.setNombre(user);
    this.setContrasena("12345");
    this.setCorreo("gmail.com");
}
```

La llamada a `this()` debe ser la primera instrucción del constructor.

---

# Interfaces

Una **interfaz no es una clase abstracta**.

Aunque ambas pueden usarse para trabajar con abstracción, son tipos diferentes dentro de Java.

Una interfaz define principalmente un **contrato de comportamiento**.

```java
public interface ICrud {

    boolean create();

    void read();

    boolean update();

    boolean delete();
}
```

Los métodos abstractos de una interfaz son implícitamente `public abstract`.

Por eso no es obligatorio escribir:

```java
public abstract boolean create();
```

Puede escribirse simplemente:

```java
boolean create();
```

Las interfaces modernas de Java pueden contener:

- Métodos abstractos.
- Métodos `default`.
- Métodos `static`.
- Métodos `private`.
- Constantes.

Las interfaces no pueden tener:

- Constructores.
- Atributos de instancia normales.
- Objetos creados directamente con `new`.

---

# `extends` e `implements`

|Palabra|Uso|
|---|---|
|`extends`|Una clase hereda de otra clase|
|`implements`|Una clase implementa una interfaz|
|`extends` entre interfaces|Una interfaz hereda de otra interfaz|

Ejemplo de herencia entre clases:

```java
public class Cliente extends Usuario {
}
```

Esto significa que `Cliente` es un `Usuario`.

Ejemplo de implementación de una interfaz:

```java
public class Viaje implements ICrud {
}
```

Esto significa que `Viaje` cumple el contrato definido por `ICrud`.

Una clase solamente puede extender una clase:

```java
public class Cliente extends Usuario {
}
```

Pero puede implementar varias interfaces:

```java
public class Cliente implements ICrud, Comparable<Cliente> {
}
```

---

# `Usuario implements ICrud`

Esta declaración es válida:

```java
public abstract class Usuario implements ICrud {
}
```

Como `Usuario` es abstracta, puede dejar sin implementar los métodos de `ICrud`.

La primera clase concreta de la jerarquía deberá implementar todos los métodos pendientes:

```java
public class Cliente extends Usuario {

    @Override
    public boolean altaEnBDD() {
        return true;
    }

    @Override
    public boolean create() {
        return altaEnBDD();
    }

    @Override
    public void read() {
        System.out.println("Leyendo cliente");
    }

    @Override
    public boolean update() {
        return true;
    }

    @Override
    public boolean delete() {
        return true;
    }
}
```

## Corrección importante sobre la redundancia

Implementar `ICrud` en `Usuario` no evita automáticamente que `Cliente` y `Conductor` tengan que escribir los métodos.

Para evitar la repetición, `Usuario` debe proporcionar implementaciones concretas:

```java
public abstract class Usuario implements ICrud {

    @Override
    public void read() {
        System.out.println("Leyendo usuario");
    }

    @Override
    public boolean update() {
        return true;
    }

    @Override
    public boolean delete() {
        return true;
    }
}
```

Ahora `Cliente` y `Conductor` heredan esos métodos y solamente necesitan implementar lo que sea diferente.

La regla correcta es:

```text
Implementar la interfaz en el padre
        +
proporcionar la implementación en el padre
        =
reutilización del comportamiento en los hijos
```

---

# Clase abstracta vs interfaz

## Clase abstracta

Se utiliza cuando existe una relación jerárquica real.

```text
Usuario
├── Cliente
└── Conductor
```

Una clase abstracta puede compartir:

- Atributos.
- Constructores.
- Estado.
- Comportamiento.
- Métodos abstractos.

La pregunta que ayuda a identificarla es:

> ¿Qué es este objeto?

Ejemplos:

- Un `Cliente` es un `Usuario`.
- Un `Conductor` es un `Usuario`.

## Interfaz

Se utiliza para describir una capacidad o contrato que pueden compartir clases de jerarquías distintas.

```text
Usuario ─────┐
             ├── ICrud
Viaje ───────┘
```

`Viaje` no es un `Usuario`, pero ambos pueden realizar operaciones CRUD.

La pregunta que ayuda a identificarla es:

> ¿Qué sabe hacer este objeto?

Ejemplos:

- `Usuario` puede realizar operaciones CRUD.
- `Viaje` puede realizar operaciones CRUD.

---

# El prefijo `I` en las interfaces

Nombrar una interfaz como:

```java
ICrud
```

es una convención, pero no es un requisito de Java.

También podría llamarse:

```java
CrudRepository
```

La biblioteca estándar de Java contiene interfaces sin el prefijo `I`, por ejemplo:

```java
Runnable
Comparable
Serializable
```

Lo importante es mantener una convención consistente en todo el proyecto.

---

# Métodos `default`

Un método `default` es un método de interfaz que ya contiene una implementación.

```java
default boolean ping() {
    return true;
}
```

Las clases que implementen la interfaz heredarán el método:

```java
Viaje viaje = new Viaje();

if (viaje.ping()) {
    viaje.create();
}
```

La clase puede utilizar la implementación predeterminada o sobrescribirla.

```java
@Override
public boolean ping() {
    return false;
}
```

---

# Error lógico en `ping()`

El código original contiene:

```java
default boolean ping() {

    boolean resultado;

    Random random = new Random();

    int tiempoUtilizado = random.nextInt(191) + 10;

    if (tiempoUtilizado <= TIEMPOMAX) {
        resultado = true;
    } else {
        resultado = false;
    }

    return true;
}
```

Aunque se calcula la variable `resultado`, el método siempre devuelve `true`.

La corrección es:

```java
return resultado;
```

El método completo puede escribirse así:

```java
default boolean ping() {

    Random random = new Random();

    int tiempoUtilizado = random.nextInt(191) + 10;

    return tiempoUtilizado <= TIEMPOMAX;
}
```

La expresión:

```java
random.nextInt(191) + 10
```

genera números entre `10` y `200`, incluidos ambos límites.

---

# Atributos de una interfaz

Los atributos declarados dentro de una interfaz son implícitamente:

```java
public static final
```

Por lo tanto:

```java
public static final int TIEMPOMAX = 100;
```

es equivalente a:

```java
int TIEMPOMAX = 100;
```

En ambos casos se trata de una constante:

- `public`: accesible públicamente.
- `static`: pertenece a la interfaz.
- `final`: no puede reasignarse.

Por convención, las constantes se escriben en mayúsculas y separadas con guion bajo:

```java
int TIEMPO_MAXIMO = 100;
```

---

# Significado de `static`

`static` significa que un atributo o método pertenece a la **clase**, no a cada objeto individual.

Ejemplo:

```java
public class Viaje {

    private double precio;

    public static int duracionMaxima = 200;
}
```

Si creamos tres objetos:

```java
Viaje viaje1 = new Viaje();
Viaje viaje2 = new Viaje();
Viaje viaje3 = new Viaje();
```

cada objeto tiene su propio `precio`, pero los tres comparten el mismo campo `duracionMaxima`.

```text
viaje1
└── precio

viaje2
└── precio

viaje3
└── precio

Viaje
└── duracionMaxima
```

Podemos acceder al campo mediante la clase:

```java
System.out.println(Viaje.duracionMaxima);
```

## Regla mental

```text
Sin static → pertenece a cada objeto.
Con static → pertenece a la clase.
```

---

# Corrección de `DURACIONMAXIMA`

En el código aparece:

```java
public static int DURACIONMAXIMA = 200;
```

Ese atributo pertenece a la clase, pero todavía puede modificarse:

```java
Viaje.DURACIONMAXIMA = 500;
```

Si el valor debe representar una constante, debería declararse así:

```java
public static final int DURACION_MAXIMA = 200;
```

|Declaración|Significado|
|---|---|
|`static int`|Un valor compartido que puede cambiar|
|`static final int`|Una constante compartida que no puede reasignarse|

---

# Métodos `static`

Un método `static` pertenece a la clase y puede llamarse sin crear un objeto.

```java
public static String welcome() {
    return "Bienvenido al servicio";
}
```

Se utiliza así:

```java
String mensaje = Viaje.welcome();
```

No es necesario crear:

```java
Viaje viaje = new Viaje();
```

Un método `static`:

- No tiene una referencia implícita `this`.
- No puede acceder directamente a atributos de instancia.
- Puede acceder a otros miembros `static`.
- Puede crear objetos.
- Puede llamar otros métodos estáticos.
- Puede consultar una base de datos si tiene acceso a los recursos necesarios.

Por ejemplo, esto no es válido:

```java
public static String obtenerOrigen() {
    return origen;
}
```

`origen` pertenece a un objeto particular de `Viaje`, pero el método `static` no está asociado con ningún objeto específico.

---

# `static` no significa “información dinámica”

El método:

```java
public static String topViajes() {
    return "Información de los viajes";
}
```

no es `static` porque devuelva información dinámica.

Es `static` porque pertenece a la clase y puede llamarse así:

```java
Viaje.topViajes();
```

La información devuelta puede ser fija o puede obtenerse de una base de datos. Eso no determina si el método debe ser `static`.

La decisión depende de si la operación necesita trabajar con el estado de un objeto específico.

---

# Métodos `static` en interfaces

Una interfaz también puede tener métodos estáticos:

```java
public interface ICrud {

    static boolean probarConexion() {
        return true;
    }
}
```

Estos métodos se llaman mediante el nombre de la interfaz:

```java
ICrud.probarConexion();
```

No se heredan como métodos de instancia:

```java
Viaje viaje = new Viaje();

// No es válido:
viaje.probarConexion();
```

Esto es diferente de un método `default`, que sí se hereda:

```java
viaje.ping();
```

---

# Uso de `final`

## Variable `final`

```java
final int IVA = 16;
```

No puede reasignarse:

```java
IVA = 15; // Error
```

## Método `final`

```java
public final String getNombreCompleto() {
    return nombreCompleto.toUpperCase();
}
```

Las clases hijas pueden utilizar el método, pero no pueden sobrescribirlo.

## Clase `final`

```java
public final class Conductor extends Usuario {
}
```

`Conductor` puede heredar de `Usuario`, pero nadie puede heredar de `Conductor`.

Esto no es válido:

```java
public class ConductorPremium extends Conductor {
}
```

> [!important]
> Declarar una clase como `final` no significa que sus objetos sean inmutables.
>
> Si `Conductor` tiene setters, sus atributos todavía pueden modificarse.

---

# Sobrescritura de `setEdad()` en `Conductor`

El método original es válido:

```java
@Override
public void setEdad(double edad) {

    if (edad >= 25) {
        super.setEdad(edad);
    } else {
        super.setEdad(25);
    }
}
```

Puede simplificarse utilizando `Math.max()`:

```java
@Override
public void setEdad(double edad) {
    super.setEdad(Math.max(edad, 25));
}
```

De esta forma:

- Un `Usuario` tiene una edad mínima de `18`.
- Un `Conductor` tiene una edad mínima de `25`.

---

# `public static void main(String[] args)`

La declaración:

```java
public static void main(String[] args)
```

puede separarse de la siguiente manera:

|Elemento|Significado|
|---|---|
|`public`|La JVM puede acceder al método|
|`static`|Puede ejecutarse sin crear un objeto|
|`void`|No devuelve ningún valor|
|`main`|Es el punto de entrada del programa|
|`String[]`|Es un arreglo de cadenas|
|`args`|Variable que recibe argumentos de línea de comandos|

La JVM puede ejecutar `main()` sin crear primero un objeto de la clase porque el método es `static`.

---

# Corrección de `System.out.println()`

En:

```java
System.out.println("Hola");
```

tenemos:

- `System`: clase.
- `out`: campo `public static final` de `System`.
- `out`: contiene una referencia a un objeto `PrintStream`.
- `println()`: método de instancia de `PrintStream`.

Por lo tanto, `println()` no es un método estático de `System`.

```text
System
  │
  └── out
       │
       ▼
   PrintStream
       │
       └── println()
```

`println()` está sobrecargado para recibir distintos tipos:

```java
System.out.println("Hola");
System.out.println(10);
System.out.println(10.5);
System.out.println(true);
```

---

# Argumentos de línea de comandos

El parámetro `args` contiene los argumentos utilizados al ejecutar el programa.

```java
public static void main(String[] args) {

    for (int i = 0; i < args.length; i++) {
        System.out.println(i + ": " + args[i]);
    }
}
```

Si se ejecuta:

```bash
java Abstractos gg equis de
```

el arreglo contiene:

```text
args[0] = "gg"
args[1] = "equis"
args[2] = "de"
```

Por lo tanto:

```java
args.length
```

vale `3`.

---

# Herencia entre interfaces

Una interfaz puede extender otra interfaz:

```java
public interface ICrudPremium extends ICrud {

    boolean operacionPremium();
}
```

Una clase concreta que implemente `ICrudPremium` deberá cumplir con:

- Los métodos abstractos de `ICrud`.
- Los métodos abstractos de `ICrudPremium`.

---

# Manejo de excepciones

Una **excepción** es un objeto que representa una situación anormal ocurrida durante la ejecución del programa.

Por ejemplo:

```java
int resultado = 100 / 0;
```

produce una:

```text
ArithmeticException
```

El programa también puede producir una `InputMismatchException` si `Scanner.nextInt()` recibe un valor que no puede interpretar como entero.

---

# `try` y `catch`

El código susceptible de producir una excepción se coloca dentro de `try`.

Las excepciones se manejan con uno o varios bloques `catch`.

```java
try {

    numero = sc.nextInt();

    System.out.println(100 / numero);

} catch (InputMismatchException e) {

    System.out.println("Solo se aceptan números enteros");

} catch (ArithmeticException e) {

    System.out.println("No se puede dividir entre cero");
}
```

Cuando ocurre una excepción:

1. Java crea un objeto que describe el problema.
2. Se interrumpe el flujo normal dentro del `try`.
3. Java busca un `catch` compatible.
4. El bloque `catch` maneja la situación.

---

# Jerarquía de excepciones

No todos los errores derivan de `Exception`.

La jerarquía simplificada es:

```text
Throwable
├── Error
└── Exception
    └── RuntimeException
        ├── ArithmeticException
        └── NoSuchElementException
            └── InputMismatchException
```

- `Throwable` es la clase base.
- `Error` representa problemas graves de la JVM o del entorno.
- `Exception` representa condiciones que una aplicación podría manejar.
- `RuntimeException` contiene excepciones no verificadas.

`InputMismatchException` y `ArithmeticException` son excepciones no verificadas, también llamadas **unchecked exceptions**.

Java no obliga a capturarlas, aunque puede ser conveniente hacerlo.

---

# Orden de los bloques `catch`

Los bloques deben escribirse de lo más específico a lo más general:

```java
try {

    // Código

} catch (InputMismatchException e) {

    // Excepción específica

} catch (ArithmeticException e) {

    // Excepción específica

} catch (Exception e) {

    // Excepción general
}
```

Esto no es válido:

```java
try {

    // Código

} catch (Exception e) {

    // Ya captura las excepciones hijas

} catch (ArithmeticException e) {

    // Código inalcanzable
}
```

`Exception` debe colocarse al final porque también puede capturar las excepciones que heredan de ella.

---

# Obtención de información de una excepción

La variable `e` contiene la referencia al objeto que representa la excepción.

```java
catch (ArithmeticException e) {
    System.out.println(e.getMessage());
}
```

Métodos comunes:

```java
e.getMessage();
e.printStackTrace();
```

- `getMessage()` devuelve un mensaje asociado con la excepción.
- `printStackTrace()` muestra la pila de llamadas y es útil para depuración.

---

# Error en el ejemplo de la división

El código original contiene:

```java
System.out.printf(
    "1000 / " + numero + "=" + (100 / numero)
);
```

El texto muestra `1000`, pero la operación utiliza `100`.

Debe corregirse para que ambos coincidan:

```java
System.out.println(
    "1000 / " + numero + " = " + (1000 / numero)
);
```

También podría mantenerse el cálculo con `100`:

```java
System.out.println(
    "100 / " + numero + " = " + (100 / numero)
);
```

---

# División entera

En esta expresión:

```java
100 / numero
```

ambos operandos son enteros. Por lo tanto, Java realiza una división entera.

Por ejemplo:

```java
100 / 6
```

produce:

```text
16
```

La parte decimal se pierde.

Para obtener decimales:

```java
100.0 / numero
```

produciría aproximadamente:

```text
16.666666666666668
```

Sin embargo, existe una diferencia importante:

```java
100 / 0
```

lanza `ArithmeticException`.

En cambio:

```java
100.0 / 0
```

produce:

```text
Infinity
```

Por eso, si el objetivo es demostrar `ArithmeticException`, conviene mantener una división entre enteros.

---

# Uso correcto de `printf()`

En el ejemplo original se utiliza `printf()` sin especificadores de formato:

```java
System.out.printf(
    "100 / " + numero + " = " + (100 / numero)
);
```

Aunque funciona, `println()` es más apropiado:

```java
System.out.println(
    "100 / " + numero + " = " + (100 / numero)
);
```

Si se quiere utilizar realmente `printf()`, se recomienda:

```java
System.out.printf(
    "100 / %d = %d%n",
    numero,
    100 / numero
);
```

Especificadores usados:

|Especificador|Uso|
|---|---|
|`%d`|Número entero|
|`%f`|Número decimal|
|`%s`|Cadena|
|`%n`|Salto de línea|

---

# `throw` y `throws`

## `throw`

`throw` permite lanzar explícitamente un objeto de excepción:

```java
if (edad < 18) {
    throw new IllegalArgumentException(
        "La edad no puede ser menor de 18"
    );
}
```

## `throws`

`throws` se utiliza en la firma de un método para declarar que puede propagar una excepción:

```java
public void registrarUsuario() throws SQLException {
    // Operación de base de datos
}
```

|Palabra|Función|
|---|---|
|`throw`|Lanza un objeto de excepción|
|`throws`|Declara posibles excepciones propagadas por un método|

---

# Excepciones personalizadas

Podemos crear nuestras propias excepciones.

Una excepción comprobada puede extender `Exception`:

```java
public class EdadInvalidaException extends Exception {

    public EdadInvalidaException(String mensaje) {
        super(mensaje);
    }
}
```

Una excepción no comprobada puede extender `RuntimeException`:

```java
public class EdadInvalidaException extends RuntimeException {

    public EdadInvalidaException(String mensaje) {
        super(mensaje);
    }
}
```

Puede lanzarse así:

```java
throw new EdadInvalidaException(
    "La edad del conductor debe ser al menos 25"
);
```

---

# Cierre de `Scanner`

Un `Scanner` normalmente debe cerrarse cuando termina de utilizarse.

Se puede usar `try-with-resources`:

```java
try (Scanner sc = new Scanner(System.in)) {

    System.out.println("Dame un número entero:");

    int numero = sc.nextInt();

    System.out.println(
        "100 / " + numero + " = " + (100 / numero)
    );

} catch (InputMismatchException e) {

    System.out.println("Solo se aceptan números enteros");

} catch (ArithmeticException e) {

    System.out.println("No se puede dividir entre cero");
}
```

Debe considerarse que cerrar un `Scanner` creado con `System.in` también cierra `System.in`.

En un programa pequeño esto normalmente no representa un problema. En un programa más grande puede convenir utilizar un único `Scanner` y cerrarlo solamente cuando finalice toda la aplicación.

---

# Código corregido de `ICrud`

```java
import java.util.Random;

public interface ICrud {

    int TIEMPO_MAXIMO = 100;

    boolean create();

    void read();

    boolean update();

    boolean delete();

    default boolean ping() {

        Random random = new Random();

        int tiempoUtilizado = random.nextInt(191) + 10;

        return tiempoUtilizado <= TIEMPO_MAXIMO;
    }
}
```

---

# Código corregido de `Usuario`

```java
public abstract class Usuario implements ICrud {

    private String nombre;
    private String contrasena;
    private String correo;
    private int tipoUsuario;
    private double edad;
    private String nombreCompleto;
    private boolean activo;

    public Usuario() {
        this.nombre = "";
        this.contrasena = "";
        this.correo = "";
        this.tipoUsuario = 0;
        this.edad = 0;
        this.nombreCompleto = "";
        this.activo = false;
    }

    public Usuario(String user) {
        this();

        this.setNombre(user);
        this.setContrasena("12345");
        this.setCorreo("gmail.com");
    }

    public String getNombre() {
        return nombre;
    }

    public void setNombre(String nombre) {
        this.nombre = nombre;
    }

    public String getContrasena() {
        return contrasena;
    }

    public void setContrasena(String contrasena) {
        this.contrasena = contrasena;
    }

    public String getCorreo() {
        return correo;
    }

    public void setCorreo(String correo) {
        this.correo = correo;
    }

    public int getTipoUsuario() {
        return tipoUsuario;
    }

    public void setTipoUsuario(int tipoUsuario) {
        this.tipoUsuario = tipoUsuario;
    }

    public double getEdad() {
        return edad;
    }

    public void setEdad(double edad) {

        if (edad >= 18) {
            this.edad = edad;
        } else {
            this.edad = 18;
        }
    }

    public final String getNombreCompleto() {
        return nombreCompleto.toUpperCase();
    }

    public void setNombreCompleto(String nombreCompleto) {
        this.nombreCompleto = nombreCompleto;
    }

    public boolean isActivo() {
        return activo;
    }

    public void setActivo(boolean activo) {
        this.activo = activo;
    }

    public abstract boolean altaEnBDD();

    @Override
    public String toString() {
        return "Usuario{" +
                "nombre='" + getNombre() + '\'' +
                ", correo='" + getCorreo() + '\'' +
                ", tipoUsuario=" + getTipoUsuario() +
                ", edad=" + getEdad() +
                ", activo=" + isActivo() +
                '}';
    }
}
```

---

# Código corregido de `Conductor`

```java
public final class Conductor extends Usuario {

    private String licencia;

    public String getLicencia() {
        return licencia;
    }

    public void setLicencia(String licencia) {
        this.licencia = licencia;
    }

    @Override
    public void setEdad(double edad) {
        super.setEdad(Math.max(edad, 25));
    }

    @Override
    public boolean altaEnBDD() {
        return true;
    }

    @Override
    public boolean create() {
        return altaEnBDD();
    }

    @Override
    public boolean update() {
        return true;
    }

    @Override
    public boolean delete() {
        return true;
    }

    @Override
    public void read() {
        System.out.println("Leyendo los datos del conductor");
    }

    @Override
    public String toString() {
        return super.toString()
                + " Conductor{"
                + "licencia='" + licencia + '\''
                + '}';
    }
}
```

---

# Código corregido de excepciones

```java
import java.util.InputMismatchException;
import java.util.Scanner;

public class Excepciones {

    public static void main(String[] args) {

        System.out.println("Manejo de excepciones");

        Scanner sc = new Scanner(System.in);

        System.out.println("Dame un número entero:");

        try {

            int numero = sc.nextInt();

            System.out.printf(
                "100 / %d = %d%n",
                numero,
                100 / numero
            );

        } catch (InputMismatchException e) {

            System.out.println(e.getMessage());
            System.out.println(
                "Solo se aceptan números enteros"
            );

        } catch (ArithmeticException e) {

            System.out.println(e.getMessage());
            System.out.println(
                "No se puede dividir entre cero"
            );
        }
    }
}
```

---

# Resumen de errores corregidos

|Error o imprecisión|Corrección|
|---|---|
|Un constructor es un método `void`|Un constructor no declara ningún tipo de retorno|
|Una interfaz es una clase abstracta|Una interfaz es un tipo distinto que define un contrato|
|`println()` es un método `static`|`out` es `static`; `println()` es un método de `PrintStream`|
|`ping()` devuelve el resultado calculado|El código original siempre devolvía `true`|
|`DURACIONMAXIMA` es una constante|Solo es constante si se declara también `final`|
|`static` significa información dinámica|`static` significa que el miembro pertenece a la clase|
|Implementar `ICrud` en el padre elimina automáticamente la repetición|El padre debe proporcionar implementaciones concretas para que los hijos las hereden|
|`Usuario(String user)` inicializa todo el objeto|No inicializaba `nombreCompleto` y podía causar `NullPointerException`|
|El programa calcula `1000 / numero`|El mensaje mostraba `1000`, pero el código calculaba `100 / numero`|
|Todas las condiciones anormales derivan de `Exception`|`Exception` y `Error` derivan de `Throwable`|
|Los nombres de los parámetros deben coincidir al sobrescribir|Pueden cambiar; deben coincidir sus tipos y orden|
|Una clase `final` produce objetos inmutables|Solo impide que otra clase herede de ella|
|`100 / 6` produce decimales|Al ser enteros, el resultado es `16`|
|`throw` y `throws` significan lo mismo|`throw` lanza una excepción y `throws` la declara|

---

> [!tip] Conclusión clave
> Los conceptos centrales de los apuntes eran correctos. Las correcciones más importantes son: cambiar `return true` por el resultado real en `ping()`, recordar que los constructores no llevan `void`, distinguir correctamente una interfaz de una clase abstracta, entender que `println()` no es estático, inicializar correctamente todos los atributos de `Usuario` y diferenciar entre miembros de instancia, miembros `static` y constantes `static final`.