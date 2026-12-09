# 7. Herencia, clases abstractas e interfaces

En el [capítulo anterior](06-agregacion-composicion-dependencia.md) vimos que una flota agrupa vehículos y que un alquiler puede contener extras. Ahora vamos a representar otra idea: **un coche es un tipo de vehículo**. También veremos cómo expresar que clases diferentes pueden ofrecer una misma operación, como generar un resumen de sus datos.

## 7.1. Generalización y herencia

La **generalización** relaciona un tipo especializado con otro más general. En UML se dibuja con una **línea continua y un triángulo hueco** que apunta al tipo general. En Java, una subclase usa `extends` para indicar de qué clase hereda.

En la empresa de alquiler, `Coche` y `Furgoneta` tienen matrícula. Podemos definirla una sola vez en `Vehiculo` y añadir en cada subclase lo que le corresponde. Por ejemplo, el número de puertas en `Coche` y el volumen de carga en `Furgoneta`.

=== "Diagrama"

    ```mermaid
    classDiagram
        class Vehiculo {
            -matricula : String
            +getMatricula() String
        }
        class Coche {
            -numPuertas : int
        }
        class Furgoneta {
            -volumenCarga : double
        }
        Vehiculo <|-- Coche
        Vehiculo <|-- Furgoneta
    ```

=== "PlantUML"

    ```text
    @startuml
    class Vehiculo {
        - matricula : String
        + getMatricula() : String
    }
    class Coche {
        - numPuertas : int
    }
    class Furgoneta {
        - volumenCarga : double
    }
    Vehiculo <|-- Coche
    Vehiculo <|-- Furgoneta
    @enduml
    ```

Lee cada flecha desde la subclase hacia el triángulo: «`Coche` es un `Vehiculo`». Por eso una operación que recibe un `Vehiculo`, como `incorporar` en `Flota`, admite un coche o una furgoneta. El atributo privado `matricula` se declara en `Vehiculo`. Las subclases pueden consultarlo mediante `getMatricula()`.

## 7.2. Clases y operaciones abstractas

Una **clase abstracta** sirve como base para otras clases. Puede declarar atributos, constructores y operaciones con implementación. También puede declarar operaciones **abstractas**, cuya implementación queda a cargo de las subclases concretas.

Supongamos que el sistema solo registra vehículos de tipos concretos y que cada tipo aplica su propia tarifa. Modelamos `Vehiculo` como clase abstracta y declaramos en ella `calcularTarifaDiaria()` como operación abstracta. Cada subclase concreta debe proporcionar una implementación o heredar una ya concreta.

En UML, el nombre de una clase abstracta y la firma de una operación abstracta se escriben en *cursiva*. Puedes añadir `{abstract}` cuando la cursiva sea difícil de apreciar. En estos ejemplos Mermaid muestra la clase con la anotación `«abstract»` y usa el modificador `*` en el código de la operación.

=== "Diagrama"

    ```mermaid
    classDiagram
        class Vehiculo {
            <<abstract>>
            -matricula : String
            +getMatricula() String
            +calcularTarifaDiaria() double*
        }
        class Coche {
            +calcularTarifaDiaria() double
        }
        class Furgoneta {
            +calcularTarifaDiaria() double
        }
        Vehiculo <|-- Coche
        Vehiculo <|-- Furgoneta
    ```

=== "PlantUML"

    ```text
    @startuml
    abstract class Vehiculo {
        - matricula : String
        + getMatricula() : String
        {abstract} + calcularTarifaDiaria() : double
    }
    class Coche {
        + calcularTarifaDiaria() : double
    }
    class Furgoneta {
        + calcularTarifaDiaria() : double
    }
    Vehiculo <|-- Coche
    Vehiculo <|-- Furgoneta
    @enduml
    ```

### Del diagrama a Java

Este ejemplo simplifica los constructores y usa tarifas fijas para centrarse en la herencia.

```java
abstract class Vehiculo {
    private final String matricula;

    protected Vehiculo(String matricula) {
        this.matricula = matricula;
    }

    public String getMatricula() {
        return matricula;
    }

    public abstract double calcularTarifaDiaria();
}

class Coche extends Vehiculo {
    Coche(String matricula) {
        super(matricula);
    }

    @Override
    public double calcularTarifaDiaria() {
        return 45.0;
    }
}

class Furgoneta extends Vehiculo {
    Furgoneta(String matricula) {
        super(matricula);
    }

    @Override
    public double calcularTarifaDiaria() {
        return 70.0;
    }
}
```

Dentro de un método, puedes escribir `Vehiculo vehiculo = new Coche("1234ABC");`. Al llamar a `vehiculo.calcularTarifaDiaria()`, se ejecuta la implementación de `Coche` y se obtiene `45.0`. La variable tiene tipo `Vehiculo` y el objeto es de tipo `Coche`. Esta selección de la implementación según el objeto es un ejemplo de **polimorfismo**. La expresión `new Vehiculo(...)` sería inválida porque la clase es abstracta.

