# Modelo verbal definitivo – Paw&Whiskers

## Descripción del proyecto  
Paw&Whiskers es una aplicación web que busca ofrecer a los dueños de mascotas una plataforma integral donde puedan centralizar la gestión de sus animales de compañía. El sistema permitirá registrar y administrar información básica de las mascotas, consultar y adquirir productos especializados, así como generar un historial organizado de todas las interacciones realizadas. La idea es que el usuario encuentre en un solo lugar tanto herramientas de control como servicios y productos que faciliten el cuidado responsable de sus animales.  
Como valor añadido, la aplicación contará con un **chatbot con inteligencia artificial** que brindará asistencia a los usuarios. Este chatbot podrá responder preguntas frecuentes, recomendar productos según las características de la mascota. 

## Alcance del proyecto  
El sistema estará dividido en dos secciones principales:  

1. **Sección para el usuario final**: dirigida a propietarios de mascotas. En este espacio podrán registrarse, iniciar sesión, añadir la información de sus animales, consultar un catálogo de productos, realizar pedidos y revisar el historial asociado a sus mascotas.  
   
2. **Sección para el administrador**: tendrá control sobre la gestión del sistema, incluyendo la administración de productos, la revisión de pedidos, el control de usuarios registrados y la generación de reportes básicos.  

Además de las operaciones CRUD tradicionales (crear, leer, actualizar y eliminar), el sistema contemplará un conjunto de funcionalidades adicionales que le darán un mayor valor al proyecto:  

- Búsqueda de productos o mascotas mediante filtros y criterios específicos.  
- Visualización de los productos más vendidos o más consultados en la plataforma.  
- Generación automática de facturas de compra en formato PDF.  
- Recomendación de productos o servicios ajustados al perfil de cada mascota (por ejemplo, edad, especie o historial médico).  
- Chatbot con inteligencia artificial para resolver dudas, dar soporte y sugerir opciones personalizadas.  

Es importante aclarar que el alcance del proyecto se centra en la gestión básica de mascotas, usuarios y productos, junto con las funcionalidades descritas. No se contemplan, en esta fase, integraciones con pasarelas de pago reales, aunque se deja abierta la posibilidad de implementarlas en futuras etapas.  

## Actores involucrados  
- **Usuario final**: personas que poseen mascotas y que utilizan la plataforma para gestionar su información, consultar productos y programar citas.  
- **Mascota**: entidad fundamental del sistema, cuya información básica y médica será administrada por su propietario dentro de la plataforma.  
- **Administrador**: responsable del control del sistema. Puede agregar, modificar o eliminar productos, supervisar usuarios y validar los datos de la aplicación.    
**Chatbot con IA**: componente asistente que interactúa con los usuarios para responder preguntas, dar recomendaciones y facilitar la navegación en la aplicación.  

## Beneficios de la propuesta  
El desarrollo de Paw&Whiskers aporta beneficios tanto para los usuarios finales como para los administradores:  

- Permite centralizar en una sola plataforma la gestión de la información relacionada con las mascotas.  
- Ofrece a los usuarios la posibilidad de acceder a productos y servicios de forma rápida y organizada.   
- Mejora la experiencia del propietario de mascotas al automatizar procesos como la generación de facturas o la recomendación de productos.  
- Para los administradores, brinda un sistema estructurado para gestionar inventario y usuarios lo que les permite tener un mayor control de las operaciones y tomar decisiones informadas.  
- Incorpora un chatbot con inteligencia artificial que facilita la interacción con el sistema y resuelve dudas de forma inmediata.

En conjunto, Paw&Whiskers busca ser una herramienta práctica, confiable y fácil de usar, que aporte valor tanto a los dueños de mascotas como a quienes administran el sistema.  

# Diagrama de Clases

<img width="1267" height="1009" alt="image" src="https://github.com/user-attachments/assets/241d5162-febe-4234-8d05-4f7666a3d8ff" />


# Diagrama de Arquitectura

<img width="2162" height="665" alt="image" src="https://github.com/user-attachments/assets/e277f852-c18b-488a-905c-3f326eb4b7ad" />


# Funcionalidades Interesantes

- Filtrar por nombre, categoria y/o precio.
- ChatBot funcional
- Ingresar productos desde un Excel
- Exportar CSV con los pedidos


# Guía de estilo de programación – Paw&Whiskers

Esta guía define cómo debe escribirse el código dentro del proyecto **Paw&Whiskers** para asegurar consistencia, legibilidad y mantenibilidad.

