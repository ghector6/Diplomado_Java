---
tags:
  - diplomado
  - java
  - spring
  - unam
topic: Clase 7 — Excepciones, enumeraciones, paquetes, clases envolventes y genéricos
last-reviewed: 2026-12-04
---

# Clase 7 — Excepciones, enumeraciones, paquetes, clases envolventes y genéricos

> [!abstract] Introducción
> En esta clase se profundiza en el **manejo de excepciones** (`try`, `catch`, `finally`, `throw`, excepciones comprobadas y personalizadas), se introducen las **enumeraciones** (`enum`), los **paquetes** junto con los **modificadores de acceso**, las **clases envolventes** y los **genéricos**. La clase `Usuario` de sesiones anteriores sirve como base de los ejemplos.

## Temas de la clase

1. Clase base de los ejemplos: `Usuario`
2. Manejo de excepciones (`try`, `catch`, `finally`, `throw`, excepciones propias)
3. Enumeraciones (`enum`)
4. Paquetes y modificadores de acceso
5. Clases envolventes (*wrapper classes*)
6. Genéricos

> [!note] Nota sobre el material
> Las clases `Cliente` e `ICrud` no forman parte de este material (ver [[Clase 5]] y [[Clase 6]]). En los ejemplos se asume que `Cliente` es una subclase concreta de `Usuario` que no sobrescribe `setEdad`, `equals` ni `hashCode`, y que está en el paquete por defecto (por eso se usa sin `import`).

---

# 1. Clase base de los ejemplos: `Usuario`

`Usuario` se usa en los ejemplos de excepciones (`setEdad` lanza una excepción) y de genéricos (`equals` permite comparar objetos `Cliente`). Por eso conviene entenderla primero.

```java
import java.util.Objects;

public abstract class Usuario implements ICrud { // como la clase es abstract ya no la puedo instanciar. si puede  tener hijos
    //Atributos

    private String nombre;
    private String contrasena;
    private String correo;
    private int tipoUsuario;
    private double edad;
    private String nombreCompleto;
    private boolean activo;

    //Constructore(s)
    //no tienen tipo de retorno (ni siquiera void) y se llaman como la clase   (comentario corregido)
    public Usuario(){//Se ejecuta cuando una subclase llama a super(), p. ej. new Cliente()   (comentario corregido)
        this.nombre = "";
        this.contrasena = "";
        this.correo = "";
        this.tipoUsuario = 0;
        this.edad = 0;
        this.nombreCompleto = "";
        this.activo = false;

    }

    public Usuario(String user) {
        this.setNombre(user);
        this.setContrasena("12345");
        this.setCorreo("gmail.com");
    }




    //Setter & Getter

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

    public  void setEdad(double edad) {
        if(edad>=18){
            this.edad = edad;
        }
        else{
            IllegalArgumentException newException = new IllegalArgumentException("Solo mayores ");
            throw  newException;
        }
    }

    public final String getNombreCompleto() { // final: las subclases no pueden sobrescribir este metodo   (comentario corregido)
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


    //metodos abstractos

    public abstract boolean altaEnBDD();
    //public abstract boolean bajaEnBDD();
    //public abstract boolean cambioEnBDD();






    //toString()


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

    @Override
    public boolean equals(Object o) {
        if (o == null || getClass() != o.getClass()) return false;
        Usuario usuario = (Usuario) o;
        return Double.compare(getEdad(), usuario.getEdad()) == 0 && Objects.equals(getCorreo(), usuario.getCorreo()) && Objects.equals(getNombreCompleto(), usuario.getNombreCompleto());
    }

    @Override
    public int hashCode() {
        return Objects.hash(getCorreo(), getEdad(), getNombreCompleto());
    }
}
```

## Clase abstracta

- Una clase `abstract` **no se puede instanciar** directamente: `new Usuario()` produce un error de compilación.
- Sí puede tener subclases, atributos, métodos concretos y **constructores**. Los constructores de una clase abstracta se ejecutan cuando una subclase los invoca con `super(...)` (de forma explícita o implícita) al crear un objeto, por ejemplo con `new Cliente()`.
- Puede declarar **métodos abstractos** (sin cuerpo), como `altaEnBDD()`. La primera subclase concreta está obligada a implementarlos.
- Como es abstracta, `Usuario` puede declarar `implements ICrud` sin implementar todos los métodos de la interfaz: esa obligación pasa a sus subclases concretas.

## Constructores

Un constructor se llama igual que la clase y **no tiene tipo de retorno, ni siquiera `void`**. Si se le escribe `void`, deja de ser constructor y se convierte en un método común que casualmente se llama como la clase.

`Usuario` tiene dos constructores (**sobrecarga de constructores**):

- `Usuario()` inicializa todos los atributos con valores explícitos.
- `Usuario(String user)` solo asigna nombre, contraseña y correo. Los demás atributos conservan su **valor por defecto**: `null` para `String`, `0` para `int`, `0.0` para `double` y `false` para `boolean`.

> [!warning] Cuidado
> Con el segundo constructor, `nombreCompleto` queda en `null`. Llamar después a `getNombreCompleto()`, `equals()` o `hashCode()` provoca una `NullPointerException`, porque `getNombreCompleto()` ejecuta `nombreCompleto.toUpperCase()`.

## Validación en el *setter*

`setEdad` es un ejemplo de **encapsulamiento**: el atributo es `private` y la única forma de modificarlo es el método, que valida el valor. Si la edad es menor de 18, lanza una `IllegalArgumentException`, que es una excepción **no comprobada** (*unchecked*), por lo que el método no necesita declararla con `throws` (ver sección 2).

Observa que el constructor `Usuario()` asigna `this.edad = 0` directamente, sin pasar por `setEdad`. Por eso crear un `Cliente` no lanza la excepción aunque la edad inicial sea 0.

## Método `final`

