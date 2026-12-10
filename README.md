## Veterinaria Animal Farm grupo_5
## Integrantes: Laura Liced Molano Amorocho
## Bridel Sharith Chaparro Rodriguez 
## Karen Juliana Acosta Rivera
## Juan Sebastian Gil Salamanca



### Servicio Nacional de Aprendizaje (SENA) | Regional Boyacá – Centro Minero
**Programa de Formación:** Tecnólogo en Análisis y Desarrollo de Software (ADSO)   
**Ficha:** 3490984
**Competencia:** `220501093` - Evaluar requisitos de la solución de software de acuerdo con metodologías de análisis y estándares.  
**Resultado de Aprendizaje (RAP):** `RAP 02` - Modelar las funciones del software de acuerdo con el informe de requisitos técnicos.

---
### Planteamiento del problema
El presente documento tiene como propósito definir los requisitos funcionales y no funcionales del aplicativo web, asimismo establecer las necesidades, funcionalidades y restricciones que son necesarias para el desarrollo, implementación y mantenimiento en caso de requerirse; el sistema tiene como finalidad de optimizar el manejo de citas, historiales clínicos, finanzas, hospitalización, vacunas e inventario, reemplazando los registros manuales realizados actualmente en agendas. Además, la implementación de esta plataforma permitirá mejorar la organización de la información, reducir los tiempos de búsqueda de registros clínicos, administrativos, y facilitar el seguimiento de las mascotas atendidas en la veterinaria. De esta manera, el sistema contribuirá a una gestión más eficiente de los procesos internos, brindando mayor control sobre las citas, vacunas, tratamientos e inventario, así como una mejor experiencia tanto para el personal de la clínica como para los propietarios de las mascotas.

### Planteamiento del problema
Este proyecto surge de la necesidad que se vio en la veterinaria Animal Farm de Aquitania, se observó que la agendación de citas se anotaba en un cuaderno haciendo el proceso más lento, desordenado y complicado a la hora de buscar que citas habían para el dia, tambien se hacian los cierres mensuales por medio de un cuaderno teniendo muchos problemas y errores las cuentas no eran seguras.
El aplicativo web busca solucionar el desorden al agendar las citas reemplazando el cuaderno con un sistema digital, esto permitirá al personal y a los clientes agendar y consultar los turnos médicos o estéticos de una forma más rápida y clara. Además de que ayudará a llevar las finanzas y los cierres mensuales de manera automática y segura evitando los descuadres y errores comunes en el registro manual.
El aplicativo también ayudará a la salud de las mascotas, mediante la consulta de síntomas en el Chatbot y  dependiendo de la situación en la que se encuentre la mascota se recomendará una cita. Todo esto funcionara como un aplicativo web el cual requiere de conexión a internet, garantiza que en el historial clínico el único que pueda modificar la información sea el veterinario autorizado.

### Objetivo general
Diseñar y crear un aplicativo web para una veterinaria ubicada en Aquitania llamada Animal farm, se busca que este aplicativo web sea sencillo y fácil de usar para que la veterinaria pueda organizar mejor sus citas y finanzas, permitiendo que el personal del negocio como los dueños de las mascotas puedan hacer su agendación de citas ya sean médicas o estéticas de una forma mucho más fácil y rápida.

### Objetivos especificos 
1. Crear un espacio seguro donde el personal de la veterinaria pueda registrar, ver y organizar las citas médicas y los servicios de la veterinaria ya sean estos médicos o estéticos.
2. Asegurar que los historiales médicos de las mascotas estén protegidos en el perfil del usuario, solo el usuario y el administrador podrán ver el historial.
3. Desarrollar un perfil sencillo para los dueños de las mascotas, donde podrán agendar sus citas fácilmente desde su celular o computador.
4. Se integrará un Chatbot automático en la página, este responderá dudas básicas de los clientes sobre los síntomas de sus mascotas y les recomendará cuando sea necesario programar una consulta médica.
5. Diseñar una sección sencilla dentro del aplicativo donde el dueño de la veterinaria pueda ingresar los ingresos diarios, podrá llevar cuentas claras.
6. Permitir que los empleados de la veterinaria puedan ver la agenda del día de un solo vistazo, facilitando la asignación de consultas ya sean médicas o de peluquería.

