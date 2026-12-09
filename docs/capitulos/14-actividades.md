# 14. Diagramas de actividades

Un diagrama de actividades muestra cómo avanza un proceso. Permite indicar qué acciones se ejecutan, qué caminos puede seguir el flujo y cuándo deben terminar varias tareas antes de continuar.

## 14.1. Símbolos y reglas de lectura

| Elemento | Símbolo UML | Para qué sirve |
|---|---|---|
| Nodo inicial | Círculo negro | Marca dónde comienza el flujo. |
| Acción | Rectángulo con esquinas redondeadas | Representa un paso, como verificar disponibilidad. |
| Flujo de control | Flecha continua | Indica por dónde puede avanzar el control. |
| Decisión | Rombo con una entrada y varias salidas en los ejemplos | Elige una salida según su guarda. Usa condiciones excluyentes y cubre los casos, por ejemplo con `[else]`. |
| Fusión | Rombo con varias entradas y una salida | Reúne caminos alternativos. El flujo puede avanzar cuando llega por cualquiera de ellos. |
| Bifurcación | Barra gruesa con una entrada y varias salidas | Abre ramas concurrentes. |
| Unión o sincronización | Barra gruesa con varias entradas y una salida | Por defecto espera a todas las ramas de entrada. |
| Final de actividad | Círculo negro rodeado de otro círculo | Termina la actividad completa. |
| Final de flujo | Círculo con una X | Termina solo el flujo que llega a él. |

## 14.2. Ejemplo resuelto de alquiler y entrega

Al solicitar un alquiler se comprueba la disponibilidad. El rechazo termina el recorrido. Si se confirma el alquiler, se pueden preparar en paralelo los documentos y el vehículo. El empleado espera a que ambas tareas finalicen antes de registrar la entrega. Para este recorrido suponemos que el cliente acude y no cancela.

=== "Diagrama"

    ![Actividad de alquiler con una decisión y dos tareas de preparación concurrentes](../img/comportamiento/actividades.png)

=== "PlantUML"

    [Descargar código PlantUML](../img/comportamiento/actividades.puml)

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

Sigue la salida **[sí]** desde el rombo. La primera barra divide el trabajo y la segunda espera a las dos tareas. Si terminas la documentación mientras el vehículo sigue en preparación, la entrega todavía no se puede registrar.

## 14.3. Carriles y caminos alternativos

Un **carril** o **partición** agrupa acciones de un mismo responsable. Por ejemplo, puedes colocar `Introducir fechas` en el carril del Cliente, `Verificar disponibilidad` en el de la Aplicación y `Registrar entrega` en el del Empleado. Las flechas pueden cruzar de carril cuando cambia el responsable.

Si tienes dos maneras alternativas de recibir la documentación, en papel o en formato digital, representa la elección con una **decisión** y reúne ambas opciones con una **fusión** antes del paso común. Reserva la unión para esperar ramas que deben completarse juntas.

## Resumen del capítulo

- Modela las acciones con verbos y escribe las guardas en las salidas de las decisiones.
- La decisión selecciona un camino y la fusión reúne alternativas. Las barras abren y sincronizan ramas concurrentes.

## Actividades

1. Si la documentación ya está preparada pero el vehículo todavía no, ¿puede continuar la entrega? Indica el símbolo que lo expresa.
2. Modela la devolución con este enunciado. El empleado inspecciona el vehículo. Si hay daños, registra una incidencia. En ambos casos registra la devolución.
3. Asigna carriles a tres acciones del ejercicio anterior si la aplicación es la encargada de guardar la incidencia y la devolución.

??? success "Solución"
    1. La barra de unión espera a las dos ramas, de modo que la entrega queda pendiente.
    2. Inicio → Inspeccionar vehículo → decisión. La salida `[hay daños]` conduce a Registrar incidencia y `[sin daños]` va directamente a la fusión. La fusión da paso a Registrar devolución y después al final.
    3. `Inspeccionar vehículo` va en el carril Empleado. `Guardar incidencia` y `Guardar devolución` van en el carril Aplicación. Si quieres modelar también la introducción de datos, añade las acciones del empleado antes de cada guardado.
