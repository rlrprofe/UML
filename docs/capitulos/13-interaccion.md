# 13. Diagramas de interacción

Los diagramas de interacción muestran cómo se coordinan varios participantes para realizar un escenario. Vamos a modelar la solicitud de alquiler desde el primer mensaje del cliente hasta la confirmación o el rechazo.

## 13.1. Secuencia

| Elemento | Símbolo UML | Cómo se interpreta |
|---|---|---|
| Línea de vida | Cabecera y línea vertical discontinua | Identifica a un participante. `pantalla : PantallaAlquiler` nombra una instancia y su tipo. |
| Mensaje síncrono | Línea continua con punta triangular rellena | El emisor espera a que termine la llamada. |
| Mensaje asíncrono | Línea continua con punta abierta | El emisor puede continuar sin esperar su finalización. |
| Respuesta | Línea discontinua con punta abierta | Devuelve, por ejemplo, la disponibilidad o el localizador. Se puede omitir si queda clara. |
| Activación | Rectángulo fino sobre la línea de vida | Representa un intervalo de ejecución. |
| Fragmento combinado | Marco con operador y operandos | `alt` separa alternativas, `opt` delimita un comportamiento opcional y `loop` expresa repetición. |

Lee los eventos **de arriba abajo en cada línea de vida** y sigue las flechas de emisor a receptor. La distancia vertical no mide la duración real de la operación. Las guardas se escriben entre corchetes. En un `alt` con las guardas `[disponible]` y `[else]`, se recorre el fragmento que corresponda.

=== "Diagrama"

    ![Secuencia de solicitud de alquiler con alternativa de rechazo](../img/comportamiento/secuencia.png)

=== "PlantUML"

    [Descargar código PlantUML](../img/comportamiento/secuencia.puml)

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

En el primer tramo, el servicio consulta la flota. La respuesta `disponible` representa el dato devuelto. Si es verdadero, el servicio envía a la pantalla el localizador. En el segundo operando comunica el rechazo. El ejemplo deja el almacenamiento dentro del servicio para centrarse en la interacción.

## 13.2. Comunicación, antes llamado colaboración

El diagrama de **comunicación** dibuja los participantes unidos por enlaces y anota los mensajes junto a ellos. Los números indican el orden. Por ejemplo, `1.1` sucede durante la ejecución de `1`. Se puede dibujar una rama concreta para facilitar la lectura. Aquí se representa el **escenario de éxito** y se omiten las respuestas.

=== "Diagrama"

    ![Comunicación entre cliente, pantalla, servicio y flota con mensajes numerados](../img/comportamiento/comunicacion.png)

=== "PlantUML"

    [Descargar código PlantUML](../img/comportamiento/comunicacion.puml)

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

| Mensaje | Emisor → receptor | Qué significa |
|---|---|---|
| `1: introducirSolicitud(...)` | Cliente → pantalla | El cliente aporta los datos. |
| `1.1: solicitarAlquiler(...)` | pantalla → servicio | La pantalla delega la solicitud. |
| `1.1.1: estaDisponible(...)` | servicio → flota | El servicio consulta la disponibilidad. |
| `1.1.2: registrarAlquiler(...)` | servicio → servicio | El servicio registra un alquiler cuando hay disponibilidad. |

## 13.3. Del caso de uso a los mensajes

1. Elige un escenario de la ficha del caso de uso. Empieza por el recorrido de éxito.
2. Enumera quienes intervienen y decide quién es responsable de cada comprobación.
3. Dibuja las llamadas. Añade los resultados que afecten a lo que ocurre después.
4. Incorpora las variantes con fragmentos o dibuja otro escenario cuando la lectura quede más clara.

!!! tip "Comprobar el reparto de responsabilidades"
    Si la pantalla recibe la solicitud, puede recoger y mostrar los datos. La decisión de aceptar el alquiler recae en el servicio. Esto permite utilizar las mismas reglas desde otra interfaz.

## Resumen del capítulo

- El diagrama de secuencia muestra el orden de los mensajes sobre las líneas de vida.
- El diagrama de comunicación resalta los enlaces entre los participantes y numera los mensajes.

## Actividades

1. ¿Quién debería recibir `estaDisponible(vehiculo, fechas)` en el ejemplo? ¿Qué devuelve?
2. Modifica el diagrama de secuencia para mostrar que el servicio consulta cada fecha antes de aceptar. Supón que se revisan todos los días solicitados y se acumula el resultado.
3. Escribe la numeración de los mensajes desde que el empleado pide registrar la devolución hasta que el servicio solicita al alquiler el cambio de estado.

??? success "Solución"
    1. La flota recibe la consulta y devuelve un booleano que indica si el vehículo está disponible durante todo el intervalo.
    2. Añade un marco `loop [por cada día de las fechas solicitadas]` alrededor de la consulta y su respuesta. Fuera del marco, usa `alt [todos los días disponibles]` y `[else]`.
    3. `1: introducirDevolucion(localizador)` del empleado a la pantalla, `1.1: registrarDevolucion(localizador)` de la pantalla al servicio y `1.1.1: devolver()` del servicio al alquiler.
