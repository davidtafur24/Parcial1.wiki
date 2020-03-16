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

* E2E: Para las pruebas E2E se recorrió la aplicación, teniendo en cuenta sus funcionalidades principales. Entre estas se visitaron las pestañas de bandeja, actividades para el día, actividades para los próximos 7 días, etiquetas, filtros, 
 rendimiento y ajustes. Debido a que el presupuesto de horas hombre son limitadas no se entró en detalle en ninguna de las funcionalidades en esta prueba. La evaluación de las funcionalidades se reservo para las pruebas BDT. El desarrollo de estas pruebas se hizo utilizando las herramientas:

  * Cypress
  * Puppeteer (Headful y headless)
  * Playwright* (Headful y Headless)

* Con el fin de verificar el funcionamiento de la aplicación, no solo en diferentes dispositivos pero en diferentes browsers, Playwright se despliega en Mozilla Firefox.

* BDT: Las pruebas BDT se enfocaron en evaluar las funcionalidades principales de la aplicación. Desde el ingreso hasta la creación de tareas y proyectos, este tipo de pruebas analizó el uso de diferentes partes de la aplicación. En total se evaluaron 8 funcionalidades de la aplicación utilizando la herramienta "Cucumber". 