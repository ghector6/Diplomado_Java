---
tags:
  - diplomado
  - java
  - spring
  - unam
---

# Clase 5 — Herencia, sobrescritura, `final` y polimorfismo en Java

> [!abstract] Introducción
> En esta clase se estudian la **herencia**, la **sobrescritura de métodos**, la palabra reservada **`final`** y el **polimorfismo**. Estos conceptos permiten reutilizar clases existentes, especializar comportamientos, restringir modificaciones y tratar objetos diferentes mediante un tipo común.

---

# Herencia

La **herencia** es un mecanismo de la programación orientada a objetos que permite crear una clase nueva a partir de una clase existente.

La clase original recibe diferentes nombres:

- **Superclase**
- **Clase padre**
- **Clase base**

La clase nueva se conoce como:

- **Subclase**
- **Clase hija**
- **Clase derivada**

Una clase hija puede:

- Reutilizar los métodos accesibles de la clase padre.
- Agregar nuevos atributos.
- Agregar nuevos métodos.
- Sobrescribir métodos heredados.
- Implementar reglas de negocio más específicas.

## Sintaxis básica

Java utiliza la palabra reservada `extends` para establecer una relación de herencia:

```java
public class Cliente extends Usuario {
}
```

En este ejemplo:

- `Usuario` es la superclase.
- `Cliente` es la subclase.
- `Cliente` hereda el estado y el comportamiento accesible de `Usuario`.

> [!important]
> Java admite **herencia simple entre clases**. Esto significa que una clase solamente puede extender directamente una superclase.

---

# Superclase `Usuario`

La clase `Usuario` contiene los atributos y comportamientos generales que pueden compartir diferentes tipos de usuarios.

```java
public class Usuario {

    // Atributos
    private String nombre;
    private String contrasena;
    private String correo;
    private int tipoUsuario;
    private double edad;
    private String nombreCompleto;
    private boolean activo;

    // Constructor sin parámetros
    public Usuario() {
        this.nombre = "";
        this.contrasena = "";
        this.correo = "";
        this.tipoUsuario = 0;
        this.edad = 18;
        this.nombreCompleto = "";
        this.activo = false;
    }

    // Constructor sobrecargado
    public Usuario(String nombre) {
        this();
        this.nombre = nombre;
        this.contrasena = "12345";
        this.correo = "gmail.com";
    }

    // Getters y setters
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
        return nombreCompleto;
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

## Regla importante sobre los constructores

Un constructor:

- Tiene el mismo nombre que la clase.
- No tiene tipo de retorno.
- Se ejecuta cuando se crea un objeto con `new`.

```java
Usuario usuario = new Usuario();
```

> [!warning]
> Un constructor no se declara con `void`. Si escribimos `public void Usuario()`, estamos creando un método, no un constructor.

## Sobrecarga de constructores

La clase `Usuario` contiene dos constructores:

```java
public Usuario()
```

```java
public Usuario(String nombre)
```

Esto es un ejemplo de **sobrecarga**, porque ambos constructores tienen el mismo nombre, pero reciben parámetros diferentes.

La instrucción:

```java
this();
```

llama a otro constructor de la misma clase. Debe ser la primera instrucción del constructor.

---

# ¿Qué se hereda realmente?

Un objeto de la clase hija contiene el estado definido en su clase padre. Sin embargo, los modificadores de acceso determinan qué miembros pueden utilizarse directamente desde la clase hija.

|Modificador|¿Es accesible directamente desde la clase hija?|
|---|---|
|`public`|Sí|
|`protected`|Sí|
|Sin modificador|Solo si las clases están en el mismo paquete|
|`private`|No|

Aunque los atributos privados forman parte del estado del objeto hijo, la clase hija no puede acceder a ellos directamente.

Por ejemplo, dentro de `Cliente` no podemos escribir:

```java
this.nombre = "Carlos";
```

Esto no está permitido porque `nombre` es `private` en `Usuario`.

Sin embargo, la clase hija sí puede utilizar un método público:

```java
this.setNombre("Carlos");
```

El método `setNombre()` pertenece a `Usuario` y es el responsable de modificar el atributo privado.

> [!important]
> No es completamente correcto decir que “solo se hereda lo público”. El objeto hijo contiene el estado de la clase padre, incluidos sus atributos privados, pero no puede acceder directamente a esos atributos.

---

# Subclase `Cliente`

Un `Cliente` también es un `Usuario`, pero agrega atributos y comportamientos particulares.

```java
public class Cliente extends Usuario {