`getNombreCompleto()` es `final`: ninguna subclase puede sobrescribirlo. Se usa cuando se quiere garantizar que cierto comportamiento no cambie en la jerarquía.

## `toString`, `equals` y `hashCode`

- `toString()` define la representación en texto del objeto (la que usa `System.out.println(objeto)`). Aquí no incluye la contraseña, lo cual es una buena práctica.
- `equals(Object o)` define cuándo dos objetos se consideran **iguales en contenido**. Sin sobrescribirlo, `equals` heredado de `Object` se comporta como `==`: solo devuelve `true` si ambas referencias apuntan **al mismo objeto**.
- `hashCode()` debe sobrescribirse siempre que se sobrescriba `equals`, usando los mismos atributos: dos objetos iguales según `equals` deben producir el mismo `hashCode`. Las colecciones basadas en *hash* (como `HashMap` o `HashSet`) dependen de esa regla.

En esta implementación, dos usuarios son iguales si tienen la misma clase real (`getClass()`), la misma edad, el mismo correo y el mismo nombre completo. Como se compara `getNombreCompleto()` (que devuelve mayúsculas), `"Juan"` y `"JUAN"` se consideran iguales.

---

# 2. Manejo de excepciones

Una **excepción** es un evento que interrumpe el flujo normal del programa. En Java se representa con un **objeto** cuya clase desciende de `Throwable`.

## 2.1 Jerarquía de excepciones

La raíz de la jerarquía no es `Exception`, sino `Throwable`:

```text
Throwable
├── Error                                  (unchecked: fallas graves de la JVM, no se suelen atrapar)
└── Exception                              (checked)
    ├── ReflectiveOperationException       (checked)
    │   └── IllegalAccessException
    ├── IOException, ...                   (checked)
    └── RuntimeException                   (unchecked)
        ├── ArithmeticException
        ├── IllegalArgumentException
        ├── NullPointerException
        ├── IndexOutOfBoundsException
        │   └── ArrayIndexOutOfBoundsException
        ├── NoSuchElementException
        │   └── InputMismatchException
        └── MiExcepcion                    (la creada en clase)
```

Como todas las excepciones del diagrama (salvo `Error`) heredan de `Exception`, un `catch (Exception e)` puede atrapar cualquiera de ellas. Esto es polimorfismo aplicado a las excepciones.

## 2.2 Excepciones comprobadas y no comprobadas

| Tipo | Clases | ¿El compilador obliga a manejarla? |
|---|---|---|
| **Comprobada** (*checked*) | `Exception` y sus subclases, **excepto** `RuntimeException` | Sí |
| **No comprobada** (*unchecked*) | `RuntimeException`, `Error` y sus subclases | No |

Las excepciones comprobadas están sujetas al requisito **"catch or specify"**: el código que puede lanzarlas debe **atraparlas** con `try`/`catch` o **declararlas** en la firma del método con `throws`. Si no se hace ninguna de las dos cosas, el programa **no compila**.

Ejemplo visto en clase:

- `IllegalAccessException` es **comprobada** (hereda de `Exception` a través de `ReflectiveOperationException`). Si un método puede lanzarla, hay que manejarla obligatoriamente.
- `IllegalArgumentException` es **no comprobada** (hereda de `RuntimeException`). `setEdad` la lanza sin declarar `throws` y quien llama no está obligado a usar `try`/`catch`.

Ejemplo adicional (no forma parte del material original):

```java
// Excepción comprobada: el método debe declararla con throws
public static void validarPositivo(int n) throws Exception {
    if (n < 0) {
        throw new Exception("El número no puede ser negativo");
    }
}

// Quien llama debe atraparla (o declararla también con throws)
try {
    validarPositivo(-3);
} catch (Exception e) {
    System.out.println(e.getMessage());
}
```

## 2.3 `try`, `catch` y `finally`

- **`try`**: contiene el código que puede lanzar una excepción. En cuanto se lanza una, el resto del `try` **no se ejecuta**.
- **`catch (Tipo e)`**: se ejecuta si la excepción lanzada es de ese tipo **o de una subclase**. Se revisan en orden y solo se ejecuta el primero compatible.
- **`finally`**: se ejecuta **siempre que el bloque `try` termina**: sin excepción, con una excepción atrapada o con una excepción que ningún `catch` atrapó (en ese caso, `finally` se ejecuta y luego la excepción sigue propagándose). La única situación en que puede no ejecutarse es que la JVM termine durante el `try` o el `catch` (por ejemplo, con `System.exit()`).

`finally` se usa para código de limpieza: cerrar archivos, conexiones, liberar recursos. Un `try` puede ir solo con `finally`, sin ningún `catch`.

**Orden de los `catch`:** las excepciones más específicas van antes que las más generales. Si se pone `catch (Exception e)` antes de `catch (InputMismatchException e)`, el segundo nunca podría alcanzarse y el compilador marca error.

**Multi-catch (Java 7+).** Cuando varias excepciones se manejan igual, se pueden agrupar en un solo `catch` con `|`. Los tipos agrupados no pueden ser subclase uno del otro, y la variable `e` es implícitamente `final`:

```java
try {
    numero = sc.nextInt();
    System.out.println(1000 / numero);
} catch (InputMismatchException | ArithmeticException e) {
    System.out.println("Entrada inválida: " + e);
}
```

> [!tip] Relación con la Clase 6
> El bloque `try-with-resources`, que cierra automáticamente los objetos `AutoCloseable` (como `Scanner`) al terminar el `try`, se revisó en [[Clase 6]].

## 2.4 `throw` y propagación

`throw` **lanza** un objeto excepción:

```java
throw new IllegalArgumentException("Solo mayores");
```

Crear el objeto con `new` **no lo lanza**; solo `throw` interrumpe el flujo.

Cuando se lanza una excepción:

1. Si la instrucción está dentro de un `try` con un `catch` compatible, ese `catch` la atrapa.
2. Si no, la excepción **se propaga** al método que hizo la llamada, y así sucesivamente por la pila de llamadas.
3. Si llega a `main` y nadie la atrapa, el programa termina y la JVM muestra la traza (*stack trace*).

No confundir:

| Palabra | Dónde va | Qué hace |
|---|---|---|
| `throw` | Dentro del cuerpo de un método | Lanza una excepción concreta |
| `throws` | En la firma del método | Declara qué excepciones (comprobadas) puede lanzar el método |

## 2.5 ¿Atrapar siempre `Exception`?

Algunas personas escriben siempre `catch (Exception e)`. Funciona, porque atrapa cualquier excepción, pero tiene desventajas:

- Trata igual errores muy distintos (un dato mal capturado y un error de programación como `NullPointerException`).
- Puede ocultar errores que deberían corregirse en el código.

Es preferible atrapar las excepciones **específicas** que se esperan y saben manejarse, y dejar `Exception` como último recurso.

## 2.6 Excepciones personalizadas

Se crea una excepción propia heredando de una clase de excepción existente:

```java
public class MiExcepcion extends RuntimeException {
    public MiExcepcion(String message) {
        super(message);
    }
}
```

- Como hereda de `RuntimeException`, `MiExcepcion` es **no comprobada**: no obliga a usar `try`/`catch` ni `throws`.
- Si heredara de `Exception`, sería **comprobada**.
- `super(message)` pasa el mensaje al constructor de la clase padre; después se recupera con `getMessage()`.

## 2.7 Ejemplo de clase: `Excepciones`

```java
import java.util.InputMismatchException;
import java.util.Scanner;

public class Excepciones {
    public static void metodo (int numero){
        if(numero == 4){
            MiExcepcion newExcepcion = new MiExcepcion("Se ha producido un error");
        }
        System.out.println("numero recibido: " + numero);
    }

    public static void main(String[] args) {
        System.out.println("Manejor de excepciones ");
        Scanner sc = new Scanner(System.in);
        System.out.println("Dame un numero entero: ");
        int numero = 0;
        double[] numeros = {3,6,5,7,500,988,234,3,543};
        try {
            numero = sc.nextInt();
            System.out.printf("1000 / " + numero + "=" + (100/numero));
            //System.out.println(numeros[numero]);
            // agregando el catrch de valores enteros
            if(numero == 6){
                ArithmeticException newException = new ArithmeticException();
                throw newException;
            }
            if(numero == 5){
                MiExcepcion newException = new MiExcepcion("Mensaje");
                throw newException;
            }

            metodo(numero);
            System.out.println("Ultima linea del try ");
        }catch (InputMismatchException e){
            System.out.println(e.getMessage());
            System.out.println("Solo se aceptan enteros papi");
        }/*catch (ArithmeticException e){
            System.out.println(e.getMessage());
            System.out.println("Solo inserta un numero valido perro ramero");
        }*/
        finally {
            System.out.println("¿Cuándo se ejecuta este codigo?");

        }

        Cliente cliente = new Cliente();
        System.out.println(cliente);
        cliente.setEdad(30);
        System.out.println(cliente);
        cliente.setEdad(11);
        System.out.println(cliente);

        try{
            cliente.setEdad(5);
            System.out.println(cliente);
        }catch (Exception e){
            System.out.println(e.getMessage());
        }




    }
}
```

### Comportamiento según la entrada

Solo existe un `catch` activo (`InputMismatchException`); el de `ArithmeticException` está comentado.

| Entrada | Qué ocurre en el `try` | ¿Se atrapa? | ¿Continúa el programa después del `finally`? |
|---|---|---|---|
| `abc` | `nextInt()` lanza `InputMismatchException` | Sí | Sí |
| `0` | `100/0` lanza `ArithmeticException` (`/ by zero`) | No | No: se ejecuta `finally` y el programa termina con la traza |
| `6` | Se lanza manualmente `ArithmeticException` | No | No |
| `5` | Se lanza `MiExcepcion("Mensaje")` | No | No |
| `4` | `metodo(4)` crea una `MiExcepcion` pero **no la lanza** | No hay excepción | Sí |
| Otro entero | Flujo normal | No hay excepción | Sí |

Puntos que demuestra el ejemplo:

- **`finally` se ejecuta en todos los casos**, incluso cuando la excepción no se atrapa (`0`, `5`, `6`). Después, la excepción no atrapada sigue propagándose y detiene `main`.
- En el caso `abc`, `e.getMessage()` puede imprimir `null`: `InputMismatchException` tiene un constructor sin mensaje, y es el que normalmente usa `Scanner` cuando el texto no tiene forma de número.
- `catch (Exception e)` en el último bloque atrapa la `IllegalArgumentException` de `setEdad(5)` porque es subclase de `Exception`.

### Errores detectados y correcciones mínimas

**1. `metodo` crea la excepción pero no la lanza.** Instanciar una excepción no interrumpe nada; hace falta `throw`. Si la intención era lanzarla con el número 4:

```java
if(numero == 4){
    MiExcepcion newExcepcion = new MiExcepcion("Se ha producido un error");
    throw newExcepcion; // línea añadida
}
```

Con este cambio, al capturar `4` la excepción se propaga desde `metodo` hasta `main`; como no hay `catch` compatible, se ejecuta `finally` y el programa termina. Esto ilustra la **propagación** entre métodos.

**2. El texto no coincide con la operación.** Se imprime `"1000 / "` pero se divide `100/numero`: con `2` se muestra `1000 / 2=50`. Además, `printf` no agrega salto de línea, así que lo siguiente se imprime en la misma línea. Corrección mínima:

```java
System.out.println("1000 / " + numero + "=" + (1000/numero));
```

