---
topic: "Plan de estudio de 2 semanas — Refuerzo del Módulo 1"
last-reviewed: 2026-12-07
tags: [diplomado, java, poo, plan-de-estudio, junit]
---

# Plan de estudio de 2 semanas — Refuerzo del Módulo 1

> [!abstract] Cómo usar este plan
> - **12 sesiones de máximo 1 hora** y 2 días de descanso (días 7 y 14).
> - Intenta cada ejercicio **antes** de abrir la pista y la solución.
> - La semana 1 se verifica con `main()` y la consola. La semana 2 agrega JUnit 5 como parte **opcional**.
> - Resuelve los ejercicios en el proyecto `modulo-1/PracticaModulo1` del repositorio [Diplomado_Java_Practicas](https://github.com/ghector6/Diplomado_Java_Practicas) (un paquete por día: `dia01`, `dia02`…).
> - Todas las soluciones se compilaron y ejecutaron con Java 17; las pruebas JUnit (5.11.4) pasan.

> [!note] Temas considerados como Módulo 1
> Tomé como Módulo 1 las notas de la carpeta `Modulo 1.`: [[Clase 1]] a [[Clase 8]]. Los fundamentos de las clases 1 a 3 (variables, operadores, `switch`, ciclos, arreglos, `printf`, *casting*) no tienen días propios: se usan como herramienta en todos los ejercicios. El plan se centra en los temas que evaluó tu práctica: clases y objetos, encapsulamiento, herencia, polimorfismo, abstractas, interfaces, `final`, excepciones, `enum`, `ArrayList` y lambdas. Estos dos últimos siguen la [[Clase 8]], sin Streams.
>
> No reciben días propios la recursividad, los *varargs*, los paquetes, las clases envolventes, los genéricos más allá de `ArrayList<Tipo>` ni las colecciones distintas de `ArrayList` que presenta la [[Clase 8]] (`Set`, `Queue`, `Deque`, `Map`). Para una ruta más amplia, consulta [[Plan de estudio — Módulo 1]].

---

## 1. Diagnóstico de la práctica

### Puntos fuertes

| Tema | Evidencia en tu práctica |
|---|---|
| Encapsulamiento | Atributos `private`, getters y setters en `Usuario`, `Cliente` y `Conductor`. |
| Validación en *setters* | `setEdad()` lanza `IllegalArgumentException` en lugar de imprimir un error. |
| `toString()` con `super` | `Cliente` y `Conductor` reutilizan `super.toString()`. |
| `equals()` y `hashCode()` | Sobrescritos con los mismos atributos; entendiste que `remove(objeto)` usa `equals()`. |
| Abstractas y `final` | `Usuario` abstracta con `altaEnBDD()`; `Conductor` final; `getNombreCompleto()` final. |
| Sobrescritura | `Conductor.setEdad()` cambia la regla del padre usando `super.setEdad()`. |
| `enum` con atributos | `Nivel` con constructor, atributos privados y getters. |
| Excepción personalizada | `MiExcepcion extends RuntimeException` con `super(message)`. |
| Lambdas básicas | `Predicate`, `Function`, `Consumer` y `Supplier` usados correctamente. |
| `ArrayList` básico | `add`, `add(índice, …)`, `get`, `remove` por índice y por objeto, `Collections.sort`. |

### Puntos débiles

| # | Error o parte incompleta | Concepto implicado | Días de refuerzo |
|---|---|---|---|
| 1 | `Usuario(String)` no llamaba a `this()`: `nombreCompleto` quedaba en `null` (riesgo de `NullPointerException`). | Encadenamiento de constructores | 1, 3, 6, 13 |
| 2 | Comentario «los constructores son públicos `void`». | Qué es un constructor | 1 |
| 3 | `Herencia.main` quedó comentado al volver abstracta a `Usuario`; las subclases no tenían constructores con `super(...)`. | Herencia, `super(...)`, polimorfismo | 3, 4, 6, 13 |
| 4 | `ping()` calculaba `resultado` pero siempre devolvía `true`; además, el rango de `nextInt((191)+10)` era incorrecto. | Métodos `default`, lógica de retorno | 5, 6, 13 |
| 5 | `metodo()` creaba `MiExcepcion` sin `throw`. | `throw` | 8, 9 |
| 6 | `setEdad(11)` fuera de un `try` detenía el programa; `catch (Exception e)` genérico; `catch` comentado. | `try`, `catch` específicos, propagación | 2, 8, 9, 13 |
| 7 | El texto decía `1000 /` y el código dividía entre `100`; un arreglo declarado y no usado. | Atención al detalle y verificación de la salida | 8 |
| 8 | `add(1, …)` donde el comentario pedía `set`; etiqueta incorrecta en `size()`; sin recorridos. | `ArrayList`: `add` frente a `set`, ciclos | 12, 13 |
| 9 | `BiFunction` y `BiPredicate` solo en comentarios; secciones de salida en desorden. | Interfaces funcionales | 11, 13 |
| 10 | `enum` con uso mínimo: sin `values()`, `switch`, `valueOf()` ni `ordinal()`. | Enumeraciones | 10, 13 |

**Conclusión:** dominas la sintaxis de la POO. Tus fallas están en **detalles de comportamiento**: lo que un método realmente devuelve, cuándo se lanza una excepción y qué hace cada constructor. Por eso cada ejercicio pide verificar la salida exacta.

---

## 2. Calendario general

| Día | Tema                                                  | Ejercicios                          |     JUnit     | Completado |
| :-: | ----------------------------------------------------- | ----------------------------------- | :-----------: | :--------: |
|  1  | Clases, objetos, constructores y `this()`             | `Libro` + predice `Mascota`         |      No       |     ☐      |
|  2  | Encapsulamiento, validación, `equals()`/`hashCode()`  | `Producto`                          |      No       |     ☐      |
|  3  | Herencia, `super`, sobrescritura y sobrecarga         | `Empleado`, `Gerente`, `Becario`    |      No       |     ☐      |
|  4  | Polimorfismo y `final`                                | Nómina + «¿compila?»                |      No       |     ☐      |
|  5  | Clases abstractas, interfaces y métodos `default`     | `Figura`, `IEscalable`              |      No       |     ☐      |
|  6  | **Repaso integrador 1**                               | Predice la salida + estacionamiento |      No       |     ☐      |
|  7  | 🌴 Descanso                                           | —                                   |       —       |     ☐      |
|  8  | Excepciones I: `try`, `catch`, `finally`, `throw`     | `Calculadora`                       | Sí (opcional) |     ☐      |
|  9  | Excepciones II: personalizadas, `throws`, propagación | `Cuenta` y cajero                   | Sí (opcional) |     ☐      |
| 10  | Enumeraciones                                         | `EstadoPedido`                      | Sí (opcional) |     ☐      |
| 11  | Lambdas e interfaces funcionales                      | `Validaciones` + interfaz propia    | Sí (opcional) |     ☐      |
| 12  | `ArrayList` con objetos y lambdas                     | `ListaTareas` + trampa de `remove`  | Sí (opcional) |     ☐      |
| 13  | **Repaso integrador 2**                               | Predice la salida + gimnasio        | Sí (opcional) |     ☐      |
| 14  | 🌴 Descanso                                           | —                                   |       —       |     ☐      |

### Seguimiento

- [x] Día 1 — Constructores y `this()`
- [ ] Día 2 — Encapsulamiento y `equals()`
- [ ] Día 3 — Herencia y sobrescritura
- [ ] Día 4 — Polimorfismo y `final`
- [ ] Día 5 — Abstractas e interfaces
- [ ] Día 6 — Repaso integrador 1
- [ ] Día 7 — Descanso
- [ ] Día 8 — Excepciones I (+ JUnit opcional)
- [ ] Día 9 — Excepciones II (+ JUnit opcional)
- [ ] Día 10 — Enumeraciones (+ JUnit opcional)
- [ ] Día 11 — Lambdas (+ JUnit opcional)
- [ ] Día 12 — `ArrayList` (+ JUnit opcional)
- [ ] Día 13 — Repaso integrador 2 (+ JUnit opcional)
- [ ] Día 14 — Descanso

---

# Semana 1 — POO núcleo

## Día 1 — Clases, objetos, constructores y `this()`

**Objetivo:** crear objetos completamente inicializados con constructores sobrecargados y encadenados. *(Refuerza los puntos débiles 1 y 2.)*

**Repaso previo:** [[Clase 4]], secciones «Constructores», «Sobrecarga de constructores», «Llamar a otro constructor con `this()`» y «`toString()`». Repasa también la corrección de `Usuario(String)` en [[Clase 6]].

**Distribución (60 min):** 10 min de repaso · 30 min para el ejercicio 1 · 15 min para el ejercicio 2 · 5 min de verificación.

### Ejercicio 1 — Biblioteca

Crea la clase `Libro` con los atributos privados `titulo`, `autor`, `paginas` y `disponible`.

Requisitos:
1. Tres constructores: `Libro()`, `Libro(String titulo)` y `Libro(String titulo, String autor, int paginas)`.
2. Solo `Libro()` asigna valores directamente. Los demás deben reutilizarlo con `this(...)`.
3. Ningún atributo puede quedar en `null`.
4. Sobrescribe `toString()` con `@Override`.
5. En una clase `PruebaLibro`, crea un libro con cada constructor e imprímelos.

**Verificación:**

```text
Libro{titulo='Sin título', autor='Anónimo', paginas=0, disponible=true}
Libro{titulo='Cien años de soledad', autor='Anónimo', paginas=0, disponible=true}
Libro{titulo='Rayuela', autor='Julio Cortázar', paginas=600, disponible=true}
```

> [!tip]- Pista
> `this(...)` debe ser la primera instrucción del constructor. Encadénalos en cascada: el de tres parámetros llama al de uno, y el de uno llama al vacío.

> [!example]- Solución
> ```java
> // Archivo: Libro.java
> public class Libro {
>     private String titulo;
>     private String autor;
>     private int paginas;
>     private boolean disponible;
>
>     // Constructor sin parámetros: ningún atributo queda en null.
>     public Libro() {
>         this.titulo = "Sin título";
>         this.autor = "Anónimo";
>         this.paginas = 0;
>         this.disponible = true;
>     }
>
>     // this() reutiliza el constructor anterior; después solo cambia el título.
>     public Libro(String titulo) {
>         this();
>         this.titulo = titulo;
>     }
>
>     // this(titulo) encadena con el constructor de un parámetro.
>     public Libro(String titulo, String autor, int paginas) {
>         this(titulo);
>         this.autor = autor;
>         this.paginas = paginas;
>     }
>
>     // Sobrescribe el método heredado de Object.
>     @Override
>     public String toString() {
>         return "Libro{titulo='" + titulo + "', autor='" + autor
>                 + "', paginas=" + paginas + ", disponible=" + disponible + "}";
>     }
> }
>
> // Archivo: PruebaLibro.java
> public class PruebaLibro {
>     public static void main(String[] args) {
>         Libro l1 = new Libro();
>         Libro l2 = new Libro("Cien años de soledad");
>         Libro l3 = new Libro("Rayuela", "Julio Cortázar", 600);
>         System.out.println(l1);
>         System.out.println(l2);
>         System.out.println(l3);
>     }
> }
> ```

### Ejercicio 2 — Predice la salida (sin ejecutar)

Escribe en papel qué imprime cada línea de `main` y si el programa termina con error.

```java
// Archivo: Mascota.java
public class Mascota {
    private String nombre;
    private String especie;

    public Mascota() {
        this.nombre = "Sin nombre";
        this.especie = "Desconocida";
    }

    public Mascota(String nombre) {
        this.nombre = nombre;
    }

    public String getEspecie() {
        return especie;
    }

    @Override
    public String toString() {
        return nombre + " (" + especie + ")";
    }

    public static void main(String[] args) {
        Mascota m1 = new Mascota();
        Mascota m2 = new Mascota("Firulais");
        System.out.println(m1);
        System.out.println(m2);
        System.out.println(m1.getEspecie().length());
        System.out.println(m2.getEspecie().length());
    }
}
```

> [!example]- Solución
> ```text
> Sin nombre (Desconocida)
> Firulais (null)
> 11
> Exception in thread "main" java.lang.NullPointerException
> ```
> `Mascota(String)` no llama a `this()`, así que `especie` conserva su valor por defecto: `null`. Imprimirla funciona, pero invocar `.length()` sobre `null` lanza `NullPointerException`. Es el mismo error que tenía `Usuario(String)`. **Corrección:** agregar `this();` como primera línea de `Mascota(String)` y después asignar el nombre.

> [!question]- Reto opcional
> Agrega a `Libro` un atributo `private static int totalLibros` que se incremente en `Libro()`. Crea 3 libros y comprueba que vale 3. ¿Por qué basta con incrementarlo en un solo constructor?

---

## Día 2 — Encapsulamiento, validación y `equals()`

**Objetivo:** proteger el estado de un objeto con *setters* que validan, y definir cuándo dos objetos son iguales. *(Refuerza el punto débil 6.)*

**Repaso previo:** [[Clase 4]], «Encapsulamiento y `private`», «Validaciones dentro de los setters» y «Por qué no conviene usar `System.out.println()` para reportar errores de negocio». En [[Clase 7]], «`toString`, `equals` y `hashCode`».

**Distribución (60 min):** 10 min de repaso · 40 min de ejercicio · 10 min de verificación.

### Ejercicio — Inventario de papelería

Crea la clase `Producto` con `codigo`, `nombre`, `precio` y `existencias`.

Requisitos:
1. Un constructor con los cuatro valores que **use los *setters*** para validar.
2. `setPrecio()` lanza `IllegalArgumentException` si el precio es `<= 0`. `setExistencias()` la lanza si es negativo.
3. El método `vender(int cantidad)` reduce las existencias y lanza `IllegalArgumentException` si no alcanzan.
4. Dos productos son iguales si tienen el mismo `codigo`. Sobrescribe `equals()` y `hashCode()`.
5. En `main`, prueba cada operación inválida dentro de **su propio** `try`, atrapando `IllegalArgumentException` (no `Exception`). El programa debe llegar hasta la última línea.

**Verificación:**

```text
Producto{codigo='A-01', nombre='Cuaderno', precio=35.5, existencias=10}
p1 == p2: false
p1.equals(p2): true
Existencias después de vender: 7
Error: El precio debe ser mayor que cero
Error: El precio debe ser mayor que cero
Error: Existencias insuficientes
Precio final de p1: 35.5
```

> [!tip]- Pista
> En `equals()`, primero verifica `null` y `getClass()`, después convierte `Object` a `Producto` y compara con `Objects.equals()`. Si un `try` contiene dos operaciones inválidas, la segunda nunca se ejecuta.

> [!example]- Solución
> ```java
> // Archivo: Producto.java
> import java.util.Objects;
>
> public class Producto {
>     private String codigo;
>     private String nombre;
>     private double precio;
>     private int existencias;
>
>     public Producto(String codigo, String nombre, double precio, int existencias) {
>         this.codigo = codigo;
>         this.nombre = nombre;
>         // Se usan los setters para que la validación también aplique al crear el objeto.
>         setPrecio(precio);
>         setExistencias(existencias);
>     }
>
>     public String getCodigo() {
>         return codigo;
>     }
>
>     public String getNombre() {
>         return nombre;
>     }
>
>     public double getPrecio() {
>         return precio;
>     }
>
>     public int getExistencias() {
>         return existencias;
>     }
>
>     // Setter con validación: lanza la excepción en lugar de corregir el dato en silencio.
>     public void setPrecio(double precio) {
>         if (precio <= 0) {
>             throw new IllegalArgumentException("El precio debe ser mayor que cero");
>         }
>         this.precio = precio;
>     }
>
>     public void setExistencias(int existencias) {
>         if (existencias < 0) {
>             throw new IllegalArgumentException("Las existencias no pueden ser negativas");
>         }
>         this.existencias = existencias;
>     }
>
>     // Comportamiento del objeto: modifica el estado de forma controlada.
>     public void vender(int cantidad) {
>         if (cantidad > existencias) {
>             throw new IllegalArgumentException("Existencias insuficientes");
>         }
>         existencias = existencias - cantidad;
>     }
>
>     // Dos productos son iguales si tienen el mismo código.
>     @Override
>     public boolean equals(Object o) {
>         if (this == o) return true;
>         if (o == null || getClass() != o.getClass()) return false;
>         Producto otro = (Producto) o;
>         return Objects.equals(codigo, otro.codigo);
>     }
>
>     // Usa el mismo atributo que equals().
>     @Override
>     public int hashCode() {
>         return Objects.hash(codigo);
>     }
>
>     @Override
>     public String toString() {
>         return "Producto{codigo='" + codigo + "', nombre='" + nombre
>                 + "', precio=" + precio + ", existencias=" + existencias + "}";
>     }
> }
>
> // Archivo: PruebaProducto.java
> public class PruebaProducto {
>     public static void main(String[] args) {
>         Producto p1 = new Producto("A-01", "Cuaderno", 35.5, 10);
>         Producto p2 = new Producto("A-01", "Cuaderno rayado", 40, 5);
>         System.out.println(p1);
>         System.out.println("p1 == p2: " + (p1 == p2));
>         System.out.println("p1.equals(p2): " + p1.equals(p2));
>
>         p1.vender(3);
>         System.out.println("Existencias después de vender: " + p1.getExistencias());
>
>         // Cada operación inválida va dentro de su propio try para que el programa continúe.
>         try {
>             p1.setPrecio(-5);
>         } catch (IllegalArgumentException e) {
>             System.out.println("Error: " + e.getMessage());
>         }
>         try {
>             Producto p3 = new Producto("B-02", "Lápiz", 0, 3);
>             System.out.println(p3);
>         } catch (IllegalArgumentException e) {
>             System.out.println("Error: " + e.getMessage());
>         }
>         try {
>             p1.vender(50);
>         } catch (IllegalArgumentException e) {
>             System.out.println("Error: " + e.getMessage());
>         }
>         System.out.println("Precio final de p1: " + p1.getPrecio());
>     }
> }
> ```

> [!question]- Reto opcional
> Haz que `vender()` también rechace cantidades `<= 0`. Agrega el caso a `main` en su propio `try`.

---

## Día 3 — Herencia, `super`, sobrescritura y sobrecarga

**Objetivo:** construir una jerarquía en la que cada subclase inicializa al padre con `super(...)` y redefine comportamiento. *(Refuerza los puntos débiles 1 y 3.)*

**Repaso previo:** [[Clase 5]], «La palabra reservada `super`», «Sobrescritura de métodos» y «Sobrescritura frente a sobrecarga». En [[Clase 3]], «Sobrecarga de métodos».

**Distribución (60 min):** 10 min de repaso · 40 min de ejercicio · 10 min de verificación.

### Ejercicio — Nómina de una empresa

1. `Empleado` con `nombre` y `sueldoBase`, un constructor de dos parámetros y **sin** constructor vacío.
   - `calcularSueldo()` regresa el sueldo base.
   - `calcularSueldo(int horasExtra)` (**sobrecarga**) suma `$150` por hora extra al resultado de `calcularSueldo()`.
   - `toString()` muestra el nombre y `calcularSueldo()`.
2. `Gerente extends Empleado` agrega `bono`. **Sobrescribe** `calcularSueldo()` reutilizando `super.calcularSueldo()`. Su `toString()` reutiliza el del padre.
3. `Becario extends Empleado` tiene la constante `APOYO = 6000` y un constructor que solo recibe el nombre. Los becarios **no cobran horas extra**: sobrescribe la versión con parámetro.

**Verificación** (en `PruebaEmpleados`, con Ana `15000`, Luis `25000 + 5000` de bono y Sofía becaria):

```text
Empleado{nombre='Ana', sueldo=15000.0}
Empleado{nombre='Luis', sueldo=30000.0} Gerente{bono=5000.0}
Empleado{nombre='Sofía', sueldo=6000.0}
Ana con 2 horas extra: 15300.0
Luis con 2 horas extra: 30300.0
Sofía con 2 horas extra: 6000.0
```

> [!tip]- Pista
> Como `Empleado` no tiene constructor vacío, si una subclase no llama a `super(nombre, sueldoBase)`, **no compila**. Observa el caso de Luis: `calcularSueldo(2)` está en `Empleado`, pero llama a la versión de `calcularSueldo()` de `Gerente`.

> [!example]- Solución
> ```java
> // Archivo: Empleado.java
> public class Empleado {
>     private String nombre;
>     private double sueldoBase;
>
>     public Empleado(String nombre, double sueldoBase) {
>         this.nombre = nombre;
>         this.sueldoBase = sueldoBase;
>     }
>
>     public String getNombre() {
>         return nombre;
>     }
>
>     public double getSueldoBase() {
>         return sueldoBase;
>     }
>
>     public double calcularSueldo() {
>         return sueldoBase;
>     }
>
>     // Sobrecarga: mismo nombre, distinta lista de parámetros.
>     public double calcularSueldo(int horasExtra) {
>         return calcularSueldo() + horasExtra * 150;
>     }
>
>     @Override
>     public String toString() {
>         return "Empleado{nombre='" + nombre + "', sueldo=" + calcularSueldo() + "}";
>     }
> }
>
> // Archivo: Gerente.java
> public class Gerente extends Empleado {
>     private double bono;
>
>     // super(...) debe inicializar la parte heredada de Empleado.
>     public Gerente(String nombre, double sueldoBase, double bono) {
>         super(nombre, sueldoBase);
>         this.bono = bono;
>     }
>
>     public double getBono() {
>         return bono;
>     }
>
>     // Sobrescritura: reutiliza el cálculo del padre y agrega el bono.
>     @Override
>     public double calcularSueldo() {
>         return super.calcularSueldo() + bono;
>     }
>
>     @Override
>     public String toString() {
>         return super.toString() + " Gerente{bono=" + bono + "}";
>     }
> }
>
> // Archivo: Becario.java
> public class Becario extends Empleado {
>     public static final double APOYO = 6000;
>
>     // El becario siempre recibe el mismo apoyo económico.
>     public Becario(String nombre) {
>         super(nombre, APOYO);
>     }
>
>     // Sobrescribe la versión sobrecargada: los becarios no cobran horas extra.
>     @Override
>     public double calcularSueldo(int horasExtra) {
>         return calcularSueldo();
>     }
> }
>
> // Archivo: PruebaEmpleados.java
> public class PruebaEmpleados {
>     public static void main(String[] args) {
>         Empleado e = new Empleado("Ana", 15000);
>         Gerente g = new Gerente("Luis", 25000, 5000);
>         Becario b = new Becario("Sofía");
>
>         System.out.println(e);
>         System.out.println(g);
>         System.out.println(b);
>         System.out.println("Ana con 2 horas extra: " + e.calcularSueldo(2));
>         System.out.println("Luis con 2 horas extra: " + g.calcularSueldo(2));
>         System.out.println("Sofía con 2 horas extra: " + b.calcularSueldo(2));
>     }
> }
> ```

> [!question]- Reto opcional
> Agrega `Vendedor extends Empleado` con un porcentaje de comisión sobre un monto de ventas. ¿Qué método sobrescribes?

---

## Día 4 — Polimorfismo y `final`

**Objetivo:** tratar objetos distintos a través de la clase padre y distinguir entre el tipo de la referencia y el tipo del objeto. *(Refuerza el punto débil 3.)*

**Repaso previo:** [[Clase 5]], «Polimorfismo», «Tipo de referencia frente a tipo del objeto», «¿Por qué un `Usuario[]` puede guardar objetos hijos?» y «La palabra reservada `final`». En [[Clase 6]], «Uso de `final`».

**Distribución (60 min):** 10 min de repaso · 30 min para el ejercicio 1 · 15 min para el ejercicio 2 · 5 min de verificación.

### Ejercicio 1 — Nómina polimórfica

Usa las clases del día 3.

1. Haz `final` el método `getNombre()` de `Empleado` y la clase `Becario`.
2. En `PruebaNomina`, crea un `Empleado[]` con: Ana (empleada, 15000), Luis (gerente, 25000 + 5000), Sofía (becaria) y Marta (gerente, 20000 + 3000).
3. Escribe `public static double calcularNomina(Empleado[] plantilla)`, que sume `calcularSueldo()` con un for-each.
4. Imprime cada nombre con su sueldo usando un `for` con índice, y después el total.

**Verificación:**

```text
Ana: 15000.0
Luis: 30000.0
Sofía: 6000.0
Marta: 23000.0
Nómina total: 74000.0
```

> [!tip]- Pista
> `calcularNomina()` no necesita saber qué tipo de empleado recibe: Java ejecuta la versión del objeto real.

> [!example]- Solución
> ```java
> // En Empleado.java: método final.
> public final String getNombre() {
>     return nombre;
> }
>
> // En Becario.java: clase final.
> public final class Becario extends Empleado {
>     // ... igual que en el día 3
> }
> ```
>
> ```java
> // Archivo: PruebaNomina.java
> public class PruebaNomina {
>     // Recibe la clase padre: acepta cualquier subclase de Empleado.
>     public static double calcularNomina(Empleado[] plantilla) {
>         double total = 0;
>         for (Empleado empleado : plantilla) {
>             // Se ejecuta la versión de calcularSueldo() del tipo real del objeto.
>             total += empleado.calcularSueldo();
>         }
>         return total;
>     }
>
>     public static void main(String[] args) {
>         Empleado[] plantilla = new Empleado[4];
>         plantilla[0] = new Empleado("Ana", 15000);
>         plantilla[1] = new Gerente("Luis", 25000, 5000);
>         plantilla[2] = new Becario("Sofía");
>         plantilla[3] = new Gerente("Marta", 20000, 3000);
>
>         for (int i = 0; i < plantilla.length; i++) {
>             System.out.println(plantilla[i].getNombre() + ": " + plantilla[i].calcularSueldo());
>         }
>         System.out.println("Nómina total: " + calcularNomina(plantilla));
>     }
> }
> ```

### Ejercicio 2 — ¿Compila o no?

Sin usar el IDE, indica si cada instrucción compila. Si no compila, explica por qué. Si compila, indica qué imprime.

```java
Empleado e = new Gerente("Luis", 25000, 5000);    // 1
Gerente g = new Empleado("Ana", 15000);           // 2
System.out.println(e.getBono());                  // 3
System.out.println(e.calcularSueldo());           // 4
class Practicante extends Becario { }             // 5
// 6: en Gerente → public String getNombre() { return "Sr. " + super.getNombre(); }
Empleado[] lista = {new Becario("Sofía"), e};     // 7
```

> [!example]- Solución
> 1. ✅ Compila: un `Gerente` **es un** `Empleado`.
> 2. ❌ No compila: un `Empleado` no necesariamente es un `Gerente`.
> 3. ❌ No compila: la referencia es de tipo `Empleado`, que no declara `getBono()`. El tipo de la referencia decide **qué métodos puedes llamar**.
> 4. ✅ Imprime `30000.0`: el tipo del objeto decide **qué versión se ejecuta**.
> 5. ❌ No compila: `Becario` es `final`.
> 6. ❌ No compila: `getNombre()` es `final`.
> 7. ✅ Compila: un arreglo de la clase padre acepta objetos de sus subclases.

> [!question]- Reto opcional
> Escribe `public static Empleado mayorSueldo(Empleado[] plantilla)`, que regrese el empleado con el sueldo más alto.

---

## Día 5 — Clases abstractas, interfaces y métodos `default`

**Objetivo:** combinar una clase abstracta con una interfaz y escribir un método `default` que **devuelva lo que calcula**. *(Refuerza el punto débil 4.)*

**Repaso previo:** [[Clase 6]], «Clases y métodos abstractos», «Interfaces», «`extends` e `implements`», «Clase abstracta vs interfaz», «Métodos `default`» y «Error lógico en `ping()`».

**Distribución (60 min):** 10 min de repaso · 40 min de ejercicio · 10 min de verificación.

### Ejercicio — Figuras geométricas

1. `Figura`, abstracta, con `nombre`, los métodos abstractos `area()` y `perimetro()`, y el método concreto `describir()`. Este imprime con `printf` usando 2 decimales.
2. La interfaz `IEscalable` con:
   - la constante `FACTOR_MAXIMO = 3`;
   - el método abstracto `void escalar(double factor)`;
   - el método `default boolean factorValido(double factor)`, que regresa `true` solo si `0 < factor <= FACTOR_MAXIMO`.
3. `Rectangulo extends Figura implements IEscalable`. `escalar()` lanza `IllegalArgumentException` si el factor no es válido.
4. `Circulo extends Figura`, que **no** implementa la interfaz.
5. En `main`: recorre un `Figura[]`, escala el rectángulo por 2 y luego intenta escalarlo por 5 dentro de un `try`.

**Verificación** (con un `Rectangulo(4, 2)` y un `Circulo(1)`):

```text
Rectángulo -> área: 8.00, perímetro: 12.00
Círculo -> área: 3.14, perímetro: 6.28
Rectángulo -> área: 32.00, perímetro: 24.00
Error: Factor fuera de rango: 5.0
¿Factor 3 válido? true
```

> [!note]
> Según la configuración regional de tu equipo, `printf` puede mostrar `8,00` en lugar de `8.00`. Ambas salidas son correctas.

> [!tip]- Pista
> `factorValido()` puede resolverse en una sola línea: `return factor > 0 && factor <= FACTOR_MAXIMO;`. Si guardas el resultado en una variable, **regrésala**: no repitas el error de `ping()`.

> [!example]- Solución
> ```java
> // Archivo: Figura.java
> // Clase abstracta: no se puede instanciar, pero define lo común a todas las figuras.
> public abstract class Figura {
>     private String nombre;
>
>     public Figura(String nombre) {
>         this.nombre = nombre;
>     }
>
>     public String getNombre() {
>         return nombre;
>     }
>
>     // Métodos abstractos: cada subclase concreta debe implementarlos.
>     public abstract double area();
>
>     public abstract double perimetro();
>
>     // Método concreto que usa los métodos abstractos.
>     public void describir() {
>         System.out.printf("%s -> área: %.2f, perímetro: %.2f%n", nombre, area(), perimetro());
>     }
> }
>
> // Archivo: IEscalable.java
> public interface IEscalable {
>     // Constante: implícitamente public, static y final.
>     double FACTOR_MAXIMO = 3;
>
>     void escalar(double factor);
>
>     // Método default: regresa el resultado calculado, no un valor fijo.
>     default boolean factorValido(double factor) {
>         return factor > 0 && factor <= FACTOR_MAXIMO;
>     }
> }
>
> // Archivo: Rectangulo.java
> public class Rectangulo extends Figura implements IEscalable {
>     private double base;
>     private double altura;
>
>     public Rectangulo(double base, double altura) {
>         super("Rectángulo");
>         this.base = base;
>         this.altura = altura;
>     }
>
>     @Override
>     public double area() {
>         return base * altura;
>     }
>
>     @Override
>     public double perimetro() {
>         return 2 * (base + altura);
>     }
>
>     // Implementa el método de la interfaz usando su método default.
>     @Override
>     public void escalar(double factor) {
>         if (!factorValido(factor)) {
>             throw new IllegalArgumentException("Factor fuera de rango: " + factor);
>         }
>         base = base * factor;
>         altura = altura * factor;
>     }
> }
>
> // Archivo: Circulo.java
> public class Circulo extends Figura {
>     private double radio;
>
>     public Circulo(double radio) {
>         super("Círculo");
>         this.radio = radio;
>     }
>
>     @Override
>     public double area() {
>         return Math.PI * radio * radio;
>     }
>
>     @Override
>     public double perimetro() {
>         return 2 * Math.PI * radio;
>     }
> }
>
> // Archivo: PruebaFiguras.java
> public class PruebaFiguras {
>     public static void main(String[] args) {
>         Rectangulo rectangulo = new Rectangulo(4, 2);
>         Figura[] figuras = {rectangulo, new Circulo(1)};
>
>         for (Figura figura : figuras) {
>             figura.describir();
>         }
>
>         rectangulo.escalar(2);
>         rectangulo.describir();
>
>         try {
>             rectangulo.escalar(5);
>         } catch (IllegalArgumentException e) {
>             System.out.println("Error: " + e.getMessage());
>         }
>         System.out.println("¿Factor 3 válido? " + rectangulo.factorValido(3));
>     }
> }
> ```

> [!question]- Reto opcional
> Haz que `Circulo` también implemente `IEscalable`. ¿Necesitas reescribir `factorValido()`?

---

## Día 6 — Repaso integrador 1

**Objetivo:** combinar herencia, sobrecarga, sobrescritura, polimorfismo, abstractas, interfaces y `final` sin apoyo de los apuntes. *(Refuerza los puntos débiles 1, 3 y 4.)*

**Repaso previo:** solo 5 minutos. Hojea los títulos de [[Clase 5]] y [[Clase 6]]. Intenta resolver todo sin abrirlos.

**Distribución (60 min):** 5 min de repaso · 15 min para predecir la salida · 35 min para el ejercicio · 5 min de verificación.

### Ejercicio 1 — Predice la salida (sin ejecutar)

Escribe las 6 líneas que imprime el programa. Después ejecútalo y compara.

```java
// Archivo: PrediceAnimales.java
class Animal {
    public String sonido() {
        return "...";
    }

    public String presentar() {
        return "Soy un animal que hace " + sonido();
    }

    public String comer(String comida) {
        return "Animal come " + comida;
    }

    public String comer(int porciones) {
        return "Animal come " + porciones + " porciones";
    }
}

class Perro extends Animal {
    @Override
    public String sonido() {
        return "guau";
    }

    @Override
    public String comer(String comida) {
        return "Perro come " + comida;
    }
}

class Gato extends Animal {
    public String sonido(String estado) {
        return "miau " + estado;
    }
}

public class PrediceAnimales {
    public static void main(String[] args) {
        Animal a1 = new Perro();
        Animal a2 = new Gato();
        Gato g = new Gato();
        System.out.println(a1.presentar());
        System.out.println(a2.presentar());
        System.out.println(a1.comer("croquetas"));
        System.out.println(a1.comer(3));
        System.out.println(g.sonido("feliz"));
        System.out.println(g.sonido());
    }
}
```

> [!example]- Solución
> ```text
> Soy un animal que hace guau
> Soy un animal que hace ...
> Perro come croquetas
> Animal come 3 porciones
> miau feliz
> ...
> ```
> - Línea 1: `presentar()` está en `Animal`, pero `sonido()` está **sobrescrito** en `Perro`. Se ejecuta la versión del objeto real.
> - Línea 2: `Gato` **no sobrescribe** `sonido()`: `sonido(String)` es una **sobrecarga**, porque cambia la lista de parámetros.
> - Línea 4: `Perro` solo sobrescribió `comer(String)`. La versión `comer(int)` se hereda sin cambios.

### Ejercicio 2 — Estacionamiento

1. La interfaz `ICobrable` con la constante `IVA = 0.16`, el método abstracto `double tarifaPorHora()` y el método `default double calcularTotal(int horas)`. Este regresa el subtotal más IVA y lanza `IllegalArgumentException` si `horas <= 0`.
2. `Vehiculo`, abstracta, que implementa `ICobrable`, con `placa`, el método **final** `getPlaca()` y `toString()`.
3. `Auto` (tarifa `$25`) y `Motocicleta` (tarifa `$10`, clase **final**).
4. En `Estacionamiento.main`, recorre un `Vehiculo[]` e imprime el total por 4 horas. Después intenta cobrar 0 horas.

**Verificación:**

```text
Vehiculo{placa='ABC-123', tarifa=25.0}
ABC-123 por 4 horas: $116.0
Vehiculo{placa='XYZ-99', tarifa=10.0}
XYZ-99 por 4 horas: $46.4
Error: Las horas deben ser mayores que cero
```

> [!tip]- Pista
> `Vehiculo` puede declarar `implements ICobrable` sin implementar `tarifaPorHora()` porque es abstracta: la obligación pasa a `Auto` y `Motocicleta`. El método `default` llama a `tarifaPorHora()` y obtiene la versión de cada subclase.

> [!example]- Solución
> ```java
> // Archivo: ICobrable.java
> public interface ICobrable {
>     double IVA = 0.16;
>
>     double tarifaPorHora();
>
>     // Método default: calcula el total con IVA y valida las horas.
>     default double calcularTotal(int horas) {
>         if (horas <= 0) {
>             throw new IllegalArgumentException("Las horas deben ser mayores que cero");
>         }
>         double subtotal = tarifaPorHora() * horas;
>         return subtotal + subtotal * IVA;
>     }
> }
>
> // Archivo: Vehiculo.java
> // Abstracta: implementa ICobrable sin definir tarifaPorHora(); esa obligación pasa a las subclases.
> public abstract class Vehiculo implements ICobrable {
>     private String placa;
>
>     public Vehiculo(String placa) {
>         this.placa = placa;
>     }
>
>     // Método final: la placa se obtiene igual en todos los vehículos.
>     public final String getPlaca() {
>         return placa;
>     }
>
>     @Override
>     public String toString() {
>         return "Vehiculo{placa='" + placa + "', tarifa=" + tarifaPorHora() + "}";
>     }
> }
>
> // Archivo: Auto.java
> public class Auto extends Vehiculo {
>     public Auto(String placa) {
>         super(placa);
>     }
>
>     @Override
>     public double tarifaPorHora() {
>         return 25;
>     }
> }
>
> // Archivo: Motocicleta.java
> // Clase final: no se puede heredar de Motocicleta.
> public final class Motocicleta extends Vehiculo {
>     public Motocicleta(String placa) {
>         super(placa);
>     }
>
>     @Override
>     public double tarifaPorHora() {
>         return 10;
>     }
> }
>
> // Archivo: Estacionamiento.java
> public class Estacionamiento {
>     public static void main(String[] args) {
>         Vehiculo[] vehiculos = {new Auto("ABC-123"), new Motocicleta("XYZ-99")};
>
>         // Polimorfismo: cada vehículo usa su propia tarifa dentro del método default.
>         for (Vehiculo vehiculo : vehiculos) {
>             System.out.println(vehiculo);
>             System.out.println(vehiculo.getPlaca() + " por 4 horas: $" + vehiculo.calcularTotal(4));
>         }
>
>         try {
>             vehiculos[0].calcularTotal(0);
>         } catch (IllegalArgumentException e) {
>             System.out.println("Error: " + e.getMessage());
>         }
>     }
> }
> ```

> [!question]- Reto opcional
> Intenta escribir `class MotoElectrica extends Motocicleta {}` y lee el mensaje de error del compilador.

---

## Día 7 — 🌴 Descanso

Sin actividades.

---

# Semana 2 — Excepciones, `enum`, lambdas y `ArrayList` (+ JUnit opcional)

> [!info] Sobre JUnit en esta semana
> Las secciones marcadas con **🧪 JUnit (opcional)** duran como máximo 15 a 20 minutos. Si decides omitirlas, usa ese tiempo para el reto opcional o para repetir el ejercicio sin ver la solución. Solo se usan `@Test`, `assertEquals`, `assertTrue`, `assertFalse` y `assertThrows`.

## Día 8 — Excepciones I: `try`, `catch`, `finally` y `throw`

**Objetivo:** atrapar excepciones específicas, entender cuándo se ejecuta `finally` y lanzar excepciones con `throw`. *(Refuerza los puntos débiles 5, 6 y 7.)*

**Repaso previo:** [[Clase 6]], «`try` y `catch`», «Orden de los bloques `catch`» y «`throw` y `throws`». En [[Clase 7]], «2.3 `try`, `catch` y `finally`» y «2.4 `throw` y propagación».

**Distribución (60 min):** 10 min de repaso · 25 min de ejercicio · 20 min de 🧪 JUnit (opcional) · 5 min de verificación.

### Ejercicio — Calculadora segura

1. La clase `Calculadora` con tres métodos `static`:
   - `int dividir(int dividendo, int divisor)`;
   - `int elementoEn(int[] datos, int indice)`;
   - `void validarEdad(int edad)`, que **lanza** `IllegalArgumentException` con `throw` si la edad es negativa y, si no, imprime `Edad válida: …`.
2. En `PruebaExcepciones`, usa `datos = {10, 20, 30}`, `indices = {1, 2, 7}` y `divisores = {5, 0, 2}`. En un ciclo, para cada caso `i`, obtén `datos[indices[i]]` y divídelo entre `divisores[i]`.
3. Usa un `catch` para `ArithmeticException` y otro para `ArrayIndexOutOfBoundsException` (no `Exception`). Agrega un `finally` que imprima `Fin del caso N`.
4. Llama a `validarEdad(20)` y luego a `validarEdad(-3)` dentro de un `try`. Verifica que la línea siguiente a `validarEdad(-3)` **no** se imprima.
5. Comprueba que el **texto** de cada mensaje coincida con la operación que realmente se ejecuta.

**Verificación:**

```text
Resultado: 4
Fin del caso 1
Error aritmético: / by zero
Fin del caso 2
Índice inválido: 7
Fin del caso 3
Edad válida: 20
Error: La edad no puede ser negativa: -3
El programa terminó normalmente
```

> [!tip]- Pista
> Coloca el `try` **dentro** del `for`. Así, un error en un caso no impide procesar los siguientes. En `validarEdad()`, recuerda que `new IllegalArgumentException(...)` solo crea el objeto: sin `throw` no pasa nada.

> [!example]- Solución
> ```java
> // Archivo: Calculadora.java
> public class Calculadora {
>     // Lanza ArithmeticException si el divisor es 0.
>     public static int dividir(int dividendo, int divisor) {
>         return dividendo / divisor;
>     }
>
>     // Lanza ArrayIndexOutOfBoundsException si el índice no existe.
>     public static int elementoEn(int[] datos, int indice) {
>         return datos[indice];
>     }
>
>     // throw lanza la excepción; crearla con new no basta.
>     public static void validarEdad(int edad) {
>         if (edad < 0) {
>             throw new IllegalArgumentException("La edad no puede ser negativa: " + edad);
>         }
>         System.out.println("Edad válida: " + edad);
>     }
> }
>
> // Archivo: PruebaExcepciones.java
> public class PruebaExcepciones {
>     public static void main(String[] args) {
>         int[] datos = {10, 20, 30};
>         int[] indices = {1, 2, 7};
>         int[] divisores = {5, 0, 2};
>
>         for (int i = 0; i < indices.length; i++) {
>             try {
>                 int elemento = Calculadora.elementoEn(datos, indices[i]);
>                 System.out.println("Resultado: " + Calculadora.dividir(elemento, divisores[i]));
>             } catch (ArithmeticException e) {
>                 System.out.println("Error aritmético: " + e.getMessage());
>             } catch (ArrayIndexOutOfBoundsException e) {
>                 System.out.println("Índice inválido: " + indices[i]);
>             } finally {
>                 // Se ejecuta en cada vuelta, con o sin excepción.
>                 System.out.println("Fin del caso " + (i + 1));
>             }
>         }
>
>         try {
>             Calculadora.validarEdad(20);
>             Calculadora.validarEdad(-3);
>             System.out.println("Esta línea no se imprime");
>         } catch (IllegalArgumentException e) {
>             System.out.println("Error: " + e.getMessage());
>         }
>         System.out.println("El programa terminó normalmente");
>     }
> }
> ```

### 🧪 JUnit (opcional) — Configuración sin Maven ni Gradle

**Paso 1. Proyecto.** Usa tu proyecto `PracticaModulo1`. Si lo creas ahora: *File → New → Project → Java*, con **Build system: IntelliJ** y JDK 17.

**Paso 2. Carpeta de pruebas.** Clic derecho sobre la raíz del proyecto → *New → Directory* → `test`. Después, clic derecho sobre `test` → *Mark Directory as → Test Sources Root* (la carpeta se vuelve verde).

**Paso 3. Agregar JUnit 5.** Elige una opción:
- **A (la más sencilla):** abre `Calculadora.java`, coloca el cursor sobre el nombre de la clase y presiona `⌥ ↩` → *Create Test*. En *Testing library*, elige **JUnit5**. Si aparece «JUnit5 library not found in the module», presiona **Fix** → *OK*. IntelliJ descarga la biblioteca y la agrega al módulo.
- **B (manual):** *File → Project Structure* (`⌘ ;`) → *Modules → Dependencies → + → Library… → New Library → From Maven…*. Escribe `org.junit.jupiter:junit-jupiter:5.11.4`, marca *Download to* `lib/` y acepta. Cambia el *Scope* a **Test**.

> [!note]
> La opción B usa el repositorio de Maven solo para **descargar** los archivos `.jar`. El proyecto no usa Maven como herramienta de construcción.

**Paso 4. Primera prueba.** Crea `test/CalculadoraTest.java`:

```java
// Archivo: CalculadoraTest.java
import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.Test;

class CalculadoraTest {

    @Test
    void dividirRegresaElCociente() {
        Assertions.assertEquals(5, Calculadora.dividir(10, 2));
    }

    @Test
    void dividirTruncaElResultado() {
        // División entera: 7 / 2 da 3, no 3.5.
        Assertions.assertEquals(3, Calculadora.dividir(7, 2));
    }

    @Test
    void elementoEnRegresaElValorDeLaPosicion() {
        int[] datos = {10, 20, 30};
        Assertions.assertEquals(20, Calculadora.elementoEn(datos, 1));
    }
}
```

- `@Test` marca un método como prueba.
- `assertEquals(esperado, real)` falla si los valores son distintos. Es un método `static` de la clase `Assertions`, como los que viste en [[Clase 6]]. IntelliJ puede generar `import static ...Assertions.*;` para escribir solo `assertEquals(...)`: ambas formas son válidas.

**Paso 5. Ejecutar.** Presiona el triángulo verde junto a `class CalculadoraTest` o usa `⌃ ⇧ R`.

**Verificación:** el panel muestra **3 tests passed** en verde. Después cambia el `5` por `6` en la primera prueba y ejecuta de nuevo. Deberías ver un mensaje como `expected: <6> but was: <5>`. Regresa el valor a `5`.

> [!question]- Reto opcional
> Agrega lectura con `Scanner` (como en tu práctica) y un `catch` para `InputMismatchException`. Cierra el `Scanner` en el `finally`.

---

## Día 9 — Excepciones II: personalizadas, `throws` y propagación

**Objetivo:** distinguir excepciones comprobadas de no comprobadas, declarar con `throws` y dejar que una excepción se propague a quien la puede manejar. *(Refuerza los puntos débiles 5 y 6.)*

**Repaso previo:** [[Clase 7]], «2.2 Excepciones comprobadas y no comprobadas», «2.4 `throw` y propagación», «2.5 ¿Atrapar siempre `Exception`?» y «2.6 Excepciones personalizadas».

**Distribución (60 min):** 10 min de repaso · 30 min de ejercicio · 15 min de 🧪 JUnit (opcional) · 5 min de verificación.

### Ejercicio — Cuenta bancaria y cajero

1. `SaldoInsuficienteExcepcion extends Exception` (**comprobada**) y `MontoInvalidoExcepcion extends RuntimeException` (**no comprobada**), cada una con un constructor que reciba el mensaje.
2. `Cuenta` con `titular` y `saldo`:
   - `depositar(double monto)` lanza `MontoInvalidoExcepcion` si `monto <= 0`;
   - `retirar(double monto)` lanza `MontoInvalidoExcepcion` si `monto <= 0` y `SaldoInsuficienteExcepcion` si `monto > saldo`. ¿Qué debe declarar la firma?
3. En `Cajero`, escribe `retirarDosVeces(Cuenta cuenta, double monto)`, que **no atrape** la excepción, sino que la **propague** con `throws`.
4. En `main`, deposita `500` en una cuenta con `1000`. Después llama a `retirarDosVeces(cuenta, 1000)` en un `try` con `catch` y `finally`, y finalmente intenta depositar `-20`.

**Verificación:**

```text
Saldo después del depósito: 1500.0
Primer retiro correcto, saldo: 500.0
Error: Saldo insuficiente: disponible 500.0, solicitado 1000.0
Saldo final: 500.0
Error: El depósito debe ser mayor que cero
```

> [!tip]- Pista
> Si quitas `throws SaldoInsuficienteExcepcion` de `retirar()`, el código no compila, porque es comprobada. Con `MontoInvalidoExcepcion` el compilador no exige nada, porque hereda de `RuntimeException`.

> [!example]- Solución
> ```java
> // Archivo: SaldoInsuficienteExcepcion.java
> // Hereda de Exception: es comprobada, obliga a usar try-catch o throws.
> public class SaldoInsuficienteExcepcion extends Exception {
>     public SaldoInsuficienteExcepcion(String mensaje) {
>         super(mensaje);
>     }
> }
>
> // Archivo: MontoInvalidoExcepcion.java
> // Hereda de RuntimeException: es no comprobada.
> public class MontoInvalidoExcepcion extends RuntimeException {
>     public MontoInvalidoExcepcion(String mensaje) {
>         super(mensaje);
>     }
> }
>
> // Archivo: Cuenta.java
> public class Cuenta {
>     private String titular;
>     private double saldo;
>
>     public Cuenta(String titular, double saldoInicial) {
>         if (saldoInicial < 0) {
>             throw new MontoInvalidoExcepcion("El saldo inicial no puede ser negativo");
>         }
>         this.titular = titular;
>         this.saldo = saldoInicial;
>     }
>
>     public String getTitular() {
>         return titular;
>     }
>
>     public double getSaldo() {
>         return saldo;
>     }
>
>     public void depositar(double monto) {
>         if (monto <= 0) {
>             throw new MontoInvalidoExcepcion("El depósito debe ser mayor que cero");
>         }
>         saldo = saldo + monto;
>     }
>
>     // throws es obligatorio porque SaldoInsuficienteExcepcion es comprobada.
>     public void retirar(double monto) throws SaldoInsuficienteExcepcion {
>         if (monto <= 0) {
>             throw new MontoInvalidoExcepcion("El retiro debe ser mayor que cero");
>         }
>         if (monto > saldo) {
>             throw new SaldoInsuficienteExcepcion("Saldo insuficiente: disponible "
>                     + saldo + ", solicitado " + monto);
>         }
>         saldo = saldo - monto;
>     }
> }
>
> // Archivo: Cajero.java
> public class Cajero {
>     // No atrapa la excepción: la propaga a quien llama con throws.
>     public static void retirarDosVeces(Cuenta cuenta, double monto) throws SaldoInsuficienteExcepcion {
>         cuenta.retirar(monto);
>         System.out.println("Primer retiro correcto, saldo: " + cuenta.getSaldo());
>         cuenta.retirar(monto);
>         System.out.println("Segundo retiro correcto");
>     }
>
>     public static void main(String[] args) {
>         Cuenta cuenta = new Cuenta("Ana", 1000);
>         cuenta.depositar(500);
>         System.out.println("Saldo después del depósito: " + cuenta.getSaldo());
>
>         // Captura la excepción comprobada que se propagó desde retirarDosVeces().
>         try {
>             retirarDosVeces(cuenta, 1000);
>         } catch (SaldoInsuficienteExcepcion e) {
>             System.out.println("Error: " + e.getMessage());
>         } finally {
>             System.out.println("Saldo final: " + cuenta.getSaldo());
>         }
>
>         // Captura la excepción no comprobada.
>         try {
>             cuenta.depositar(-20);
>         } catch (MontoInvalidoExcepcion e) {
>             System.out.println("Error: " + e.getMessage());
>         }
>     }
> }
> ```

### 🧪 JUnit (opcional) — `assertThrows`

Escribe `CuentaTest` con 4 pruebas:
1. Depositar `500` en una cuenta con `1000` deja el saldo en `1500.0` (`assertEquals`).
2. Retirar `300` deja `700.0`. Esta prueba debe declarar `throws`. ¿Por qué?
3. Retirar `5000` lanza `SaldoInsuficienteExcepcion` (`assertThrows`).
4. Depositar `0` lanza `MontoInvalidoExcepcion`.

`assertThrows` recibe la clase de la excepción esperada y una **expresión lambda** sin parámetros con el código que debe fallar: `() -> cuenta.retirar(5000)`. La sintaxis de las lambdas está en [[Clase 8]], sección «6.2 Sintaxis»; la verás a fondo el día 11.

> [!tip]- Pista
> `Assertions.assertThrows(SaldoInsuficienteExcepcion.class, () -> cuenta.retirar(5000));`

> [!example]- Solución (JUnit)
> ```java
> // Archivo: CuentaTest.java
> import org.junit.jupiter.api.Assertions;
> import org.junit.jupiter.api.Test;
>
> class CuentaTest {
>
>     @Test
>     void depositarAumentaElSaldo() {
>         Cuenta cuenta = new Cuenta("Ana", 1000);
>         cuenta.depositar(500);
>         Assertions.assertEquals(1500.0, cuenta.getSaldo());
>     }
>
>     // La prueba declara throws porque retirar() lanza una excepción comprobada.
>     @Test
>     void retirarDisminuyeElSaldo() throws SaldoInsuficienteExcepcion {
>         Cuenta cuenta = new Cuenta("Ana", 1000);
>         cuenta.retirar(300);
>         Assertions.assertEquals(700.0, cuenta.getSaldo());
>     }
>
>     // assertThrows recibe una lambda con el código que debe fallar.
>     @Test
>     void retirarMasDelSaldoLanzaExcepcion() {
>         Cuenta cuenta = new Cuenta("Ana", 1000);
>         Assertions.assertThrows(SaldoInsuficienteExcepcion.class, () -> cuenta.retirar(5000));
>     }
>
>     @Test
>     void depositarCeroLanzaExcepcion() {
>         Cuenta cuenta = new Cuenta("Ana", 1000);
>         Assertions.assertThrows(MontoInvalidoExcepcion.class, () -> cuenta.depositar(0));
>     }
> }
> ```

> [!question]- Reto opcional
> Agrega `transferir(Cuenta destino, double monto)` a `Cuenta`. Debe reutilizar `retirar()` y `depositar()`. ¿Necesita `throws`?

---

## Día 10 — Enumeraciones

**Objetivo:** usar un `enum` con atributos, métodos, `switch`, `values()`, `ordinal()` y `valueOf()`. *(Refuerza el punto débil 10 y repasa excepciones.)*

**Repaso previo:** [[Clase 7]], «3. Enumeraciones (`enum`)», «Un `enum` es una clase» y «Asociar valores a cada constante». En [[Clase 2]], «Expresión `switch` moderna».

**Distribución (60 min):** 10 min de repaso · 30 min de ejercicio · 15 min de 🧪 JUnit (opcional) · 5 min de verificación.

### Ejercicio — Seguimiento de pedidos

1. `enum EstadoPedido` con `RECIBIDO`, `PREPARANDO`, `ENVIADO`, `ENTREGADO` y `CANCELADO`. Cada constante tiene una `descripcion` y `diasEstimados` (`private final`).
2. `boolean esFinal()` regresa `true` para `ENTREGADO` y `CANCELADO`. Compara con `==`.
3. `EstadoPedido siguiente()` usa `values()` y `ordinal()` para regresar la siguiente constante. Si el estado es final, lanza `IllegalArgumentException`.
4. En `PruebaPedidos`, escribe `mensajeCliente(EstadoPedido)` con una expresión `switch` **sin `default`**.
5. En `main`, avanza desde `RECIBIDO` con un `while` hasta llegar a un estado final. Después convierte los textos `"ENVIADO"`, `"PERDIDO"` y `"enviado"` con `valueOf()`, atrapando la excepción.

**Verificación:**

```text
RECIBIDO (1 días): Recibimos tu pedido
PREPARANDO (2 días): Estamos preparando tu pedido
ENVIADO (3 días): Tu pedido va en camino
Estado final: Entregado al cliente
ENVIADO -> posición 2
PERDIDO no es un estado válido
enviado no es un estado válido
```

> [!tip]- Pista
> `values()[ordinal() + 1]` obtiene la constante siguiente. `valueOf()` distingue mayúsculas de minúsculas: `"enviado"` no coincide con `ENVIADO`.

> [!example]- Solución
> ```java
> // Archivo: EstadoPedido.java
> public enum EstadoPedido {
>     RECIBIDO("Pedido recibido", 1),
>     PREPARANDO("En preparación", 2),
>     ENVIADO("En camino", 3),
>     ENTREGADO("Entregado al cliente", 0),
>     CANCELADO("Pedido cancelado", 0);
>
>     // Atributos final: los valores de cada constante no cambian.
>     private final String descripcion;
>     private final int diasEstimados;
>
>     EstadoPedido(String descripcion, int diasEstimados) {
>         this.descripcion = descripcion;
>         this.diasEstimados = diasEstimados;
>     }
>
>     public String getDescripcion() {
>         return descripcion;
>     }
>
>     public int getDiasEstimados() {
>         return diasEstimados;
>     }
>
>     // Las constantes se comparan con == porque cada una es un objeto único.
>     public boolean esFinal() {
>         return this == ENTREGADO || this == CANCELADO;
>     }
>
>     // values() y ordinal() permiten obtener la constante que sigue.
>     public EstadoPedido siguiente() {
>         if (esFinal()) {
>             throw new IllegalArgumentException("El estado " + name() + " no tiene siguiente");
>         }
>         return values()[ordinal() + 1];
>     }
> }
>
> // Archivo: PruebaPedidos.java
> public class PruebaPedidos {
>     // Uso del enum en una expresión switch.
>     public static String mensajeCliente(EstadoPedido estado) {
>         return switch (estado) {
>             case RECIBIDO -> "Recibimos tu pedido";
>             case PREPARANDO -> "Estamos preparando tu pedido";
>             case ENVIADO -> "Tu pedido va en camino";
>             case ENTREGADO -> "Gracias por tu compra";
>             case CANCELADO -> "Tu pedido fue cancelado";
>         };
>     }
>
>     public static void main(String[] args) {
>         EstadoPedido estado = EstadoPedido.RECIBIDO;
>         while (!estado.esFinal()) {
>             System.out.println(estado + " (" + estado.getDiasEstimados() + " días): " + mensajeCliente(estado));
>             estado = estado.siguiente();
>         }
>         System.out.println("Estado final: " + estado.getDescripcion());
>
>         // valueOf() lanza IllegalArgumentException si el texto no coincide exactamente.
>         String[] textos = {"ENVIADO", "PERDIDO", "enviado"};
>         for (String texto : textos) {
>             try {
>                 EstadoPedido convertido = EstadoPedido.valueOf(texto);
>                 System.out.println(texto + " -> posición " + convertido.ordinal());
>             } catch (IllegalArgumentException e) {
>                 System.out.println(texto + " no es un estado válido");
>             }
>         }
>     }
> }
> ```

### 🧪 JUnit (opcional)

Escribe `EstadoPedidoTest` con:
1. `assertEquals`: el siguiente de `RECIBIDO` es `PREPARANDO`.
2. `assertTrue` y `assertFalse`: `ENTREGADO` es final y `ENVIADO` no.
3. `assertThrows`: `CANCELADO.siguiente()` lanza `IllegalArgumentException`.
4. `assertThrows`: `EstadoPedido.valueOf("PERDIDO")` lanza `IllegalArgumentException`.

> [!example]- Solución (JUnit)
> ```java
> // Archivo: EstadoPedidoTest.java
> import org.junit.jupiter.api.Assertions;
> import org.junit.jupiter.api.Test;
>
> class EstadoPedidoTest {
>
>     @Test
>     void siguienteDeRecibidoEsPreparando() {
>         Assertions.assertEquals(EstadoPedido.PREPARANDO, EstadoPedido.RECIBIDO.siguiente());
>     }
>
>     @Test
>     void entregadoEsFinalYEnviadoNo() {
>         Assertions.assertTrue(EstadoPedido.ENTREGADO.esFinal());
>         Assertions.assertFalse(EstadoPedido.ENVIADO.esFinal());
>     }
>
>     @Test
>     void canceladoNoTieneSiguiente() {
>         Assertions.assertThrows(IllegalArgumentException.class, () -> EstadoPedido.CANCELADO.siguiente());
>     }
>
>     @Test
>     void valueOfConTextoInvalidoLanzaExcepcion() {
>         Assertions.assertThrows(IllegalArgumentException.class, () -> EstadoPedido.valueOf("PERDIDO"));
>     }
> }
> ```

> [!question]- Reto opcional
> Haz que la conversión acepte `"enviado"` aplicando `toUpperCase()` antes de `valueOf()`.

---

## Día 11 — Lambdas e interfaces funcionales

**Objetivo:** implementar interfaces funcionales de `java.util.function` con lambdas de una línea y de bloque. *(Refuerza el punto débil 9.)*

**Repaso previo:** [[Clase 8]], secciones «6.2 Sintaxis», «6.3 Lambda frente a clase anónima», «7. Interfaces funcionales», «7.1 Las cuatro interfaces más comunes» y «7.2 Variantes». Compara con tu `ExpresionesLamda.java`.

**Distribución (60 min):** 10 min de repaso · 30 min de ejercicio · 15 min de 🧪 JUnit (opcional) · 5 min de verificación.

### Ejercicio — Validaciones de registro escolar

En la clase `Validaciones`, declara estas lambdas como `public static final`:

| Constante | Interfaz | Qué hace |
|---|---|---|
| `CORREO_VALIDO` | `Predicate<String>` | Contiene `@` y termina en `.mx`. |
| `APROBADO` | `Predicate<Double>` | Calificación `>= 6`. |
| `A_LETRA` | `Function<Double, String>` | `>= 9` → `"A"`, `>= 8` → `"B"`, `>= 6` → `"C"`, otro valor → `"NA"`. Lambda **de bloque**. |
| `PROMEDIO` | `BiFunction<Double, Double, Double>` | Promedio de dos calificaciones. |
| `CONTRASENAS_IGUALES` | `BiPredicate<String, String>` | Compara dos textos con `equals()`. |
| `AVISO` | `Consumer<String>` | Imprime `[AVISO] ` seguido del mensaje. |
| `FOLIO` | `Supplier<Integer>` | Número aleatorio entre 1000 y 9999. Usa `Math.random()` y un *casting* a `int`. |
| `BONIFICAR` | `Bonificacion` (interfaz **propia**) | Suma puntos extra a una calificación sin pasar de 10. Usa el operador ternario. |

Para `BONIFICAR`, declara en el mismo archivo una interfaz funcional propia, `Bonificacion`, con `@FunctionalInterface` y un único método abstracto: `double aplicar(double calificacion, double puntos)`. Como explica la [[Clase 8]], una interfaz funcional no tiene que ser genérica ni estar en `java.util.function`.

En `main`, usa cada una con su método: `test`, `apply`, `accept`, `get` o `aplicar`.

**Verificación:**

```text
true
false
Promedio: 8.25 -> B
¿5.9 aprueba? false
true
[AVISO] Registro completado
Folio entre 1000 y 9999: true
Bonificación 7.0 + 1.0 = 8.0
Bonificación 9.5 + 1.0 = 10.0
```

> [!tip]- Pista
> Para el folio: `(int) (Math.random() * 9000) + 1000`. Una lambda de bloque usa llaves `{ }` y debe tener `return` en **todos** los caminos. Con dos parámetros, los paréntesis son obligatorios: `(calificacion, puntos) -> ...`.

> [!example]- Solución
> ```java
> // Archivo: Validaciones.java
> import java.util.function.BiFunction;
> import java.util.function.BiPredicate;
> import java.util.function.Consumer;
> import java.util.function.Function;
> import java.util.function.Predicate;
> import java.util.function.Supplier;
>
> // Interfaz funcional propia: tiene exactamente un método abstracto.
> @FunctionalInterface
> interface Bonificacion {
>     double aplicar(double calificacion, double puntos);
> }
>
> public class Validaciones {
>     // Predicate: recibe un valor y regresa boolean con test().
>     public static final Predicate<String> CORREO_VALIDO = correo -> correo.contains("@") && correo.endsWith(".mx");
>     public static final Predicate<Double> APROBADO = calificacion -> calificacion >= 6;
>
>     // Function: transforma un valor con apply(); lambda con bloque y return.
>     public static final Function<Double, String> A_LETRA = calificacion -> {
>         if (calificacion >= 9) {
>             return "A";
>         } else if (calificacion >= 8) {
>             return "B";
>         } else if (calificacion >= 6) {
>             return "C";
>         }
>         return "NA";
>     };
>
>     // BiFunction y BiPredicate: reciben dos valores.
>     public static final BiFunction<Double, Double, Double> PROMEDIO = (a, b) -> (a + b) / 2;
>     public static final BiPredicate<String, String> CONTRASENAS_IGUALES = (c1, c2) -> c1.equals(c2);
>
>     // Consumer: recibe un valor y no regresa nada.
>     public static final Consumer<String> AVISO = mensaje -> System.out.println("[AVISO] " + mensaje);
>
>     // Supplier: no recibe nada y regresa un valor con get().
>     public static final Supplier<Integer> FOLIO = () -> (int) (Math.random() * 9000) + 1000;
>
>     // La lambda implementa el método aplicar() de la interfaz propia; el máximo es 10.
>     public static final Bonificacion BONIFICAR = (calificacion, puntos) -> calificacion + puntos > 10 ? 10 : calificacion + puntos;
>
>     public static void main(String[] args) {
>         System.out.println(CORREO_VALIDO.test("ana@unam.mx"));
>         System.out.println(CORREO_VALIDO.test("ana.unam.mx"));
>         double promedio = PROMEDIO.apply(7.5, 9.0);
>         System.out.println("Promedio: " + promedio + " -> " + A_LETRA.apply(promedio));
>         System.out.println("¿5.9 aprueba? " + APROBADO.test(5.9));
>         System.out.println(CONTRASENAS_IGUALES.test("abc123", "abc123"));
>         AVISO.accept("Registro completado");
>         int folio = FOLIO.get();
>         System.out.println("Folio entre 1000 y 9999: " + (folio >= 1000 && folio <= 9999));
>         System.out.println("Bonificación 7.0 + 1.0 = " + BONIFICAR.aplicar(7.0, 1.0));
>         System.out.println("Bonificación 9.5 + 1.0 = " + BONIFICAR.aplicar(9.5, 1.0));
>     }
> }
> ```

### 🧪 JUnit (opcional)

Escribe `ValidacionesTest` con `assertTrue` y `assertFalse` para el correo, `assertEquals` para `A_LETRA`, `PROMEDIO` y `BONIFICAR`, y `assertThrows(NullPointerException.class, ...)` para `CORREO_VALIDO.test(null)`.

> [!example]- Solución (JUnit)
> ```java
> // Archivo: ValidacionesTest.java
> import org.junit.jupiter.api.Assertions;
> import org.junit.jupiter.api.Test;
>
> class ValidacionesTest {
>
>     @Test
>     void correoConArrobaYTerminacionMxEsValido() {
>         Assertions.assertTrue(Validaciones.CORREO_VALIDO.test("ana@unam.mx"));
>         Assertions.assertFalse(Validaciones.CORREO_VALIDO.test("ana@gmail.com"));
>     }
>
>     @Test
>     void calificacionSeConvierteALetra() {
>         Assertions.assertEquals("B", Validaciones.A_LETRA.apply(8.25));
>         Assertions.assertEquals("NA", Validaciones.A_LETRA.apply(5.0));
>     }
>
>     @Test
>     void promedioDeDosCalificaciones() {
>         Assertions.assertEquals(8.25, Validaciones.PROMEDIO.apply(7.5, 9.0));
>     }
>
>     @Test
>     void bonificacionNoSuperaDiez() {
>         Assertions.assertEquals(8.0, Validaciones.BONIFICAR.aplicar(7.0, 1.0));
>         Assertions.assertEquals(10.0, Validaciones.BONIFICAR.aplicar(9.5, 1.0));
>     }
>
>     // Una lambda dentro de otra: assertThrows ejecuta la que usa el Predicate.
>     @Test
>     void correoNuloLanzaNullPointerException() {
>         Assertions.assertThrows(NullPointerException.class, () -> Validaciones.CORREO_VALIDO.test(null));
>     }
> }
> ```

> [!question]- Reto opcional
> Reescribe `BONIFICAR` como una **clase anónima** que implemente `Bonificacion`, igual que `suma1` en la sección 6.3 de la [[Clase 8]]. Compara cuántas líneas ocupa cada versión. Después agrega un segundo método abstracto a `Bonificacion`: ¿qué error marca `@FunctionalInterface`?

---

## Día 12 — `ArrayList` con objetos y lambdas

**Objetivo:** dominar las operaciones básicas de `ArrayList` con objetos propios, distinguir `add` de `set` y recorrer la lista. *(Refuerza el punto débil 8.)*

**Repaso previo:** [[Clase 8]], secciones «3. Recorrido de colecciones» (`iterator()`, `forEach` y modificación durante el recorrido), «4. Métodos comunes de `Collection`» y «5. `ArrayList`», incluida la trampa «5.3 `remove(int)` frente a `remove(Object)`». Compara con tu `EjemploArrayList.java`.

**Distribución (60 min):** 10 min de repaso · 25 min para el ejercicio 1 · 5 min para el ejercicio 2 · 15 min de 🧪 JUnit (opcional) · 5 min de verificación.

### Ejercicio 1 — Lista de tareas

1. `Tarea` con `descripcion`, `prioridad` y `completada`, el método `marcarCompletada()` y `equals()`/`hashCode()` por `descripcion`. `toString()` muestra `[x]` o `[ ]` usando el operador ternario.
2. En `ListaTareas`, escribe `static ArrayList<Tarea> filtrar(ArrayList<Tarea> tareas, Predicate<Tarea> criterio)` con un for-each, **sin Streams**.
3. En `main`:
   - agrega 3 tareas y luego inserta `"Revisar correo"` en la posición 0;
   - imprime el tamaño y la tarea en la posición 1;
   - **reemplaza** la posición 2 con `set`;
   - marca como completada la tarea 0;
   - busca `"Leer Clase 6"` con `contains()` e `indexOf()`, usando un objeto **nuevo**;
   - filtra las pendientes y las de prioridad 1 con lambdas;
   - elimina las tareas completadas con un **`Iterator`** (`hasNext()`, `next()`, `remove()`);
   - elimina por índice y por objeto;
   - recorre la lista con un `for` con índice y después con **`forEach`** y una lambda;
   - vacíala con `clear()`.

**Verificación:**

```text
Tareas (4): [[ ] Revisar correo (prioridad 3), [ ] Estudiar herencia (prioridad 1), [ ] Hacer ejercicio (prioridad 3), [ ] Leer Clase 6 (prioridad 2)]
Posición 1: Estudiar herencia
Después de set: [[x] Revisar correo (prioridad 3), [ ] Estudiar herencia (prioridad 1), [ ] Hacer ejercicio 30 min (prioridad 3), [ ] Leer Clase 6 (prioridad 2)]
¿Contiene 'Leer Clase 6'? true
Posición: 3
Pendientes: [[ ] Estudiar herencia (prioridad 1), [ ] Hacer ejercicio 30 min (prioridad 3), [ ] Leer Clase 6 (prioridad 2)]
Prioridad 1: [[ ] Estudiar herencia (prioridad 1)]
Sin completadas: [[ ] Estudiar herencia (prioridad 1), [ ] Hacer ejercicio 30 min (prioridad 3), [ ] Leer Clase 6 (prioridad 2)]
Eliminada: [ ] Estudiar herencia (prioridad 1)
¿Eliminó 'Leer Clase 6'? true
¿Eliminó 'No existe'? false
1. [ ] Hacer ejercicio 30 min (prioridad 3)
- Hacer ejercicio 30 min
¿Vacía? true
```

> [!tip]- Pista
> `add(i, x)` **inserta** y recorre los demás elementos; `set(i, x)` **reemplaza** y el tamaño no cambia. Sin `equals()` sobrescrito, `contains()` con un objeto nuevo regresaría `false`. No elimines con `tareas.remove(...)` dentro de un for-each: puede lanzar `ConcurrentModificationException`. Usa `it.remove()`.

> [!example]- Solución
> ```java
> // Archivo: Tarea.java
> import java.util.Objects;
>
> public class Tarea {
>     private String descripcion;
>     private int prioridad;
>     private boolean completada;
>
>     public Tarea(String descripcion, int prioridad) {
>         this.descripcion = descripcion;
>         this.prioridad = prioridad;
>         this.completada = false;
>     }
>
>     public String getDescripcion() {
>         return descripcion;
>     }
>
>     public int getPrioridad() {
>         return prioridad;
>     }
>
>     public boolean isCompletada() {
>         return completada;
>     }
>
>     public void marcarCompletada() {
>         this.completada = true;
>     }
>
>     // contains(), indexOf() y remove(objeto) usan este equals().
>     @Override
>     public boolean equals(Object o) {
>         if (this == o) return true;
>         if (o == null || getClass() != o.getClass()) return false;
>         Tarea otra = (Tarea) o;
>         return Objects.equals(descripcion, otra.descripcion);
>     }
>
>     @Override
>     public int hashCode() {
>         return Objects.hash(descripcion);
>     }
>
>     @Override
>     public String toString() {
>         return (completada ? "[x] " : "[ ] ") + descripcion + " (prioridad " + prioridad + ")";
>     }
> }
>
> // Archivo: ListaTareas.java
> import java.util.ArrayList;
> import java.util.Iterator;
> import java.util.function.Predicate;
>
> public class ListaTareas {
>     // Recorre con for-each y guarda las tareas que cumplen el criterio (sin Streams).
>     public static ArrayList<Tarea> filtrar(ArrayList<Tarea> tareas, Predicate<Tarea> criterio) {
>         ArrayList<Tarea> resultado = new ArrayList<Tarea>();
>         for (Tarea tarea : tareas) {
>             if (criterio.test(tarea)) {
>                 resultado.add(tarea);
>             }
>         }
>         return resultado;
>     }
>
>     public static void main(String[] args) {
>         ArrayList<Tarea> tareas = new ArrayList<Tarea>();
>         tareas.add(new Tarea("Estudiar herencia", 1));
>         tareas.add(new Tarea("Hacer ejercicio", 3));
>         tareas.add(new Tarea("Leer Clase 6", 2));
>         // add(indice, elemento) inserta y recorre los demás.
>         tareas.add(0, new Tarea("Revisar correo", 3));
>         System.out.println("Tareas (" + tareas.size() + "): " + tareas);
>         System.out.println("Posición 1: " + tareas.get(1).getDescripcion());
>
>         // set(indice, elemento) reemplaza; no inserta.
>         tareas.set(2, new Tarea("Hacer ejercicio 30 min", 3));
>         tareas.get(0).marcarCompletada();
>         System.out.println("Después de set: " + tareas);
>
>         // Se busca con un objeto nuevo: funciona porque equals() compara la descripción.
>         Tarea buscada = new Tarea("Leer Clase 6", 0);
>         System.out.println("¿Contiene 'Leer Clase 6'? " + tareas.contains(buscada));
>         System.out.println("Posición: " + tareas.indexOf(buscada));
>
>         System.out.println("Pendientes: " + filtrar(tareas, t -> !t.isCompletada()));
>         System.out.println("Prioridad 1: " + filtrar(tareas, t -> t.getPrioridad() == 1));
>
>         // Iterator permite eliminar durante el recorrido sin ConcurrentModificationException.
>         Iterator<Tarea> it = tareas.iterator();
>         while (it.hasNext()) {
>             Tarea tarea = it.next();
>             if (tarea.isCompletada()) {
>                 it.remove();
>             }
>         }
>         System.out.println("Sin completadas: " + tareas);
>
>         // remove(int) elimina por posición y regresa el elemento eliminado.
>         System.out.println("Eliminada: " + tareas.remove(0));
>         System.out.println("¿Eliminó 'Leer Clase 6'? " + tareas.remove(buscada));
>         System.out.println("¿Eliminó 'No existe'? " + tareas.remove(new Tarea("No existe", 1)));
>
>         for (int i = 0; i < tareas.size(); i++) {
>             System.out.println((i + 1) + ". " + tareas.get(i));
>         }
>
>         // forEach recibe un Consumer escrito como lambda.
>         tareas.forEach(t -> System.out.println("- " + t.getDescripcion()));
>
>         tareas.clear();
>         System.out.println("¿Vacía? " + tareas.isEmpty());
>     }
> }
> ```

### Ejercicio 2 — Predice la salida: `remove(int)` frente a `remove(Object)`

Sin ejecutar, escribe las 3 líneas que imprime este programa.

```java
// Archivo: TrampaRemove.java
import java.util.ArrayList;

public class TrampaRemove {
    public static void main(String[] args) {
        ArrayList<Integer> folios = new ArrayList<Integer>();
        folios.add(3);
        folios.add(1);
        folios.add(2);
        folios.add(1);

        folios.remove(1);
        System.out.println(folios);
        folios.remove(Integer.valueOf(1));
        System.out.println(folios);
        System.out.println(folios.indexOf(2) + " " + folios.contains(1) + " " + folios.size());
    }
}
```

> [!example]- Solución
> ```text
> [3, 2, 1]
> [3, 2]
> 1 false 2
> ```
> `folios.remove(1)` recibe un `int`, así que el compilador elige `remove(int index)`: elimina la **posición** 1 (el primer `1`), no el valor. `remove(Integer.valueOf(1))` recibe un objeto y elimina el **valor** 1. Es una sobrecarga ([[Clase 3]]), explicada en la sección 5.3 de la [[Clase 8]].

### 🧪 JUnit (opcional)

Escribe `ListaTareasTest`. Crea un método auxiliar `crearLista()` para que cada prueba tenga su propia lista, y prueba que:
1. `set` no cambia el tamaño;
2. `contains` usa `equals()`;
3. `filtrar` con prioridad 1 regresa 2 elementos;
4. el `Iterator` elimina las tareas completadas;
5. `get(10)` lanza `IndexOutOfBoundsException`.

> [!example]- Solución (JUnit)
> ```java
> // Archivo: ListaTareasTest.java
> import java.util.ArrayList;
> import java.util.Iterator;
> import org.junit.jupiter.api.Assertions;
> import org.junit.jupiter.api.Test;
>
> class ListaTareasTest {
>
>     // Cada prueba crea su propia lista para no depender de otras pruebas.
>     private ArrayList<Tarea> crearLista() {
>         ArrayList<Tarea> tareas = new ArrayList<Tarea>();
>         tareas.add(new Tarea("Estudiar", 1));
>         tareas.add(new Tarea("Correr", 2));
>         tareas.add(new Tarea("Leer", 1));
>         return tareas;
>     }
>
>     @Test
>     void setReemplazaSinCambiarElTamano() {
>         ArrayList<Tarea> tareas = crearLista();
>         tareas.set(1, new Tarea("Nadar", 2));
>         Assertions.assertEquals(3, tareas.size());
>         Assertions.assertEquals("Nadar", tareas.get(1).getDescripcion());
>     }
>
>     @Test
>     void containsUsaEquals() {
>         ArrayList<Tarea> tareas = crearLista();
>         Assertions.assertTrue(tareas.contains(new Tarea("Leer", 5)));
>         Assertions.assertFalse(tareas.contains(new Tarea("Cocinar", 1)));
>     }
>
>     @Test
>     void filtrarPorPrioridad() {
>         ArrayList<Tarea> resultado = ListaTareas.filtrar(crearLista(), t -> t.getPrioridad() == 1);
>         Assertions.assertEquals(2, resultado.size());
>     }
>
>     @Test
>     void iteratorEliminaLasCompletadas() {
>         ArrayList<Tarea> tareas = crearLista();
>         tareas.get(0).marcarCompletada();
>         Iterator<Tarea> it = tareas.iterator();
>         while (it.hasNext()) {
>             if (it.next().isCompletada()) {
>                 it.remove();
>             }
>         }
>         Assertions.assertEquals(2, tareas.size());
>         Assertions.assertFalse(tareas.contains(new Tarea("Estudiar", 1)));
>     }
>
>     @Test
>     void getConIndiceInexistenteLanzaExcepcion() {
>         ArrayList<Tarea> tareas = crearLista();
>         Assertions.assertThrows(IndexOutOfBoundsException.class, () -> tareas.get(10));
>     }
> }
> ```

> [!question]- Reto opcional
> Construye un `ArrayList<String>` con las descripciones de las tareas y ordénalo con `Collections.sort()`, como en tu práctica.

---

## Día 13 — Repaso integrador 2

**Objetivo:** integrar todo el módulo en un solo programa y predecir comportamientos que mezclan polimorfismo, sobrecarga y `finally`. *(Refuerza los puntos débiles 1, 3, 4, 6, 8, 9 y 10.)*

**Repaso previo:** 5 minutos con tu tabla de puntos débiles de este archivo. Después, sin apuntes.

**Distribución (60 min):** 5 min de repaso · 15 min para predecir la salida · 25 min para el ejercicio · 15 min de 🧪 JUnit (opcional).

### Ejercicio 1 — Predice la salida (sin ejecutar)

```java
// Archivo: PrediceFinal.java
class Base {
    public String mostrar(String texto) {
        return "Base: " + texto;
    }

    public String mostrar(int numero) {
        return "Base número: " + numero;
    }

    public String saludar() {
        return "Hola desde " + nombre();
    }

    public String nombre() {
        return "Base";
    }
}

class Derivada extends Base {
    @Override
    public String mostrar(String texto) {
        return "Derivada: " + texto;
    }

    @Override
    public String nombre() {
        return "Derivada";
    }
}

public class PrediceFinal {
    public static int procesar(int x) {
        try {
            if (x == 0) {
                throw new IllegalArgumentException("cero");
            }
            System.out.println("A");
            return 10 / x;
        } catch (IllegalArgumentException e) {
            System.out.println("B " + e.getMessage());
            return -1;
        } finally {
            System.out.println("C");
        }
    }

    public static void main(String[] args) {
        Base b = new Derivada();
        System.out.println(b.mostrar("hola"));
        System.out.println(b.mostrar(7));
        System.out.println(b.saludar());
        System.out.println(procesar(2));
        System.out.println(procesar(0));
    }
}
```

> [!example]- Solución
> ```text
> Derivada: hola
> Base número: 7
> Hola desde Derivada
> A
> C
> 5
> B cero
> C
> -1
> ```
> - `mostrar(String)` está sobrescrito y se ejecuta la versión de `Derivada`. `mostrar(int)` es una sobrecarga que solo existe en `Base`.
> - `saludar()` está en `Base`, pero llama a `nombre()`, que está sobrescrito.
> - `finally` se ejecuta **antes** de que el valor del `return` llegue a quien llamó. Por eso `C` aparece antes de `5` y de `-1`.

### Ejercicio 2 — Gimnasio

Para ahorrar tiempo, ya tienes el `enum` y la interfaz:

```java
// Archivo: Membresia.java
public enum Membresia {
    BASICA(300),
    PREMIUM(600);

    private final double precio;

    Membresia(double precio) {
        this.precio = precio;
    }

    public double getPrecio() {
        return precio;
    }
}

// Archivo: ICuota.java
public interface ICuota {
    double calcularCuota();

    // Método default basado en el método abstracto de la interfaz.
    default double cuotaAnual() {
        return calcularCuota() * 12;
    }
}
```

Completa:
1. `Socio`, abstracta, que implementa `ICuota`, con `nombre` (getter **final**), `membresia` y `toString()`.
2. `SocioEstudiante` paga el 50 % del precio. `SocioGeneral` (clase **final**) paga el precio completo.
3. `CupoLlenoExcepcion`, **comprobada**.
4. `ClaseGrupal` con `nombre`, `cupo` y `ArrayList<Socio> inscritos`:
   - `inscribir(Socio)` lanza `IllegalArgumentException` si el socio ya está inscrito y `CupoLlenoExcepcion` si no hay lugar;
   - `contar(Predicate<Socio> criterio)`;
   - `ingresoMensual()`, que suma las cuotas de forma polimórfica.
5. En `Gimnasio.main`, intenta inscribir a Ana (estudiante, premium), Beto (general, básica), otra vez a Ana y a Carla (general, premium) en una clase de Yoga con cupo 2.

**Verificación:**

```text
Inscrito: Ana (PREMIUM, cuota $300.0)
Inscrito: Beto (BASICA, cuota $300.0)
Aviso: Ana ya está inscrito
No se pudo inscribir a Carla: Cupo lleno en Yoga (2 lugares)
Inscritos: 2
Ingreso mensual: $600.0
Socios premium: 1
Cuota anual de Ana: $3600.0
```

> [!tip]- Pista
> Un mismo `try` puede tener un `catch` para `CupoLlenoExcepcion` y otro para `IllegalArgumentException`. Para detectar a Ana repetida basta `contains()`: es el **mismo objeto**, aunque `Socio` no sobrescriba `equals()`.

> [!example]- Solución
> ```java
> // Archivo: Socio.java
> // Clase abstracta que implementa la interfaz; calcularCuota() lo definen las subclases.
> public abstract class Socio implements ICuota {
>     private String nombre;
>     private Membresia membresia;
>
>     public Socio(String nombre, Membresia membresia) {
>         this.nombre = nombre;
>         this.membresia = membresia;
>     }
>
>     public final String getNombre() {
>         return nombre;
>     }
>
>     public Membresia getMembresia() {
>         return membresia;
>     }
>
>     @Override
>     public String toString() {
>         return nombre + " (" + membresia + ", cuota $" + calcularCuota() + ")";
>     }
> }
>
> // Archivo: SocioEstudiante.java
> public class SocioEstudiante extends Socio {
>     public SocioEstudiante(String nombre, Membresia membresia) {
>         super(nombre, membresia);
>     }
>
>     // Los estudiantes pagan la mitad del precio de su membresía.
>     @Override
>     public double calcularCuota() {
>         return getMembresia().getPrecio() * 0.5;
>     }
> }
>
> // Archivo: SocioGeneral.java
> public final class SocioGeneral extends Socio {
>     public SocioGeneral(String nombre, Membresia membresia) {
>         super(nombre, membresia);
>     }
>
>     @Override
>     public double calcularCuota() {
>         return getMembresia().getPrecio();
>     }
> }
>
> // Archivo: CupoLlenoExcepcion.java
> // Excepción personalizada comprobada.
> public class CupoLlenoExcepcion extends Exception {
>     public CupoLlenoExcepcion(String mensaje) {
>         super(mensaje);
>     }
> }
>
> // Archivo: ClaseGrupal.java
> import java.util.ArrayList;
> import java.util.function.Predicate;
>
> public class ClaseGrupal {
>     private String nombre;
>     private int cupo;
>     private ArrayList<Socio> inscritos;
>
>     public ClaseGrupal(String nombre, int cupo) {
>         this.nombre = nombre;
>         this.cupo = cupo;
>         this.inscritos = new ArrayList<Socio>();
>     }
>
>     public int getTotalInscritos() {
>         return inscritos.size();
>     }
>
>     public void inscribir(Socio socio) throws CupoLlenoExcepcion {
>         if (inscritos.contains(socio)) {
>             throw new IllegalArgumentException(socio.getNombre() + " ya está inscrito");
>         }
>         if (inscritos.size() >= cupo) {
>             throw new CupoLlenoExcepcion("Cupo lleno en " + nombre + " (" + cupo + " lugares)");
>         }
>         inscritos.add(socio);
>     }
>
>     // Cuenta los socios que cumplen el criterio recibido como lambda.
>     public int contar(Predicate<Socio> criterio) {
>         int total = 0;
>         for (Socio socio : inscritos) {
>             if (criterio.test(socio)) {
>                 total++;
>             }
>         }
>         return total;
>     }
>
>     // Polimorfismo: cada socio calcula su cuota según su tipo real.
>     public double ingresoMensual() {
>         double total = 0;
>         for (Socio socio : inscritos) {
>             total += socio.calcularCuota();
>         }
>         return total;
>     }
> }
>
> // Archivo: Gimnasio.java
> public class Gimnasio {
>     public static void main(String[] args) {
>         Socio ana = new SocioEstudiante("Ana", Membresia.PREMIUM);
>         Socio beto = new SocioGeneral("Beto", Membresia.BASICA);
>         Socio carla = new SocioGeneral("Carla", Membresia.PREMIUM);
>         ClaseGrupal yoga = new ClaseGrupal("Yoga", 2);
>
>         Socio[] solicitudes = {ana, beto, ana, carla};
>         for (Socio socio : solicitudes) {
>             try {
>                 yoga.inscribir(socio);
>                 System.out.println("Inscrito: " + socio);
>             } catch (CupoLlenoExcepcion e) {
>                 System.out.println("No se pudo inscribir a " + socio.getNombre() + ": " + e.getMessage());
>             } catch (IllegalArgumentException e) {
>                 System.out.println("Aviso: " + e.getMessage());
>             }
>         }
>
>         System.out.println("Inscritos: " + yoga.getTotalInscritos());
>         System.out.println("Ingreso mensual: $" + yoga.ingresoMensual());
>         System.out.println("Socios premium: " + yoga.contar(s -> s.getMembresia() == Membresia.PREMIUM));
>         System.out.println("Cuota anual de Ana: $" + ana.cuotaAnual());
>     }
> }
> ```

### 🧪 JUnit (opcional)

Escribe `ClaseGrupalTest` con 3 pruebas: la cuota y la cuota anual de un estudiante premium (`assertEquals`), la inscripción con el cupo lleno (`assertThrows`) y el conteo de socios premium con una lambda.

> [!example]- Solución (JUnit)
> ```java
> // Archivo: ClaseGrupalTest.java
> import org.junit.jupiter.api.Assertions;
> import org.junit.jupiter.api.Test;
>
> class ClaseGrupalTest {
>
>     @Test
>     void estudiantePagaLaMitad() {
>         Socio ana = new SocioEstudiante("Ana", Membresia.PREMIUM);
>         Assertions.assertEquals(300.0, ana.calcularCuota());
>         Assertions.assertEquals(3600.0, ana.cuotaAnual());
>     }
>
>     @Test
>     void inscribirMasDelCupoLanzaExcepcion() throws CupoLlenoExcepcion {
>         ClaseGrupal spinning = new ClaseGrupal("Spinning", 1);
>         spinning.inscribir(new SocioGeneral("Beto", Membresia.BASICA));
>         Socio carla = new SocioGeneral("Carla", Membresia.PREMIUM);
>         Assertions.assertThrows(CupoLlenoExcepcion.class, () -> spinning.inscribir(carla));
>         Assertions.assertEquals(1, spinning.getTotalInscritos());
>     }
>
>     @Test
>     void contarSociosPremium() throws CupoLlenoExcepcion {
>         ClaseGrupal yoga = new ClaseGrupal("Yoga", 5);
>         yoga.inscribir(new SocioEstudiante("Ana", Membresia.PREMIUM));
>         yoga.inscribir(new SocioGeneral("Beto", Membresia.BASICA));
>         Assertions.assertEquals(1, yoga.contar(s -> s.getMembresia() == Membresia.PREMIUM));
>         Assertions.assertTrue(yoga.ingresoMensual() > 0);
>     }
> }
> ```

> [!question]- Reto opcional
> Agrega `Membresia.FAMILIAR(900)`. ¿Necesitas modificar `Socio`, `SocioEstudiante` o `ClaseGrupal`? ¿Por qué?

---

## Día 14 — 🌴 Descanso

Sin actividades. Si quieres medir tu avance la próxima semana, repite los ejercicios de «predice la salida» de los días 6 y 13 sin ver las soluciones.
