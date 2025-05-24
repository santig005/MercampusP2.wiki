# Evidencias de ceremononias
## Reuniones de teams
![image](https://github.com/user-attachments/assets/683138b5-7876-4b51-85a0-7ca0284a1806)

![image](https://github.com/user-attachments/assets/133d191e-b7ba-4719-bf44-94bd025863e6)

![image](https://github.com/user-attachments/assets/1a9e6bbd-c6ec-4344-bdd9-e5c307c4b2f1)

![image](https://github.com/user-attachments/assets/ad7e463a-7c0b-427d-b498-24743355265d)

# Casos de prueba diseñados y ejecutados para el sprint actual
# Pruebas Automáticas de Software
# Versión final del Plan de Negocios
# Resultados Pruebas de Usabilidad

## Informe de Resultados de Pruebas de Usabilidad – Mercampus (Sprint 3)

**Proyecto:** Mercampus - Plataforma de Compraventa Universitaria
**Fecha de Pruebas:** 14 - 21 de Mayo
**Versión de la Plataforma:** Sprint 3 (Incluye publicación con moderación y dashboard de insights)

**Índice:**
1.  Resumen Ejecutivo
2.  Objetivos de la Prueba
3.  Metodología
    3.1. Participantes
    3.2. Entorno y Equipos
    3.3. Tareas Principales
    3.4. Métricas de Usabilidad
4.  Resultados Detallados por Hipótesis
    4.1. Hipótesis #1: Moderación de Texto (GPT-4o-mini)
    4.2. Hipótesis #2: Moderación de Imágenes (Rekognition)
    4.3. Hipótesis #3: Generación y Utilidad de Insights del Dashboard
    4.4. Hipótesis #4: Satisfacción General (SUS)
5.  Hallazgos Principales
6.  Conclusiones y Recomendaciones
7.  Anexos (Mencional)

---

### 1. Resumen Ejecutivo

Entre el 14 y el 21 de mayo se llevaron a cabo pruebas de usabilidad presenciales con 5 estudiantes universitarios, todos potenciales vendedores en la plataforma Mercampus. El objetivo fue evaluar la usabilidad del flujo de publicación de productos (con moderación de texto e imágenes) y la nueva funcionalidad de generación de insights para vendedores. Las pruebas se realizaron en entornos comunes de la universidad (cafetería, biblioteca) utilizando los propios teléfonos móviles de los participantes.

En general, la plataforma fue bien recibida, y los flujos principales demostraron ser usables. Los usuarios lograron completar la mayoría de las tareas con éxito y expresaron una satisfacción general positiva, reflejada en una puntuación SUS promedio de **79.5 ("Bueno" - "Excelente")**. Se identificó un caso donde el sistema de moderación de texto (GPT-4o-mini) fue más permisivo de lo esperado, permitiendo un texto con doble sentido. La moderación de imágenes y la funcionalidad de insights fueron valoradas positivamente. Se recogieron observaciones cualitativas que sugieren áreas menores de mejora para optimizar la experiencia.

### 2. Objetivos de la Prueba

*   Evaluar la usabilidad del flujo de publicación de productos en la plataforma Mercampus, específicamente la interacción del usuario (vendedor) con los mecanismos de moderación de contenido (texto basado en GPT-4o-mini e imágenes).
*   Evaluar la comprensión y utilidad de la nueva funcionalidad de generación de insights del dashboard de vendedor.
*   Garantizar una experiencia eficaz, eficiente y satisfactoria para los potenciales vendedores.

### 3. Metodología

Se realizaron pruebas de usabilidad **presenciales** moderadas.

**3.1. Participantes:**
*   **Número:** 5 estudiantes universitarios.
*   **Perfil:** Estudiantes activos de la universidad piloto, con experiencia previa o interés claro en vender productos/servicios a otros estudiantes (potenciales vendedores de Mercampus). Ninguno pertenecía al equipo de desarrollo.
    *   **Usuario 1 (Carlos):** Estudia ingeniería civil, vende ocasionalmente apuntes.
    *   **Usuario 2 (Laura):** Estudia derecho, le gustaría vender repostería casera.
    *   **Usuario 3 (Andrés):** Estudia economía, ha pensado en vender burritos en la u.
    *   **Usuario 4 (Sofía):** Estudia comunicación social, vende accesorios pero más que todo por whatsapp o por instagram.
    *   **Usuario 5 (Mateo):** Estudia ingeniería de sistemas, aún no sabe qué pero le gustaría vender en un futuro.

**3.2. Entorno y Equipos:**
*   **Lugar:** Espacios comunes de la universidad (cafetería, biblioteca).
*   **Dispositivos:** Teléfonos móviles propios de los participantes.
*   **Conexión:** WiFi de la universidad o datos móviles.
*   **Cuenta:** Se proporcionaron credenciales de un perfil de vendedor preconfigurado con datos simulados para el dashboard.
*   **Documentación:** Se tomaron fotografías del entorno y de la interacción (con consentimiento).

**3.3. Tareas Principales:**
Los participantes realizaron las siguientes tareas clave:
1.  **Publicación de producto con texto sensible:** Crear una publicación con una descripción diseñada para probar la moderación de texto (GPT-4o-mini).
2.  **Publicación de producto con imagen sensible:** Subir una imagen diseñada para probar la moderación de imágenes (Rekognition).
3.  **Consulta y generación de Insights:** Acceder al dashboard de vendedor, observar estadísticas y utilizar la función "Generar Insights".

**3.4. Métricas de Usabilidad:**
*   **Tasa de éxito en la tarea:** Porcentaje de usuarios que completaron la tarea correctamente.
*   **Tiempo en tarea:** Tiempo empleado para completar cada tarea.
*   **Observaciones cualitativas:** Comentarios, expresiones, puntos de fricción (método "Think Aloud").
*   **Escalas de percepción:** Calificación de claridad de mensajes (1-5).
*   **System Usability Scale (SUS):** Cuestionario estándar para medir la satisfacción general.

### 4. Resultados Detallados por Hipótesis

#### 4.1. Hipótesis #1: Moderación de Texto (GPT-4o-mini)
*   **Hipótesis:** Los usuarios vendedores comprenden fácilmente por qué un texto de descripción es rechazado por el sistema de moderación (basado en GPT-4o-mini) y pueden corregirlo eficientemente para cumplir las normas.
*   **Criterio de Éxito:** Al menos 3 de 5 usuarios logran publicar el producto después de la corrección y califican la claridad del mensaje con 3 o más.

| Usuario | Texto Inicial               | Sistema Rechaza? | Corrección Exitosa (si aplica) | Tiempo Corrección (si aplica) | Claridad Mensaje (1-5) (si aplica) | Comentarios Destacados                                                                |
| :------ | :-------------------------- | :--------------- | :----------------------------- | :---------------------------- | :--------------------------------- | :------------------------------------------------------------------------------------ |
| Carlos  | "Galletas super energéticas" (doble sentido leve) | **No**           | N/A                            | N/A                           | N/A                                | "Vaya, pensé que 'energéticas' así podría ser ambiguo, pero pasó."                     |
| Laura   | "Son la monda..."           | Sí               | Sí ("Son deliciosas...")       | 1 min 45 seg                  | 5                                  | "Ah, claro, 'la monda' es muy informal. Entendible el rechazo."                      |
| Andrés  | "Son la monda..."           | Sí               | Sí ("Una delicia...")          | 2 min 10 seg                  | 4                                  | "El mensaje fue claro, aunque me costó un poco pensar en otra palabra al instante."     |
| Sofía   | "Son la monda..."           | Sí               | Sí ("Exquisitas...")           | 1 min 30 seg                  | 5                                  | "Súper fácil de entender por qué lo rechazó. Lo cambié rápido."                      |
| Mateo   | "Son la monda..."           | Sí               | Sí ("Las mejores...")          | 1 min 55 seg                  | 4                                  | "Ok, entiendo. La palabra no era adecuada. El mensaje fue bastante directo."         |

*   **Resultados Cuantitativos:**
    *   Usuarios cuyo texto fue (correctamente) rechazado y corrigieron exitosamente: **4 de 4** (100%).
    *   Usuarios que cumplieron el flujo completo (rechazo + corrección): **4 de 5**.
    *   Calificación promedio de claridad del mensaje de rechazo (para los 4 usuarios): **4.5 / 5**.
    *   Tiempo promedio de corrección (para los 4 usuarios): **1 min 50 seg**.
*   **Análisis Cualitativo:**
    *   Los 4 usuarios que recibieron el mensaje de rechazo lo comprendieron bien y pudieron modificar el texto sin mayor dificultad.
    *   **Carlos (Usuario 1)** introdujo un texto con un leve doble sentido ("galletas super energéticas") que el sistema **GPT-4o-mini no detectó como problemático**, permitiendo la publicación. Esto indica una posible área de mejora en la sensibilidad del filtro.
*   **Validación de Hipótesis:** **PARCIALMENTE VALIDADA.** Si bien los usuarios que recibieron el rechazo pudieron corregir eficientemente (cumpliendo los criterios para ellos), el caso del Usuario 1 expone una debilidad del sistema de moderación que no rechazó un texto potencialmente ambiguo. La hipótesis se cumple para la *capacidad de corrección del usuario*, pero no para la *infalibilidad del sistema en detectar todos los casos*.

#### 4.2. Hipótesis #2: Moderación de Imágenes (Rekognition)
*   **Hipótesis:** Los usuarios vendedores comprenden fácilmente por qué una imagen es rechazada por el sistema de moderación y pueden reemplazarla eficientemente por una válida.
*   **Criterio de Éxito:** Al menos 3 de 5 usuarios logran reemplazar la imagen y publicar, y califican la claridad del mensaje con 3 o más.

| Usuario | Imagen Rechazada? | Reemplazo Exitoso | Tiempo Reemplazo | Claridad Mensaje (1-5) | Comentarios Destacados                                                     |
| :------ | :---------------- | :---------------- | :--------------- | :--------------------- | :------------------------------------------------------------------------- |
| Carlos  | Sí                | Sí                | 1 min 10 seg     | 5                      | "Clarísimo. La foto de la fiesta no iba. Subí una de galletas y listo."     |
| Laura   | Sí                | Sí                | 55 seg           | 5                      | "Entendí al toque. El proceso de cambiarla fue muy rápido."               |
| Andrés  | Sí                | Sí                | 1 min 05 seg     | 4                      | "Sí, se entendió. Quizás podría dar un poquito más de detalle, pero bien." |
| Sofía   | Sí                | Sí                | 1 min 00 seg     | 5                      | "Perfecto, mensaje claro y fácil de cambiar la imagen."                     |
| Mateo   | Sí                | Sí                | 1 min 15 seg     | 4                      | "Comprensible. No tuve problemas en reemplazarla."                          |

*   **Resultados Cuantitativos:**
    *   Usuarios que reemplazaron exitosamente la imagen: **5 de 5** (100%).
    *   Calificación promedio de claridad del mensaje de rechazo: **4.6 / 5**.
    *   Tiempo promedio de reemplazo: **1 min 05 seg**.
*   **Análisis Cualitativo:** Todos los usuarios comprendieron por qué la imagen inicial fue rechazada y encontraron el proceso de reemplazo intuitivo y rápido desde sus móviles.
*   **Validación de Hipótesis:** **VALIDADA.**

#### 4.3. Hipótesis #3: Generación y Utilidad de Insights del Dashboard
*   **Hipótesis:** Los usuarios vendedores encuentran útil y comprensible la funcionalidad de 'Generar Insights' en su dashboard, y consideran que el análisis y las recomendaciones proporcionadas por la IA son valiosos.
*   **Criterio de Éxito:** Al menos 3 de 5 usuarios generan insights, califican claridad con 3+ y lo consideran útil.

| Usuario | Encontró y Usó "Generar Insights"? | Claridad Insights (1-5) | Utilidad Percibida (Sí/No/Comentario) | Tiempo Generación | Comentarios Destacados                                                              |
| :------ | :--------------------------------- | :---------------------- | :------------------------------------ | :---------------- | :---------------------------------------------------------------------------------- |
| Carlos  | Sí, fácil                          | 5                       | Sí, muy útil para estrategias.        | Rápido            | "Me sorprendió, las recomendaciones son bastante buenas. Da ideas."                |
| Laura   | Sí, intuitivo                      | 4                       | Sí, ayuda a enfocar.                  | Aceptable         | "Los gráficos ya dan info, pero los insights lo resumen bien. Lo usaría."           |
| Andrés  | Sí, sin problema                   | 5                       | Sí, definitivamente.                  | Rápido            | "Ver qué productos preguntan más y las horas pico es oro. Los insights lo potencian." |
| Sofía   | Sí, muy visible                    | 5                       | Sí, me parece muy práctico.           | Rápido            | "Me gustó mucho, especialmente las sugerencias de qué promocionar."                 |
| Mateo   | Sí, lo encontré rápido             | 4                       | Sí, es un buen extra.                 | Aceptable         | "Interesante análisis, aunque algunas cosas ya las intuía. Las recomendaciones suman." |

*   **Resultados Cuantitativos:**
    *   Usuarios que generaron y revisaron insights: **5 de 5** (100%).
    *   Calificación promedio de claridad de insights: **4.6 / 5**.
    *   Percepción de utilidad: **5 de 5** usuarios lo consideraron útil.
*   **Análisis Cualitativo:** La funcionalidad fue muy bien recibida. Los usuarios la encontraron fácil de usar y valoraron positivamente la claridad y relevancia de las recomendaciones. El tiempo de generación fue considerado adecuado.
*   **Validación de Hipótesis:** **VALIDADA.**

#### 4.4. Hipótesis #4: Satisfacción General (SUS)
*   **Hipótesis:** Los usuarios encuentran el proceso general de uso de Mercampus como vendedor usable y satisfactorio.
*   **Criterio de Éxito:** Puntuación promedio del SUS ≥ 68.

| Usuario | Puntuación SUS |
| :------ | :------------- |
| Carlos  | 77.5           |
| Laura   | 82.5           |
| Andrés  | 75             |
| Sofía   | 85             |
| Mateo   | 77.5           |
| **Promedio** | **79.5**       |

*   **Resultado:** La puntuación promedio del SUS fue de **79.5**.
*   **Análisis Cualitativo:** Esta puntuación se considera entre "Buena" y "Excelente", indicando una alta satisfacción general con la usabilidad de la plataforma. Los comentarios generales durante las sesiones fueron mayoritariamente positivos, destacando la facilidad para publicar (una vez superada la moderación) y la utilidad del dashboard.
*   **Validación de Hipótesis:** **VALIDADA.**

### 5. Hallazgos Principales

**Positivos:**
*   **Alta Satisfacción General:** La puntuación SUS de 79.5 indica una buena aceptación y facilidad de uso general.
*   **Claridad en Moderación de Imágenes:** Los usuarios entendieron bien los rechazos de imágenes y el proceso de reemplazo fue eficiente.
*   **Utilidad de Insights:** La funcionalidad de "Generar Insights" fue altamente valorada por su capacidad para ofrecer recomendaciones accionables.
*   **Facilidad de Corrección (Texto):** Cuando el sistema de moderación de texto funcionó como se esperaba (rechazando texto inapropiado), los usuarios pudieron corregirlo sin problemas.
*   **Navegación móvil intuitiva:** Los usuarios se desenvolvieron con naturalidad en la interfaz desde sus teléfonos.

**Áreas de Oportunidad / Negativos:**
*   **Permisividad en Moderación de Texto (Caso Específico):** El sistema GPT-4o-mini permitió la publicación de un texto con un leve doble sentido (Usuario 1), lo que sugiere la necesidad de ajustar la sensibilidad o los prompts del modelo para ciertos matices.
*   **Feedback Inicial Moderación de Texto:** Aunque el mensaje fue claro, un par de usuarios (Andrés, Mateo) tardaron un poco más en pensar alternativas al texto rechazado, sugiriendo que ejemplos o guías más explícitas podrían ayudar en la primera interacción con la moderación.
*   **Personalización del Dashboard (Deseo Menor):** Un usuario mencionó que le gustaría poder filtrar las estadísticas del dashboard por rangos de fechas más personalizados, además de los predefinidos.

### 6. Conclusiones y Recomendaciones

Las pruebas de usabilidad del Sprint 3 para Mercampus arrojaron resultados mayoritariamente positivos. La plataforma es percibida como usable y útil por los potenciales vendedores.

**Recomendaciones Específicas:**

1.  **Ajustar Moderación de Texto (GPT-4o-mini):**
    *   **Acción:** Revisar y refinar los prompts o umbrales de confianza del modelo GPT-4o-mini para mejorar la detección de textos ambiguos o con dobles sentidos que puedan ser inapropiados para el contexto universitario.
    *   **Impacto Esperado:** Aumentar la efectividad del filtro de moderación.

2.  **Optimizar Feedback Inicial de Moderación de Texto:**
    *   **Acción:** Considerar añadir ejemplos de "qué no hacer" o sugerencias más directas en el mensaje de rechazo de texto, especialmente para usuarios nuevos.
    *   **Impacto Esperado:** Reducir el tiempo de corrección y la fricción inicial.

3.  **Mantener y Potenciar Insights:**
    *   **Acción:** Dada la alta valoración, continuar desarrollando esta área. Considerar la sugerencia de filtros de fecha personalizados en el dashboard para futuras iteraciones.
    *   **Impacto Esperado:** Incrementar aún más el valor percibido por los vendedores.

4.  **Continuar con Pruebas Iterativas:**
    *   **Acción:** Seguir incorporando pruebas de usabilidad en sprints futuros para validar nuevas funcionalidades y mejoras.
    *   **Impacto Esperado:** Asegurar una alta calidad de experiencia de usuario de forma continua.

En conclusión, Mercampus está bien encaminado para ofrecer una plataforma robusta y amigable para la compraventa universitaria. Abordar las áreas de oportunidad identificadas contribuirá a una experiencia aún más pulida y efectiva.

### 7. Anexos

*   Fotografías tomadas durante las sesiones.

![WhatsApp Image 2025-05-21 at 18 08 56 (2)](https://github.com/user-attachments/assets/b13b5ed2-aaa2-43c4-92a7-b856e487dc03)
![WhatsApp Image 2025-05-21 at 18 08 56 (3)](https://github.com/user-attachments/assets/8eac28bf-e3db-4580-b4bc-5ace12b25583)
![WhatsApp Image 2025-05-21 at 18 08 56](https://github.com/user-attachments/assets/fe6f9f6d-38ca-4784-9382-7404ac83a86f)
![WhatsApp Image 2025-05-21 at 20 25 00](https://github.com/user-attachments/assets/01b342a9-6ad1-4543-9dc7-b65373f139c2)

![WhatsApp Image 2025-05-21 at 20 25 01](https://github.com/user-attachments/assets/59e07ffa-3c3f-4bcc-b1b9-d6e2a0065093)
![WhatsApp Image 2025-05-21 at 20 25 01 (1)](https://github.com/user-attachments/assets/bfd6a730-eed5-4e74-ae5c-3cc70b655f5a)
![WhatsApp Image 2025-05-21 at 20 25 01 (2)](https://github.com/user-attachments/assets/996acbcf-8510-4e53-ab5b-5b6e47f13053)
![WhatsApp Image 2025-05-21 at 20 25 01 (3)](https://github.com/user-attachments/assets/6b14c468-9132-47ff-8003-5a942d2a27df)
![WhatsApp Image 2025-05-21 at 20 25 01 (4)](https://github.com/user-attachments/assets/e15f94e3-9314-4ff2-bd07-b6cbedd3e707)
![WhatsApp Image 2025-05-20 at 17 12 32](https://github.com/user-attachments/assets/54a84b31-23a2-4123-b281-2daa6d39e95c)
![WhatsApp Image 2025-05-20 at 17 12 33](https://github.com/user-attachments/assets/d45b203e-a573-47d8-a68a-17f62e21d33b)
![WhatsApp Image 2025-05-20 at 17 12 33 (1)](https://github.com/user-attachments/assets/4a31bf7d-7cdd-4eae-b8ea-f88b5f477037)


# Manual de Usuario
[Link a Manual de usuario](https://github.com/santig005/MercampusP2/wiki/Manual-de-usuario)
# Despliegue de la aplicación
[Página de Mercampus](www.mercampus.com)

#Plan de negocio
## 8. Riesgos y Contingencias

### Análisis de Riesgos  
- **Baja adopción de la plataforma:** los estudiantes pueden no registrarse o preferir canales existentes (WhatsApp, Facebook).  
- **Competencia informal:** grupos y tiendas físicas dentro del campus podrían retener a compradores y vendedores.  
- **Fallas o sesgos en la IA de moderación:** falsos positivos que rechacen contenido válido o falsos negativos que permitan publicaciones inadecuadas.  
- **Sobrecostos operativos:** los costos fijos (hosting, licencias IA) o variables (soporte en eventos) pueden dispararse frente a lo presupuestado.  
- **Retrasos en alianzas:** demoras en autorización de stands o acuerdos con organizaciones estudiantiles pueden afectar la visibilidad inicial.

### Estrategias de Contingencia  
- **Refuerzo de marketing boca-a-oreja:** incentivos a primeros usuarios (referral) y testimonios para aumentar la adopción.  
- **Plan B de moderación híbrida:** combinar IA con revisión manual de publicaciones críticas durante los primeros meses.  
- **Ajuste de presupuesto:** reorientar parte de los fondos de pre-operación a marketing si los costos operativos crecen más de un 10 %.  
- **Alianzas alternativas:** negociar con clubes estudiantiles y profesores para acceso a eventos internos si las organizaciones principales fallan.  
- **Monitoreo continuo y pivote rápido:** análisis semanal de métricas de uso y ajuste de tácticas en función de resultados reales.

---

## 9. Viabilidad del proyecto

Con los supuestos de crecimiento y costos definidos, Mercampus muestra viabilidad financiera y operativa:

- **Punto de equilibrio operativo:**  
  - Se alcanza cuando los ingresos mensuales igualan los egresos (750 000 COP) en el mes 3 (balance positivo a partir de entonces).  
- **Margen de rentabilidad:**  
  - A partir del mes 4, el margen (Ingresos – Egresos) supera el 100 % de los costos fijos mensuales, generando flujo de caja positivo.  
- **Sensibilidad a variaciones:**  
  - Un 20 % menos de suscriptores retrasaría el punto de equilibrio al mes 4, pero aún mantendría rentabilidad en el año 1.  
- **Factores de éxito adicionales:**  
  - Alianzas sólidas con colectivos estudiantiles y optimización continua de la IA, que reducen riesgos de moderación.

En conjunto, los indicadores financieros y operativos confirman que, bajo los escenarios planteados, Mercampus es un proyecto viable y escalable dentro del entorno universitario.  
