# 1. Introducción a UML

En este capítulo aprenderemos por qué conviene representar un sistema antes de programarlo y cómo UML nos ayuda a comprender, diseñar y documentar aplicaciones. No es necesario dominar todavía la programación orientada a objetos: introduciremos sus conceptos de forma progresiva y los relacionaremos con Java.

!!! info "Objetivos de aprendizaje"
    Al finalizar el capítulo podrás explicar qué es un modelo, distinguir UML de un lenguaje de programación o una metodología, identificar las familias de diagramas y elegir una representación adecuada para un problema sencillo.

## 1.1. ¿Por qué modelar?

Antes de construir un edificio, arquitectos, ingenieros y constructores utilizan planos para acordar qué se va a construir. En el desarrollo de software ocurre algo parecido: cuando una aplicación crece, intervienen varias personas o cambian los requisitos, comenzar directamente por el código puede dificultar la comprensión del problema y la coordinación del equipo.

Modelar no significa que debamos dibujar todos los detalles antes de programar. Significa seleccionar una representación que nos ayude a tomar decisiones y que podamos revisar a medida que aprendemos más sobre el problema.

Un **modelo** es una representación simplificada de un sistema que deja fuera los detalles irrelevantes para centrarse en lo que importa en cada momento. Modelar sirve para:

- **Entender** el problema antes de resolverlo.
- **Comunicar** el diseño al resto del equipo (y al cliente) sin leer código.
- **Detectar errores pronto**, cuando corregirlos es barato: es mucho más fácil borrar una caja de un dibujo que reescribir mil líneas de Java.
- **Documentar** el sistema para quien lo mantenga después.

### Ejemplo: diseñar una aplicación de alquiler de vehículos

Imagina que una empresa nos pide un programa para alquilar vehículos. Antes de abrir VS Code, necesitamos saber qué información guardaremos, quién utilizará la aplicación y qué operaciones deberá permitir. Por ejemplo, ¿podemos alquilar un vehículo que ya está ocupado? ¿Cómo se calcula el precio? ¿Qué ocurre al devolverlo?

Podemos representar el proceso de alquiler mediante un esquema sencillo:

```mermaid
flowchart TD
    A[Solicitar alquiler] --> B{Vehículo disponible}
    B -->|Sí| C[Registrar alquiler]
    B -->|No| D[Informar al cliente]
    C --> E[Calcular importe]
```

Este esquema es un boceto de un proceso, no un diagrama UML formal. Permite discutir las decisiones antes de escribir las instrucciones `if` de Java. Para que las representaciones tengan un significado compartido necesitamos una notación común. Una de las más utilizadas en el diseño orientado a objetos es **UML**.

## 1.2. Qué es UML

**UML** (*Unified Modeling Language*, Lenguaje Unificado de Modelado) es un **lenguaje de modelado estándar** para visualizar, especificar, construir y documentar sistemas, especialmente sistemas de software orientados a objetos. Utiliza principalmente representaciones gráficas con reglas y significados definidos.

Por ejemplo, una caja puede representar una clase y una línea puede expresar una relación entre clases. No basta con dibujar cajas y flechas: su significado depende de la notación del diagrama utilizado.

### Un poco de historia

A principios de los años 90 existían decenas de métodos y notaciones para modelar sistemas orientados a objetos, y cada equipo dibujaba a su manera. Tres de sus autores más influyentes, Grady Booch, James Rumbaugh e Ivar Jacobson, se unieron en la empresa Rational Software y **unificaron sus notaciones** en una sola. De ahí el nombre. En 1997 el organismo de estandarización **OMG** (*Object Management Group*) adoptó UML como estándar, y desde entonces lo mantiene.

La versión de referencia utilizada en este curso es **UML 2.5.1**, publicada por el OMG, y la familia UML 2 también cuenta con una normalización internacional (**ISO/IEC 19505**).

### Qué es UML y qué no es

Es habitual confundir UML con otras cosas. Conviene aclararlo desde el principio:

| UML **es**… | UML **no es**… |
|---|---|
| Un **lenguaje** de modelado: define símbolos y reglas para dibujar | Una **metodología**: no dice qué pasos seguir para desarrollar un proyecto |
| Un **estándar** con una notación compartida | Una **herramienta** concreta: se puede dibujar con papel, con draw.io o con PlantUML |
| **Independiente** del lenguaje de programación | Un lenguaje de programación de propósito general como Java |
| **Visual**: facilita la comprensión de determinados aspectos del sistema | Un sustituto del código: describe el sistema, no lo implementa |

## 1.3. Características de UML

