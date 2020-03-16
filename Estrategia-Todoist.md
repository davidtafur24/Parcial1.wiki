# Introducción

La estrategia de pruebas para la aplicación web Todoist se hizo en base a un caso de estudio específico donde se fijan las siguientes condiciones:



# Objetivos

- Generar un suite de pruebas que sirvan para hacer un proceso de regresión.

# Presupuesto

El presupuesto definido para las pruebas dedicadas a la aplicacion Todoist fue de: 

- 8 horas hombre
- Horas máquina a discreción de la persona encargada de las pruebas


# Pruebas (Nivel y Tipo)

Las pruebas realizadas para la página web fueron seleccionadas teniendo en cuenta el objetivo principal: Generar un suite de pruebas para un eventual proceso de regresión. 

Debido a que la página web no permite visitar versiones anteriores, se desarrollaron pruebas que, independiente de la versión, deberían cumplir funcionalidades claves del la aplicación. Ya que los cambios pueden ser significativos en términos del GUI, Random testing no fue considerado. Además su aplicación en procesos de regresión no ha sido especificado en el curso.

Según estas consideraciones el tipo de pruebas implementados fueron:

- E2E testing
- BDT testing