## 7.3. Interfaces y realización

Una **interfaz** define un contrato. Por ejemplo, si la aplicación necesita obtener un resumen de un alquiler y de una factura, ambas clases pueden ofrecer `generarResumen()` a través de la interfaz `Resumible`. Cada una decide qué datos incluye.

La relación de **realización** se dibuja con una **línea discontinua y un triángulo hueco** hacia la interfaz. En Java corresponde a `implements`. Una clase Java puede extender una sola clase e implementar varias interfaces.

=== "Diagrama"

    ```mermaid
    classDiagram
        class Resumible {
            <<interface>>
            +generarResumen() String*
        }
        class Alquiler {
            +generarResumen() String
        }
        class Factura {
            +generarResumen() String
        }
        Resumible <|.. Alquiler
        Resumible <|.. Factura
    ```

=== "PlantUML"

    ```text
    @startuml
    interface Resumible {
        + generarResumen() : String
    }
    class Alquiler {
        + generarResumen() : String
    }
    class Factura {
        + generarResumen() : String
    }
    Resumible <|.. Alquiler
    Resumible <|.. Factura
    @enduml
    ```

=== "Java"

    ```java
    interface Resumible {
        String generarResumen();
    }

    class Factura implements Resumible {
        private final String numero;

        Factura(String numero) {
            this.numero = numero;
        }

        @Override
        public String generarResumen() {
            return "Factura " + numero;
        }
    }
    ```

Una vez implementado el contrato en ambas clases, un método como `mostrarResumen(Resumible documento)` puede recibir tanto un alquiler como una factura y llamar a `documento.generarResumen()`.

## 7.4. Elegir la relación según el enunciado

| Enunciado | Relación | Cómo reconocerla en UML |
|---|---|---|
| Un coche es un vehículo. | Generalización | Línea continua y triángulo hueco hacia `Vehiculo`. |
| Una factura se compromete a ofrecer las operaciones de `Resumible`. | Realización | Línea discontinua y triángulo hueco hacia `Resumible`. |
| Un alquiler tiene asignado un vehículo. | Asociación | Línea continua entre `Alquiler` y `Vehiculo`. |
| Un alquiler contiene extras que pertenecen exclusivamente a ese alquiler y desaparecen al eliminarlo. | Composición | Rombo relleno en el extremo de `Alquiler`. |

!!! tip "Comprueba si la subclase se puede usar como el tipo general"
    Si la flota trabaja con vehículos, comprueba que puede incorporar un coche aplicando las mismas reglas. Si el enunciado dice que un alquiler tiene un vehículo asignado, dibuja el vínculo entre ambos y expresa la cantidad con multiplicidades.

## Resumen del capítulo

- El triángulo hueco apunta hacia el tipo general o hacia la interfaz. El trazado continuo indica generalización y el discontinuo, realización.
- Una clase abstracta puede reunir estado y comportamiento común. Las subclases concretas aportan las implementaciones abstractas que queden pendientes.
- Una interfaz permite trabajar con un mismo contrato desde objetos de tipos distintos.

## Actividades

### Actividad 1. Leer las flechas

Indica el símbolo y el sentido para representar que `Furgoneta` hereda de `Vehiculo` y que `Factura` implementa `Resumible`.

??? success "Solución"
    Desde `Furgoneta`, dibuja una línea continua con triángulo hueco hacia `Vehiculo`. Desde `Factura`, dibuja una línea discontinua con triángulo hueco hacia `Resumible`.

### Actividad 2. Añadir una motocicleta

Añade `Motocicleta` como clase concreta. Aplica una tarifa diaria de 30 euros y explica qué ocurriría con la llamada a `calcularTarifaDiaria()` si la variable estuviese declarada como `Vehiculo`.

??? success "Solución"
    Dibuja la generalización con el triángulo hacia `Vehiculo`. Escribe `+calcularTarifaDiaria() : double` en `Motocicleta` como operación concreta. Su implementación devuelve `30.0`. La llamada ejecuta esa implementación porque el objeto referenciado es una motocicleta.

### Actividad 3. Combinar relaciones

Dibuja un modelo que incluya estas reglas. Cada alquiler tiene exactamente un vehículo. Un vehículo puede aparecer en varios alquileres a lo largo del tiempo o en ninguno. Un coche es un vehículo. Un alquiler y una factura ofrecen el contrato `Resumible`.

??? success "Solución"
    ```mermaid
    classDiagram
        class Vehiculo {
            <<abstract>>
        }
        class Resumible {
            <<interface>>
            +generarResumen() String*
        }
        Vehiculo <|-- Coche
        Alquiler "0..*" -- "1" Vehiculo : alquila
        Resumible <|.. Alquiler
        Resumible <|.. Factura
    ```

    Cada alquiler tiene un vehículo. La multiplicidad `0..*` cuenta los alquileres históricos de un vehículo. Evitar solapamientos entre fechas requiere una regla adicional.