    private int plan;
    private double saldo;

    public Cliente() {
        super();
        this.setNombre("Perro");
        this.plan = 0;
        this.saldo = 0;
    }

    public int getPlan() {
        return plan;
    }

    public void setPlan(int plan) {
        this.plan = plan;
    }

    public double getSaldo() {
        return saldo;
    }

    public void setSaldo(double saldo) {
        this.saldo = saldo;
    }

    @Override
    public String toString() {
        return "Cliente{" +
                "plan=" + plan +
                ", saldo=" + saldo +
                ", datosUsuario=" + super.toString() +
                '}';
    }
}
```

La clase `Cliente` contiene:

- El estado y comportamiento heredado de `Usuario`.
- Su propio atributo `plan`.
- Su propio atributo `saldo`.
- Su propia versión del método `toString()`.

---

# La palabra reservada `super`

La palabra reservada **`super`** hace referencia a la parte correspondiente a la superclase dentro del objeto actual.

Puede utilizarse para:

1. Llamar a un constructor de la clase padre.
2. Llamar a un método de la clase padre.
3. Acceder a un miembro heredado que fue ocultado o sobrescrito.

## Llamar al constructor del padre

```java
public Cliente() {
    super();
    this.plan = 0;
    this.saldo = 0;
}
```

La llamada a `super()` ejecuta el constructor de `Usuario`.

> [!important]
> La llamada a `super()` debe ser la primera instrucción del constructor.

Si no escribimos `super()` explícitamente, Java intenta llamar automáticamente al constructor sin parámetros de la clase padre.

Por esta razón, si la clase padre no tiene un constructor sin parámetros, la clase hija tendrá que llamar explícitamente a uno de sus constructores:

```java
public Cliente() {
    super("Cliente");
}
```

## Llamar al `toString()` del padre

Si `Cliente` sobrescribe `toString()`, todavía puede reutilizar la implementación definida en `Usuario`:

```java
@Override
public String toString() {
    return "Cliente{" +
            "plan=" + plan +
            ", saldo=" + saldo +
            ", datosUsuario=" + super.toString() +
            '}';
}
```

La expresión:

```java
super.toString()
```

llama específicamente al método `toString()` de `Usuario`.

Sin `super.toString()`, el resultado mostraría únicamente los atributos incluidos en el método `toString()` de `Cliente`.

---

# ¿Por qué `toString()` se llama automáticamente?

Todas las clases de Java heredan directa o indirectamente de la clase `Object`.

La clase `Object` define el método:

```java
public String toString()
```

Cuando una clase sobrescribe este método, Java utiliza la nueva implementación para obtener una representación textual del objeto.

## Impresión directa

La siguiente instrucción obtiene automáticamente la representación textual del objeto:

```java
System.out.println(usuario);
```

Este comportamiento es equivalente, de manera simplificada, a lo siguiente:

```java
System.out.println(String.valueOf(usuario));
```

Si el objeto no es `null`, `String.valueOf()` termina llamando a:

```java
usuario.toString();
```

Por lo tanto, estas dos instrucciones normalmente producen el mismo resultado:

```java
System.out.println(usuario);
System.out.println(usuario.toString());
```

## Concatenación con una cadena

Cuando concatenamos un objeto con un `String`, también se utiliza `toString()`:

```java
System.out.println("Usuario: " + usuario);
```

> [!important]
> No es necesario concatenar el objeto con un `String`. La instrucción `System.out.println(usuario)` también obtiene automáticamente su representación textual.

## Si no sobrescribimos `toString()`

Si una clase no sobrescribe `toString()`, se utiliza la implementación heredada de `Object`.

El resultado normalmente tendrá una apariencia similar a esta:

```text
Usuario@3fee733d
```

Esta representación incluye el nombre de la clase y un valor derivado del código hash, pero no muestra de manera útil los atributos del objeto.

---

# Sobrescritura de métodos

La **sobrescritura**, conocida en inglés como *overriding*, ocurre cuando una clase hija proporciona una implementación diferente de un método heredado.

El método de la clase hija debe tener:

- El mismo nombre.
- La misma lista de parámetros.
- Un tipo de retorno compatible.
- Un nivel de acceso igual o menos restrictivo.

La anotación `@Override` le indica al compilador que tenemos la intención de sobrescribir un método heredado.

## Ejemplo: regla de edad específica para un conductor

Un usuario general debe tener al menos 18 años, pero un conductor puede requerir una edad mínima de 25 años.

```java
public class Conductor extends Usuario {

