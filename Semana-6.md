# Lista de funcionalidades 

* Gestionar posts: Ghost permite gestionar los posts de los usuarios.

* Gestionar páginas: Ghost permite gestionar las páginas de los usuarios.

* Administración de usuarios: Ghost permite a los administradores del sitio web gestionar los usuarios y los roles que tienen acceso al sitio web. Los administradores pueden crear, editar y eliminar usuarios, así como asignarles diferentes roles y permisos según sus necesidades y responsabilidades. Los roles disponibles en Ghost son: Owner, Administrator, Editor, Author y Contributor.

# Escenario de Prueba

## Escenario de Prueba 1: SE01 – Crear post

**Objetivo:** Validar que el usuario pueda ingresar, registrar un post y publicarlo.

**Pasos:**
- Ingresar a la plataforma Ghost con un usuario
- Ingresar a la opción de posts.
- Seleccionar New Post
- Ingresar el título del post
- Ingresar el cuerpo del post
- Confirmar creación y publicación


**Resultado Esperado:**
- En las entradas de post se visualiza el nuevo post ingresado.

---

## Escenario de Prueba 2: SE02 – Crear varios posts

**Objetivo:** Validar que el usuario pueda ingresar, registrar más de un post y publicarlos.

**Pasos:**
- Ingresar a la plataforma Ghost con un usuario
- Ingresar a la opción de posts.
- Seleccionar New Post
- Ingresar el título del primer post
- Ingresar el cuerpo del primer post
- Confirmar creación y publicación
- Ingresar a la opción de posts.
- Seleccionar New Post
- Ingresar el título del segundo post
- Ingresar el cuerpo del segundo post
- Confirmar creación y publicación


**Resultado Esperado:**
- En las entradas de post se visualizan los posts ingresados.

---

## Escenario de Prueba 3: SE03 – Eliminar post

**Objetivo:** Validar que el usuario pueda ingresar, seleccionar un post y eliminarlo.

**Pasos:**
- Ingresar a la plataforma Ghost con un usuario
- Ingresar a la opción de posts.
- Seleccionar el post a eliminar.
- Confirmar la eliminación.

**Resultado Esperado:**
- En las entradas de post no se visualiza el post eliminado

---

## Escenario de Prueba 4: SE04 – Eliminar varios posts

**Objetivo:** Validar que el usuario pueda ingresar, seleccionar más de un post y eliminarlos.

**Pasos:**
- Ingresar a la plataforma Ghost con un usuario
- Ingresar a la opción de posts.
- Seleccionar el primer post a eliminar.
- Confirmar la eliminación.
- Seleccionar el segundo post a eliminar.
- Confirmar la eliminación.


**Resultado Esperado:**
- En las entradas de post no se visualiza los posts eliminados.

---

## Escenario de Prueba 5: SE05 – Editar un post

**Objetivo:** Validar que el usuario pueda ingresar, seleccionar un post y editarlo.

**Pasos:**
- Ingresar a la plataforma Ghost con un usuario
- Ingresar a la opción de posts.
- Seleccionar el post a editar.
- Edita el post.
- Confirmar los cambios y los publica.


**Resultado Esperado:**
- En las entradas de post se visualiza el post actualizado.

## Escenario de Prueba 6: SE06 - Creación de un nuevo usuario

**Objetivo:** Validar que el administrador del sitio pueda ingresar al maestro de usuarios, y crear un usuario de forma manual.

**Pasos:**
- Ingresar a la plataforma Ghost con un usuario administrador.
- Ingresar a la opción de miembros.
- Seleccionar la opción de nuevo miembro.
- Ingresar los datos básicos del usuario (nombre y correo)
- Guardar la información del miembro

**Resultado Esperado:**
- El nuevo usuario se despliega en el listado de miembros del sitio.

