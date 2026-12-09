# 15. Diagramas de estados

Una máquina de estados describe el ciclo de vida de una instancia. En este capítulo seguiremos un alquiler concreto desde que se registra hasta que se devuelve o cancela.

## 15.1. Elementos y notación

| Elemento | Símbolo UML | Ejemplo |
|---|---|---|
| Estado | Rectángulo de esquinas redondeadas | `Confirmado`. Puede mantenerse mientras se espera la entrega. |
| Pseudoestado inicial | Círculo negro | Entrada al modelo tras registrar el alquiler. |
| Transición | Flecha continua desde el origen al destino | El alquiler pasa de Confirmado a Activo. |
| Estado final | Círculo negro rodeado de otro círculo | Indica que terminó el comportamiento modelado. |

La etiqueta de una transición puede seguir el patrón `evento [guarda] / efecto`. Los tres componentes se interpretan así:

- **Evento.** Algo ocurre, por ejemplo `registrarEntrega`.
- **Guarda.** Condición booleana que debe cumplirse, por ejemplo `[documentación y vehículo preparados]`.
- **Efecto.** Acción que se ejecuta al tomar la transición, por ejemplo `/ guardarFechaEntrega()`.

Si el empleado intenta registrar la entrega antes de terminar los preparativos, la guarda es falsa y esa transición no se toma. El alquiler permanece confirmado. Una transición sin evento entre un estado y el final es de **finalización**. En este ejemplo, `Devuelto` y `Cancelado` completan el comportamiento modelado sin esperar una nueva llamada.

## 15.2. Ciclo de vida de un alquiler

=== "Diagrama"

    ![Estados Confirmado, Activo, Devuelto y Cancelado de un alquiler](../img/comportamiento/estados.png)

=== "PlantUML"

    [Descargar código PlantUML](../img/comportamiento/estados.puml)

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

| Estado actual | Evento | Condición en este modelo | Estado siguiente |
|---|---|---|---|
| Confirmado | Registrar entrega | Documentación y vehículo preparados | Activo |
| Confirmado | Cancelar | Basta con que siga confirmado | Cancelado |
| Activo | Registrar devolución | Basta con que esté activo | Devuelto |

Un rechazo por falta de disponibilidad sucede antes de que exista el alquiler. `Devuelto` y `Cancelado` son resultados de negocio que pueden seguir guardados y consultarse después de que termine el comportamiento de la máquina.

## 15.3. Estado, acción y comprobación con pruebas

`Confirmado` describe una situación que puede durar. `Preparar vehículo` es un paso del proceso de trabajo. `Registrar entrega` es el evento que puede provocar el cambio. Para comprobar un modelo, prueba cada transición y los intentos que deberían conservar el estado.

| Prueba | Inicio | Acción | Resultado esperado |
|---|---|---|---|
| Entrega válida | Confirmado | Registrar entrega con ambas tareas terminadas | Activo y fecha de entrega guardada |
| Entrega anticipada | Confirmado | Registrar entrega con el vehículo sin preparar | Confirmado |
| Cancelación tardía | Activo | Cancelar | Activo |
| Devolución válida | Activo | Registrar devolución | Devuelto y fecha de devolución guardada |

## Resumen del capítulo

- Define primero la instancia que estás siguiendo y sus estados significativos.
- Comprueba qué eventos admite cada estado y cuándo se puede tomar cada transición.

## Actividades

1. Distingue el estado, el evento, la guarda y el efecto en la transición de Confirmado a Activo.
2. Añade caducidad automática si transcurren 24 horas desde la entrada en Confirmado sin que se haya registrado la entrega.
3. Describe qué debería pasar si se recibe `registrarDevolucion` mientras el alquiler aún está Confirmado.

??? success "Solución"
    1. Confirmado es el estado de origen y Activo el de destino. `registrarEntrega` es el evento, la preparación de la documentación y el vehículo es la guarda, y guardar la fecha de entrega es el efecto.
    2. Añade `Confirmado → Caducado` con `after(24 h) / liberarVehiculo()`. Es un evento temporal relativo a la entrada en Confirmado. Añade también la finalización desde Caducado.
    3. El estado permanece Confirmado. La devolución se admite desde Activo. La aplicación puede informar de que primero hay que registrar la entrega.