    private String licencia;

    public String getLicencia() {
        return licencia;
    }

    public void setLicencia(String licencia) {
        this.licencia = licencia;
    }

    @Override
    public void setEdad(double edad) {
        if (edad >= 25) {
            super.setEdad(edad);
        } else {
            super.setEdad(25);
        }
    }

    @Override
    public String toString() {
        return "Conductor{" +
                "licencia='" + licencia + '\'' +
                ", datosUsuario=" + super.toString() +
                '}';
    }
}
```

El método `setEdad()` de `Conductor` redefine la regla de edad, pero continúa utilizando:

```java
super.setEdad(edad);
```

De esta forma se reutiliza el comportamiento definido en la clase `Usuario`.

---

# Sobrescritura frente a sobrecarga

La **sobrescritura** y la **sobrecarga** son conceptos diferentes.

|Aspecto|Sobrescritura|Sobrecarga|
|---|---|---|
|Nombre en inglés|Overriding|Overloading|
|Propósito|Cambiar un comportamiento heredado|Crear varias versiones de un método|
|¿Requiere herencia?|Sí|No|
|Nombre del método|Igual|Igual|
|Parámetros|Iguales|Diferentes|
|Selección del método|Durante la ejecución|Durante la compilación|
|Anotación común|`@Override`|Ninguna|

## Ejemplo de sobrescritura

```java
@Override
public void setEdad(double edad) {
    // Implementación especializada
}
```

## Ejemplo de sobrecarga

```java
public void registrar(String nombre) {
}

public void registrar(String nombre, String correo) {
}
```

Los dos métodos se llaman `registrar()`, pero reciben diferentes parámetros.

> [!tip]
> **Sobrecargar** significa utilizar el mismo nombre con diferentes parámetros.  
> **Sobrescribir** significa reemplazar un comportamiento heredado con una implementación especializada.

---

# La palabra reservada `final`

El significado de **`final`** depende del lugar donde se utilice.

|Uso|Significado|
|---|---|
|Variable `final`|No puede recibir una segunda asignación|
|Método `final`|No puede ser sobrescrito|
|Clase `final`|No puede ser heredada|

---

## Variables `final`

Una variable declarada con `final` solamente puede recibir una asignación.

```java
final int IVA = 16;
System.out.println("IVA: " + IVA);
```

La siguiente reasignación no está permitida:

```java
IVA = 15;
```

Por convención, las constantes se escriben con mayúsculas:

```java
final int IVA = 16;
final double DESCUENTO_MAXIMO = 0.25;
```

Cuando una constante pertenece a toda la clase, normalmente se utilizan `static` y `final`:

```java
public static final int IVA = 16;
```

- `static` indica que la variable pertenece a la clase.
- `final` indica que no puede ser reasignada.

> [!warning]
> `final` no siempre convierte un objeto en inmutable. En el caso de una referencia, evita que la variable apunte a otro objeto, pero el estado interno del objeto todavía podría modificarse.

Ejemplo:

```java
final Cliente cliente = new Cliente();

