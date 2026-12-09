# 11. Panorama de los diagramas de comportamiento

En los capítulos anteriores dibujaste las clases de una empresa de alquiler y sus relaciones. Si sabes que un `Alquiler` está asociado a un `Vehiculo`, todavía queda por averiguar quién solicita el alquiler, cómo se comprueba la disponibilidad y qué ocurre cuando se devuelve el vehículo. Cada una de esas preguntas requiere una vista diferente del sistema.

## 11.1. Qué diagrama elegir

| Pregunta | Diagrama | Ejemplo en la empresa |
|---|---|---|
| ¿Qué objetivo puede alcanzar alguien con la aplicación? | Casos de uso | El cliente solicita un alquiler. |
| ¿Qué mensajes se envían y en qué orden? | Secuencia | La pantalla pide al servicio que compruebe la disponibilidad. |
| ¿Entre qué participantes circulan los mensajes? | Comunicación | La pantalla se comunica con el servicio, que a su vez consulta la flota. |
| ¿Qué pasos, decisiones y tareas paralelas hay? | Actividades | Si el vehículo está disponible, se registra el alquiler y se prepara la entrega. |
| ¿Cómo cambia un objeto cuando llegan eventos? | Estados | Un alquiler confirmado pasa a activo cuando se entrega el vehículo. |

Los diagramas de secuencia y de comunicación pertenecen a los **diagramas de interacción**, un grupo dentro de los diagramas de comportamiento. UML también incluye los diagramas de tiempo y de visión general de la interacción. En esta unidad trabajaremos la secuencia y la comunicación.

## 11.2. El caso que seguiremos

El cliente solicita alquilar un vehículo. La aplicación comprueba la disponibilidad para las fechas solicitadas. Si está disponible, registra un alquiler confirmado. Si no está disponible, informa al cliente. Tras una confirmación, la empresa puede preparar la documentación y el vehículo en paralelo. El empleado entrega el vehículo cuando ambas tareas han terminado. Después registra la devolución. Antes de la entrega se puede cancelar el alquiler.

Usaremos `Alquiler` y `Vehiculo`, como en la Parte II. Las pantallas, servicios y operaciones que aparezcan en estos ejemplos forman parte del diseño didáctico de la aplicación.

## 11.3. Un requisito en cuatro vistas

Pensemos en la entrega. El empleado quiere **registrar la entrega**, que es un objetivo del sistema. En un diagrama de secuencia podemos mostrar la llamada de la pantalla al servicio. En uno de actividades podemos ver qué preparativos tienen que terminar. En uno de estados podemos expresar el paso de **Confirmado** a **Activo** para el alquiler concreto.

!!! tip "Empieza por formular la pregunta"
    «¿Qué pasos siguen en la oficina?» te lleva al flujo de trabajo. «¿Qué le puede ocurrir a este alquiler a partir de ahora?» te lleva al ciclo de vida de un objeto.

## Resumen del capítulo

- Elige el diagrama según la pregunta y la parte del sistema que quieras explicar.
- Un mismo requisito puede aparecer en varias vistas. Usa los mismos nombres y reglas de negocio al pasar de una a otra.

## Actividades

1. Elige un diagrama para mostrar que el personal prepara documentación y vehículo en paralelo.
2. Elige un diagrama para mostrar qué mensajes se envían cuando se registra la devolución y otro para mostrar qué estados recorre un alquiler.

??? success "Solución"
    1. Actividades. Permite mostrar el inicio de ambas tareas y la espera hasta que se completen.
    2. Secuencia para ordenar los mensajes. Estados para seguir el ciclo de vida del alquiler.

## Referencia

[Especificación UML 2.5.1 del Object Management Group](https://www.omg.org/spec/UML/2.5.1)