## Estilo general
- Usar **Python 3.10+**. 
- Sangría de **4 espacios**.  
- Líneas con máximo de **100 caracteres**.  
- Nombres en inglés para el código (`CarritoItem`, `Message`, `Conversation`) y en español solo para textos de la interfaz (`{% "Añadir al carrito" %}`).  
- Usar **snake_case** para funciones y variables: `agregar_carrito()`, `subtotal_carrito`.  
- Usar **PascalCase** para clases: `CarritoItem`, `CuentaCliente`.  
- Constantes en **MAYÚSCULAS**: `ESTADO_CHOICES`.  

## Modelos (models.py)
- Cada clase debe tener `__str__()` que devuelva una representación legible.  
- Los `ForeignKey` y `ManyToManyField` siempre deben definir `on_delete`.  
- Usar `choices` para campos con valores limitados (ej. `estado` en `Pedido`).  
- Definir `related_name` en relaciones cuando se requiera claridad.  
- Validar los nombres de campos: claros y descriptivos (`direccionPedido`, `metodoPago`).  

## Vistas (views.py)
- Usar **decoradores** de Django para controlar acceso (`@login_required`, `@user_passes_test`).  
- Siempre retornar un `render()` con un **contexto claro**.  
- Manejar mensajes al usuario con `django.contrib.messages`.  
- Mantener vistas con una única responsabilidad.  
- Manejar errores con `get_object_or_404` en lugar de `try/except` largos.  
- Agrupar vistas por funcionalidad (Carrito, Productos, Pedidos, Chatbot).  

## Plantillas (templates)
- Todas las vistas deben extender de `base.html`.  
- Todo el contenido debe estar dentro de bloques (`{% block content %}` … `{% endblock %}`).    
- Archivos organizados en carpetas por app (`templates/carrito/`, `templates/productos/`, etc.).  
- Evitar lógica en templates, solo mostrar datos.  

## Rutas (urls.py)
- Toda ruta debe estar asociada a un **view**.  
- Usar nombres descriptivos para `name` en las rutas (`"ver_carrito"`, `"realizar_pedido"`).  
- Agrupar rutas por app y usar `include()` en `urls.py` principal.  
- Evitar duplicidad de rutas.  

## JavaScript / CSS
- Ubicar en `static/`.
- La logica JS va en el template.
- Usar **camelCase** en funciones JS.  

## Documentación y comentarios
- Cada archivo debe tener al inicio un comentario con **autor**.    
- No dejar código comentado innecesario.  

---

# 📏 Reglas de programación – Paw&Whiskers

Estas reglas son **obligatorias** en el desarrollo. Todo commit debe cumplirlas.

## Reglas para **Modelos**
1. Cada modelo debe incluir un método `__str__()` claro.  
2. Todos los `ForeignKey` deben definir `on_delete`.  
3. Usar `choices` para campos categóricos (ej: estado de pedido).  
4. Cada modelo debe tener nombres de campos consistentes y descriptivos.  
5. Se prohíbe duplicar modelos que ya existan en otra app.  

## Reglas para **Vistas**
1. Toda vista que acceda a datos de usuario debe tener `@login_required`.  
2. Las vistas de administración deben estar protegidas con `@user_passes_test` o decoradores personalizados (`admin_required`).  
3. Todas las vistas deben retornar un template HTML con extensión de `base.html`.  
4. Los mensajes al usuario deben manejarse con `messages` de Django.  
5. El acceso a objetos debe hacerse con `get_object_or_404`.  

## Reglas para **Templates**
1. Todo template debe extender de `base.html`.  
2. Puede debe haber lógica compleja en templates (ademas condiciones simples `{% if %}`).   
3. Los archivos deben estar en carpetas separadas por app.  

## Reglas para **Rutas**
1. Cada ruta debe estar asociada a un `view`.  
2. No debe haber rutas “huérfanas” sin implementación.  
3. Los nombres de rutas (`name`) deben ser únicos y representativos.  
4. Todas las apps deben tener su propio `urls.py` y ser incluidas en el `urls.py` principal.  

## Reglas para **Controladores del Chatbot**
1. El chatbot debe validar que `message` no esté vacío.  
2. Si el servicio externo (Groq API) no responde, se debe retornar un error JSON con código 503.  
3. El chatbot nunca debe mostrar información de otros usuarios.  
4. Las respuestas deben formatearse con contexto (productos, carrito, favoritos, pedidos).  

## Reglas para **Pedidos**
1. Antes de crear un pedido se debe verificar disponibilidad de stock.  
2. Después de confirmar un pedido, los productos deben descontar stock.  
3. Todo pedido debe registrarse en `RegistroActividad`.  
4. El estado de un pedido solo puede cambiarse desde vistas de administración.  
5. Exportar pedidos en CSV solo desde vistas con permisos de admin.  

