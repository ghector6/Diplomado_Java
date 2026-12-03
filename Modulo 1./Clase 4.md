---
tags:
  - diplomado
  - java
  - spring
  - unam
  - poo
  - clases
  - constructores
  - encapsulamiento
  - getters-setters
  - tostring
clase: 4
materia: Java
---

# Clase 4 — Clases, constructores, `toString()` y encapsulamiento

> [!info] Alcance
> Estas notas corresponden **solo a la Clase 4**. No se mezclan con clases anteriores.

## 1. Caracteres de escape

Comenzamos la clase repasando los **caracteres de escape**, que permiten representar ciertos caracteres especiales dentro de un `String`.

| Secuencia | Significado |
|---|---|
| `\n` | Salto de linea |
| `\t` | Tabulacion |
| `\"` | Comillas dobles |
| `\'` | Comilla simple |
| `\\` | Barra invertida |

Ejemplo:

```java
System.out.println("Nombre:\tHector\nCurso:\tJava");
```

---

## 2. Repaso de clases

Una **clase** funciona como un molde para crear objetos. En ella podemos definir:

- **Atributos:** describen el estado o las caracteristicas del objeto.
- **Metodos:** definen el comportamiento del objeto.

```java
public class Casa {
    String color;
    double precio;
    boolean jardin;

    public void imprimir() {
        System.out.println("Casa de color " + this.color);
    }
}
```

### Atributos vs. variables locales

Si una variable se declara como parte de la clase, pero **fuera de los metodos**, es un **atributo** o **campo**.

```java
public class Casa {
    String color; // atributo

    public void ejemplo() {
        int numero = 10; // variable local
    }
}
```

> [!important]
> Los atributos reciben **valores por defecto** cuando se crea un objeto. Las variables locales, en cambio, deben inicializarse antes de utilizarlas.

### Valores por defecto de los atributos

| Tipo | Valor por defecto |
|---|---|
| `byte`, `short`, `int`, `long` | `0` |
| `float`, `double` | `0.0` |
| `char` | `\u0000` |
| `boolean` | `false` |
| Tipos de referencia como `String` | `null` |

---

## 3. Referencias a objetos

Supongamos que tenemos:

```java
Casa casa1 = new Casa();
Casa casa2 = new Casa();

casa2 = casa1;
```

Al hacer:

```java
casa2 = casa1;
```

**no estamos copiando los valores de `casa1` dentro de otro objeto.**

Lo que ocurre es que `casa1` y `casa2` pasan a guardar una referencia al **mismo objeto**.

Por eso, si modificamos el objeto a traves de una referencia, el cambio tambien sera visible desde la otra:

```java
casa1.color = "Azul";
System.out.println(casa2.color); // Azul
```

> [!warning] Precision importante
> A veces se explica esto como "apuntar al hash o direccion de memoria", pero tecnicamente conviene decir que la variable contiene una **referencia al objeto**. Un `hashCode()` no es una direccion de memoria.

Ademas, el objeto que originalmente habia sido creado para `casa2` puede quedar sin referencias. Si ya no es alcanzable, Java puede posteriormente liberar esa memoria mediante el **Garbage Collector**.

---

## 4. Comportamiento de una clase: metodos

Las clases no solamente tienen atributos. Tambien tienen **comportamiento**.

Ese comportamiento se representa mediante **metodos**.

```java
public class Casa {
    String color;

    public void imprimirColor() {
        System.out.println(this.color);
    }
}
```

En Programacion Orientada a Objetos, un metodo es una funcion definida dentro de una clase y asociada al comportamiento de esa clase u objeto.

### Metodos de instancia y `static`

En los metodos que pertenecen al comportamiento de un objeto normalmente **no necesitamos `static`**.

```java
public void imprimir() {
    System.out.println(this.color);
}
```

Para ejecutar ese metodo necesitamos una instancia:

```java
Casa casa = new Casa();
casa.imprimir();
```

---

## 5. La palabra `this`

Dentro de un objeto, `this` hace referencia a la **instancia actual**.