cliente.setSaldo(500.0); // Permitido
// cliente = new Cliente(); // No permitido
```

La referencia `cliente` no puede cambiar para apuntar a otro objeto, pero el objeto actual todavía puede modificarse mediante sus métodos.

---

## Métodos `final`

Un método declarado como `final` no puede sobrescribirse en una subclase.

```java
public final String getNombreCompleto() {
    return nombreCompleto;
}
```

La clase hija no podría hacer lo siguiente:

```java
@Override
public String getNombreCompleto() {
    return "Otro nombre";
}
```

Esto produciría un error de compilación porque el método heredado es `final`.

Si `setEdad()` fuera declarado como `final` dentro de `Usuario`:

```java
public final void setEdad(double edad) {
    if (edad >= 18) {
        this.edad = edad;
    } else {
        this.edad = 18;
    }
}
```

Entonces `Conductor` ya no podría sobrescribirlo para aplicar la edad mínima de 25 años.

> [!important]
> Un método `final` no es un “método inmutable”. La forma correcta de expresarlo es que se trata de un método que **no puede sobrescribirse**.

---

## Clases `final`

Una clase declarada como `final` no puede tener subclases.

```java
public final class Conductor extends Usuario {
}
```

Esto es válido porque `Conductor` está heredando de `Usuario`. Sin embargo, ninguna otra clase podrá heredar de `Conductor`.

Lo siguiente sería inválido:

```java
public class ConductorPremium extends Conductor {
}
```

Si la clase padre `Usuario` fuera `final`:

```java
public final class Usuario {
}
```

Entonces `Cliente` y `Conductor` ya no podrían extenderla:

```java
public class Cliente extends Usuario {
}
```

> [!important]
> Una clase `final` no es automáticamente inmutable. `final` únicamente impide que otra clase herede de ella. La inmutabilidad también requiere controlar los atributos, constructores, setters y objetos mutables almacenados en la clase.

---

# Polimorfismo

El **polimorfismo** permite que una referencia de un tipo general apunte a objetos de diferentes subclases relacionadas, mientras cada objeto conserva su comportamiento real.

Por ejemplo:

```java
Usuario usuario = new Cliente();
```

Esta instrucción contiene dos tipos importantes:

|Parte|Tipo|
|---|---|
|Tipo de la referencia|`Usuario`|
|Tipo real del objeto|`Cliente`|

La variable está declarada como `Usuario`, pero el objeto creado en memoria es un `Cliente`.

Esto es válido porque un `Cliente` **es un** `Usuario`.

## ¿Para qué sirve?

El polimorfismo permite que un programa administre diferentes objetos relacionados mediante un tipo común.

Por ejemplo, en un sistema podrían existir:

- Usuarios generales.
- Clientes.
- Conductores.

Todos estos objetos pueden almacenarse en un arreglo de tipo `Usuario[]`:

```java
Usuario[] personas = new Usuario[5];

personas[0] = new Usuario("Carlo");
personas[1] = new Usuario("Mandi");
personas[2] = new Usuario("Hector");
personas[3] = new Cliente();
personas[4] = new Conductor();
```

Esto es posible porque `Cliente` y `Conductor` heredan de `Usuario`.

Después podemos procesar todos los objetos mediante un mismo ciclo:

```java
for (int i = 0; i < personas.length; i++) {
    System.out.println(personas[i]);
}
```

Cuando se imprime cada objeto, Java ejecuta el método `toString()` correspondiente a su tipo real:

- Un `Usuario` ejecuta `Usuario.toString()`.
- Un `Cliente` ejecuta `Cliente.toString()`.
- Un `Conductor` ejecuta `Conductor.toString()`.

Esta selección del método durante la ejecución se conoce como **despacho dinámico de métodos**.

---

# Tipo de referencia frente a tipo del objeto

Consideremos la siguiente instrucción:

```java
Usuario objeto = new Cliente();
```

El **tipo de la referencia** determina cuáles miembros puede utilizar directamente el compilador.

El **tipo real del objeto** determina cuál implementación sobrescrita se ejecutará.

Por ejemplo:

```java
objeto.getNombre();
objeto.setEdad(20);
objeto.toString();
```

Estos métodos pueden utilizarse porque están declarados en `Usuario`.

Sin embargo, lo siguiente no está permitido directamente:

```java
objeto.getPlan();
```

Aunque el objeto real es un `Cliente`, la referencia está declarada como `Usuario`, y la clase `Usuario` no define el método `getPlan()`.

Para utilizar los métodos específicos de `Cliente`, podemos comprobar el tipo y realizar una conversión:

```java
if (objeto instanceof Cliente) {
    Cliente cliente = (Cliente) objeto;
    System.out.println(cliente.getPlan());
}
```

En versiones modernas de Java también podemos utilizar coincidencia de patrones:

```java
if (objeto instanceof Cliente cliente) {
    System.out.println(cliente.getPlan());
}
```

> [!important]
> El polimorfismo no significa que el objeto cambie de clase. El objeto continúa siendo un `Cliente`; solamente está siendo referenciado mediante el tipo más general `Usuario`.

---

# ¿Por qué un `Usuario[]` puede guardar objetos hijos?

Un arreglo declarado como:

```java
Usuario[] personas = new Usuario[5];
```

puede almacenar objetos de tipo `Usuario` y objetos de cualquier clase que herede de `Usuario`.

Por eso, las siguientes asignaciones son válidas:

```java
personas[0] = new Usuario();
personas[1] = new Cliente();
personas[2] = new Conductor();
```

Sin embargo, un arreglo declarado como `Cliente[]` solamente puede almacenar objetos `Cliente` u objetos de clases que hereden de `Cliente`.

```java
Cliente[] clientes = new Cliente[3];