### Alcance del proyecto
El sistema a desarrollar para Animal Farm de Aquitania tendrá como propósito optimizar y tener eficacia en base a los procesos de la veterinaria mediante instrumentos digitales para la gestión de inventario, información, citas y demás procedimientos que se realizan día a día en la veterinaria Animal Farm..
En su primera versión el aplicativo permitirá el registro e inicio de sesión de usuarios, administración de citas y servicios estéticos, control de vacunas con sus respectivos recordatorios, asimismo el sistema gestionará el inventario de medicamentos, vacunas y productos veterinarios, generando alertas cuando el stock sea bajo o cuando un producto se encuentre próximo a vencer, facilitando la reposición oportuna de los insumos necesarios para la atención de las mascotas.
El sistema también incluirá herramientas orientadas al seguimiento de las mascotas atendidas, permitiendo almacenar información sobre consultas, tratamientos, cirugías, hospitalizaciones y observaciones realizadas por el veterinario. De igual forma, se incorporará un módulo de reportes y un dashboard administrativo que permitirá visualizar estadísticas generales sobre citas, servicios prestados e inventario, apoyando la toma de decisiones dentro de la veterinaria.
Adicionalmente, la plataforma contará con un módulo de mapa corporal inteligente que permitirá registrar visualmente lesiones, inflamaciones o hallazgos clínicos sobre una silueta interactiva de la mascota, mejorando la documentación y el seguimiento de las condiciones médicas detectadas durante las consultas.
El aplicativo estará orientado a optimizar el manejo de la información que actualmente se registra de forma manual, reduciendo errores, agilizando la búsqueda de datos y mejorando la organización de los procesos administrativos y clínicos de la veterinaria. Con ello se busca ofrecer una atención más eficiente tanto para el personal de la clínica como para los propietarios de las mascotas.

### Perspectiva del producto
La plataforma para la veterinaria Animal Farm será un sistema completamente nuevo que no reemplazará un software previo dentro de la veterinaria, debido que actualmente gran parte de la información se registra de manera manual en cuadernos y agendas físicas. Lo que hará el sistema será integrar en una sola plataforma la gestión de citas, historiales clínicos, vacunas, inventario y reportes administrativos, permitiendo un manejo más organizado y eficiente de la información.
El aplicativo podrá ser utilizado por el administrador, el veterinario y la recepcionista desde las instalaciones de la veterinaria, así como por los clientes desde cualquier dispositivo con acceso a internet para consultar información relacionada con sus mascotas y sus citas programadas. Además, su estructura modular permitirá que el sistema funcione de manera estable y pueda ampliarse en el futuro con nuevas funcionalidades sin afectar el funcionamiento de los módulos existentes.

### Modulos del aplicativo
1. Gestion de usuarios: Permite el registro, inicio de sesion y gestion de permisos para los roles que se designen(administrador, cliente, veterinario y recepcionista)
2.  Mascotas: Permite el registro, consulta y actualizacion de informacion de una mascota
3. Agenda de citas: Permite registra una cita, especificar el servicio que el cliente requiera o necesite, opcion para reprogramar, cancelar y activar la cita y consultar la agenda de citas ya programadas
4. Mapa corporal: Permite la visualizacion de una silueta 3D, registra la lesion alli, generar las sugerencias orientativas basadas en la zona seleccionada asimismo generar una alerta o mnesaje en donde se informe el incumplimiento de la ley angel 
5. Historial clinico: Permite el registro de consultas medicas, hospitalizaciones, registro de vacunas aplicadas en las mascotas, consulta del historial clinico de la mascota y finalmente el diligenciamiento de informaciion de las mascotas
6. Vacunas: Permite registrar vacunas aplicadas, calcular proxima vacuna, consultar vacunas apliocadas y que se encuentran en estado pendiente, genera alertas de vacunacion en donde se encuentren las vacunas a vencer, que no esten aplicadas, generar el carne o certificado de vacunacion de la mascota, generar reportes de vacunacion por periodo, especie, tipo de vacuna, veterinario, cliente o estado de aplicacion
7. IA: Permite analizar los sintomas, sugerir diagnosticos, predecir el inventario, chatbot y recomendaciones
8. Gestion de productos: Permite registar el producto, consultar el inventario, actualizar el stock, generar alerta de stock bajo, generar alerta de vencimiento
9. Gestion de facturas: Permite crear factura, registar pago, reporte de ventas y cierre de caja diaria
10. Marcas: Permite Registar marca, consultar, listar, editar y actualizar marca, eliminar una marca, filtrar o mostrar informes por marca



## 👥 Equipo de Trabajo y Créditos

* **Centro:** SENA Centro Minero – Regional Boyacá (Sogamoso, Colombia)  
* **Coordinación:** Área de Teleinformática, Sistemas y Software (ADSO)  
* **Vigencia:** Año 2026