Se cambia a `println` porque no se está usando ningún formato (`%d`, `%s`...). Con `printf`, un texto que contenga `%` podría provocar un error.

**3. `cliente.setEdad(11)` está fuera de un `try`.** Lanza `IllegalArgumentException`, nadie la atrapa y el programa termina ahí: el último bloque `try` (con `setEdad(5)`) **nunca llega a ejecutarse**. Si la intención era mostrar el `catch`, esa llamada debe ir dentro del `try`:

```java
try{
    cliente.setEdad(11);
    System.out.println(cliente);
    cliente.setEdad(5);
    System.out.println(cliente);
}catch (Exception e){
    System.out.println(e.getMessage()); // "Solo mayores "
}
```

Si la intención era precisamente mostrar una excepción no atrapada que detiene el programa, el código original es correcto para ese propósito.

---

# 3. Enumeraciones (`enum`)

Un **`enum`** define un tipo cuyos valores posibles son un **conjunto fijo de constantes con nombre**. Una variable de ese tipo solo puede contener una de esas constantes (o `null`, al ser un tipo de referencia).

```java
enum Tamano {CHICO, MEDIANO, GRANDE}

Tamano t1 = Tamano.CHICO;
```

- Las constantes se escriben en **mayúsculas por convención**, porque son constantes; el lenguaje no lo exige.
- Se accede a ellas con `NombreDelEnum.CONSTANTE`.
- Asignar un valor que no pertenece al `enum` es un **error de compilación**: esto es la **seguridad de tipos** (*type safety*) que ofrece frente a usar `int` o `String` sueltos.

```java
Tamano t2 = Tamano.EXTRA; // error de compilación: EXTRA no existe en Tamano
Tamano t3 = 1;            // error de compilación: int no es Tamano
```

## Un `enum` es una clase

La declaración `enum` define una **clase especial**:

- Todo `enum` hereda implícitamente de `java.lang.Enum`, por lo que no puede heredar de otra clase.
- Cada constante es un **objeto único** de ese tipo, creado automáticamente. No se pueden crear más con `new`.
- Puede declararse dentro de otra clase o en su propio archivo. Si es `public`, el archivo debe llamarse igual: `Tamano.java` con `public enum Tamano { ... }`.
- Si está en otro paquete, se importa como cualquier clase: `import paquete.Tamano;`.

## ¿Se puede "cambiar el valor"?

Hay que distinguir dos cosas:

- La **variable** sí puede cambiar a otra constante del mismo tipo: `t1 = Tamano.GRANDE;` es válido.
- Las **constantes** no se pueden modificar ni reasignar: son implícitamente `public static final`. `Tamano.CHICO = ...` no compila.

## Asociar valores a cada constante

Un `enum` puede tener atributos, constructor y métodos. Las constantes se listan primero, terminadas en `;`, y los argumentos entre paréntesis se pasan al constructor. El constructor de un `enum` no puede ser `public` ni `protected`; si no se escribe modificador, es implícitamente `private`.

Ejemplo adicional (no forma parte del material original):

```java
public enum Tamano {
    CHICO("S", 250),
    MEDIANO("M", 350),
    GRANDE("L", 500);   // el ; es obligatorio si siguen atributos o métodos

    private final String clave;
    private final int mililitros;

    Tamano(String clave, int mililitros) {
        this.clave = clave;
        this.mililitros = mililitros;
    }

    public String getClave() {
        return clave;
    }

    public int getMililitros() {
        return mililitros;
    }
}
```

```java
Tamano t = Tamano.MEDIANO;
System.out.println(t.getMililitros()); // 350

for (Tamano x : Tamano.values()) {     // values(): arreglo con todas las constantes
    System.out.println(x + " -> " + x.getClave());
}

Tamano g = Tamano.valueOf("GRANDE");   // obtiene la constante a partir de su nombre
```

Métodos disponibles en todo `enum`: `values()`, `valueOf(String)`, `name()` y `ordinal()` (posición, empezando en 0). Los `enum` también pueden usarse en `switch` y compararse con `==`, porque cada constante es un objeto único. Aunque no pueden heredar de otra clase, **sí pueden implementar interfaces**.

```java
String descripcion = switch (t) {   // dentro del switch se escribe CHICO, no Tamano.CHICO
    case CHICO   -> "Para llevar";
    case MEDIANO -> "Estándar";
    case GRANDE  -> "Para compartir";
};
```

Al cubrir todas las constantes, la expresión `switch` no necesita `default`.

> [!tip] Aplicación en el proyecto
> Atributos como `int tipoUsuario` son "números mágicos": ¿qué significa `tipoUsuario = 2`? Un `enum TipoUsuario { CLIENTE, CONDUCTOR, ADMIN }` hace que el compilador rechace valores inválidos (Bloch, *Effective Java*, ítem 34: usar `enum` en lugar de constantes `int`).

---

# 4. Paquetes y modificadores de acceso

## 4.1 Paquetes

Un **paquete** (*package*) agrupa clases relacionadas y define un **espacio de nombres**. En la práctica, cada paquete corresponde a una carpeta del proyecto, y los subpaquetes a subcarpetas.

Sirven para:

- **Organizar** el código por áreas. Por ejemplo, un paquete para recursos humanos, otro para producción (almacén, productos) y otro para ventas.
- **Evitar conflictos de nombres**: dos clases pueden llamarse igual si están en paquetes distintos. Su **nombre completo** (*fully qualified name*) las distingue: `Paquete1.SubClaseA` y `Paquete2.SubClaseA` son clases diferentes.
- **Controlar el acceso**, junto con los modificadores.

Reglas básicas:

- La declaración `package Paquete1;` debe ser la **primera instrucción** del archivo (solo pueden ir comentarios antes).
- Para usar una clase de otro paquete se usa `import Paquete1.ClaseA;` o su nombre completo: `Paquete1.ClaseA obj = new Paquete1.ClaseA();`.
- Solo las clases `public` son visibles desde otros paquetes. Una clase sin modificador solo es visible dentro de su paquete.
- Si se importan dos clases con el mismo nombre simple, hay conflicto; una de ellas debe usarse con su nombre completo.
- Las clases sin `package` (como `PruebaGenericos` o `Excepciones`) están en el **paquete por defecto** (*unnamed package*). Pueden importar clases de paquetes con nombre, pero las clases de un paquete con nombre **no pueden importarlas** a ellas.

> [!note] Convención
> Los nombres de paquete se escriben en minúsculas (`paquete1`, `com.empresa.ventas`). `Paquete1` es válido, pero no sigue la convención.

## 4.2 Modificadores de acceso

Java tiene **cuatro niveles** de acceso para atributos, métodos y constructores. El cuarto se obtiene al **no escribir ningún modificador** (*package-private* o acceso de paquete):

| Modificador | Misma clase | Mismo paquete | Subclase en otro paquete | Cualquier otra clase |
|---|---|---|---|---|
| `public` | Sí | Sí | Sí | Sí |
| `protected` | Sí | Sí | Sí (con la restricción de 4.3) | No |
| *(ninguno)* | Sí | Sí | No | No |
| `private` | Sí | No | No | No |

Los modificadores de acceso son la herramienta con que Java implementa el **encapsulamiento**, pero no son lo mismo: el encapsulamiento es el principio de diseño (ocultar el estado interno y exponer operaciones controladas, como en `Usuario`), y los modificadores son el mecanismo del lenguaje.

Ejemplo del material: en `SubClaseAP1`, el atributo `Integer inte = 7;` no tiene modificador, así que solo es accesible desde clases de `Paquete2`.

## 4.3 El caso de `protected`

`protected` incluye **todo el acceso de paquete** y, además, acceso desde **subclases en otros paquetes**. Pero ese acceso desde otro paquete tiene una restricción importante:

> Desde una subclase `S` en otro paquete, un miembro de instancia `protected` solo se puede usar a través de referencias cuyo tipo sea `S` (o una subclase de `S`): por ejemplo, `this.protegido` o `otraS.protegido`. **No** se puede usar a través de una referencia del tipo de la clase padre.

Esto aclara la idea de los apuntes "a nivel clase sí se puede acceder a `protected`, pero a nivel instancia no". La formulación precisa es:

- Desde una clase de otro paquete **que no es subclase** (`PruebaEnP2`), un miembro `protected` **no es accesible** en ningún caso.
- Desde una **subclase en otro paquete** (`SubClaseAP1`), sí es accesible mediante herencia (`this.protegido`, o una referencia de tipo `SubClaseAP1`), pero no a través de un objeto `ClaseA`.
- Desde **cualquier clase del mismo paquete** (`Prueba1`), es accesible incluso a través de instancias (`obj1.protegido`), porque `protected` incluye el acceso de paquete.

## 4.4 Ejemplo de clase

`Paquete1/ClaseA.java`:

```java
package Paquete1;

public class ClaseA {
    //Atributos
    public int publico;
    private int privado;
    protected int protegido;
   //Metodos
    public void metodoPublico(){
        System.out.println("MetodoPublico");
    }

    private void metodoPrivado(){
        System.out.println("MetodoPrivado");
    }

    protected void metodoProtegido(){
        System.out.println("MetodoProtegido");
    }
}
```

`Paquete1/SubClaseA.java` (subclase en el **mismo** paquete):

```java
package Paquete1;

public class SubClaseA extends ClaseA{
    public void metodo(){
        this.publico = 1;
        metodoPublico();

        //Acceso a lo privado
        //NO this.privado = 2;
        //No this.metodoPrivado();

        //Protegido
        protegido = 3;
        metodoProtegido();
    }



}
```

Los miembros `private` **no se heredan como accesibles**: existen en el objeto, pero solo el código de `ClaseA` puede usarlos directamente.

`Paquete1/Prueba1.java` (**mismo** paquete, no es subclase):

```java
package Paquete1;

public class Prueba1 {
    public static void main(String[] args) {
        System.out.println("Prueba en primer paquete");
        ClaseA obj1 = new ClaseA();
        SubClaseA obj2 = new SubClaseA();

        obj1.publico=1;
        obj1.metodoPublico();
        obj1.metodoProtegido();
        obj1.protegido=9;
        obj2.metodoProtegido();
        // no acceso a lo privado

        obj2.metodoPublico();
        obj2.protegido=9;
        obj2.metodoProtegido();
        obj2.publico=9;
        obj2.metodoProtegido();

        //obj2.privado=8; no tengo acceso a este
    }
}
```

Aquí `obj1.protegido` sí compila porque `Prueba1` está en el mismo paquete que `ClaseA`.

`Paquete2/PruebaEnP2.java` (**otro** paquete, no es subclase):

```java
package Paquete2;

import Paquete1.ClaseA;
import Paquete1.SubClaseA;

public class PruebaEnP2 {
    public static void main(String[] args) {
        System.out.println("PruebaEnP2");
        ClaseA obj1 = new ClaseA();
        SubClaseA obj2 = new SubClaseA();

        obj1.publico=9;
        obj1.metodoPublico();

        //obj1.protegido; aqui ya no tengo aceso a lo protegido
    }
}
```

Instanciar `ClaseA` o `SubClaseA` desde otro paquete es posible porque ambas son `public` y se importan. Pero desde aquí solo se ven sus miembros `public`.

`Paquete2/SubClaseAP1.java` (subclase en **otro** paquete):

```java
package Paquete2;

import Paquete1.ClaseA;

public class SubClaseAP1 extends ClaseA {
    Integer inte = 7;

    public void metodo(){
        this.publico=9;
        //No puedo
        //no puedo this.privado=9;

        this.protegido=9;
        this.metodoProtegido();

    }
}
```