clientes[0] = new Cliente();

// Asignaciones inválidas:
// clientes[1] = new Usuario();
// clientes[2] = new Conductor();
```

Un `Usuario` no necesariamente es un `Cliente`, y un `Conductor` no es una subclase de `Cliente`.

La relación correcta es:

```text
Usuario
├── Cliente
└── Conductor
```

`Cliente` y `Conductor` son clases hermanas porque comparten la misma clase padre. Una no hereda de la otra.

---

# Explicación práctica del polimorfismo

Supongamos que tenemos:

```java
Usuario objeto4 = new Cliente();
```

Podemos leerlo de la siguiente manera:

> “La variable `objeto4` puede manejar usuarios y actualmente contiene un objeto específico de tipo `Cliente`”.

Gracias a esto, podemos escribir métodos generales como:

```java
public static void imprimirUsuario(Usuario usuario) {
    System.out.println(usuario);
}
```

Este método puede recibir diferentes objetos:

```java
imprimirUsuario(new Usuario());
imprimirUsuario(new Cliente());
imprimirUsuario(new Conductor());
```

No necesitamos crear un método diferente para cada clase.

## Ejemplo con el teléfono celular

Un teléfono celular puede cumplir diferentes funciones:

- Teléfono.
- Cámara.
- Radio.
- Reproductor de música.

Es el mismo objeto físico, pero puede ser tratado de acuerdo con la función o abstracción que se necesite.

De manera similar, un objeto `Cliente` puede ser referenciado como:

- `Cliente`, su tipo específico.
- `Usuario`, su clase padre.
- `Object`, la clase base de todas las clases de Java.

```java
Cliente cliente = new Cliente();
Usuario usuario = cliente;
Object objeto = cliente;
```

En los tres casos, el objeto real continúa siendo un `Cliente`.

---

# Ejemplo completo

## Archivo `Usuario.java`

```java
public class Usuario {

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
        this.edad = 18;
        this.nombreCompleto = "";
        this.activo = false;
    }

    public Usuario(String nombre) {
        this();
        this.nombre = nombre;
        this.contrasena = "12345";
        this.correo = "gmail.com";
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
        return nombreCompleto;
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

    @Override
    public String toString() {
        return "Usuario{" +
                "nombre='" + nombre + '\'' +
                ", correo='" + correo + '\'' +
                ", tipoUsuario=" + tipoUsuario +
                ", edad=" + edad +
                ", activo=" + activo +
                '}';
    }
}
```

## Archivo `Cliente.java`

```java
public class Cliente extends Usuario {

    private int plan;
    private double saldo;

    public Cliente() {
        super();
        this.setNombre("Perro");
        this.plan = 0;
        this.saldo = 0;
    }

    public int getPlan() {
        return plan;
    }

    public void setPlan(int plan) {
        this.plan = plan;
    }

    public double getSaldo() {
        return saldo;
    }

    public void setSaldo(double saldo) {
        this.saldo = saldo;
    }

    @Override
    public String toString() {
        return "Cliente{" +
                "plan=" + plan +
                ", saldo=" + saldo +
                ", datosUsuario=" + super.toString() +
                '}';
    }
}
```

## Archivo `Conductor.java`

```java
public final class Conductor extends Usuario {

    private String licencia;

    public Conductor() {
        super();
        this.licencia = "";
    }

    public String getLicencia() {
        return licencia;
    }

    public void setLicencia(String licencia) {
        this.licencia = licencia;
    }

    @Override
    public void setEdad(double edad) {
        if (edad >= 25) {
            super.setEdad(edad);
        } else {
            super.setEdad(25);
        }
    }

    @Override
    public String toString() {
        return "Conductor{" +
                "licencia='" + licencia + '\'' +
                ", datosUsuario=" + super.toString() +
                '}';
    }
}
```

## Archivo `Herencia.java`

```java
public class Herencia {

