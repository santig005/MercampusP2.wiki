# Sección 1. Generalidades del proyecto

## Descripción del problema y su solución (software)

Mercampus es una plataforma que conecta vendedores con compradores dentro de las Universidades. Esta plataforma permite que cada vendedor tenga su propio perfil, pueda subir fotos de sus productos y agregar una descripción que se ajuste a la publicación.

### Problema identificado
El problema detectado es que cualquier vendedor puede subir cualquier tipo de fotografía o texto inapropiado, lo que puede violar las normas de la aplicación. También se ha identificado la necesidad de agregar estadísticas de predicción para los vendedores.

### Solución propuesta
Para abordar estos problemas, se propone:
- **Uso de Inteligencia Artificial (IA)** para el reconocimiento y detección de imágenes inapropiadas.
- **Implementación de algoritmos de predicción y Machine Learning** para ofrecer estadísticas de ventas y recomendaciones a los vendedores.

Mercampus permitirá a los vendedores universitarios ofrecer sus productos de manera organizada, mientras que la IA garantizará la seguridad y calidad del contenido publicado.

## Personas y roles del proyecto

| Persona          | Contacto                           | Rol                     |
|-----------------|---------------------------------|--------------------------|
| Santiago Gómez  | sjgomeza@eafit.edu.co / 3197139921 | Analista/Developer       |
| Victor Villadiego | vjvilladia@eafit.edu.co / 3024488437 | Scrum Master/Developer  |
| Jacobo Zuluaga  | jzuluagaj@eafit.edu.co            | Arquitecto/Developer    |
| Mateo Zapata    | mateozacar@gmail.com             | Asesor                  |
| Marco Gómez     | 319 4279930                      | Product Owner           |

## 1.3 Público objetivo y contexto

### 1. Estudiantes Vendedores
Beneficiarios directos de la funcionalidad de predicción.

**Interacciones con el sistema:**
- Acceder a reportes de predicción de ventas basados en tendencias previas.
- Recibir recomendaciones sobre mejores horarios y días para publicar productos.
- Conocer qué productos tienen mayor demanda en función de los datos del mercado.
- Ser notificados si una imagen o descripción contiene contenido inapropiado.

### 2. Estudiantes Compradores
Usuarios beneficiados indirectamente al encontrar productos más relevantes y una plataforma más segura.

**Interacciones con el sistema:**
- Recibir sugerencias de productos basadas en compras previas y tendencias de la comunidad.
- Contar con una plataforma más limpia y segura gracias a la detección automática de contenido inapropiado.

### 3. Administradores del Sistema
Encargados de la supervisión y optimización del sistema de IA.

**Interacciones con el sistema:**
- Revisar y validar alertas de contenido inapropiado generadas por el sistema.
- Ajustar los criterios de detección de imágenes y texto si es necesario.
- Visualizar reportes sobre tendencias de productos y predicciones de ventas.

## 1.4 Algoritmos de IA y Machine Learning (Módulos Internos)

### Módulo de Detección de Contenido Sensible
- Utiliza modelos de visión por computadora para analizar imágenes y detectar contenido inapropiado (pornografía, armas, drogas, etc.).
- Implementa procesamiento de lenguaje natural (NLP) para analizar descripciones de productos y detectar términos prohibidos.
- Envía alertas automáticas a los administradores cuando se detecta contenido indebido.

### Módulo de Machine Learning para Predicción de Ventas
- Analiza historial de ventas, horarios, categorías y productos más vendidos.
- Utiliza modelos de regresión y aprendizaje supervisado para generar pronósticos de ventas.
- Proporciona recomendaciones personalizadas a los vendedores sobre precios, horarios de publicación y productos en tendencia.

## 1.5 Descripción del proceso de interacción

### 1. Estudiantes Vendedores (Publicación de Productos y Acceso a Insights)