Ejemplo adicional (no forma parte del material original): método que podría agregarse a `SubClaseAP1` para ver la restricción de `protected`:

```java
public void pruebaReferencias(){
    this.protegido = 1;                // Sí: acceso heredado
    SubClaseAP1 otra = new SubClaseAP1();
    otra.protegido = 2;                // Sí: la referencia es de tipo SubClaseAP1
    ClaseA base = new ClaseA();
    // base.protegido = 3;             // Error: la referencia es de tipo ClaseA y estamos en otro paquete
}
```

### Resumen del ejemplo

| Desde | `publico` | `protegido` | `privado` |
|---|---|---|---|
| `ClaseA` | Sí | Sí | Sí |
| `SubClaseA` (Paquete1, subclase) | Sí | Sí | No |
| `Prueba1` (Paquete1, no subclase) | Sí | Sí | No |
| `SubClaseAP1` (Paquete2, subclase) | Sí | Solo vía `this` o referencias `SubClaseAP1` | No |
| `PruebaEnP2` (Paquete2, no subclase) | Sí | No | No |

---

# 5. Clases envolventes (*wrapper classes*)

Cada tipo primitivo tiene una **clase envolvente** en `java.lang` que representa ese valor como objeto:

| Primitivo | Clase envolvente |
|---|---|
| `boolean` | `Boolean` |
| `byte` | `Byte` |
| `short` | `Short` |
| `int` | `Integer` |
| `long` | `Long` |
| `float` | `Float` |
| `double` | `Double` |
| `char` | `Character` |

Son necesarias cuando se requiere un **objeto** en lugar de un primitivo, como en los **genéricos** y las colecciones: `ClaseGenerica<Double, Double>` es válido, `ClaseGenerica<double, double>` no.

## Autoboxing y unboxing

El compilador convierte automáticamente entre primitivos y envolventes:

- **Autoboxing**: primitivo → objeto. `Integer inte = 7;` (en `SubClaseAP1`), `objetoG3.atributoGenerico = 5.5;` (en `PruebaGenericos`).
- **Unboxing**: objeto → primitivo. `int n = inte;`

Dos precauciones:

- Comparar envolventes con `==` compara **referencias**, no valores. Para comparar valores se usa `equals()` (o se convierte a primitivo).
- Hacer *unboxing* de una referencia `null` provoca `NullPointerException`.

El primer punto es engañoso porque **a veces parece funcionar**: la especificación garantiza que el *autoboxing* de valores `int` entre `-128` y `127` devuelve siempre el mismo objeto (caché de `Integer.valueOf`). Fuera de ese rango, normalmente se crean objetos distintos:

```java
Integer a = 127, b = 127;
System.out.println(a == b);       // true  (mismo objeto en caché)

Integer c = 128, d = 128;
System.out.println(c == d);       // false (objetos distintos)
System.out.println(c.equals(d));  // true  (mismo valor)
```

Las clases envolventes también ofrecen utilidades `static`, como `Integer.parseInt("42")` (texto → `int`) o `Integer.MAX_VALUE`.

---

# 6. Genéricos

## 6.1 Qué son y para qué sirven

Los **genéricos** permiten escribir clases, interfaces y métodos que funcionan con **distintos tipos de datos**, indicando el tipo concreto al usarlos. Se introdujeron en Java 5.

Ventajas:

- **Verificación de tipos en compilación**: el compilador impide guardar un valor del tipo incorrecto.
- **Sin conversiones manuales** (*casts*): el compilador ya sabe el tipo.
- **Reutilización**: una sola implementación sirve para `String`, `Double`, `Cliente`, etc.

Su propósito se parece al de las plantillas de C++, pero la implementación es distinta: en C++ se genera código separado para cada tipo, mientras que en Java hay **una sola clase** y la información de tipos genéricos se elimina al compilar (ver 6.4).

## 6.2 Clase genérica del curso

```java
public class ClaseGenerica<T, T2> {
    //Clase que tiene sus atributos
    public int aEntero;
    public T atributoGenerico;
    public T2 atributoGenerico2;


    //sus metodos
    public void metodoImprime(){
        for(int i = 0; i<=this.aEntero; i++){
            System.out.println(this.atributoGenerico);
        }
    }
    //metodo que usa el parametro de tipo T de la clase   (comentario corregido)
    public boolean metodoCompara(T atributo){
        return atributo.equals(this.atributoGenerico);//uso equals porque no puedo comparar objetos con ref
    }

}
```

- `T` y `T2` son **parámetros de tipo**: marcadores que se sustituyen por tipos concretos al declarar una variable de la clase. Una clase puede tener tantos parámetros de tipo como necesite, separados por comas.
- La clase puede combinar atributos genéricos con atributos de **tipo fijo**, como `aEntero`.
- Por convención, los parámetros de tipo se nombran con una sola letra mayúscula (`T`, `U`, `E`, `K`, `V`). `T2` es válido, pero `U` sería lo convencional.
- `metodoImprime` imprime `aEntero + 1` veces, porque la condición es `i <= aEntero` y el ciclo empieza en 0.

**Sobre el comentario de `equals`:** con objetos, `==` compara si dos **referencias apuntan al mismo objeto**, mientras que `equals` compara **contenido**, siempre que la clase lo haya sobrescrito. `String` y `Double` ya lo sobrescriben; para `Cliente` funciona gracias al `equals` de `Usuario`.

> [!warning] Precaución
> Si el argumento es `null`, `atributo.equals(...)` lanza `NullPointerException`. `Objects.equals(atributo, this.atributoGenerico)` evitaría ese caso.

## 6.3 Uso de la clase genérica

