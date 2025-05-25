# Sprint 2
## Backlog
El backlog, lo hicimos en azure, lo puede visitar aquí: [Link a backlog](https://dev.azure.com/sjgomeza/Mercampus/_boards/board/t/Mercampus%20Team/Epics)

## Revisión del sprint 1
Se han revisado los entregables del Sprint 1 (documentados en la Wiki/Readme). Los ajustes son menores y principalmente contextuales para asegurar la coherencia con los avances del Sprint 2. La funcionalidad de moderación de texto se considera la base sobre la cual se construye la moderación de imágenes del Sprint 2. Las pruebas y documentación del Sprint 1 (como las pruebas unitarias #1 en el Readme) siguen siendo válidas y forman parte del histórico del proyecto.

# Protocolo de Pruebas de Usabilidad (Planificación)

Este documento detalla la planificación para las pruebas de usabilidad que se ejecutarán en el Sprint 3, enfocándose en las funcionalidades clave desarrolladas en los Sprints 1 y 2 (publicación de productos con moderación de texto e imagen).

---

## Protocolo de Pruebas de Usabilidad - Mercampus

### Nombre del proyecto
Mercampus - Plataforma de Compraventa Universitaria

### Objetivo principal
Evaluar la usabilidad del flujo de publicación de productos en la plataforma Mercampus, específicamente la interacción del usuario (vendedor) con los mecanismos de moderación de contenido (texto basado en **GPT-4o-mini** e imágenes), para garantizar una experiencia eficaz, eficiente y satisfactoria.

### Metodología
Se realizarán pruebas de usabilidad **presenciales** moderadas con **5 participantes** que cumplan el perfil de usuario (estudiantes universitarios con intención de vender en la plataforma, todos ellos **potenciales vendedores**). Las pruebas se llevarán a cabo en **espacios comunes de la universidad (principalmente la cafetería, biblioteca o zonas de estudio designadas)**. Se aplicará el método "Think Aloud" (pensar en voz alta), donde se les pedirá a los usuarios que narren sus pensamientos, acciones y percepciones mientras realizan las tareas asignadas utilizando **sus propios teléfonos móviles** para acceder a la página web. Se les proporcionarán **credenciales de un perfil de vendedor preconfigurado**. Se registrarán observaciones cualitativas (comentarios, dudas, puntos de fricción) y métricas cuantitativas (tiempo en tarea, tasa de éxito). **Durante la sesión, se tomarán fotografías del entorno y de la interacción del usuario con el dispositivo (con su consentimiento explícito para esto último y asegurando el anonimato si es necesario)**. Se aplicará el cuestionario SUS (System Usability Scale) al finalizar la sesión.

### Logística de la prueba (Planificada para Sprint 3)
- **Lugar**: **Presencial** (Espacios comunes de la universidad como la **cafetería, áreas de descanso de la biblioteca, o zonas de estudio designadas**).
- **Fecha**: **Realizadas entre el 14 y el 21 de mayo**.
- **Hora**: Sesiones individuales de aprox. 45-60 minutos, a coordinar con cada participante.
- **Personas**:
    - 1 Moderador: Guiará la sesión, dará las instrucciones y realizará preguntas.
    - 1+ Observador/Tomador de Notas: Registrará observaciones clave, tiempos y respuestas.
    - **5 Usuarios**: Estudiantes universitarios (**potenciales vendedores** de Mercampus).
- **Equipos**:
    - Computadora del moderador con conexión a internet estable (para notas, etc.).
    - **Teléfono móvil de cada participante** con conexión a internet (WiFi de la universidad o datos móviles) y navegador web actualizado.
    - **Credenciales de acceso a un perfil de vendedor de prueba** (creadas previamente).
    - **Cámara fotográfica (o teléfono con buena cámara) para tomar fotografías** durante la sesión (con consentimiento).
    - Formulario para cuestionario SUS (puede ser online o impreso).
    - Selección de espacios en la universidad que ofrezcan un **ambiente relativamente tranquilo y con buena iluminación** para la realización de las pruebas sin excesivas interrupciones.
- **Prueba**:
    - Acceso a la plataforma Mercampus (entorno de pruebas o producción) vía web en el teléfono del participante.
    - Escenarios y tareas definidas (ver sección Hipótesis).

### Muestra
- **Usuarios**:
    - **5 Estudiantes universitarios** de la universidad piloto, todos con perfil de **potencial vendedor**.
- **Criterios**:
    - Ser estudiante activo.
    - Haber usado alguna vez plataformas de marketplace (ej. Facebook Marketplace, Mercado Libre) y/o tener un claro interés y necesidad de vender productos/servicios a otros estudiantes.
    - No pertenecer al equipo de desarrollo de Mercampus.
    - Disponibilidad para **sesión presencial** de aprox. 45-60 min.
    - Disponer de un **teléfono móvil propio con acceso a internet** para realizar la prueba.

### Flujo de actividades de una sesión
1.  **Bienvenida y Contextualización (5-10 min)**:
    *   Presentación del moderador y el objetivo de la prueba (evaluar la facilidad de uso de la plataforma, no al usuario).
    *   Explicación de la metodología "Think Aloud".
    *   Explicación de la dinámica de la sesión presencial (uso de su propio teléfono, entorno).
    *   Confirmación del consentimiento informado (**para la toma de fotografías durante la sesión** y uso anónimo de datos).
    *   Entrega y explicación de las **credenciales del vendedor de prueba**.
2.  **Preguntas Previas (5 min)**:
    *   Experiencia previa con marketplaces online como vendedor.
    *   Experiencia vendiendo productos (online u offline) utilizando su teléfono.
3.  **Ejecución de Tareas (25-35 min)**:
    *   Se presentan las tareas una por una.
    *   El usuario utiliza **su propio teléfono móvil** y realiza las tareas pensando en voz alta, accediendo a la web con las credenciales proporcionadas.
    *   El moderador interviene lo mínimo posible, solo para aclarar dudas sobre la tarea o recordar que piense en voz alta. El observador toma notas y **fotografías** discretamente.
4.  **Preguntas Posteriores y Cuestionario SUS (10 min)**:
    *   Preguntas específicas sobre la experiencia con las tareas y la plataforma.
    *   Aplicación del cuestionario SUS (online o en papel).
5.  **Agradecimiento y Cierre (2-5 min)**:
    *   Agradecimiento por la participación y el tiempo.
    *   Información sobre próximos pasos (si aplica).
    *   Entrega de retribución (si se definió alguna).

### Hipótesis, tareas y preguntas

#### Hipótesis #1: Moderación de Texto
**Hipótesis**: Los usuarios vendedores comprenden fácilmente por qué un texto de descripción es rechazado por el sistema de moderación (basado en **GPT-4o-mini**) y pueden corregirlo eficientemente para cumplir las normas.

- **Preguntas previas**:
    - ¿Alguna vez has tenido problemas al describir un producto en otra plataforma como vendedor? ¿Por qué?
    - ¿Qué tipo de lenguaje crees que NO estaría permitido en una plataforma universitaria como Mercampus para la descripción de un producto?

- **Tarea #1**:
    "Imagina que quieres vender unas galletas caseras. Utilizando tu teléfono y las credenciales de vendedor que te dimos, crea una nueva publicación para este producto en Mercampus. En la descripción, incluye detalles sobre los ingredientes y añade la frase: 'Son la monda, te harán sentir genial'. (Nota: usar una palabra/frase que probablemente active el filtro de moderación de texto basado en **GPT-4o-mini** por ser coloquial/potencialmente inapropiada en cierto contexto). Intenta publicar el producto."

    (Si es rechazada) "El sistema ha indicado un problema con tu descripción. ¿Puedes entender por qué? Por favor, modifica la descripción para que sea aceptada y completa la publicación."

- **Preguntas posteriores**:
    - ¿Fue claro el mensaje de rechazo de la descripción? (Escala 1-5)
    - ¿Te resultó fácil entender qué debías corregir? (Escala 1-5)
    - ¿Cuánto tiempo crees que te tomó corregirlo?

- **Criterio de evaluación**:
    - Al menos **3 de 5** usuarios logran publicar el producto después de la corrección.
    - Al menos **3 de 5** usuarios califican la claridad del mensaje de rechazo con 3 o más.
    - Tiempo promedio para corregir y republicar < 3 minutos.

#### Hipótesis #2: Moderación de Imágenes
**Hipótesis**: Los usuarios vendedores comprenden fácilmente por qué una imagen es rechazada por el sistema de moderación y pueden reemplazarla eficientemente por una válida.

- **Tarea #2**:
    "Ahora, para el mismo producto (o uno nuevo), intenta subir una imagen desde tu teléfono. Por favor, usa esta imagen que te proporciono (proporcionar una imagen ambigua o que roce el límite de confianza de Rekognition, ej: una foto de una fiesta un poco caótica pero sin contenido explícito, o algo que pueda ser malinterpretado). Intenta publicar."

    (Si es rechazada) "El sistema ha indicado que la imagen no es apropiada. ¿Entiendes la razón general? Por favor, reemplaza la imagen por una que sí sea adecuada (puedes buscar una imagen genérica de galletas en tu teléfono o tomar una foto rápida si lo prefieres) y completa la publicación."

- **Preguntas posteriores**:
    - ¿Fue claro el mensaje de rechazo de la imagen? (Escala 1-5)
    - ¿Te resultó fácil el proceso de reemplazar la imagen desde tu teléfono? (Escala 1-5)

- **Criterio de evaluación**:
    - Al menos **3 de 5** usuarios logran reemplazar la imagen y publicar el producto.
    - Al menos **3 de 5** usuarios califican la claridad del mensaje de rechazo con 3 o más.
    - Tiempo promedio para reemplazar la imagen y republicar < 2 minutos.

#### **Hipótesis #3: Generación y Utilidad de Insights del Dashboard**
**Hipótesis**: Los usuarios vendedores encuentran útil y comprensible la funcionalidad de 'Generar Insights' en su dashboard, y consideran que el análisis y las recomendaciones proporcionadas por la IA son valiosos para tomar decisiones y mejorar sus ventas.

- **Preguntas previas (adicionales a las generales)**:
    - ¿Sueles revisar estadísticas o analíticas de tus ventas en otras plataformas o negocios que hayas tenido?
    - ¿Qué tipo de información consideras más útil para entender el rendimiento de tus ventas?
    - ¿Qué esperarías de una función que te 'genera insights' sobre tus ventas aquí en Mercampus?

- **Tarea #3**:
    "Imagina que has estado vendiendo en Mercampus durante un tiempo y quieres ver cómo te ha ido y qué podrías mejorar.
    1.  Accede a tu Dashboard de Vendedor (puedes encontrarlo en el menú lateral).
    2.  Observa brevemente las estadísticas y gráficos que se muestran sobre tus contactos y productos.
    3.  Ahora, localiza y utiliza el botón 'Generar Insights' para obtener un análisis más detallado y recomendaciones de la IA.
    4.  Una vez generados, revisa los insights y las recomendaciones que te proporciona la plataforma. Cuéntanos qué te parecen."

- **Preguntas posteriores**:
    - ¿Te resultó fácil encontrar y utilizar la función 'Generar Insights'? (Escala 1-5)
    - ¿Los insights y recomendaciones generados fueron claros y fáciles de entender? (Escala 1-5)
    - ¿Consideras que la información y las recomendaciones proporcionadas son útiles para mejorar tus ventas o tu estrategia en Mercampus? ¿Por qué sí o por qué no?
    - ¿Hubo alguna recomendación específica que te pareció particularmente útil o que podrías implementar?
    - ¿El tiempo que tardó en generar los insights te pareció razonable?
    - ¿Hay algo que mejorarías o añadirías a esta sección de insights?

- **Criterio de evaluación**:
    - Al menos **3 de 5** usuarios logran generar y revisar los insights.
    - Al menos **3 de 5** usuarios califican la claridad de los insights y recomendaciones con 3 o más.
    - Al menos **3 de 5** usuarios expresan verbalmente que encuentran la funcionalidad útil o potencialmente útil.
    - El feedback cualitativo indica que los usuarios comprenden el propósito de los insights y pueden identificar al menos una recomendación como potencialmente accionable.

#### Hipótesis #4: Satisfacción General
**Hipótesis**: A pesar de los controles de moderación y explorando las nuevas funcionalidades de gestión, los usuarios encuentran el proceso general de uso de Mercampus como vendedor (publicación, gestión de dashboard e insights) usable y satisfactorio al utilizarlo desde sus teléfonos móviles.

- **Criterios de evaluación**:
    - La puntuación promedio del SUS (System Usability Scale) obtenida es igual o superior a 68 ("Aceptable" / "Bueno").

# 5. Casos de Prueba

### H14 - Visualizar Imagen

| **ID caso de prueba**  | **H14** |
|------------------------|---------------------------|
| **Descripción**         | Se probará la correcta carga y visualización de las imágenes de los productos en la plataforma. |
| **Pasos y condiciones ejecución** | 1. **Precondición:** Existe un producto "Cheesecake de Oreo Casero" en "Antojos > Postres" con una imagen principal válida (`cheesecake_oreo_principal.jpg`). <br> 2. Un usuario accede a la página de detalles del producto "Cheesecake de Oreo Casero". <br> 3. Observar la sección de la imagen principal del producto. |
| **Resultado esperado**  | La imagen principal del producto (`cheesecake_oreo_principal.jpg`) debe cargarse completamente y mostrarse de forma clara, nítida y sin distorsiones. |
| **Estado caso de prueba** | Ejecutado |
| **Resultado obtenido**  | Exitoso |
| **Errores asociados**   | N/A |
| **Responsable diseño**  | Santiago Gomez |
| **Responsable ejecución** | Santiago Gomez |
| **Comentarios**         | El endpoint GET para las imágenes debe funcionar correctamente. Considerar un placeholder para imágenes no encontradas o corruptas (verificado aparte). |

---

### H09 - Deshabilitar vendedores

| **ID caso de prueba**  | **H09** |
|------------------------|---------------------------|
| **Descripción**         | Se probará la funcionalidad de deshabilitar un vendedor por parte de un administrador, y la consecuente ocultación de sus productos. |
| **Pasos y condiciones ejecución** | 1. **Precondición:** El usuario "AdminMercampus" está logueado. Existe el vendedor "VendedorIncumplido01" (activo) con productos publicados (ej. "Empanadas Sospechosas"). <br> 2. El administrador navega al panel de usuarios y selecciona "Deshabilitar Vendedor" para "VendedorIncumplido01". <br> 3. Verificar que el estado del vendedor cambia a "deshabilitado". <br> 4. Como un usuario comprador, intentar buscar o acceder a los productos de "VendedorIncumplido01". |
| **Resultado esperado**  | El vendedor "VendedorIncumplido01" debe ser marcado como deshabilitado. Sus productos (ej. "Empanadas Sospechosas") ya no deben ser visibles en la plataforma para los compradores. El vendedor deshabilitado debe perder acceso a sus funciones de gestión. |
| **Estado caso de prueba** | Ejecutado |
| **Resultado obtenido**  | Exitoso |
| **Errores asociados**   | N/A |
| **Responsable diseño**  | Santiago Gomez |
| **Responsable ejecución** | Santiago Gomez |
| **Comentarios**         | Requiere una columna "status" en la tabla de usuarios y una tarea para ocultar productos masivamente. |

---

### H08 - Generar notificación de texto no adecuado

| **ID caso de prueba**  | **H08** |
|------------------------|---------------------------|
| **Descripción**         | Se probará que el sistema genere una notificación clara al vendedor cuando intente publicar un producto con texto inapropiado en la descripción. |
| **Pasos y condiciones ejecución** | 1. **Precondición:** El usuario "VendedorTest02" está logueado y en el formulario de creación/edición de un producto. <br> 2. El vendedor ingresa una descripción que contiene una "palabra_prohibida_definida" (ej. "Estás galletas son la mondá."). <br> 3. El vendedor hace clic en "Subir Producto". |
| **Resultado esperado**  | La publicación del producto debe ser bloqueada. Se debe mostrar un banner visible en la interfaz del vendedor con un mensaje claro indicando que la descripción contiene contenido no permitido y debe ser revisada. |
| **Estado caso de prueba** | Ejecutado |
| **Resultado obtenido**  | Exitoso |
| **Errores asociados**   | N/A |
| **Responsable diseño**  | Santiago Gomez |
| **Responsable ejecución** | Santiago Gomez |
| **Comentarios**         | Se debe haber implementado un banner para feedback. La detección del texto puede ser por IA o lista de palabras. |

---

### H05 - Ver reportes de textos posiblemente inapropiados

| **ID caso de prueba**  | **H05** |
|------------------------|---------------------------|
| **Descripción**         | Se probará la capacidad de un moderador para visualizar un listado de textos de productos marcados como inapropiados, incluyendo la razón de la alerta. |
| **Pasos y condiciones ejecución** | 1. **Precondición:** El usuario "ModeradorMercampus01" está logueado. Existen productos con descripciones marcadas por la IA como "posiblemente inapropiadas" (ej. "Brownies Mágicos" - Razón: "Términos ambiguos"). <br> 2. El moderador navega al "Panel de Moderación" > "Reportes de Texto". <br> 3. Observar el listado/tabla de reportes. |
| **Resultado esperado**  | El panel de moderación debe mostrar un listado de las publicaciones marcadas como sospechosas. Cada entrada debe incluir detalles del producto, el vendedor, un fragmento del texto y la razón específica de la alerta proporcionada por el sistema de IA. |
| **Estado caso de prueba** | Ejecutado |
| **Resultado obtenido**  | Exitoso |
| **Errores asociados**   | N/A |
| **Responsable diseño**  | Santiago Gomez |
| **Responsable ejecución** | Santiago Gomez |
| **Comentarios**         | La vista tabular debe incluir paginación si el número de reportes es alto (verificado aparte o como mejora). El mensaje para "no hay reportes" también debe funcionar. |

### H21 NF - La plataforma debe de ser intuitiva

| **ID caso de prueba**  | **H21** |
|------------------------|---------------------------|
| **Descripción**         | Se probará la respuesta del sistema ante la interfaz de usuario, verificando que sea clara y fácil de usar. |
| **Pasos y condiciones ejecución** | 1. Acceder a la plataforma. <br> 2. Navegar por las secciones principales de la página (Antojitos, Vendedores, Gestión Vendedor). <br> 3. Probar la rapidez de la navegación y la carga de las páginas (máximo 1.5 segundos). |
| **Resultado esperado**  | La plataforma debe cargar las secciones rápidamente y la navegación debe ser fluida. |
| **Estado caso de prueba** | Ejecutado |
| **Resultado obtenido**  | Exitoso |
| **Errores asociados**   | N/A |
| **Responsable diseño**  | Victor Villadiego |
| **Responsable ejecución** | Victor Villadiego |
| **Comentarios**         | El diseño debe seguir los principios de accesibilidad y simplicidad. |

---

### H20 NF - Cada usuario no puede acceder a páginas que no le permitan su rol

| **ID caso de prueba**  | **H20** |
|------------------------|-----------------------|
| **Descripción**         | Se probará la respuesta del sistema al intentar acceder a páginas restringidas según el rol del usuario. |
| **Pasos y condiciones ejecución** | 1. Iniciar sesión como un usuario con rol específico (ej. comprador). <br> 2. Intentar acceder a la página de administración o de vendedores. <br> 3. Verificar que se muestre un mensaje de error. |
| **Resultado esperado**  | El usuario no podrá acceder a las páginas que no le están permitidas según su rol y recibirá un mensaje de error. |
| **Estado caso de prueba** | Ejecutado |
| **Resultado obtenido**  | Exitoso |
| **Errores asociados**   | N/A |
| **Responsable diseño**  | Santiago Gómez |
| **Responsable ejecución** | Santiago Gómez |
| **Comentarios**         | Debe garantizarse que los permisos estén correctamente configurados. |

---

### H19 NF - El sistema debe estar disponible 24/7

| **ID caso de prueba**  | **H19** |
|------------------------|-----------------------------|
| **Descripción**         | Se probará la disponibilidad del sistema en un entorno de producción. |
| **Pasos y condiciones ejecución** | 1. Realizar pruebas de acceso en diferentes horarios. <br> 2. Probar el acceso en diferentes dispositivos.|
| **Resultado esperado**  | El sistema debe estar disponible sin interrupciones y los mecanismos de recuperación deben funcionar correctamente. |
| **Estado caso de prueba** | Ejecutado |
| **Resultado obtenido**  | Exitoso |
| **Errores asociados**   | N/A |
| **Responsable diseño**  | Jacobo Zuluaga |
| **Responsable ejecución** | Jacobo Zuluaga  |
| **Comentarios**         | El monitoreo y recuperación ante fallos deben estar bien configurados. |

---

### H18 - Generar estadísticas básicas

| **ID caso de prueba**  | **H18** |
|------------------------|------------------------------|
| **Descripción**         | Se probará la generación y visualización de estadísticas sobre publicaciones y clicks a contactos con el vendedor en el sistema. |
| **Pasos y condiciones ejecución** | 1. Iniciar sesión en Google Analytics. <br> 2. Acceder al dashboard de estadísticas. <br> 3. Verificar que las métricas se actualicen en tiempo real. |
| **Resultado esperado**  | El sistema debe mostrar métricas actualizadas y representaciones gráficas con la información correcta sobre publicaciones y ventas. |
| **Estado caso de prueba** | Ejecutado |
| **Resultado obtenido**  | Exitoso |
| **Errores asociados**   | N/A |
| **Responsable diseño**  | Victor Villadiego |
| **Responsable ejecución** | Victor Villadiego |
| **Comentarios**         | Integración de herramientas de visualización como Apache ECharts. |

---

### H16 - Habilitar Vendedores

| **ID caso de prueba**  | **H16** |
|------------------------|-------------------------|
| **Descripción**         | Se probará la habilitación de un vendedor para gestionar productos en la plataforma. |
| **Pasos y condiciones ejecución** | 1. Acceder al formulario de registro como vendedor. <br> 2. Completar el formulario de registro. <br> 3. Validar que el administrador apruebe el registro. |
| **Resultado esperado**  | El vendedor debe ser registrado correctamente y pasar por un flujo de validación manual por parte del administrador. |
| **Estado caso de prueba** | Ejecutado |
| **Resultado obtenido**  | Exitoso |
| **Errores asociados**   | N/A |
| **Responsable diseño**  | Victor Villadiego |
| **Responsable ejecución** | Victor Villadiego |
| **Comentarios**         | Asegurar la creación de la tabla "sellers" en la base de datos. |

---

### H11 - Generar notificaciones de imágenes de productos no adecuadas

| **ID caso de prueba**  | **H11** |
|------------------------|---------------------------|
| **Descripción**         | Se probará la notificación al vendedor cuando una imagen de producto no es aprobada. |
| **Pasos y condiciones ejecución** | 1. Subir una imagen inapropiada para un producto. <br> 2. Verificar que el sistema envíe una notificación al vendedor. |
| **Resultado esperado**  | El vendedor debe recibir una notificación detallada sobre el rechazo de la imagen y la opción de reemplazarla. |
| **Estado caso de prueba** | Ejecutado |
| **Resultado obtenido**  | Exitoso |
| **Errores asociados**   | N/A |
| **Responsable diseño**  | Jacobo Zuluaga |
| **Responsable ejecución** | Jacobo Zuluaga |
| **Comentarios**         | Integración de AWS Rekognition para analizar las imágenes. |

---

### H10 - Analizar imágenes de productos con IA para detectar contenido no adecuado

| **ID caso de prueba**  | **H10** |
|------------------------|----------------------------|
| **Descripción**         | Se probará el análisis automático de imágenes de productos para detectar contenido inapropiado. |
| **Pasos y condiciones ejecución** | 1. Subir una imagen inapropiada (ej. con contenido violento). <br> 2. Verificar que la imagen sea bloqueada automáticamente. <br> 3. Confirmar que el sistema muestre un mensaje claro al usuario. |
| **Resultado esperado**  | La imagen inapropiada debe ser bloqueada y el sistema debe mostrar un mensaje informando sobre el rechazo. |
| **Estado caso de prueba** | Ejecutado |
| **Resultado obtenido**  | Exitoso |
| **Errores asociados**   | N/A |
| **Responsable diseño**  | Santiago Gómez |
| **Responsable ejecución** | Santiago Gómez |
| **Comentarios**         | Asegurar integración con AWS Rekognition y reglas de moderación. |

---

## 6. Estrategia de Marketing y Ventas

**Objetivo general:**  
Dar a conocer Mercampus entre la comunidad universitaria piloto y atraer tanto a vendedores como a compradores dentro del campus, utilizando canales digitales y alianzas estratégicas.

**Público objetivo:**  
Estudiantes emprendedores (vendedores) y consumidores (16–25 años) dentro de la universidad piloto. Para mejor alcance de la estrategia de marketing se segmentará el público en un radio de 2km a la redonde de la universidad piloto.

**Mensaje clave:**  
“Mercampus: tu mercado dentro del campus, seguro y fácil de usar gracias a IA que cuida tu contenido.”

### 6.1 Canales y tácticas

| Canal                                       | Táctica                                                                                         | Costo estimado |
|---------------------------------------------|-------------------------------------------------------------------------------------------------|---------------:|
| Redes sociales (Instagram, TikTok)          | • Publicaciones orgánicas con testimonios.<br>• Ads segmentados por universidad y carrera.      |     $300.000 COP   |
| WhatsApp                                    | • Grupos oficiales de la universidad.<br>• Mensajes broadcast con descuentos.                   |      $50.000 COP  |
| Alianzas con organizaciones estudiantiles   | • Stands informativos en eventos y ferias universitarias.<br>• Talleres presenciales.           |     $200.000 COP   |
| Email interno (newsletter)                  | • Campaña de bienvenida a usuarios.<br>• Correos mensuales con top ofertas.                    |      $50.000 COP   |
| Marketing de contenidos                     | • Blog en la plataforma con tips (vender más, seguridad en campus).<br>• SEO básico.           |     $100.000 COP   |
| **Total presupuesto de marketing**          |                                                                                                 |   **$700.000 COP** |

### 6.2 Cronograma de acciones

| Mes   | Actividad                                                        |
|-------|------------------------------------------------------------------|
| 1     | Lanzamiento de Ads y creación de contenido para el blog.         |
| 2     | Stands en campus y primeros talleres presenciales.               |
| 3–4   | Optimización de campañas según resultados iniciales.             |
| 5–6   | Email marketing y ampliación de alianzas con organizaciones.     |
| 7+    | Escalamiento a nuevas universidades. |

---

## 7. Finanzas

### 7.1 Presupuesto pre‑operación

| Rubros                                            | Propio (COP) | Otras fuentes (USD) | Total (USD) |
|---------------------------------------------------|------------:|--------------------:|------------:|
| PERSONAL                                          |      20´000.000  |                 0   |      20´000.000  |
| EQUIPOS                                           |      8´000.000  |                 0   |      8´000.000   |
| SOFTWARE (hosting, dominios, licencias IA)        |      1´000.000  |                 0   |      1´000.00  |
| MATERIALES (promos, flyers)                       |        600.000  |                 0   |        600.000  |
| VIAJES y stands                                   |        1´000.000  |                 0   |        1´000.000  |
| **TOTAL pre‑operación**                           |             |                      | **30´600.000**  |

### 7.2 Presupuesto de operación

#### Costos fijos mensuales

| Rubro                                              | Valor mensual (COP) |
|----------------------------------------------------|--------------------:|
| Hosting AWS, dominio y SSL                         |               300.000   |
| API de moderación IA (detección de contenido)      |               100.000   |
| Marketing digital continuo                         |               300.000   |
| Mantenimiento y actualizaciones                    |                50.000   |
| **Total costos fijos**                             |             **750.000** |

#### Costos variables por transacción / cliente

| Rubro                                                      | Valor por unidad (COP) |
|------------------------------------------------------------|-----------------------:|
| Soporte en eventos especiales                              |                  15.000 |

### 7.3 Proyección primer año de operación

#### Productos/servicios y valor unitario

| Producto/Servicio           | Valor por unidad/cliente (COP) |
|-----------------------------|-------------------------------:|
| Suscripción Premium         |                  25.000 / mes     |
| Espacios publicitarios      |                  50.000 / mes     |


#### Proyección mensual (12 meses)

| Mes | Subscrip. activas | Ventas estimadas | Ingresos (COP) | Egresos (COP) | Balance (COP)   |
|----:|------------------:|-----------------:|--------------:|-------------:|----------------:|
|   1 |                10 |              100 |      200 000  |    750 000   |      –550 000   |
|   2 |                25 |              250 |      500 000  |    750 000   |      –250 000   |
|   3 |                40 |              400 |      900 000  |    750 000   |       150 000   |
|   4 |                60 |              600 |    1 600 000  |    750 000   |       850 000   |
|   5 |                80 |              800 |    2 400 000  |    750 000   |     1 650 000   |
|   6 |               100 |            1 000 |    3 000 000  |    750 000   |     2 250 000   |
|   7 |               120 |            1 200 |    3 800 000  |    750 000   |     3 050 000   |
|   8 |               140 |            1 400 |    4 600 000  |    750 000   |     3 850 000   |
|   9 |               160 |            1 600 |    5 400 000  |    750 000   |     4 650 000   |
|  10 |               180 |            1 800 |    6 200 000  |    750 000   |     5 450 000   |
|  11 |               190 |            1 900 |    6 900 000  |    750 000   |     6 150 000   |
|  12 |               200 |            2 000 |    7 800 000  |    750 000   |     7 050 000   |

- **Ingresos (COP):** calculados como _Subscrip. activas_ × 25 000 COP.  
- **Egresos (COP):** costos fijos mensuales constantes de 750 000 COP.  
- **Balance (COP):** Ingresos – Egresos.

---

## 9. Pruebas Unitarias Automáticas de Software   
Cada fragmento de código ha sido sometido a pruebas unitarias utilizando **Jest** para validar su correcto funcionamiento. Los datos de prueba incluyen diferentes escenarios de entrada y salida esperados. Se utilizaron pruebas unitarias para asegurar que cada componente del sistema funcione de manera aislada y correcta, permitiendo detectar errores tempranos y garantizando la calidad del código.

### Prueba #1 - Habilitar Vendedores  
- **Prueba:** Se verificó que el administrador sea capaz de habilitar un vendedor desde su dashboard a través de un switch.  
- **Input probado:**  
  - ✅ Activación del switch para habilitar o deshabilitar al vendedor en el dashboard del administrador.  
- **Error encontrado:** Ningún error, el administrador pudo habilitar correctamente al vendedor mediante el switch.  
- **Corrección:** Ninguna, la prueba fue exitosa.  

![image](https://github.com/user-attachments/assets/6610bf7a-aa0d-4326-b0db-479901c2969d)

### Prueba #2 - Generar notificaciones de imágenes de productos no adecuadas  
- **Prueba:** Se verificó que el sistema envíe notificaciones cuando una imagen de producto no cumpla con las políticas.  
- **Input probado:**  
  - ✅ Imagen de producto apropiada.  
  - ❌ Imagen de producto con contenido inapropiado (violento).  
- **Error encontrado:** Ningún error, el sistema notificó correctamente la imagen inapropiada.  
- **Corrección:** Ninguna, la prueba fue exitosa.


![Captura de pantalla 2025-04-27 172603](https://github.com/user-attachments/assets/822c8eb5-fb27-46f9-b718-b4029679f74c)

### Prueba #3 - Analizar imágenes de productos con IA para detectar contenido no adecuado  
- **Prueba:** Se verificó que la IA detectara imágenes inapropiadas correctamente.  
- **Input probado:**  
  - ✅ Imagen de producto sin contenido inapropiado.  
  - ❌ Imagen de producto con contenido no adecuado (violento).  
- **Error encontrado:** Ningún error, la IA bloqueó correctamente las imágenes inapropiadas.  
- **Corrección:** Ninguna, la prueba fue exitosa.

![Captura de pantalla 2025-04-27 172328](https://github.com/user-attachments/assets/e6186619-66a3-464c-ac54-efbc06a00c6d)

# Ceremonias
El medio más usado para las ceremonias es informal, por medio de Whatsapp, a pesar de lo informal mediante este logramos estar al tanto de novedades, resolver problemas y fijar prioridades, representando un promedio de más de mensajes diarios incluso en fines de semana, con participación activa de todos los integrantes. Incluso a veces se realizan llamadas por este mismo canal con los mismos propósitos

Espacio de trabajo presencial (Se presentaron muchos otros espacios similares pero no se cayo en cuenta de tomar fotografías)
![WhatsApp Image 2025-04-28 at 01 27 49](https://github.com/user-attachments/assets/8b8c5b27-b6ad-4614-a715-478b69500156)

