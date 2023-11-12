# Lista de funcionalidades 

* Editor de Contenido en Tiempo Real: Ghost ofrece un editor de contenido en tiempo
real que permite a los usuarios ver cómo se verá su publicación mientras la están
escribiendo.

* Tema Personalizable: Los usuarios pueden elegir entre una variedad de temas
prediseñados o crear su propio tema personalizado para adaptar el aspecto de su sitio
web o blog según sus necesidades.

* Administración de usuarios: Ghost permite a los administradores del sitio web gestionar los usuarios y los roles que tienen acceso al sitio web. Los administradores pueden crear, editar y eliminar usuarios, así como asignarles diferentes roles y permisos según sus necesidades y responsabilidades. Los roles disponibles en Ghost son: Owner, Administrator, Editor, Author y Contributor.

# Casos de Prueba

## Caso de Prueba 1: Verificación del Editor de Contenido en Tiempo Real

**Objetivo:** Asegurarse de que el editor de contenido en tiempo real funcione correctamente y permita a los usuarios visualizar los cambios en tiempo real.

**Pasos:**
- Ingresar al sistema Ghost.
- Crear una nueva publicación.
- Utilizar el editor de contenido en tiempo real para agregar texto e imágenes.
- Verificar que los cambios realizados en el contenido se reflejen inmediatamente en la vista previa.

**Resultado Esperado:**
- Los cambios en el contenido deben reflejarse en tiempo real en la vista previa del editor.

---

## Caso de Prueba 2: Personalización de Temas Prediseñados

**Objetivo:** Confirmar que los usuarios pueden seleccionar y aplicar temas prediseñados de manera efectiva.

**Pasos:**
- Ingresar al panel de configuración del tema.
- Seleccionar un tema prediseñado de la lista.
- Guardar la selección del tema.
- Verificar que el sitio web o blog ahora refleje el nuevo tema seleccionado.

**Resultado Esperado:**
- El tema prediseñado seleccionado debe aplicarse correctamente al sitio web o blog.

---

## Caso de Prueba 3: Creación de Tema Personalizado

**Objetivo:** Asegurarse de que los usuarios puedan crear un tema personalizado de manera exitosa.

**Pasos:**
- Ingresar al panel de configuración del tema.
- Seleccionar la opción para crear un tema personalizado.
- Modificar colores, fuentes y otros elementos de diseño.
- Guardar el tema personalizado.
- Verificar que el sitio web o blog ahora refleje el nuevo tema personalizado.

**Resultado Esperado:**
- El tema personalizado creado por el usuario debe aplicarse correctamente al sitio web o blog.

---

## Caso de Prueba 4: Cambio Dinámico de Temas

**Objetivo:** Comprobar que los cambios en los temas se aplican de manera dinámica y sin afectar la disponibilidad del sitio web.

**Pasos:**
- Ingresar al panel de configuración del tema.
- Cambiar el tema actual a otro prediseñado o personalizado.
- Verificar que el cambio se aplique instantáneamente en el sitio web sin afectar su disponibilidad.

**Resultado Esperado:**
- Los cambios de temas deben aplicarse dinámicamente sin causar interrupciones en la accesibilidad del sitio web.

---

## Caso de Prueba 5: Validación de la Previsualización del Tema Personalizado

**Objetivo:** Confirmar que la previsualización del tema personalizado proporciona una representación precisa del aspecto final del sitio web.

**Pasos:**
- Ingresar al panel de configuración del tema.
- Seleccionar la opción de previsualización para el tema personalizado.
- Realizar cambios en el diseño y contenido dentro de la previsualización.
- Verificar que los cambios realizados en la previsualización coincidan con la apariencia final del sitio web.

**Resultado Esperado:**
- Los cambios realizados en la previsualización deben reflejar de manera precisa la apariencia final del sitio web después de aplicar el tema personalizado.

## Escenario de Prueba 6: SE06 - Creación de un nuevo usuario de forma manual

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

## Escenario de Prueba 8: SE08 - Creación de varios usuarios de forma manual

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

## Escenario de Prueba 9: SE09 - Eliminar un usuario de forma manual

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
