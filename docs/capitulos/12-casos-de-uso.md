# 12. Casos de uso

Un **caso de uso** expresa un objetivo que un actor puede alcanzar a través del sistema y cuyo resultado tiene valor para alguien. Dibujar casos de uso ayuda a acordar qué debe ofrecer la aplicación de alquiler antes de decidir cómo se implementará.

## 12.1. Actores, objetivos y límite del sistema

| Elemento | Símbolo UML | Ejemplo |
|---|---|---|
| Actor | Figura humana con un nombre de rol, o rectángulo con el estereotipo `«actor»` | Cliente, Empleado. |
| Caso de uso | Elipse con un nombre que suele comenzar con verbo | Solicitar alquiler. |
| Límite del sistema | Rectángulo con el nombre del sistema. Dentro van los casos de uso y fuera los actores | Aplicación de alquiler. |
| Asociación | Línea continua entre actor y caso de uso | Empleado — Registrar devolución. |

Un actor representa un **rol externo**. Una misma persona puede desempeñar varios roles. Otro sistema también puede ser un actor si está fuera del límite y participa en el objetivo. Para una aplicación que almacena sus propios alquileres, su base de datos interna forma parte de la solución técnica.

## 12.2. Inclusión, extensión y generalización

| Relación | Cómo se representa | Cuándo usarla |
|---|---|---|
| Inclusión | Flecha discontinua con `«include»`, del caso que incluye al caso incluido | El caso incorpora un comportamiento requerido, como verificar la disponibilidad en toda solicitud. Puede reutilizarse en otros casos. |
| Extensión | Flecha discontinua con `«extend»`, del caso que añade comportamiento al caso base | El caso base puede completarse por sí mismo. La conducta adicional se inserta en un punto de extensión bajo una condición, como añadir un conductor si el cliente lo solicita durante la confirmación. |
| Generalización | Línea continua con triángulo hueco hacia el elemento general | Un rol especializado hereda las participaciones del general. Por ejemplo, un Responsable es un tipo de Empleado si puede hacer todo lo que hace este rol. |

En el ejemplo, **solicitar** ejecuta la verificación aunque el resultado final sea un rechazo. **Añadir conductor adicional** es una ampliación posible durante la solicitud cuando hay disponibilidad y el cliente lo pide. **Cancelar alquiler** tiene su propio objetivo y se inicia después de la confirmación.

=== "Diagrama"

    ![Casos de uso de la aplicación de alquiler, con actores, inclusión y extensión](../img/comportamiento/casos.png)

=== "PlantUML"

    [Descargar código PlantUML](../img/comportamiento/casos.puml)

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

## 12.3. Escribir un caso de uso

### Solicitar alquiler

| Campo | Descripción |
|---|---|
| Actor principal | Cliente. |
| Inicio | El cliente solicita un vehículo para unas fechas. |
| Precondición | El vehículo figura en el catálogo. |
| Resultado de éxito | La aplicación guarda un alquiler confirmado y comunica su localizador. |
| Resultado si el vehículo no está disponible | La aplicación informa al cliente y no crea un alquiler. |

**Flujo principal**

1. El cliente indica el vehículo y las fechas.
2. La aplicación verifica la disponibilidad.
3. La aplicación registra el alquiler confirmado.
4. La aplicación muestra el localizador.

**Flujo alternativo 2a. Vehículo no disponible.** La aplicación informa al cliente y termina la solicitud. Como extensión del flujo de éxito, se puede añadir un conductor antes de registrar el alquiler.

!!! tip "Prueba el nombre del caso"
    Pregunta qué obtiene el actor al completarlo. «Registrar devolución» expresa un resultado del trabajo del empleado. «Pulsar el botón Guardar» describe un gesto de la interfaz.

## Resumen del capítulo

- Los actores quedan fuera del límite. Los objetivos que ofrece la aplicación se dibujan dentro.
- Usa la ficha textual para documentar pasos, resultados y alternativas que el diagrama no detalla.

## Actividades

1. ¿Dónde dibujarías al empleado? ¿Dónde colocarías la operación de una base de datos interna?
2. En un sistema que permite enviar un justificante de devolución solo cuando el cliente lo solicita, decide el tipo y el sentido de la relación con `Registrar devolución`. Supón que el envío se ofrece durante ese mismo caso de uso.
3. Escribe el resultado de éxito y un resultado alternativo de `Cancelar alquiler`.

??? success "Solución"
    1. El empleado va fuera como actor. La operación interna de base de datos corresponde al diseño técnico y se omite de esta vista.
    2. `Enviar justificante` **extiende** a `Registrar devolución`. La flecha apunta hacia `Registrar devolución`. El cliente debe pedir el justificante para que se ejecute la ampliación.
    3. Éxito. Un alquiler confirmado pasa a cancelado. Alternativa. Si ya está activo porque el vehículo se entregó, se informa al usuario y el estado sigue siendo activo.