[Video SE06](https://youtu.be/V1Ce90CSKhg )

## Escenario de Prueba 7: SE07 - Creación de un usuario existente

**Objetivo:** Validar que el administrador del sitio pueda ingresar al maestro de usuarios, y el sistema no le permita ingresar un usuario existente.

**Pasos:**
- Ingresar a la plataforma Ghost con un usuario administrador.
- Ingresar a la opción de miembros.
- Seleccionar la opción de nuevo miembro.
- Ingresar los datos básicos del usuario (nombre y correo)
- Guardar la información del miembro

**Resultado Esperado:**
- El nuevo usuario no es creado en la plataforma y por lo tanto el listado de miembros se mantiene igual.

[Video SE07](https://youtu.be/7X8zftK-GfY )

## Escenario de Prueba 8: SE08 - Creación de varios usuarios

**Objetivo:** Validar que el administrador del sitio pueda ingresar al maestro de usuarios, y crear varios usuarios.

**Pasos:**
- Ingresar a la plataforma Ghost con un usuario administrador.
- Ingresar a la opción de miembros.
- Seleccionar la opción de nuevo miembro.
- Ingresar los datos básicos del primer usuario (nombre y correo)
- Guardar la información del miembro
- Ingresar los datos básicos del segundo usuario (nombre y correo)
- Guardar la información del miembro
- Ingresar los datos básicos del tercer usuario (nombre y correo)
- Guardar la información del miembro

**Resultado Esperado:**
- Los nuevos usuarios se despliegan en el listado de miembros del sitio.

[Video SE08](https://youtu.be/-KKUIBo2hZM)

## Escenario de Prueba 9: SE09 - Eliminar un usuario

**Objetivo:** Validar que el administrador del sitio pueda ingresar al maestro de usuarios, y eliminar un usuario.

**Pasos:**
- Ingresar a la plataforma Ghost con un usuario administrador.
- Ingresar a la opción de miembros.
- Seleccionar el miembro a eliminar.
- Selecciónar los ajustes del miembro
- Seleccionar la opción de eliminar
- Confirmar la eliminación del miembro
- Ingresar al listado de miemrbos

**Resultado Esperado:**
- El listado de miembros no muestra el usuario previamente eliminado

[Video SE09](https://youtu.be/YNPC-c6EtMU)

## Escenario de Prueba 10: SE10 - Eliminar varios usuarios

**Objetivo:** Validar que el administrador del sitio pueda ingresar al maestro de usuarios, y elimine varios usuarios.

**Pasos:**
- Ingresar a la plataforma Ghost con un usuario administrador.
- Ingresar a la opción de miembros.
- Seleccionar el primer miembro a eliminar.
- Selecciónar los ajustes del miembro
- Seleccionar la opción de eliminar
- Confirmar la eliminación del miembro
- Seleccionar el segundo miembro a eliminar.
- Selecciónar los ajustes del miembro
- Seleccionar la opción de eliminar
- Confirmar la eliminación del miembro
- Ingresar al listado de miemrbos

**Resultado Esperado:**
- El listado de miembros no muestra los usuarios previamente eliminados

## Escenario de Prueba 11: SE11 – Crear page

**Objetivo:** Validar que el usuario pueda ingresar, registrar una página y publicarla.

**Pasos:**
- Ingresar a la plataforma Ghost con un usuario
- Ingresar a la opción de pages.
- Seleccionar New Page
- Ingresar el título de la página
- Ingresar el cuerpo de la página
- Confirmar creación y publicación


**Resultado Esperado:**
- En las entradas de las páginas se visualiza la nueva página ingresado

## Escenario de Prueba 12: SE12 – Crear varias pages

**Objetivo:** Validar que el usuario pueda ingresar, registrar más de una página y publicarlas.

**Pasos:**
- Ingresar a la plataforma Ghost con un usuario
- Ingresar a la opción de pages.
- Seleccionar New Page
- Ingresar el título de la primera página
- Ingresar el cuerpo de la segunda página
- Confirmar creación y publicación
- Ingresar a la opción de pages.
- Seleccionar New Page
- Ingresar el título de la segunda página
- Ingresar el cuerpo de la segunda página
- Confirmar creación y publicación



**Resultado Esperado:**
- En la lista de páginas se visualizan las nuevas páginas ingresadas

## Escenario de Prueba 13: SE13 – Eliminar page

**Objetivo:** Validar que el usuario pueda ingresar, seleccionar una página y eliminarla.

**Pasos:**
- Ingresar a la plataforma Ghost con un usuario
- Ingresar a la opción de pages.
- Seleccionar la página a eliminar.
- Confirmar la eliminación.


**Resultado Esperado:**
- En el listado de páginas no se visualiza la página eliminada

## Escenario de Prueba 14: SE14 – Eliminar varios posts

**Objetivo:** Validar que el usuario pueda ingresar, seleccionar más de una página y eliminarlas.

**Pasos:**
- Ingresar a la plataforma Ghost con un usuario
- Ingresar a la opción de pages.
- Seleccionar la primera página a eliminar.
- Confirmar la eliminación.
- Seleccionar la segunda página a eliminar.
- Confirmar la eliminación.



**Resultado Esperado:**
- En el listado de páginas no aparecen las páginas eliminadas.

## Escenario de Prueba 15: SE15 – Editar page

**Objetivo:** Validar que el usuario pueda ingresar, seleccionar una page y editarla.

**Pasos:**
- Ingresar a la plataforma Ghost con un usuario
- Ingresar a la opción de pages.
- Seleccionar la página a editar.
- Edita la página.
- Confirmar los cambios y publicarlos.
- En el listado de páginas se visualiza la página editada.



**Resultado Esperado:**
- En el listado de páginas no aparecen las páginas eliminadas.

# Pros y Contras de Usar Kraken

## Ventajas

1. **Código Abierto:**
   - *Pro:* Kraken es una herramienta de código abierto, lo que permite a los usuarios inspeccionar, modificar y contribuir al código fuente.

2. **Pruebas Automatizadas E2E:**
   - *Pro:* Facilita las pruebas automatizadas de extremo a extremo, asegurando una validación exhaustiva de escenarios de comunicación entre usuarios.

3. **Pruebas en Caja Negra:**
   - *Pro:* Funciona en caja negra, no requiere acceso al código fuente, haciéndolo versátil para aplicaciones sin código fuente disponible.

4. **Compatibilidad con APK:**
   - *Pro:* Trabaja con el formato de archivo APK, permitiendo pruebas sin acceso al código fuente, útil para aplicaciones compiladas.

5. **Señalización para Comunicación:**



# Pros y Contras de Usar Puppeteer

## Ventajas

1. **Automatización de Navegadores:**
   - *Pro:* Puppeteer permite la automatización completa de navegadores web, lo que es útil para tareas como la toma de capturas de pantalla, la generación de PDF, y la manipulación de contenido web.

2. **Interfaz de Usuario Basada en DevTools:**
   - *Pro:* Utiliza una interfaz basada en las herramientas de desarrollo (DevTools) de Chrome, lo que facilita la familiarización para aquellos que ya están acostumbrados a trabajar con estas herramientas.

3. **Pruebas E2E Simples:**
   - *Pro:* Facilita las pruebas de extremo a extremo (E2E) mediante la automatización de acciones del usuario, permitiendo verificar la funcionalidad de una aplicación desde el punto de vista del usuario final.

4. **Capturas de Pantalla y PDF:**
   - *Pro:* Puppeteer simplifica la toma de capturas de pantalla y la generación de archivos PDF desde páginas web, lo que puede ser valioso para informes y pruebas visuales.

5. **Control Fino sobre el Navegador:**
   - *Pro:* Proporciona un control detallado sobre el navegador, permitiendo la manipulación de cookies, la navegación por páginas, y la ejecución de scripts en el contexto de la página.

## Desventajas

1. **Limitado a Chrome y Chromium:**
   - *Con:* Puppeteer está diseñado específicamente para Chrome y Chromium, lo que podría limitar su utilidad si se requiere compatibilidad con otros navegadores.

2. **Requiere Conocimientos en JavaScript/Node.js:**
   - *Con:* Utilizar Puppeteer eficientemente requiere conocimientos en JavaScript y Node.js, lo que podría ser un inconveniente para equipos que no estén familiarizados con estas tecnologías.

3. **Complejidad en Configuración de Proxies:**
   - *Con:* Configurar proxies y trabajar con situaciones de red complejas podría ser más desafiante en comparación con herramientas específicas de prueba de red.

4. **Sin Funcionalidades de Grabación y Reproducción:**
   - *Con:* Puppeteer no ofrece funcionalidades de grabación y reproducción automáticas, lo que puede ser una desventaja en comparación con algunas herramientas que proporcionan esta capacidad.

5. **Necesidad de Mantenerse al Día con Actualizaciones:**
   - *Con:* Dado que Puppeteer depende de la compatibilidad con las versiones de Chrome y Chromium, puede ser necesario mantenerse al día con las actualizaciones para garantizar su funcionamiento óptimo.

En resumen, Puppeteer ofrece ventajas significativas en la automatización de navegadores, pero su limitación a Chrome y Chromium y la necesidad de conocimientos específicos en JavaScript y Node.js deben considerarse al decidir su adopción.

   - *Pro:* Utiliza señalización y un protocolo basado en archivos para coordinar la comunicación entre dispositivos de manera eficiente.

## Desventajas

1. **Soporte Limitado de Plataforma:**
   - *Con:* Puede tener limitaciones en términos de versiones de Android o tipos de dispositivos admitidos, dependiendo del desarrollo y la comunidad.

2. **Curva de Aprendizaje:**
   - *Con:* La adopción puede requerir tiempo de aprendizaje para el equipo de pruebas; la capacitación y documentación pueden ser necesarias.

3. **Dependencia de un Protocolo Basado en Archivos:**
   - *Con:* El protocolo basado en archivos puede tener limitaciones de rendimiento o escalabilidad en escenarios de prueba complejos.

4. **Comunidad y Documentación:**
   - *Con:* La efectividad depende de la comunidad y la documentación disponibles; la falta de estas puede dificultar la solución de problemas o la ampliación.

5. **Desafíos de Integración:**
   - *Con:* La integración con otras herramientas puede requerir esfuerzos adicionales dependiendo de la compatibilidad.

En resumen, aunque Kraken ofrece ventajas como la flexibilidad de código abierto y pruebas automatizadas E2E, los usuarios deben considerar desafíos como la curva de aprendizaje y el soporte de la plataforma al integrarlo en sus flujos de trabajo de prueba. Mantenerse involucrado en la comunidad de código abierto y verificar regularmente las actualizaciones puede ayudar a abordar algunos de estos desafíos con el tiempo.