    public static void main(String[] args) {

        System.out.println("HERENCIA");

        Usuario objeto1 = new Usuario();
        objeto1.setEdad(5);
        System.out.println("Objeto 1: " + objeto1);

        Cliente objeto2 = new Cliente();
        objeto2.setEdad(5);
        System.out.println("Objeto 2: " + objeto2);
        System.out.println("Correo: " + objeto2.getCorreo());
        System.out.println("Plan: " + objeto2.getPlan());

        Conductor objeto3 = new Conductor();
        objeto3.setEdad(19);
        System.out.println("Objeto 3: " + objeto3);

        System.out.println("===================");

        final int IVA = 16;
        System.out.println("IVA: " + IVA);

        // IVA = 15;
        // No se puede reasignar una variable final.

        System.out.println(objeto1);
        System.out.println(objeto1.toString());

        Usuario[] personas = new Usuario[5];

        personas[0] = new Usuario("Carlo");
        personas[1] = new Usuario("Mandi");
        personas[2] = new Usuario("Hector");
        personas[3] = new Cliente();
        personas[4] = new Conductor();

        for (Usuario persona : personas) {
            System.out.println(persona);
        }

        Cliente[] clientes = new Cliente[3];

        clientes[0] = new Cliente();

        // Asignaciones inválidas:
        // clientes[1] = new Usuario();
        // clientes[2] = new Conductor();

        Usuario objeto4 = new Cliente();
        System.out.println("Objeto 4: " + objeto4);

        if (objeto4 instanceof Cliente cliente) {
            System.out.println("Plan del cliente: " + cliente.getPlan());
        }
    }
}
```

---

# Errores comunes y correcciones

|Idea incorrecta|Explicación correcta|
|---|---|
|Los constructores son métodos `public void`|Los constructores no tienen tipo de retorno|
|Solo se heredan los miembros públicos|El objeto hijo contiene el estado heredado, pero no accede directamente a miembros privados|
|`toString()` solo se llama al concatenar|`System.out.println(objeto)` también obtiene automáticamente su representación textual|
|Una clase `final` es automáticamente inmutable|Una clase `final` solamente impide la herencia|
|Un objeto declarado como `final` no puede modificarse|La referencia no puede reasignarse, pero el estado interno podría cambiar|
|Un método `final` es inmutable|Un método `final` no puede sobrescribirse|
|El polimorfismo cambia la clase real del objeto|El objeto conserva su tipo real, pero puede manejarse mediante una referencia del padre|
|Una variable `Usuario` puede acceder a todos los métodos de `Cliente`|Solo puede acceder directamente a los métodos visibles mediante el tipo `Usuario`|
|`Cliente` y `Conductor` son intercambiables|Comparten una clase padre, pero ninguna hereda de la otra|
|`extends` copia físicamente el código|`extends` establece una relación de herencia entre las clases|

---

# Resumen de conceptos clave

|Concepto|Definición|Ejemplo|
|---|---|---|
|Herencia|Permite reutilizar y especializar una clase existente|`Cliente extends Usuario`|
|Superclase|Clase general de la cual se hereda|`Usuario`|
|Subclase|Clase especializada que hereda de otra|`Cliente`|
|`super`|Hace referencia a la parte del padre en el objeto actual|`super.toString()`|
|Sobrescritura|La clase hija reemplaza un comportamiento heredado|`Conductor.setEdad()`|
|Sobrecarga|Varios métodos comparten nombre, pero tienen diferentes parámetros|`Usuario()` y `Usuario(String)`|
|Variable `final`|No puede recibir una nueva asignación|`final int IVA = 16`|
|Método `final`|No puede ser sobrescrito|`final getNombreCompleto()`|
|Clase `final`|No puede tener clases hijas|`final class Conductor`|
|Polimorfismo|Una referencia del padre apunta a un objeto hijo|`Usuario u = new Cliente()`|
|Despacho dinámico|Java selecciona el método sobrescrito según el tipo real del objeto|`persona.toString()`|
|Tipo de referencia|Determina qué miembros se pueden utilizar directamente|`Usuario`|
|Tipo real|Determina qué implementación sobrescrita se ejecutará|`Cliente`|

---

> [!tip] Idea clave
> La herencia establece una relación de tipo **“es un”** entre las clases. Por ejemplo, un `Cliente` es un `Usuario`. El polimorfismo permite manejar diferentes subclases mediante una referencia común, sin perder el comportamiento especializado de cada objeto. El tipo de la referencia determina qué métodos pueden utilizarse directamente, mientras que el tipo real del objeto determina qué implementación sobrescrita se ejecuta.