# Logo

<img width="642" height="584" alt="image" src="https://github.com/user-attachments/assets/2d4e26eb-518e-4f49-a5d7-786a1b7dbb00" />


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


# Pruebas Unitarias

Prueba 1: CarritoCalculosTest
Esta prueba verifica que los cálculos matemáticos del carrito de compras funcionen correctamente utilizando productos que simulan el inventario real de la tienda de mascotas. La prueba crea dos productos (un collar para perro premium y un juguete interactivo para gato), los agrega al carrito con cantidades específicas (2 collares y 3 juguetes), y luego valida que el subtotal, los impuestos del 19% y el total final se calculen correctamente. Durante la ejecución, se muestran detalladamente todos los productos agregados con sus precios unitarios, cantidades y subtotales individuales, así como el resumen financiero completo del carrito. Esto garantiza que el sistema calcule con precisión los montos a cobrar a los clientes, evitando errores financieros que podrían resultar en pérdidas para el negocio o en cobros incorrectos a los usuarios.

<img width="849" height="803" alt="image" src="https://github.com/user-attachments/assets/0a3c9596-206b-49d2-974e-8dddd260603f" />


Prueba 2: PedidoEstadoTest
Esta prueba verifica el ciclo de vida completo de un pedido desde su creación hasta la actualización de su estado, utilizando productos que simulan el inventario real de la tienda. La prueba crea dos productos (una cama ortopédica y alimento premium para gatos), calcula el total del pedido incluyendo impuestos basándose en cantidades específicas, genera un pedido con estado inicial "Pendiente" y registra el pago asociado. Durante la ejecución, se muestra detalladamente cada producto incluido en el pedido con sus cálculos, el resumen financiero completo, la información del cliente, y el proceso de actualización del estado a "Finalizado". Esto asegura que el sistema de gestión de pedidos funcione correctamente en todas sus etapas: creación, asociación de pagos, almacenamiento de datos y transiciones de estado, garantizando la integridad de la información y el correcto seguimiento de las órdenes de los clientes desde su inicio hasta su finalización.

<img width="859" height="927" alt="image" src="https://github.com/user-attachments/assets/3a323634-1a59-43c6-8c4e-ac6e18311575" />

# Consumo de API de compañia externa

Para cumplir con el requisito de consumir un servicio de una compañía tercera, hemos integrado la API de Groq en nuestra aplicación mediante un chatbot inteligente de atención al cliente. Groq es una plataforma de inteligencia artificial que proporciona modelos de lenguaje de última generación a través de su API REST. En nuestra implementación, cuando un usuario interactúa con el chatbot, la aplicación Django realiza peticiones HTTP POST al endpoint de Groq enviando las consultas del usuario, y recibe respuestas generadas por IA en formato JSON que luego desplegamos en tiempo real en la interfaz. Este servicio externo nos permite ofrecer asistencia automatizada 24/7 a nuestros clientes, respondiendo preguntas sobre productos, políticas de la tienda, y brindando recomendaciones personalizadas, todo sin necesidad de implementar nuestra propia infraestructura de inteligencia artificial. La integración demuestra cómo nuestra aplicación puede comunicarse eficazmente con servicios externos mediante APIs, consumiendo recursos de terceros para enriquecer la experiencia del usuario.


# Inversion de Dependencias

En esta actualización cambiamos el módulo de generación de reportes de pedidos para aplicar el principio de Inversión de Dependencias (Dependency Inversion Principle). Anteriormente, las vistas dependían directamente de implementaciones concretas para exportar archivos (CSV o PDF), lo que dificultaba la extensibilidad. Ahora, se creó un archivo reporters.py con una abstracción  (ReporteExporter) y dos implementaciones concretas (CSVExporter y PDFExporter), junto con el servicio ReporteService, que permite generar reportes en distintos formatos sin modificar la lógica de las vistas. Este cambio mejora la mantenibilidad, el desacoplamiento y el cumplimiento de los principios SOLID dentro del proyecto.