# Anexo A · Guía de sintaxis de PlantUML

En el [capítulo 2](../capitulos/02-herramientas.md#25-plantuml-en-visual-studio-code) viste qué es PlantUML y cómo dibujar tu primer diagrama. Este anexo es la **guía de consulta completa**: cómo se escribe cada elemento de UML que aparece en el curso, qué dibujo produce y cuáles son los errores más frecuentes.

Todos los ejemplos usan la empresa de alquiler de vehículos de los capítulos y tienen dos pestañas: **UML**, con el dibujo, y **PlantUML**, con el código que puedes copiar y probar en VS Code.

!!! info "Cómo usar este anexo"
    No hace falta leerlo de principio a fin. Consulta el apartado que necesites mientras haces los diagramas de los capítulos. La [chuleta del apartado A.8](#a8-chuleta) resume toda la sintaxis en una página.

!!! note "Sobre los dibujos"
    El dibujo de la pestaña **UML** muestra qué significa cada instrucción. La **disposición** de las cajas la decide PlantUML, así que en tu pantalla puede aparecer colocada de otra forma, aunque el significado es el mismo.

## A.1. Cómo funciona PlantUML

PlantUML **no dibuja con el ratón**: lee un texto y genera la imagen. El texto se guarda en un archivo con extensión `.puml`.

```mermaid
flowchart LR
    A["Archivo .puml<br/>(texto)"] --> B["Motor PlantUML<br/>(Java + Graphviz)"]
    B --> C["Imagen<br/>PNG o SVG"]
```

Tú describes **qué elementos hay y cómo se relacionan**; PlantUML decide dónde coloca cada caja. Por eso un diagrama cambia de aspecto si añades un elemento, pero el significado sigue siendo el que escribiste.

### Estructura mínima

Todo diagrama va entre `@startuml` y `@enduml`. Entre las dos líneas escribes el contenido. Este es el diagrama más corto posible: una clase sin nada dentro.

=== "UML"

    ![Una clase llamada Coche, solo con el nombre](../img/plantuml/minimo.svg)

=== "PlantUML"

    ```text
    @startuml
    class Coche
    @enduml
    ```

### Reglas generales de escritura

| Regla | Ejemplo |
|---|---|
| Una instrucción por línea. Las líneas en blanco se ignoran. | `class Coche` |
| Las **palabras clave** se escriben en minúsculas. | `class`, `interface`, `note`, `package` |
| Los **nombres** distinguen mayúsculas de minúsculas. | `Coche` y `coche` son elementos distintos |
| Un nombre con espacios o símbolos va **entre comillas** y con un **alias**. | `class "Plaza Garaje" as PlazaGaraje` |
| Un comentario de una línea empieza por un apóstrofo. | `' esto no se dibuja` |
| Un comentario de varias líneas va entre `/'` y `'/`. | `/' varias líneas '/` |
| Un elemento que aparece en una relación sin haberlo declarado se **crea solo**. | `Flota o-- Vehiculo` crea las dos clases |

!!! tip "Declara siempre las clases"
    Aunque PlantUML crea las clases al usarlas, **declararlas antes de las relaciones** hace el código más legible y evita crear una clase por un error al escribir su nombre (`Vehiculos` en lugar de `Vehiculo`).

### Directivas al comienzo del diagrama

Estas líneas se escriben justo debajo de `@startuml` y cambian el aspecto de todo el diagrama.

| Directiva | Qué hace |
|---|---|
| `skinparam classAttributeIconSize 0` | Muestra la visibilidad con los símbolos `+`, `-`, `#` y `~` en lugar de iconos de colores. |
| `left to right direction` | Coloca los elementos **en horizontal** (de izquierda a derecha) en lugar de en vertical. |
| `hide circle` | Oculta el círculo con la letra (`C`, `I`…) que aparece junto al nombre de cada clase. |
| `hide empty members` | No dibuja los compartimentos de atributos u operaciones que estén vacíos. |
| `title Texto` | Pone un título al diagrama. |

## A.2. Clases

### A.2.1. Una clase con sus miembros

Los atributos y las operaciones se escriben dentro de llaves, **una línea por miembro**. PlantUML decide si una línea es un atributo o una operación según tenga **paréntesis**.

=== "UML"

    ![Clase Coche con constante y contador estáticos subrayados, atributos privados, constructor y operaciones](../img/plantuml/clase.svg)

=== "PlantUML"

    ```text
    @startuml
    skinparam classAttributeIconSize 0

    class Coche {
      + {static} VELOCIDAD_MAXIMA : int {readOnly}
      - {static} totalCoches : int
      - matricula : String {readOnly}
      - velocidad : int
      + <<create>> Coche(matricula : String)
      + acelerar(incremento : int) : void
      + {static} getTotalCoches() : int
    }
    @enduml
    ```

Cada línea sigue el mismo orden que ya conoces del [capítulo 3](../capitulos/03-clases-objetos.md): visibilidad, nombre, tipo.

| Elemento | Cómo se escribe | Qué se dibuja |
|---|---|---|
| Visibilidad | `+` pública, `-` privada, `#` protegida, `~` de paquete | El símbolo delante del miembro |
| Atributo | `- velocidad : int` | `- velocidad : int` |
| Atributo con valor inicial | `- velocidad : int = 0` | Se muestra tal cual |
| Operación | `+ acelerar(incremento : int) : void` | Una línea en el compartimento inferior |
| Miembro **estático** | `{static}` | Subrayado |
| Operación **abstracta** | `{abstract}` | Cursiva |
| Propiedad como `{readOnly}` | Se escribe al final de la línea | Se muestra como texto, sin efecto especial |
| Constructor | `+ <<create>> Coche(matricula : String)` | Aparece con el estereotipo «create» |

!!! note "Orden de los modificadores"
    `{static}` y `{abstract}` pueden escribirse antes o después del símbolo de visibilidad: `+ {static} getTotalCoches() : int` y `{static} + getTotalCoches() : int` producen el mismo dibujo.

Una clase **sin miembros** se declara solo con su nombre (`class Flota`), sin llaves. Una clase con un **nombre largo** se declara con comillas y alias: `class "Plaza Garaje" as PlazaGaraje`. Después se usa siempre el alias en las relaciones.

### A.2.2. Clases abstractas, interfaces y enumeraciones

Cada tipo de elemento tiene su palabra clave. Los **valores** de una enumeración se escriben uno por línea, sin tipo ni visibilidad.

=== "UML"

    ![Vehiculo como clase abstracta en cursiva, Resumible como interfaz y Combustible como enumeración con tres valores](../img/plantuml/clasificadores.svg)

=== "PlantUML"

    ```text
    @startuml
    skinparam classAttributeIconSize 0

    abstract class Vehiculo {
      - matricula : String
      + {abstract} calcularTarifaDiaria() : double
    }
    interface Resumible {
      + generarResumen() : String
    }
    enum Combustible {
      GASOLINA
      DIESEL
      ELECTRICO
    }
    @enduml
    ```

| Elemento | Palabra clave | Cómo se reconoce en el dibujo |
|---|---|---|
| Clase | `class` | Nombre en negrita |
| Clase abstracta | `abstract class` | Nombre en cursiva |
| Interfaz | `interface` | Estereotipo «interface» |
| Enumeración | `enum` | Estereotipo «enumeration» y la lista de valores |

Un **estereotipo** propio se añade tras el nombre: `class Coche <<Entity>>` dibuja «Entity» sobre el nombre de la clase.

## A.3. Relaciones

### A.3.1. Catálogo de flechas

Las relaciones se escriben con **flechas hechas de caracteres**. Esta tabla reúne todas las que se usan en el curso, con el dibujo que produce cada una.

| Relación | Cómo se escribe | Dibujo |
|---|---|---|
| Asociación | `Conductor -- Alquiler` | ![Línea continua entre Conductor y Alquiler](../img/plantuml/rel-asociacion.svg){ width="380" } |
| Asociación navegable | `Alquiler --> Vehiculo` | ![Flecha de Alquiler hacia Vehiculo](../img/plantuml/rel-navegable.svg){ width="380" } |
| Asociación bidireccional | `Conductor <--> Alquiler` | ![Flechas en ambos extremos](../img/plantuml/rel-bidireccional.svg){ width="380" } |
| Agregación | `Flota "1" o-- "0..*" Vehiculo : agrupa` | ![Rombo hueco en Flota](../img/plantuml/rel-agregacion.svg){ width="380" } |
| Composición | `Alquiler "1" *-- "0..*" Extra : incluye` | ![Rombo relleno en Alquiler](../img/plantuml/rel-composicion.svg){ width="380" } |
| Dependencia | `Recepcion ..> Alquiler : <<instantiate>>` | ![Flecha discontinua de Recepcion hacia Alquiler](../img/plantuml/rel-dependencia.svg){ width="380" } |
| Generalización (herencia) | <code>Vehiculo &lt;&#124;-- Coche</code> | ![Triángulo hueco en Vehiculo](../img/plantuml/rel-generalizacion.svg){ width="380" } |
| Realización (interfaz) | <code>Resumible &lt;&#124;.. Alquiler</code> | ![Línea discontinua con triángulo hueco en Resumible](../img/plantuml/rel-realizacion.svg){ width="380" } |

En la última fila, `Resumible` se ha declarado antes con `interface Resumible`. Los capítulos [5](../capitulos/05-asociaciones.md), [6](../capitulos/06-agregacion-composicion-dependencia.md) y [7](../capitulos/07-herencia-clases-abstractas-interfaces.md) explican cuándo conviene cada una.

**Cómo recordarlas.** Una flecha se compone de tres partes:

- **La línea.** Dos guiones (`--`) dan una línea **continua**; dos puntos (`..`) la dan **discontinua**.
- **La cabeza.** Se escribe **en el extremo donde quieres que aparezca**: `<|` o `|>` es un triángulo, `o` es un rombo hueco, `*` es un rombo relleno y `>` o `<` es una flecha abierta.
- **Los nombres.** Van a los lados de la flecha. En herencia y realización se escribe primero el elemento **general**.

!!! tip "Dos formas de escribir la misma herencia"
    `Vehiculo <|-- Coche` y `Coche --|> Vehiculo` dibujan lo mismo: el triángulo queda siempre en `Vehiculo`. Elige la que te resulte más fácil de leer y úsala en todo el diagrama.

### A.3.2. Multiplicidad, nombre y roles

Se añaden a la relación sin cambiar la flecha:

- La **multiplicidad** va entre comillas, junto al extremo al que se refiere.
- El **nombre** de la relación va al final, tras dos puntos. Un `>` o un `<` al final del nombre dibuja un pequeño triángulo que indica el **sentido de lectura**.
- Un **rol** se escribe dentro de las mismas comillas que la multiplicidad: `Categoria "0..1 padre" -- "0..* hijas" Categoria : contiene`.

=== "UML"

    ![Conductor realiza de cero a muchos alquileres; cada alquiler navega hacia un vehículo](../img/plantuml/multiplicidad-vertical.svg)

=== "PlantUML"

    ```text
    @startuml
    skinparam classAttributeIconSize 0

    class Conductor
    class Alquiler
    class Vehiculo

    Conductor "1" -- "0..*" Alquiler : realiza >
    Alquiler "0..*" --> "1" Vehiculo
    @enduml
    ```

La multiplicidad se lee **desde un extremo mirando el número del extremo opuesto**, como se explicó en el [capítulo 5](../capitulos/05-asociaciones.md): «un conductor realiza de cero a muchos alquileres» y «un alquiler lo realiza exactamente un conductor».

### A.3.3. Colocar los elementos

Por defecto PlantUML coloca los elementos **de arriba abajo**. Con `left to right direction` los coloca **en fila**, algo muy útil cuando el diagrama es ancho. Este es el mismo ejemplo del apartado anterior con esa directiva:

=== "UML"

    ![Los mismos tres elementos colocados en fila, de izquierda a derecha](../img/plantuml/multiplicidad-horizontal.svg)

=== "PlantUML"

    ```text
    @startuml
    left to right direction
    skinparam classAttributeIconSize 0

    class Conductor
    class Alquiler
    class Vehiculo

    Conductor "1" -- "0..*" Alquiler : realiza >
    Alquiler "0..*" --> "1" Vehiculo
    @enduml
    ```

Para empujar un elemento en una dirección concreta, puedes escribir la dirección **dentro de la flecha**: `Alquiler -up-> Vehiculo`, `-down->`, `-left->` o `-right->`. Cuantos más guiones tenga la flecha (`--->`), más **separados** quedan los dos elementos.

### A.3.4. Clase de asociación

Una clase de asociación guarda los datos de una relación muchos a muchos. Se escribe con un **par de clases entre paréntesis** unido con `..` a la clase intermedia.

=== "UML"

    ![Clase de asociación Alquiler unida con una línea discontinua a la asociación entre Conductor y Vehiculo](../img/clase-asociacion.svg)

=== "PlantUML"

    ```text
    @startuml
    skinparam classAttributeIconSize 0

    class Conductor {
      - dni : String
      - nombre : String
    }
    class Vehiculo {
      - matricula : String
    }
    class Alquiler {
      - dias : int
      - fechaInicio : LocalDate
      + getTotal() : double
    }

    Conductor "*" -- "*" Vehiculo
    (Conductor, Vehiculo) .. Alquiler
    @enduml
    ```

### A.3.5. Ejemplo integrado

Este diagrama combina varias relaciones. Léelo flecha a flecha con ayuda del catálogo: una flota agrupa vehículos, `Coche` y `Furgoneta` heredan de la clase abstracta `Vehiculo`, y `Alquiler` apunta a su vehículo e implementa una interfaz.

=== "UML"

    ![Flota agrupa vehículos; Coche y Furgoneta heredan de Vehiculo; Alquiler se asocia con Vehiculo e implementa Resumible](../img/plantuml/integrado.svg)

=== "PlantUML"

    ```text
    @startuml
    skinparam classAttributeIconSize 0

    interface Resumible
    abstract class Vehiculo {
      - matricula : String
    }
    class Coche
    class Furgoneta
    class Flota
    class Alquiler

    Flota "1" o-- "0..*" Vehiculo : agrupa
    Vehiculo <|-- Coche
    Vehiculo <|-- Furgoneta
    Alquiler "0..*" --> "1" Vehiculo
    Resumible <|.. Alquiler
    @enduml
    ```

## A.4. Objetos y enlaces

Un objeto se declara con `object`. Su nombre se escribe con el formato `nombre : Clase` entre comillas, y PlantUML lo **subraya** automáticamente. Los atributos se escriben como `atributo = valor`. Los enlaces entre objetos usan las mismas flechas que las relaciones.

=== "UML"

    ![El alquiler a1 enlaza con el conductor ana y con el coche focus](../img/plantuml/objetos.svg)

=== "PlantUML"

    ```text
    @startuml
    object "ana : Conductor" as ana {
      dni = "12345678Z"
      nombre = "Ana"
    }
    object "a1 : Alquiler" as a1 {
      dias = 3
    }
    object "focus : Coche" as focus {
      matricula = "5671BCD"
      velocidad = 60
    }

    a1 --> ana : conductor
    a1 --> focus : vehiculo
    @enduml
    ```

| Elemento | Cómo se escribe |
|---|---|
| Objeto con atributos | `object "ana : Conductor" as ana { ... }` |
| Objeto sin atributos | `object "p1 : Prestamo" as p1` (sin llaves) |
| Valor de texto | Entre comillas: `nombre = "Ana"` |
| Valor numérico o lógico | Sin comillas: `dias = 3`, `enMarcha = true` |
| Enlace con rol | `a1 --> ana : conductor` |
| Enlace sin flecha | `s1 -- p1` |

El [capítulo 3](../capitulos/03-clases-objetos.md#39-objetos-e-instanciacion) explica qué muestra un diagrama de objetos y el [capítulo 5](../capitulos/05-asociaciones.md) cómo se relaciona con el diagrama de clases.

## A.5. Organizar el diagrama y mejorar su aspecto

### A.5.1. Paquetes

Un **paquete** agrupa elementos relacionados, por ejemplo las clases del dominio y las de persistencia. Se escribe con `package` y llaves. Las relaciones entre elementos de paquetes distintos se escriben **fuera de las llaves**.

=== "UML"

    ![Paquete dominio con Alquiler y Vehiculo; paquete persistencia con AlquilerRepositorio, que depende de Alquiler](../img/plantuml/paquetes.svg)

=== "PlantUML"

    ```text
    @startuml
    package "dominio" {
      class Alquiler
      class Vehiculo
    }
    package "persistencia" {
      class AlquilerRepositorio
    }

    Alquiler --> Vehiculo
    AlquilerRepositorio ..> Alquiler
    @enduml
    ```

### A.5.2. Notas y colores

Una **nota** añade un comentario al diagrama. Se coloca junto a un elemento con `note left of`, `note right of`, `note top of` o `note bottom of`, y PlantUML la une al elemento con una línea discontinua. El **color de fondo** de una clase se indica tras su nombre, con un código hexadecimal precedido de `#`.

=== "UML"

    ![La clase Coche con fondo azul claro y una nota: solo puede acelerar si está en marcha](../img/plantuml/notas.svg)

=== "PlantUML"

    ```text
    @startuml
    skinparam classAttributeIconSize 0
    hide circle

    class Coche #E8EAF6 {
      - velocidad : int
      - enMarcha : boolean
      + acelerar(incremento : int) : void
    }
    note right of Coche : Solo puede acelerar\nsi está en marcha.
    @enduml
    ```

| Elemento | Cómo se escribe |
|---|---|
| Nota de una línea | `note right of Coche : texto` |
| Salto de línea dentro de la nota | `\n` |
| Nota de varias líneas | `note right of Coche`, las líneas de texto y `end note` en una línea final |
| Nota flotante unida a un elemento | `note "texto" as N1` y después `Coche .. N1` |
| Color de una clase | `class Coche #E8EAF6` |

!!! tip "Usa el color con sentido"
    Un color debe **significar algo**: por ejemplo, un color para las clases del dominio y otro para las de persistencia. Si todas las clases llevan un color distinto, el color deja de aportar información.

## A.6. Diagramas de comportamiento

Los diagramas de comportamiento de los capítulos [11 a 15](../capitulos/11-panorama-comportamiento.md) también se escriben en PlantUML. Cada uno tiene su propia sintaxis, pero la idea es la misma: **declaras los elementos y los unes con flechas**. Los dibujos de este apartado son los del propio curso.

### A.6.1. Casos de uso

=== "UML"

    ![Diagrama de casos de uso de la aplicación de alquiler, con los actores Cliente y Empleado](../img/comportamiento/casos.png)

=== "PlantUML"

    ```text
    @startuml
    left to right direction
    actor Cliente as C
    actor Empleado as E
    rectangle "Aplicación de alquiler" {
      usecase "Solicitar alquiler" as S
      usecase "Verificar disponibilidad" as V
      usecase "Añadir conductor adicional" as A
      usecase "Cancelar alquiler" as X
      usecase "Registrar devolución" as D
    }
    C -- S
    C -- A
    C -- X
    E -- D
    S ..> V : <<include>>
    A ..> S : <<extend>>
    @enduml
    ```

| Elemento | Cómo se escribe |
|---|---|
| Actor | `actor Cliente as C` |
| Caso de uso | `usecase "Solicitar alquiler" as S` |
| Frontera del sistema | `rectangle "Aplicación de alquiler" { ... }` |
| Actor que participa en el caso | `C -- S` |
| Inclusión | `S ..> V : <<include>>` |
| Extensión | `A ..> S : <<extend>>` (la flecha va del caso que **extiende** al caso base) |

### A.6.2. Diagrama de secuencia

=== "UML"

    ![Diagrama de secuencia de la solicitud de un alquiler](../img/comportamiento/secuencia.png)

=== "PlantUML"

    ```text
    @startuml
    actor Cliente as C
    participant "pantalla : PantallaAlquiler" as P
    participant "servicio : ServicioAlquiler" as S
    participant "flota : Flota" as F
    C -> P : introducirSolicitud(vehiculo, fechas)
    activate P
    P -> S : solicitarAlquiler(vehiculo, fechas)
    activate S
    S -> F : estaDisponible(vehiculo, fechas)
    activate F
    F --> S : disponible
    deactivate F
    alt [disponible]
      S -> S : registrarAlquiler(vehiculo, fechas)
      S --> P : localizador
      P --> C : confirmación
    else [else]
      S --> P : rechazo
      P --> C : aviso de falta de disponibilidad
    end
    deactivate S
    deactivate P
    @enduml
    ```

| Elemento | Cómo se escribe |
|---|---|
| Participante | `participant "servicio : ServicioAlquiler" as S` |
| Actor | `actor Cliente as C` |
| Mensaje síncrono | `P -> S : solicitarAlquiler(...)` |
| Respuesta (línea discontinua) | `F --> S : disponible` |
| Mensaje a sí mismo | `S -> S : registrarAlquiler(...)` |
| Barra de activación | `activate S` y, al terminar, `deactivate S` |
| Alternativa | `alt [condición]`, `else [otra]` y `end` |

### A.6.3. Diagrama de comunicación

Se escribe como un diagrama de objetos: los **mensajes** son el texto de cada enlace, con el número de orden delante.

=== "UML"

    ![Diagrama de comunicación con los mensajes numerados entre cliente, pantalla, servicio y flota](../img/comportamiento/comunicacion.png)

=== "PlantUML"

    ```text
    @startuml
    left to right direction
    object "Cliente (actor)" as C
    object "pantalla : PantallaAlquiler" as P
    object "servicio : ServicioAlquiler" as S
    object "flota : Flota" as F
    C -- P : 1: introducirSolicitud(...) >
    P -- S : 1.1: solicitarAlquiler(...) >
    S -- F : 1.1.1: estaDisponible(...) >
    S -- S : 1.1.2: registrarAlquiler(...) >
    @enduml
    ```

### A.6.4. Diagrama de actividades

=== "UML"

    ![Diagrama de actividades del proceso de alquiler con una bifurcación en paralelo](../img/comportamiento/actividades.png)

=== "PlantUML"

    ```text
    @startuml
    start
    :Introducir vehículo y fechas;
    :Verificar disponibilidad;
    if (¿Vehículo disponible?) then ([sí])
      :Registrar alquiler confirmado;
      fork
        :Preparar documentación;
      fork again
        :Preparar vehículo;
      end fork
      :Registrar entrega;
      stop
    else ([no])
      :Comunicar falta de disponibilidad;
      stop
    endif
    @enduml
    ```

| Elemento | Cómo se escribe |
|---|---|
| Inicio y fin | `start` y `stop` |
| Acción | `:Texto de la acción;` (termina en punto y coma) |
| Decisión | `if (¿pregunta?) then ([sí])`, `else ([no])` y `endif` |
| Actividades en paralelo | `fork`, `fork again` y `end fork` |

### A.6.5. Diagrama de estados

=== "UML"

    ![Diagrama de estados de un alquiler: confirmado, activo, devuelto y cancelado](../img/comportamiento/estados.png)

=== "PlantUML"

    ```text
    @startuml
    state Confirmado
    state Activo
    state Devuelto
    state Cancelado
    [*] --> Confirmado
    Confirmado --> Activo : registrarEntrega\n[documentación y vehículo preparados]\n/ guardarFechaEntrega()
    Confirmado --> Cancelado : cancelar\n/ liberarVehiculo()
    Activo --> Devuelto : registrarDevolucion\n/ guardarFechaDevolucion()
    Devuelto --> [*]
    Cancelado --> [*]
    @enduml
    ```

| Elemento | Cómo se escribe |
|---|---|
| Estado | `state Confirmado` |
| Estado inicial y final | `[*] --> Confirmado` y `Devuelto --> [*]` |
| Transición | `Confirmado --> Activo : evento` |
| Evento, guarda y acción | `evento`, `[guarda]` y `/ acción`, cada uno en su línea con `\n` |

## A.7. Exportar y resolver problemas

### A.7.1. Obtener la imagen

| Quiero… | Cómo |
|---|---|
| **Ver** el diagrama mientras escribo | En VS Code, con la extensión PlantUML, pulsa `Alt + D` |
| **Guardar** una imagen | Paleta de comandos (`Ctrl + Shift + P`) → **PlantUML: Export Current Diagram** |
| Imagen para un documento o una web | Exporta en **SVG**: se ve nítido a cualquier tamaño |
| Exportar desde la línea de comandos | `java -jar plantuml.jar -tsvg diagrama.puml` (cambia `-tsvg` por `-tpng` para PNG) |

!!! warning "Servidor de renderizado"
    Si la extensión está configurada para usar el **servidor público de PlantUML**, el texto de tu diagrama se envía a ese servidor para dibujarlo. No lo uses con diagramas que contengan datos reales o confidenciales; para eso configura el renderizado local (Java y Graphviz instalados).

### A.7.2. Errores frecuentes

Cuando el código tiene un error, PlantUML **dibuja un aviso de error** en lugar del diagrama y señala la línea del problema. Estos son los fallos más habituales:

| Síntoma | Causa probable | Solución |
|---|---|---|
| No aparece nada o sale un aviso de error | Falta `@startuml` o `@enduml` | Comprueba que están las dos líneas |
| La clase aparece vacía o cortada | Falta una llave `}` de cierre | Cuenta las `{` y las `}` |
| Un miembro sale en el compartimento equivocado | Un método sin paréntesis, o un atributo con ellos | Los métodos llevan `()` y los atributos no |
| Salen iconos de colores en lugar de `+` y `-` | Falta la directiva de visibilidad | Añade `skinparam classAttributeIconSize 0` |
| Aparece una clase que no esperabas | Un nombre mal escrito en una relación | Declara las clases antes y revisa las mayúsculas |
| Error con un nombre con espacios | El nombre no está entre comillas | `class "Plaza Garaje" as PlazaGaraje` |
| La herencia apunta al revés | El triángulo está en el extremo equivocado | Pon <code>&lt;&#124;</code> o <code>&#124;&gt;</code> en el lado de la clase **general** |
| El rombo está en la clase equivocada | Rombo escrito en el extremo contrario | El rombo va junto al **todo** (el que agrupa o contiene) |
| El diagrama sale muy alto y estrecho | Muchos elementos en vertical | Prueba `left to right direction` |

## A.8. Chuleta

### Estructura y directivas

```text
@startuml
skinparam classAttributeIconSize 0   ' visibilidad con + - # ~
left to right direction              ' disposición horizontal
hide circle                          ' sin círculo C/I junto al nombre
' comentario de una línea
@enduml
```

### Elementos

| Quiero dibujar | Escribo |
|---|---|
| Clase | `class Coche { ... }` |
| Clase abstracta | `abstract class Vehiculo` |
| Interfaz | `interface Resumible` |
| Enumeración | `enum Combustible { GASOLINA }` |
| Objeto | `object "ana : Conductor" as ana { ... }` |
| Paquete | `package "dominio" { ... }` |
| Nota | `note right of Coche : texto` |
| Nombre con espacios | `class "Plaza Garaje" as PlazaGaraje` |

### Miembros

| Quiero | Escribo |
|---|---|
| Atributo | `- matricula : String` |
| Operación | `+ acelerar(incremento : int) : void` |
| Estático | `{static}` |
| Abstracto | `{abstract}` |
| Constructor | `+ <<create>> Coche(matricula : String)` |

### Relaciones

| Relación | Escribo |
|---|---|
| Asociación | `A -- B` |
| Asociación navegable | `A --> B` |
| Bidireccional | `A <--> B` |
| Agregación | `Todo o-- Parte` |
| Composición | `Todo *-- Parte` |
| Dependencia | `A ..> B` |
| Herencia | <code>General &lt;&#124;-- Especifica</code> |
| Realización | <code>Interfaz &lt;&#124;.. Clase</code> |
| Multiplicidad y nombre | `A "1" -- "0..*" B : realiza >` |
| Clase de asociación | `(A, B) .. C` |

## Resumen del anexo

- PlantUML genera el dibujo a partir de un **texto** guardado en un archivo `.puml`, entre `@startuml` y `@enduml`.
- Una clase se declara con `class` y sus **miembros** van entre llaves, uno por línea. Los métodos llevan paréntesis y los atributos no.
- La visibilidad se escribe con `+`, `-`, `#` y `~`. Con `skinparam classAttributeIconSize 0` se ven como símbolos.
- Cada relación tiene su flecha: `--` asociación, `-->` navegable, `o--` agregación, `*--` composición, `..>` dependencia, `<|--` herencia y `<|..` realización.
- La **multiplicidad** va entre comillas junto al extremo, y el **nombre** tras dos puntos.
- Los **objetos** se escriben con `object "nombre : Clase"`; los **paquetes**, con `package`; los comentarios del diagrama, con `note`.
- Los diagramas de comportamiento usan elementos propios (`actor`, `usecase`, `participant`, `state`, `start`/`stop`), pero se escriben con la misma lógica.
- Para exportar, usa **SVG**. Si algo falla, revisa primero `@startuml`/`@enduml`, las llaves y los nombres.

## Actividades

**Actividad 1.** Lee este código **sin dibujarlo** y responde a las preguntas.

```text
@startuml
skinparam classAttributeIconSize 0

abstract class Vehiculo {
  - matricula : String
}
class Coche
class Furgoneta
class Conductor
class Alquiler

Vehiculo <|-- Coche
Vehiculo <|-- Furgoneta
Alquiler "0..*" --> "1" Vehiculo
Alquiler "0..*" --> "1" Conductor
@enduml
```

1. ¿Qué clases hay y cuál de ellas es abstracta?
2. ¿Qué relación hay entre `Vehiculo` y `Coche`? ¿Junto a qué clase se dibuja el triángulo?
3. ¿Cuántos alquileres puede tener un conductor? ¿Y cuántos conductores tiene un alquiler?
4. ¿Desde qué clase se puede navegar hasta `Vehiculo`? ¿Y desde `Vehiculo` hasta `Alquiler`?

??? success "Solución"
    ![Alquiler apunta a Vehiculo y a Conductor; Coche y Furgoneta heredan de Vehiculo](../img/plantuml/act-interpretar.svg)

    1. Hay cinco: `Vehiculo`, `Coche`, `Furgoneta`, `Conductor` y `Alquiler`. `Vehiculo` es abstracta (`abstract class`) y se dibuja en cursiva.
    2. Una **generalización**: `Coche` hereda de `Vehiculo`. El triángulo queda junto a `Vehiculo`, la clase general.
    3. Un conductor puede tener **cero o muchos** alquileres (`0..*`, junto a `Alquiler`); un alquiler tiene **exactamente un** conductor (`1`).
    4. Se navega **desde `Alquiler`**, porque las flechas salen de esa clase. Desde `Vehiculo` **no** se puede llegar a sus alquileres, porque la navegabilidad es unidireccional.

**Actividad 2.** Escribe el código PlantUML que corresponde a esta descripción:

- Un conductor realiza de cero a muchos alquileres. Solo el conductor conoce sus alquileres.
- Un alquiler incluye de cero a muchos extras (silla infantil, GPS…). Si se elimina el alquiler, se eliminan sus extras.
- La clase `Recepcion` crea objetos `Alquiler`, pero no los guarda como atributo.

??? success "Solución"
    === "UML"

        ![Conductor apunta a Alquiler; Alquiler contiene Extra con un rombo relleno; Recepcion depende de Alquiler](../img/plantuml/act-escribir.svg)

    === "PlantUML"

        ```text
        @startuml
        class Conductor
        class Alquiler
        class Extra
        class Recepcion

        Conductor "1" --> "0..*" Alquiler
        Alquiler "1" *-- "0..*" Extra : incluye
        Recepcion ..> Alquiler : <<instantiate>>
        @enduml
        ```

    Tres decisiones: la flecha `-->` indica que solo el conductor conoce sus alquileres; el rombo relleno (`*--`) indica que los extras **no existen sin el alquiler** (composición); y la dependencia `..>` expresa que `Recepcion` solo usa `Alquiler` de forma puntual.

**Actividad 3.** Este código tiene **cuatro errores** (de sintaxis o de notación). Localízalos y escribe la versión correcta.

```text
@startuml
skinparam classAttributeIconSize 0

abstract class Vehiculo {
  - matricula String
  + {abstract} calcularTarifaDiaria() : double

class Coche
class Plaza Garaje
class Conductor
class Alquiler

Coche --> Vehiculo
Conductor "1" -- "0..*" Alquiler : realiza
@enduml
```

??? success "Solución"
    1. `- matricula String`: falta el `:` entre el nombre y el tipo (`- matricula : String`).
    2. La clase `Vehiculo` **no cierra la llave** `}`.
    3. `class Plaza Garaje`: un nombre con espacios necesita comillas y alias (`class "Plaza Garaje" as PlazaGaraje`).
    4. `Coche --> Vehiculo` dibuja una asociación navegable, no una herencia. Debe ser `Vehiculo <|-- Coche`.

    === "UML"

        ![Resultado correcto: Coche hereda de Vehiculo, Plaza Garaje aparece como clase independiente y Conductor realiza Alquiler](../img/plantuml/act-errores.svg)

    === "PlantUML"

        ```text
        @startuml
        skinparam classAttributeIconSize 0

        abstract class Vehiculo {
          - matricula : String
          + {abstract} calcularTarifaDiaria() : double
        }
        class Coche
        class "Plaza Garaje" as PlazaGaraje
        class Conductor
        class Alquiler

        Vehiculo <|-- Coche
        Conductor "1" -- "0..*" Alquiler : realiza
        @enduml
        ```