#### Escenario 1: Publicación de Producto con Detección de Contenido Sensible
1. El vendedor inicia sesión en Mercampus.
2. Navega a la sección "Mis productos" y selecciona la opción "Publicar nuevo producto".
3. Sube una imagen del producto y escribe la descripción con su precio y categoría.
4. El sistema de IA analiza la imagen y la descripción en tiempo real para detectar contenido inapropiado.
5. Si no se detecta contenido inapropiado, la publicación se completa con éxito.
6. Si se detecta contenido indebido, el vendedor recibe una notificación con la razón del rechazo y sugerencias para corregirlo.
7. Si el sistema tiene dudas, envía la publicación a revisión manual por parte de un administrador.
8. Una vez aprobada la publicación, el producto queda visible en el marketplace.

#### Escenario 2: Acceso a Insights de Ventas con Machine Learning
1. El vendedor accede a su panel de control en Mercampus.
2. Selecciona la sección "Estadísticas y Recomendaciones".
3. El sistema muestra:
   - **Predicción de demanda**: qué productos pueden venderse más en los próximos días.
   - **Mejores horarios para vender** según tendencias de compra en la plataforma.
   - **Análisis de precios**: sugerencias de precios óptimos con base en productos similares y comportamiento de compradores.
   - **Recomendaciones personalizadas** para mejorar su posicionamiento en el marketplace.
4. El vendedor ajusta su estrategia con base en los datos obtenidos.

### 2. Estudiantes Compradores (Experiencia de Compra Mejorada)

#### Escenario 3: Exploración y Compra Segura de Productos
1. El comprador inicia sesión en Mercampus.
2. Busca un producto mediante la barra de búsqueda o los filtros por categoría.
3. Visualiza la lista de productos disponibles.
4. Gracias a la IA, todos los productos mostrados han sido verificados y están libres de contenido inapropiado.
5. Elige un producto y contacta al vendedor para coordinar la compra.
6. Realiza la compra y califica la experiencia con el vendedor.

### 3. Administradores (Supervisión de IA y Moderación de Contenido)

#### Escenario 4: Revisión de Publicaciones Marcadas por IA
1. Un administrador accede al panel de moderación de Mercampus.
2. Revisa las publicaciones que la IA ha marcado como potencialmente inapropiadas.
3. Evalúa la publicación y decide si:
   - Aprobarla si la IA cometió un falso positivo.
   - Bloquearla si contiene contenido prohibido.
   - Notificar al vendedor para realizar correcciones.
4. La decisión final se aplica y se actualiza la base de datos.

#### Escenario 5: Análisis Global de Tendencias en la Plataforma
1. El administrador accede a la sección "Reportes y Estadísticas".
2. Visualiza:
   - Productos más vendidos y categorías populares.
   - Horarios de mayor actividad.
   - Tendencias de precios y comportamiento de compra.
   - Historial de detecciones de contenido inapropiado y mejoras en la precisión del modelo.
3. Usa estos datos para ajustar reglas de moderación y mejorar la experiencia de los usuarios.

## 1.6 Glosario de Términos

1. **Inteligencia Artificial (IA)**: [Definición](https://planderecuperacion.gob.es/noticias/que-es-inteligencia-artificial-ia-prtr)
2. **Machine Learning**: [Definición](https://www.iberdrola.com/innovacion/machine-learning-aprendizaje-automatico)
3. **Detección de Contenido Sensible**: [Definición](https://blog.orange.es/consejos-y-trucos/contenido-sensible-internet-ninos)
4. **Modelo de Clasificación**: [Definición](https://www.pypro.mx/app/curso/machine-learning-con-python/modelos-de-clasificacion)
5. **Procesamiento de Lenguaje Natural (NLP)**: [Definición](https://aws.amazon.com/es/what-is/nlp/)

---
Este documento describe la estructura y funcionamiento de Mercampus, asegurando una plataforma segura y optimizada para la comunidad universitaria.