```java
import Paquete1.ClaseA;
import Paquete2.SubClaseAP1;

public class PruebaGenericos {
    public static void main(String[] args) {
        System.out.println("PruebaGenericos");
        ClaseGenerica<String, String> objetoG1 = new ClaseGenerica<>();
        objetoG1.aEntero=1;
        objetoG1.atributoGenerico="Hola;";
        objetoG1.atributoGenerico2="Mundo";
        objetoG1.metodoImprime();
        System.out.println(objetoG1.metodoCompara("Mundo"));

        ClaseGenerica<Cliente, Cliente> objetoG2 = new ClaseGenerica<>();
        objetoG2.aEntero=2;
        objetoG2.atributoGenerico= new Cliente();
        objetoG2.atributoGenerico2= new Cliente();
        objetoG2.atributoGenerico.setNombreCompleto("Juan");
        objetoG2.atributoGenerico.setEdad(25);
        objetoG2.atributoGenerico.setCorreo("123456789");

        objetoG2.atributoGenerico2.setNombreCompleto("Juan");
        objetoG2.atributoGenerico2.setEdad(25);
        objetoG2.atributoGenerico2.setCorreo("123456789");
        objetoG2.metodoImprime();
        System.out.println(objetoG2.metodoCompara(objetoG2.atributoGenerico2));

        ClaseGenerica<Double,Double> objetoG3 = new ClaseGenerica<>();//sintaxis simplificada (operador diamante)
        objetoG3.aEntero=3;
        objetoG3.atributoGenerico = 5.5;
        objetoG3.atributoGenerico2 = 5.5;
        objetoG3.metodoImprime();
        System.out.println(objetoG3.metodoCompara(5.6));






    }
}
```

**Sintaxis de declaración.** Los tipos concretos se escriben en el **lado izquierdo**; en el lado derecho pueden omitirse con el **operador diamante** `<>` (Java 7+), porque el compilador los infiere:

```java
ClaseGenerica<String, String> objetoG1 = new ClaseGenerica<>();   // correcto
// ClaseGenerica<> objetoG1 = new ClaseGenerica<>();              // incorrecto: no compila
```

**Resultados del ejemplo:**

| Objeto | Tipos | `metodoImprime()` | `metodoCompara(...)` |
|---|---|---|---|
| `objetoG1` | `String, String` | Imprime `Hola;` 2 veces | `"Mundo".equals("Hola;")` → `false` |
| `objetoG2` | `Cliente, Cliente` | Imprime el `toString()` del cliente 3 veces | Dos objetos distintos con los mismos datos → `true` gracias al `equals` sobrescrito |
| `objetoG3` | `Double, Double` | Imprime `5.5` 4 veces | `5.6` se convierte a `Double` (autoboxing) y `equals` → `false` |

El caso de `objetoG2` muestra por qué se sobrescribió `equals` en `Usuario`: sin esa sobrescritura, `metodoCompara` devolvería `false`, porque `atributoGenerico` y `atributoGenerico2` son objetos diferentes en memoria.

**Verificación en compilación:**

```java
objetoG1.atributoGenerico = 5;       // error de compilación: int no es String
objetoG3.metodoCompara("texto");     // error de compilación: String no es Double
```

**Observaciones menores del código:**

- Los `import` de `Paquete1.ClaseA` y `Paquete2.SubClaseAP1` no se usan. No causan error, solo una advertencia del IDE.
- `"Hola;"` incluye un punto y coma dentro de la cadena; probablemente es un error de dedo, pero no afecta la ejecución.

## 6.4 Los tipos genéricos se resuelven en compilación

Los argumentos de tipo **no se definen en tiempo de ejecución**: los verifica el **compilador**. Después, el compilador aplica **borrado de tipos** (*type erasure*): sustituye cada parámetro de tipo por `Object` (o por su límite, si se declaró uno con `extends`) e inserta las conversiones necesarias.

Consecuencias prácticas:

- En ejecución, `ClaseGenerica<String, String>` y `ClaseGenerica<Double, Double>` son la **misma clase**.
- Los genéricos no tienen costo adicional en ejecución; la protección ocurre al compilar.
- Los argumentos de tipo deben ser **tipos de referencia**. Por eso se usan las clases envolventes (`Double`, `Integer`) y no los primitivos.
- Si se usa la clase sin argumentos de tipo (`ClaseGenerica obj = new ClaseGenerica();`, un *raw type*), el compilador emite advertencias y se pierde la verificación de tipos. Debe evitarse.

## 6.5 Clase genérica frente a método genérico

`metodoCompara` **no es un método genérico** en sentido estricto: es un método normal que usa el parámetro `T` declarado por la clase.

Un **método genérico** declara **sus propios** parámetros de tipo, entre `< >` antes del tipo de retorno, y puede existir incluso en una clase no genérica.

Ejemplo adicional (no forma parte del material original):

```java
public class Utilerias {
    public static <E> void imprimeDosVeces(E valor) {
        System.out.println(valor);
        System.out.println(valor);
    }
}

Utilerias.imprimeDosVeces("Hola");   // E se infiere como String
Utilerias.imprimeDosVeces(3.14);     // E se infiere como Double
```

---

# Resumen de conceptos clave