- **Estándar y universal.** Los equipos que conocen la notación pueden interpretar los mismos símbolos, independientemente de su ubicación.
- **Visual y con una semántica definida.** Combina símbolos precisos con texto en lenguaje natural (nombres, notas).
- **Independiente del lenguaje y de la herramienta.** Un mismo diagrama de clases puede acabar en Java, C#, Python…
- **Orientado a objetos.** Incluye conceptos como clase, objeto, herencia y asociación, que iremos estudiando al aprender programación orientada a objetos.
- **Extensible.** Permite añadir significado propio con **estereotipos** (por ejemplo, un estereotipo definido en un perfil) y notas.
- **Con muchos diagramas.** Cada diagrama ofrece una **vista distinta** del mismo sistema; ninguno lo cuenta todo.

### Primer contacto con clases y objetos

Una **clase** describe un tipo de elemento del programa: qué datos puede almacenar y qué operaciones ofrece. Un **objeto** es una instancia concreta de esa clase. Por ejemplo, `Vehiculo` puede describir vehículos en general, mientras que el vehículo con matrícula `5671BCD` es un objeto concreto.

En Java, una clase puede contener atributos y métodos. Si todavía estás trabajando con variables, arrays y el método `main`, basta con entender que una clase permite organizar datos y operaciones relacionados. Estudiaremos su sintaxis con más detalle en los capítulos siguientes.

## 1.4. Los diagramas UML

UML 2 define **14 tipos de diagrama**, que se agrupan en dos grandes familias según la pregunta que responden:

- **Diagramas de estructura**: ¿*de qué está hecho* el sistema? Muestran los elementos que lo forman y cómo se relacionan, sin hablar del paso del tiempo.
- **Diagramas de comportamiento**: ¿*qué hace* el sistema y cómo evoluciona? Muestran funcionalidades, secuencias de mensajes, procesos y cambios de estado.

```mermaid
flowchart TD
    UML["Diagramas UML"] --> E["Estructura<br>¿De qué está hecho?"]
    UML --> C["Comportamiento<br>¿Qué hace?"]
    E --> E1["Clases"]
    E --> E2["Objetos"]
    E --> E3["Paquetes"]
    E --> E4["Componentes"]
    E --> E5["Despliegue"]
    E --> E6["Estructura compuesta"]
    E --> E7["Perfiles"]
    C --> C1["Casos de uso"]
    C --> C2["Actividades"]
    C --> C3["Estados"]
    C --> I["Interacción"]
    I --> I1["Secuencia"]
    I --> I2["Comunicación"]
    I --> I3["Tiempos"]
    I --> I4["Vista global de interacción"]
    classDef estudiado fill:#c5cae9,stroke:#3949ab,stroke-width:2px,color:#1a1a1a
    class E1,E2,E3,C1,C2,C3,I1,I2 estudiado
```

En este curso estudiaremos los diagramas resaltados, seleccionados por su utilidad para aprender a analizar y diseñar aplicaciones:

| Diagrama | Familia | Pregunta que responde | Capítulos |
|---|---|---|---|
| **Clases** | Estructura | ¿Qué clases hay, qué datos y operaciones tienen y cómo se relacionan? | 3 a 10 |
| **Objetos** | Estructura | ¿Cómo son los objetos concretos en un instante dado? | 3 y 5 |
| **Paquetes** | Estructura | ¿Cómo se agrupan las clases? | 8 |
| **Casos de uso** | Comportamiento | ¿Qué puede hacer cada usuario con el sistema? | 12 |
| **Secuencia** | Comportamiento (interacción) | ¿Qué mensajes se envían los objetos y en qué orden? | 13 |
| **Colaboración** (comunicación) | Comportamiento (interacción) | ¿Qué objetos colaboran y qué mensajes se envían? | 13 |
| **Actividades** | Comportamiento | ¿Qué pasos sigue un proceso y qué decisiones hay? | 14 |
| **Estados** | Comportamiento | ¿Por qué estados pasa un objeto durante su vida? | 15 |

### Un mismo sistema, tres miradas

Retomamos la empresa de alquiler de vehículos. Imaginemos que cada alquiler corresponde a un vehículo y que el importe depende del número de días. A continuación veremos tres representaciones complementarias del mismo sistema. No necesitas memorizar todavía los símbolos: céntrate en la pregunta que responde cada dibujo.

=== "Estructura: clases"

    ```mermaid
    classDiagram
        class Flota {
            -nombre : String
        }
        class Vehiculo {
            <<abstract>>
            -matricula : String
            +costeAlquiler(int dias) double*
        }
        class Alquiler {
            -dias : int
            +getTotal() double
        }
        Flota "1" o-- "0..*" Vehiculo : agrupa
        Alquiler "*" --> "1" Vehiculo : de
    ```

=== "Comportamiento: secuencia"

    ```mermaid
    sequenceDiagram
        actor Empleado
        participant Flota
        participant Alquiler
        participant Vehiculo
        Empleado->>Flota: buscarPorMatricula("5671BCD")
        Flota-->>Empleado: vehiculo
        Empleado->>Alquiler: calcular alquiler de 3 días
        Empleado->>Alquiler: getTotal()
        Alquiler->>Vehiculo: costeAlquiler(3)
        Vehiculo-->>Alquiler: 120.0
        Alquiler-->>Empleado: 120.0
    ```

