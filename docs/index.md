# UML · Diagramas de clases y de comportamiento

## Modelar antes de programar

Bienvenido a un curso de **modelado con UML** para estudiantes de desarrollo de software. UML (*Unified Modeling Language*) es el lenguaje gráfico con el que los equipos de desarrollo **dibujan, entienden y comunican** el diseño de un sistema antes (y mientras) lo programan.

Es la continuación natural del curso de [**Programación Orientada a Objetos**](https://rlrprofe.github.io/poo/): allí aprendiste qué son las clases, los objetos y las relaciones entre ellos; aquí aprenderás a **dibujarlos** y a dibujar también **cómo se comporta** un sistema.

!!! info "Cómo utilizar el curso"
    Sigue los capítulos en orden. Todos los ejemplos giran en torno a la misma **empresa de alquiler de vehículos** (`Coche`, `Vehiculo`, `Alquiler`…) que construimos en el curso de POO, de modo que los diagramas se corresponden con código que ya conoces. Al final de cada capítulo hay actividades con su solución desplegable; intenta resolverlas antes de mirarla.

## Recorrido de aprendizaje

### Parte I · Fundamentos de UML

1. **Introducción a UML**: qué es, para qué sirve, qué tipos de diagramas existen y dónde encaja en el desarrollo.
2. **Herramientas CASE**: qué son y cómo empezar con draw.io y con PlantUML en Visual Studio Code.

### Parte II · Diagramas de clases

3. **Clases y objetos en UML**: atributos, métodos, visibilidad e instanciación.
4. **Atributos, operaciones y tipos en detalle**: multiplicidad, atributos derivados, enumeraciones, restricciones y cohesión.
5. **Asociaciones**: nombre, roles, multiplicidad, navegabilidad, clases de asociación y diagrama de objetos con enlaces.
6. **Agregación, composición y dependencia**: relaciones todo-parte y de uso.
7. [**Herencia, clases abstractas e interfaces**](capitulos/07-herencia-clases-abstractas-interfaces.md). Generalización, realización y polimorfismo.
8. **Paquetes y organización del modelo** *(en preparación)*.
9. **Del enunciado al diagrama** *(en preparación)*: un método para modelar y para interpretar diagramas.
10. **Ingeniería directa e inversa** *(en preparación)*: de diagrama a código y de código a diagrama.

### Parte III · Diagramas de comportamiento

11. [**Panorama de los diagramas de comportamiento**](capitulos/11-panorama-comportamiento.md). Cómo elegir el diagrama según la pregunta.
12. [**Casos de uso**](capitulos/12-casos-de-uso.md). Actores, objetivos y alcance del sistema.
13. [**Diagramas de interacción**](capitulos/13-interaccion.md). Secuencia y comunicación (antes colaboración).
14. [**Diagramas de actividades**](capitulos/14-actividades.md). Flujos, decisiones, carriles y concurrencia.
15. [**Diagramas de estados**](capitulos/15-estados.md). Ciclo de vida y transiciones de un alquiler.

### Parte IV · Puesta en práctica

16. **Caso práctico integrado** *(en preparación)*: del requisito a todos los diagramas.

[:material-book-open-page-variant: Comenzar el curso](capitulos/01-introduccion.md){ .md-button .md-button--primary }

[:material-source-branch: Curso previo: POO](https://rlrprofe.github.io/poo/){ .md-button }

!!! tip "Los diagramas también son código"
    Muchos diagramas de este curso están escritos como texto, con **Mermaid** y con **PlantUML**. Es una forma de dibujar UML que se guarda en Git, se revisa y se versiona como cualquier otro archivo.
