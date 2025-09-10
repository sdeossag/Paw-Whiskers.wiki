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

Es importante aclarar que el alcance del proyecto se centra en la gestión básica de mascotas, usuarios y productos, junto con las funcionalidades descritas. No se contemplan, en esta fase, integraciones con pasarelas de pago reales ni sistemas externos de veterinarias, aunque se deja abierta la posibilidad de implementarlas en futuras etapas.  

## Actores involucrados  
- **Usuario final**: personas que poseen mascotas y que utilizan la plataforma para gestionar su información, consultar productos y programar citas.  
- **Mascota**: entidad fundamental del sistema, cuya información básica y médica será administrada por su propietario dentro de la plataforma.  
- **Administrador**: responsable del control del sistema. Puede agregar, modificar o eliminar productos, supervisar usuarios, gestionar citas y validar los datos de la aplicación.  
- **Veterinario (opcional en fases posteriores)**: aunque no es obligatorio en la primera versión, se contempla la figura del veterinario como actor que podría acceder al historial de las mascotas y gestionar directamente las citas programadas.  
**Chatbot con IA**: componente asistente que interactúa con los usuarios para responder preguntas, dar recomendaciones y facilitar la navegación en la aplicación.  

## Beneficios de la propuesta  
El desarrollo de Paw&Whiskers aporta beneficios tanto para los usuarios finales como para los administradores:  

- Permite centralizar en una sola plataforma la gestión de la información relacionada con las mascotas.  
- Ofrece a los usuarios la posibilidad de acceder a productos y servicios de forma rápida y organizada.  
- Facilita el control de citas médicas y el seguimiento de la salud de los animales.  
- Mejora la experiencia del propietario de mascotas al automatizar procesos como la generación de facturas o la recomendación de productos.  
- Para los administradores, brinda un sistema estructurado para gestionar inventario, usuarios y citas, lo que les permite tener un mayor control de las operaciones y tomar decisiones informadas.  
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