|Concepto|Definición|Ejemplo|
|---|---|---|
|`Throwable`|Raíz de la jerarquía de excepciones y errores|`Exception`, `Error`|
|Excepción comprobada|El compilador obliga a atraparla o declararla (*catch or specify*)|`IOException`, `IllegalAccessException`|
|Excepción no comprobada|Subclase de `RuntimeException` o `Error`; no obliga a manejarla|`IllegalArgumentException`|
|`finally`|Bloque que se ejecuta siempre que termina el `try`|Cerrar recursos|
|`throw` / `throws`|Lanza una excepción / la declara en la firma|`throw new MiExcepcion("...")`|
|Multi-catch|Un solo `catch` para varios tipos no relacionados|`catch (A \| B e)`|
|`enum`|Clase con un conjunto fijo de constantes|`enum Tamano {CHICO, MEDIANO, GRANDE}`|
|Paquete|Espacio de nombres que agrupa clases|`package paquete1;`|
|Acceso de paquete|Sin modificador: visible solo en el mismo paquete|`Integer inte = 7;`|
|`protected`|Paquete + subclases de otros paquetes (vía su propio tipo)|`this.protegido`|
|Clase envolvente|Objeto que representa un valor primitivo|`Integer`, `Double`|
|Autoboxing / unboxing|Conversión automática primitivo ↔ envolvente|`Integer i = 7; int n = i;`|
|Genéricos|Tipos parametrizados verificados en compilación|`ClaseGenerica<String, String>`|
|Operador diamante|Infiere los argumentos de tipo del lado derecho|`new ClaseGenerica<>()`|
|Borrado de tipos|Los argumentos de tipo no existen en ejecución|`T` → `Object`|
|Método genérico|Declara sus propios parámetros de tipo|`<E> void imprimeDosVeces(E valor)`|

---

# Preguntas de repaso

1. ¿Cuál es la raíz de la jerarquía de excepciones y qué dos ramas principales tiene?
2. ¿Qué diferencia hay entre una excepción comprobada y una no comprobada? Da un ejemplo de cada una.
3. ¿En qué casos se ejecuta `finally`? ¿Hay alguno en que no se ejecute?
4. ¿Por qué `catch (Exception e)` no puede ir antes que `catch (InputMismatchException e)`?
5. ¿Qué ocurre si se crea un objeto excepción con `new` pero no se usa `throw`?
6. ¿Por qué un `enum` no puede heredar de otra clase? ¿Puede implementar interfaces?
7. ¿Qué diferencia hay entre `protected` y el acceso de paquete?
8. ¿Por qué `obj1.protegido` compila en `Prueba1` pero no en `PruebaEnP2`?
9. ¿Por qué `Integer c = 128, d = 128; c == d` puede dar `false`?
10. ¿Por qué no se puede escribir `ClaseGenerica<double, double>`?
11. ¿Qué es el borrado de tipos y qué consecuencia tiene en ejecución?
12. ¿Qué diferencia hay entre una clase genérica y un método genérico?

---

# Recursos oficiales

**Excepciones**

- [The Java Tutorials: Exceptions](https://docs.oracle.com/javase/tutorial/essential/exceptions/index.html) — *catch or specify*, `finally`, multi-catch y la controversia de las excepciones no comprobadas.
- [JLS Java SE 25, capítulo 11: Exceptions](https://docs.oracle.com/javase/specs/jls/se25/html/jls-11.html) — definición formal de excepciones comprobadas y no comprobadas.
- [JLS Java SE 25, §14.20: The `try` statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20) — `catch`, multi-catch, `finally` y `try-with-resources`.
- [API Java SE 25: `ReflectiveOperationException`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ReflectiveOperationException.html) — jerarquía de `IllegalAccessException`.
- [API Java SE 25: `InputMismatchException`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/InputMismatchException.html) — constructor sin mensaje.

**Enumeraciones, paquetes y acceso**

- [Dev.java: Enums](https://dev.java/learn/classes-objects/enums/) — enums como clases, constructores, `values()`, `valueOf()` y `switch`.
- [JLS Java SE 25, §8.9: Enum Classes](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.9) — constructores de `enum`, herencia implícita de `Enum`.
- [The Java Tutorials: Packages](https://docs.oracle.com/javase/tutorial/java/package/index.html) — creación, importación y convenciones de nombres.
- [The Java Tutorials: Controlling Access to Members of a Class](https://docs.oracle.com/javase/tutorial/java/javaOO/accesscontrol.html) — tabla de niveles de acceso.
- [JLS Java SE 25, §6.6: Access Control](https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html#jls-6.6) — regla detallada de `protected` (§6.6.2).

**Clases envolventes y genéricos**

- [The Java Tutorials: Autoboxing and Unboxing](https://docs.oracle.com/javase/tutorial/java/data/autoboxing.html) — conversiones automáticas.
- [JLS Java SE 25, §5.1.7: Boxing Conversion](https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.7) — garantía de caché para valores entre `-128` y `127`.
- [The Java Tutorials: Generic Types](https://docs.oracle.com/javase/tutorial/java/generics/types.html) — convención de nombres de parámetros de tipo y operador diamante.
- [The Java Tutorials: Generic Methods](https://docs.oracle.com/javase/tutorial/java/generics/genMethods.html) — sintaxis de métodos genéricos.
- [The Java Tutorials: Type Erasure](https://docs.oracle.com/javase/tutorial/java/generics/erasure.html) — verificación en compilación y borrado de tipos.
- [Dev.java: Generics](https://dev.java/learn/generics/intro/) — introducción actualizada a los genéricos.

**Libro técnico**

- Joshua Bloch, *Effective Java*, 3.ª ed., Addison-Wesley, 2018 — ítem 34 (`enum` en lugar de constantes `int`), ítems 69–77 (uso correcto de excepciones) y capítulo 5 (genéricos; ítem 26: no usar *raw types*).

> [!note] Sobre las versiones
> Los Java Tutorials de Oracle están escritos para Java 8; los conceptos de esta clase se mantienen sin cambios en versiones posteriores. Las referencias normativas (JLS y API) apuntan a Java SE 25.

---

> [!tip] Idea clave
> Las excepciones separan el flujo normal del manejo de errores: las **comprobadas** obligan a decidir qué hacer con ellas y las **no comprobadas** suelen indicar errores de programación o datos inválidos. Los `enum`, los paquetes con sus modificadores de acceso y los genéricos tienen un objetivo común: que el **compilador** detecte los errores antes de ejecutar el programa, ya sea rechazando valores inválidos, accesos no permitidos o tipos incompatibles.
