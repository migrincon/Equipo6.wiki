# Funcionalidad 1 : Administrador de perfil de usuario

## Pruebas Manuales 
En estas pruebas se validan funcionalidades basicas del sistema buscando defectos de un usurio comun, o experto segun el tester, el pro es que si el tester es bueno puede encontrar defectos comunes que los desarrolladores olvidan, pero la contra es que consumen mucho tiempo y no siempre son replicables. 

### Escenario 1: Actualizar formulario
En esta prueba se va a actualizar manualmente los campos de texto para validar el funcionamiento de actualizar la informacion 

| Identificador de la prueba | Fecha (dd/mm/aaaa) | Autor/Tester | Funcionalidad | Requerimiento (Func., No func.) | Tipo de escenario (Positivo, Negativo, Mix) | Nombre del escenario | Enlace a video de la prueba | Errores encontrados (Id de las incidencias) |
|---------------------------|---------------------|--------------|---------------|----------------------------------|----------------------------------------|-----------------------|-----------------------------|------------------------------------------------|
| P01                       | 11/30/2023          | Miguel Parra | Actualizar formulario    | Funcional                        | Postitivo                         | Estado de prueba      |https://youtu.be/dWamku74YE4  |No encontrada                                         |


### Escenario 2: Revisar validaroes
En esta prueba se va a a revizar los validores de texto para confirmar su funcionamiento

| Identificador de la prueba | Fecha (dd/mm/aaaa) | Autor/Tester | Funcionalidad | Requerimiento (Func., No func.) | Tipo de escenario (Positivo, Negativo, Mix) | Nombre del escenario | Enlace a video de la prueba | Errores encontrados (Id de las incidencias) |
|---------------------------|---------------------|--------------|---------------|----------------------------------|----------------------------------------|-----------------------|-----------------------------|------------------------------------------------|
| P02                       | 11/30/2023          | Miguel Parra | Revisar validaroes    |No funcional                    | Negativo                        | Estado de prueba      |https://youtu.be/A1KAmThupZg  |Permite introducir numeros como nombre |

## Pruebas exploratorias
El link del repositorio es https://github.com/maparrat/monkeyWeb en el archivo feature1.cy.js

### Escenario 1: Datos aleatorios en el formulario

En esta prueba vamos a lanzar 10 monkeys que van a explorar la interzar del formulario desde la url : http://localhost:2368/ghost/#/settings/staff/miguel
y llenar los campos input y llenarlos de datos aleatorios.

### Escenario 2: Clicks aleatoerios en el formulario

En esta prueba vamos a lanzar 10 monkeys que van a explorar la interzar del formulario desde la url : http://localhost:2368/ghost/#/settings/staff/miguel
y haciendo click en datos aleatorios de la interfaz.


## Pruebas VRT
El link del repositorio es https://github.com/maparrat/monkeyWeb en el archivo feature1.cy.js

### Escenario 1: Cambiar contrasela

Estas tres pruebas están diseñadas para verificar la funcionalidad de modificar el campo de contraseña en la página de configuración de personal en Ghost. Aquí hay un resumen de cada una:

Prueba 1: Modificar el campo contraseña con un dato conocido
Contexto (GIVEN): Usuario ha iniciado sesión.
Acción (WHEN): El usuario visita la página de configuración de personal para el usuario 'miguel' y proporciona una contraseña conocida.
Resultado esperado (THEN): La contraseña debería cambiarse con éxito.
Prueba 2: Modificar el campo contraseña con datos aleatorios válidos
Contexto (GIVEN): Usuario ha iniciado sesión.
Acción (WHEN): El usuario visita la página de configuración de personal para el usuario 'miguel' y genera contraseñas aleatorias válidas utilizando Faker.
Resultado esperado (THEN): El sistema debería mostrar un mensaje indicando que las nuevas contraseñas no coinciden.
Prueba 3: Modificar el campo contraseña con datos aleatorios válidos (palabras)
Contexto (GIVEN): Usuario ha iniciado sesión.
Acción (WHEN): El usuario visita la página de configuración de personal para el usuario 'miguel' y genera palabras aleatorias válidas utilizando Faker.
Resultado esperado (THEN): El sistema debería mostrar un mensaje indicando que las nuevas contraseñas no coinciden.
En resumen, estas pruebas evalúan diferentes escenarios al intentar modificar la contraseña, incluyendo la modificación con una contraseña conocida y la validación de mensajes de error cuando se utilizan contraseñas aleatorias. Cada prueba se encarga de un caso específico para garantizar la robustez de la funcionalidad de cambio de contraseña.



### Escenario 2: Clicks aleatoerios en el formulario

Estas tres pruebas están diseñadas para verificar la funcionalidad de modificar el campo de "website" en la página de configuración de personal en Ghost. Aquí tienes un resumen de cada una:

Prueba 1: Modificar el campo "website" con un dato conocido
Contexto (GIVEN): El usuario ha iniciado sesión.
Acción (WHEN): Visitar la página de configuración de personal para el usuario 'miguel' y proporcionar un sitio web conocido.
Resultado esperado (THEN): El campo de "website" debería actualizarse con éxito.
Prueba 2: Modificar el campo "website" con datos aleatorios válidos
Contexto (GIVEN): El usuario ha iniciado sesión.
Acción (WHEN): Visitar la página de configuración de personal para el usuario 'miguel' y generar un sitio web aleatorio válido utilizando Faker.
Resultado esperado (THEN): El campo de "website" debería actualizarse con éxito.
Prueba 3: Modificar el campo "website" con datos aleatorios no válidos
Contexto (GIVEN): El usuario ha iniciado sesión.
Acción (WHEN): Visitar la página de configuración de personal para el usuario 'miguel' y generar palabras aleatorias no válidas utilizando Faker.
Resultado esperado (THEN): El sistema debería mostrar un mensaje indicando que el sitio web no es una URL válida.
Estas pruebas evalúan diferentes escenarios al intentar modificar el campo de "website", incluyendo casos con datos conocidos, aleatorios válidos y aleatorios no válidos. Cada prueba se encarga de un caso específico para garantizar la robustez de la funcionalidad de cambio de "website".

# Funcionalidad 2 : Gestionar post

## Pruebas Manuales 


### Escenario 1:                                       |


### Escenario 2: 


## Pruebas exploratorias
El link del repositorio es https://github.com/maparrat/monkeyWeb en el archivo feature2.cy.js

### Escenario 1: Datos aleatorios en el formulario

En esta prueba vamos a lanzar 10 monkeys que van a explorar la interzar del formulario desde la url : http://localhost:2368/ghost/#/posts
y entrar en links aleatorios.

### Escenario 2: Clicks aleatoerios en el formulario

En esta prueba vamos a lanzar 10 monkeys que van a explorar la interzar del formulario desde la url : http://localhost:2368/ghost/#/posts
y haciendo click en datos aleatorios de la interfaz.