=== "Comportamiento: estados"

    ```mermaid
    stateDiagram-v2
        [*] --> Parado
        Parado --> EnMarcha : ponerEnMarcha()
        EnMarcha --> EnMarcha : acelerar() / frenar()
        EnMarcha --> Parado : parar()
    ```

En el **diagrama de clases**, las cajas representan tipos de elementos y las líneas indican relaciones. Por ejemplo, un alquiler se relaciona con un vehículo. En el **diagrama de secuencia**, las flechas se leen de arriba abajo: el empleado solicita el cálculo y el vehículo proporciona el coste de tres días. En el **diagrama de estados**, las flechas representan cambios entre situaciones, como pasar de parado a en marcha.

Si el vehículo cuesta 40 euros al día, el cálculo de 120 euros puede expresarse en Java con instrucciones que ya conoces:

```java
int dias = 3;
double tarifaDiaria = 40.0;
double importe = dias * tarifaDiaria;
System.out.println(importe);
```

El código realiza el cálculo; el modelo explica cómo se organiza esa responsabilidad dentro de una aplicación más amplia. Los tres diagramas son complementarios.

## 1.5. UML en el desarrollo de software

### Dónde encajan los diagramas en el ciclo de vida

En la UT1 estudiaste las **fases del desarrollo** de software. UML puede utilizarse durante todas ellas. El siguiente esquema muestra una secuencia orientativa; en proyectos reales las fases pueden repetirse o solaparse.

```mermaid
flowchart LR
    A["Análisis<br>¿Qué debe hacer?"] --> D["Diseño<br>¿Cómo lo hacemos?"]
    D --> I["Implementación<br>Escribir el código"]
    I --> P["Pruebas"]
    P --> M["Mantenimiento"]
    A -.- a1["Casos de uso<br>Actividades"]
    D -.- d1["Clases<br>Secuencia · Estados"]
    I -.- i1["Generación de código<br>Ingeniería inversa"]
    P -.- p1["Casos de uso →<br>casos de prueba"]
    M -.- m1["Diagramas como<br>documentación"]
```

- **Análisis**: los casos de uso y los diagramas de actividades recogen *qué* necesita el cliente.
- **Diseño**: los diagramas de clases, de secuencia y de estados definen *cómo* se organiza el sistema.
- **Implementación**: el diagrama de clases puede servir de base para escribir o generar parte del código (**ingeniería directa**), y a veces se hace el camino contrario (**ingeniería inversa**). Lo verás en el capítulo 10.
- **Pruebas**: los casos de uso pueden servir como punto de partida para diseñar casos de prueba.
- **Mantenimiento**: los diagramas permiten entender un sistema ajeno sin leer todo el código.

### Ejemplo de aplicación durante el ciclo de vida

En el análisis de la aplicación de alquiler identificamos la necesidad de impedir reservas de vehículos ocupados. En el diseño decidimos qué elementos gestionarán la disponibilidad. En la implementación escribimos el código Java. Durante las pruebas comprobamos tanto un vehículo disponible como otro ocupado. Finalmente, en mantenimiento, actualizamos los modelos si cambia la regla de disponibilidad.

### UML y las metodologías de desarrollo

UML **no impone** una forma de trabajar, y por eso se usa de formas distintas según la metodología:

- En metodologías **iterativas y orientadas a objetos** como el *Proceso Unificado* y su variante Rational Unified Process (RUP), los modelos se elaboran con detalle en cada iteración.
- En metodologías **ágiles**, puede utilizarse de forma selectiva: bocetos en una pizarra para discutir una idea, sin pretender documentarlo todo.

Una forma útil de pensarlo, popularizada por Martin Fowler, es que un diagrama puede usarse como:

| Uso | Para qué | Nivel de detalle |
|---|---|---|
| **Boceto** | Pensar y conversar sobre una idea | Bajo: solo lo esencial |
| **Plano** | Describir un diseño completo para que otros lo implementen | Alto |
| **Lenguaje de programación** | Utilizar modelos suficientemente precisos para generar código con herramientas específicas | Muy alto (menos habitual) |

En este curso trabajaremos sobre todo en los dos primeros usos.

## 1.6. Piezas comunes a todos los diagramas

Antes de entrar en cada diagrama, conviene conocer tres recursos de notación que pueden aparecer en distintos diagramas:

| Elemento | Qué es | Ejemplo |
|---|---|---|
| **Estereotipo** | Etiqueta entre `<<` `>>` (o « ») que añade un significado a un elemento | `«servicio»` (si se define como estereotipo en un perfil) |
| **Nota** | Comentario libre, unido al elemento al que se refiere con una línea discontinua | «Tarifa: 40 € al día» |
| **Restricción** | Condición entre llaves que debe cumplirse | `{velocidad >= 0}` |

!!! note "Una precisión sobre la notación"
    No todas las etiquetas entre comillas angulares son estereotipos definidos por el usuario. Por ejemplo, `«interface»` identifica una interfaz en UML. Una clase abstracta se representa habitualmente con su nombre en cursiva o con la indicación `{abstract}`. Algunas herramientas utilizan convenciones gráficas propias.

Una nota puede aclarar una decisión de diseño; una restricción expresa una condición que debe cumplirse, por ejemplo `{dias > 0}`. Conviene titular los diagramas y delimitar su propósito: un diagrama demasiado cargado resulta difícil de interpretar.

## Resumen del capítulo

- Un **modelo** simplifica un sistema para entenderlo, comunicarlo y detectar errores pronto.
- **UML** es un lenguaje gráfico estándar (OMG, versión 2.5.1), independiente del lenguaje de programación. No es una metodología ni una herramienta.
- Hay 14 diagramas: de **estructura** (¿de qué está hecho?) y de **comportamiento** (¿qué hace?). Cada uno ofrece una vista distinta.
- UML acompaña a todas las fases del ciclo de vida y se adapta a distintas metodologías, desde la más formal a la más ágil.
- Los **estereotipos**, las **notas** y las **restricciones** permiten añadir significado o aclaraciones a los modelos.

## Actividades

**Actividad 1.** Indica qué tipo de diagrama usarías para responder a cada pregunta sobre la empresa de alquiler:

1. ¿Qué datos tiene un `Vehiculo` y con qué otras clases se relaciona?
2. ¿Qué cosas puede hacer un cliente con la aplicación?
3. ¿En qué orden se envían los mensajes cuando se calcula el precio de un alquiler?
4. ¿Qué pasos sigue un empleado desde que llega un cliente hasta que firma el contrato?
5. ¿Por qué situaciones pasa un `Alquiler` (reservado, en curso, finalizado…)?

??? success "Solución"
    1. **Diagrama de clases** (estructura).
    2. **Diagrama de casos de uso** (comportamiento).
    3. **Diagrama de secuencia** (interacción).
    4. **Diagrama de actividades** (proceso con pasos y decisiones).
    5. **Diagrama de estados** (ciclo de vida de un objeto).

**Actividad 2.** Indica si cada afirmación es verdadera o falsa y corrige las falsas:

1. UML es un lenguaje de programación que se compila.
2. Un diagrama de clases UML solo se puede traducir a Java.
3. UML es una metodología que obliga a seguir unas fases concretas.
4. Un diagrama de secuencia pertenece a los diagramas de comportamiento.
5. Con un único diagrama se puede describir completamente cualquier sistema.

??? success "Solución"
    1. **Falsa.** UML es un lenguaje de **modelado**, no un lenguaje de programación como Java; algunas herramientas pueden generar código a partir de modelos.
    2. **Falsa.** UML es independiente del lenguaje: el mismo diagrama puede acabar en Java, C#, Python…
    3. **Falsa.** UML es un lenguaje, no una metodología. Se puede usar con distintas metodologías.
    4. **Verdadera.** Es un diagrama de interacción, que es una familia dentro de los de comportamiento.
    5. **Falsa.** Cada diagrama es una vista parcial; por eso existen varios tipos.

**Actividad 3.** Une cada fase del desarrollo con el uso más habitual de UML en ella: análisis, diseño, implementación, pruebas.

- **A.** Generar código a partir del diagrama de clases.
- **B.** Recoger lo que necesita el cliente con casos de uso.
- **C.** Derivar casos de prueba de los casos de uso.
- **D.** Definir las clases y la secuencia de mensajes.

??? success "Solución"
    - Análisis → **B**
    - Diseño → **D**
    - Implementación → **A**
    - Pruebas → **C**

**Actividad 4. Del problema al código.** Una biblioteca permite prestar un libro si está disponible. Si no lo está, debe mostrar un aviso. Identifica los datos necesarios, la decisión que debe tomar el programa y el tipo de diagrama que utilizarías para representar el proceso.

??? success "Solución orientativa"
    Necesitamos identificar el libro y conocer su disponibilidad, que inicialmente podríamos representar con una variable `boolean`. Un `if` permite decidir si se registra el préstamo o se muestra el aviso. Un diagrama de actividades permite representar los pasos y la decisión sin necesidad de escribir todavía el código completo.

## Para saber más

- [Especificación UML del OMG](https://www.omg.org/spec/UML/): el estándar oficial.
- [ISO/IEC 19505-1:2012](https://www.iso.org/standard/32624.html): la norma internacional de UML 2.