Es especialmente util cuando un parametro tiene el mismo nombre que un atributo:

```java
public void setTitular(String titular) {
    this.titular = titular;
}
```

Aqui:

- `this.titular` -> atributo del objeto.
- `titular` -> parametro recibido por el metodo.

Sin `this`, los dos nombres podrian resultar ambiguos para nosotros al leer el codigo.

---

# 6. Constructores

Un **constructor** es un miembro especial de la clase que se ejecuta cuando creamos una instancia mediante `new`.

```java
Casa casa = new Casa();
```

En esa instruccion, `Casa()` representa la llamada al constructor.

## Caracteristicas

- Tiene el **mismo nombre que la clase**.
- **No declara tipo de retorno**, ni siquiera `void`.
- Puede recibir parametros.
- Puede sobrecargarse.
- Se ejecuta durante la creacion del objeto.

Ejemplo:

```java
public class Casa {
    String color;
    double precio;

    public Casa() {
        this.color = "Blanco";
        this.precio = 200_000;
    }
}
```

Entonces:

```java
Casa casa1 = new Casa();
Casa casa2 = new Casa();
```

Ambas casas comenzaran con los valores definidos por ese constructor.

> [!note] Sobre el modificador de acceso
> En los ejercicios usamos constructores `public`, pero Java tambien permite constructores con otros niveles de acceso, como `private` o `protected`, dependiendo del diseño de la aplicacion.

---

## 7. Sobrecarga de constructores

Podemos tener varios constructores en la misma clase siempre que tengan **diferentes listas de parametros**.

```java
public Casa() {
    this.superficie = 100;
    this.precio = 100_000;
    this.recamaras = 1;
    this.color = "Blanco";
}

public Casa(char tipo) {
    switch (tipo) {
        case 'A':
            this.superficie = 200;
            this.precio = 200_000;
            this.recamaras = 2;
            this.color = "Negro";
            break;

        case 'B':
            this.superficie = 300;
            this.precio = 300_000;
            this.recamaras = 3;
            this.color = "Azul";
            break;
    }
}
```

Podemos crear objetos de distintas maneras:

```java
Casa casaNormal = new Casa();
Casa casaTipoA = new Casa('A');
Casa casaTipoB = new Casa('B');
```

---

## 8. Llamar a otro constructor con `this()`

Un constructor puede llamar a otro constructor de **la misma clase** utilizando:

```java
this();
```

Esto se conoce como **constructor chaining** o encadenamiento de constructores.

Ejemplo:

```java
public Casa(char tipo) {
    this();

    switch (tipo) {
        case 'A':
            this.superficie = 200;
            this.precio = 200_000;
            this.recamaras = 2;
            this.color = "Negro";
            break;

        case 'B':
            this.superficie = 300;
            this.precio = 300_000;
            this.recamaras = 3;
            this.color = "Azul";
            break;
    }
}
```

Ahora, si hacemos:

```java
Casa casaTipoC = new Casa('C');
```

como no existe un `case 'C'`, el objeto conservara los valores que previamente asigno el constructor llamado mediante `this()`.

> [!important]
> Si un constructor utiliza `this(...)` para llamar a otro constructor, esa llamada debe ser la **primera instruccion del constructor**.

### Ejemplo de impresion

```java
Casa casaTipoC = new Casa('C');
casaTipoC.imprimir();

System.out.println("Iniciando la casa tipo C: " + casaTipoC);
System.out.println("\tColor: " + casaTipoC.color);
System.out.println("\tPrecio: $" + casaTipoC.precio);
System.out.println("\tTiene jardin: " + casaTipoC.jardin);
System.out.println("\tBanos: " + casaTipoC.banos);
System.out.println(casaTipoC);
```

---

# 9. `toString()`

Despues vimos el metodo `toString()`.

Todas las clases de Java heredan indirectamente de `Object`, que ya define un metodo `toString()`.

Podemos **sobrescribirlo** para decidir que representacion textual tendra nuestro objeto.

Ejemplo visto en clase:

```java
public class Cuenta {
    double saldo;
    int numero;
    String titular;

    public Cuenta() {
        this.saldo = 0;
        this.numero = 0;
        this.titular = "Por definir";
    }

    public Cuenta(int numeroDeCuenta) {
        this();

        // Simulamos consultar una base de datos
        switch (numeroDeCuenta) {
            case 123:
                this.numero = 123;
                this.titular = "Alejandro";
                this.saldo = 50;
                break;
            case 456:
                this.numero = 456;
                this.titular = "Cesar";
                this.saldo = 100;
                break;
            case 789:
                this.numero = 789;
                this.titular = "Eligio";
                this.saldo = 150;
                break;
        }
    }

    @Override
    public String toString() {
        String resultado = "Cuenta bancaria";
        return resultado;
    }
}
```

Y en `main`:

```java
public class OperacionesBancarias {
    public static void main(String[] args) {
        System.out.println("Simulacion de operaciones bancarias");

        Cuenta cuentaAlejandro = new Cuenta(123);
        Cuenta cuentaCesar = new Cuenta(456);
        Cuenta cuentaEligio = new Cuenta(789);

        System.out.println(cuentaAlejandro);
        System.out.println(cuentaCesar);
    }
}
```

Como sobrescribimos `toString()` para regresar:

```java
"Cuenta bancaria"
```

al imprimir el objeto:

```java
System.out.println(cuentaAlejandro);
```

obtenemos:

```text
Cuenta bancaria
```

Podemos hacer que `toString()` devuelva informacion mas util:

```java
@Override
public String toString() {
    return "Cuenta{" +
            "numero=" + this.numero +
            ", titular='" + this.titular + '\'' +
            ", saldo=" + this.saldo +
            '}';
}
```

### `@Override`

```java
@Override
public String toString() {
    return "Cuenta bancaria";
}
```

`@Override` indica que queremos **sobrescribir un metodo heredado**.

El profesor comento que por ahora conviene ponerlo como una especie de **double check**, porque el compilador puede verificar que realmente existe un metodo compatible en la superclase.

Por ejemplo, si escribieramos mal la firma de `toString()`, `@Override` ayudaria a detectar el error.

---

# 10. Problema: modificar atributos directamente

Con atributos accesibles desde afuera podriamos hacer algo como:

```java
cuentaAlejandro.saldo = 1_000_000;
```

Para una cuenta bancaria real esto seria un problema enorme, porque cualquier codigo externo podria modificar directamente el saldo sin respetar las reglas del sistema.

Esto nos llevo al concepto de **encapsulamiento**.

---

# 11. Encapsulamiento y `private`

Podemos restringir el acceso directo a un atributo utilizando `private`:

```java
public class Cuenta {
    private double saldo;
    private int numero;
    private String titular;
}
```

Ahora, desde otra clase, esto ya no esta permitido:

```java
cuentaAlejandro.saldo = 1_000_000; // Error de compilacion
```

La clase controla como pueden consultarse o modificarse sus datos.

---

# 12. Getters y setters

Para abrir de forma controlada el acceso a ciertos atributos podemos crear **metodos accesores**.

## Getter

Permite obtener un valor:

```java
public String getTitular() {
    return this.titular;
}
```

## Setter

Permite solicitar un cambio:

```java
public void setTitular(String titular) {
    this.titular = titular;
}
```

Convencion habitual:

- `getNombreAtributo()`
- `setNombreAtributo(...)`

Ejemplo:

```java
cuentaAlejandro.setTitular("Hector");
System.out.println(cuentaAlejandro.getTitular());
```

> [!important]
> No todos los atributos tienen obligatoriamente que tener getter y setter. Depende de que operaciones queramos permitir sobre el estado del objeto.

---

## 13. Validaciones dentro de los setters

Una ventaja del encapsulamiento es que podemos **validar** un valor antes de modificar el atributo.

```java
public void setSaldo(double saldo) {
    if (saldo >= 0) {
        this.saldo = saldo;
    }
}
```

Sin embargo, para una cuenta bancaria real probablemente ni siquiera expondriamos un `setSaldo()`. Seria mas seguro proporcionar comportamientos de negocio como:

```java
public void depositar(double cantidad) {
    // validar y depositar
}

public void retirar(double cantidad) {
    // validar saldo y retirar
}
```

Asi el objeto protege mejor sus propias reglas.

---

# 14. Por que no conviene usar `System.out.println()` para reportar errores de negocio

Tambien vimos que no es buena idea hacer algo como:

```java
if (cantidad <= 0) {
    System.out.println("Cantidad invalida");
}
```

como mecanismo principal para comunicar errores desde la logica del objeto.

¿Por que?

Porque `System.out.println()` solamente escribe en la consola. La clase quedaria innecesariamente acoplada a una interfaz de consola.

La misma logica podria utilizarse posteriormente desde:

- una aplicacion web con Spring Boot,
- una API REST,
- una interfaz grafica,
- pruebas con JUnit,
- un servicio conectado a una base de datos.

En esos escenarios, imprimir un mensaje no comunica formalmente al resto del programa que la operacion fallo.

Una opcion posterior sera aprender a comunicar estos problemas mediante mecanismos como **valores de retorno o excepciones**, dependiendo del diseño.

> [!tip] Idea clave
> La logica de negocio debe comunicar el resultado de una operacion sin depender de que exista una consola.

---

# 15. Ejercicio integrador: sistema bancario

Finalmente hicimos un sistema con operaciones como:

- **Retiros**
- **Depositos**
- **Transferencias**

El ejercicio permitio integrar los conceptos vistos:

1. Crear una clase `Cuenta`.
2. Definir atributos.
3. Crear objetos mediante constructores.
4. Sobrecargar constructores.
5. Utilizar `this` y `this()`.
6. Sobrescribir `toString()`.
7. Proteger atributos mediante `private`.
8. Utilizar getters y setters.
9. Agregar validaciones.
10. Representar comportamientos reales mediante metodos.

---

# Resumen de la Clase 4

| Concepto | Idea principal |
|---|---|
| Caracteres de escape | Representan caracteres especiales dentro de cadenas |
| Clase | Molde para crear objetos |
| Atributo | Estado o caracteristica de un objeto |
| Variable local | Variable declarada dentro de un metodo o bloque |
| Metodo | Comportamiento definido dentro de una clase |
| Referencia | Permite acceder a un objeto; dos variables pueden referenciar el mismo objeto |
| `this` | Referencia a la instancia actual |
| Constructor | Inicializa una instancia al utilizar `new` |
| Sobrecarga | Permite varias versiones de un constructor o metodo con distintos parametros |
| `this()` | Llama a otro constructor de la misma clase |
| `toString()` | Define la representacion textual del objeto |
| `@Override` | Indica que sobrescribimos un metodo heredado |
| `private` | Restringe el acceso directo a un miembro |
| Getter | Permite consultar un atributo de forma controlada |
| Setter | Permite solicitar la modificacion de un atributo |
| Encapsulamiento | Protege el estado interno y controla como se accede o modifica |

---

# Puntos clave para memorizar

> [!summary]
> - Una **clase** define estado mediante atributos y comportamiento mediante metodos.
> - Los **atributos** reciben valores por defecto; las **variables locales no**.
> - Asignar `casa2 = casa1` **no copia el objeto**: ambas variables referencian el mismo objeto.
> - `this.atributo` significa "el atributo de esta instancia".
> - Un **constructor** tiene el mismo nombre de la clase y no declara tipo de retorno.
> - Los constructores pueden estar **sobrecargados**.
> - `this()` llama a otro constructor de la misma clase y debe aparecer primero.
> - `toString()` nos permite definir como se representa textualmente un objeto.
> - `@Override` ayuda al compilador a comprobar que realmente estamos sobrescribiendo un metodo.
> - `private` evita que codigo externo modifique directamente el estado interno.
> - **Getters y setters no tienen que existir para todos los atributos**.
> - Encapsular no significa solamente "poner getters y setters": significa **controlar el acceso y proteger las reglas del objeto**.
> - La logica de negocio no deberia depender de `System.out.println()` para comunicar errores.

