# PROVEEAGRO

## Integrantes
- **Sebastián Palacio García**
- **Juan Pablo Ángel Castañeda**
- **Juan Pablo Méndez Valencia**

## Identificación del problema interés o necesidad (PIN)

La empresa colombiana Solla se especializa en la producción y desarrollo de alimentos balanceados de alta calidad para animales. Con una trayectoria sólida en la industria, Solla se dedica a ofrecer soluciones nutricionales innovadoras que promueven la salud y el bienestar animal, apoyando a productores y cuidadores en todo el país.

Solla posee una presencia significativa en el sector agrícola del suroeste antioqueño, donde se ubican numerosas granjas que forman una parte crucial de su operación. Estas granjas albergan diversos criaderos de animales, lo que permite a la empresa mantener un control directo sobre la calidad y el bienestar en cada etapa de la producción.

En la actualidad, los supervisores y reguladores de cada granja deben desplazarse físicamente a cada ubicación para recopilar datos e información relevante, necesaria para tomar decisiones sobre las operaciones, evaluar proveedores existentes, y explorar nuevas alternativas según el tipo de granja.

Por ello se propone la idea de crear una aplicación que permita la geolocalización y el almacenamiento eficiente de información para sus diversos puntos de operación. Esta herramienta facilitaría a los supervisores y reguladores obtener datos críticos, como la ubicación de proveedores cercanos y los detalles de los proveedores ya agendados para la distribución, sin necesidad de desplazarse físicamente a cada granja.

## Alcance

### Manejo de usuarios:
- Registro y autenticación de usuarios.
- Inicio de sesión para perfiles de Administrador, Usuario y Anónimo.
- Modificación de los datos de usuario y contraseña.

### Gestión de granjas:
- Registro de granjas.
- Visualización de granjas registradas.
- Visualización en el mapa de las granjas registradas.
- Edición y eliminación de granjas registradas.

### Gestión de proveedores:
- Registro de proveedores.
- Visualización de proveedores registrados, además de proveedores previamente suministrados por los administradores.
- Visualización de proveedores en el mapa.
- Edición y eliminación de proveedores propios del usuario.

### Manejo de agenda de proveedores:
- Asignación de proveedores a granjas registradas.
- Visualización de proveedores agregados a la agenda de las granjas.
- Posibilidad de eliminar proveedores agendados a las granjas.

### Geolocalización de ubicaciones:
- Visualización interactiva de todas las ubicaciones ingresadas en la aplicación, incluyendo tanto proveedores como granjas.

### Conexión con base de datos:
- Todos los datos manejados por la aplicación serán administrados por la base de datos PostgreSQL.

### Adaptabilidad entre varios dispositivos:
- La aplicación será adaptable para diferentes tipos de dispositivos, como computadores, teléfonos móviles, tablets, entre otros.

### Exclusiones del alcance:
- **Manejo de estadísticas:** El análisis y la visualización de estadísticas detalladas no se tendrán en cuenta en la aplicación.
- **Tienda virtual:** La aplicación no contará con tienda virtual como e-commerce donde se puedan comprar productos.
  - No habrá sistemas de pagos.
- **Notificaciones:** No se tendrá un sistema elaborado de notificaciones dentro de la aplicación.

## Objetivo general
Desarrollar una aplicación web que facilite la gestión de granjas, proveedores y agendas agrícolas de SOLLA.

## Objetivos específicos
- Realizar un análisis exhaustivo de las necesidades en este campo de la empresa, identificando los principales desafíos en la gestión de granjas, proveedores y agendas para definir los requisitos funcionales que tendrá la aplicación.
- Desarrollar un modelo de base de datos perfectamente estructurado que permita almacenar y conectar correctamente toda la información relacionada con las granjas, los proveedores y las agendas.
- Diseñar una interfaz de usuario simple y fácil de usar, accesible desde diferentes dispositivos, para asegurar que los usuarios puedan utilizar la aplicación de manera eficiente sin necesidad de formación técnica extensa.
- Realizar evaluaciones continuas de la aplicación a través de pruebas de usuario y análisis de rendimiento, para asegurar que cumpla con los requisitos establecidos y funcione de manera eficiente en diferentes entornos y dispositivos.
- Establecer un plan de mantenimiento y soporte técnico que garantice la actualización constante de la aplicación, la corrección de errores, y la incorporación de nuevas funcionalidades según las necesidades emergentes de los usuarios.

## Requisitos Funcionales y No Funcionales

### Actores del Sistema

| **Actor**            | **Descripción**                                                                 |
|----------------------|---------------------------------------------------------------------------------|
| Administrador        | Usuario con privilegios para gestionar granjas, proveedores y usuarios.        |
| Usuario Registrado   | Usuario que puede registrar y administrar granjas y proveedores propios.       |
| Usuario Anónimo      | Usuario con acceso limitado a la visualización de información pública.          |

### Módulos del Sistema

| **Módulo**               | **Descripción**                                                       |
|--------------------------|-----------------------------------------------------------------------|
| Manejo de Usuarios       | Funcionalidades relacionadas con la autenticación y gestión de usuarios. |
| Gestión de Granjas       | Registro, visualización, edición y eliminación de granjas.           |
| Gestión de Proveedores    | Registro, visualización, edición y eliminación de proveedores.       |
| Agenda de Proveedores    | Asignación y gestión de proveedores en granjas.                     |
| Geolocalización          | Visualización de granjas y proveedores en mapas.                    |
| Base de Datos            | Gestión de almacenamiento de datos en PostgreSQL.                   |
| Adaptabilidad            | Compatibilidad con distintos dispositivos.                            |

### Requisitos Funcionales

Lista de requisitos funcionales organizados por módulos y actores involucrados.

| **ID** | **Módulo**               | **Descripción**                                                                 | **Actores**                          |
|--------|--------------------------|---------------------------------------------------------------------------------|--------------------------------------|
| 1.1    | Manejo de Usuarios       | El sistema debe permitir el registro de nuevos usuarios con datos como nombre, correo electrónico y contraseña. | Administrador, Usuario Registrado    |
| 1.2    | Manejo de Usuarios       | El sistema debe permitir la autenticación de usuarios mediante credenciales de acceso. | Administrador, Usuario Registrado    |
| 2.1    | Gestión de Granjas       | El sistema debe permitir el registro de nuevas granjas.                        | Administrador, Usuario Registrado    |
| 3.1    | Gestión de Proveedores    | El sistema debe permitir el registro de nuevos proveedores.                    | Administrador, Usuario Registrado    |
| 4.1    | Agenda de Proveedores    | El sistema debe permitir asignar proveedores a granjas registradas.           | Administrador, Usuario Registrado    |
| 5.1    | Geolocalización          | El sistema debe permitir la visualización interactiva de todas las ubicaciones ingresadas en la aplicación. | Administrador, Usuario Registrado, Usuario Anónimo |
| 6.1    | Base de Datos            | El sistema debe utilizar una base de datos PostgreSQL para el almacenamiento y administración de datos. | Administrador                        |
| 7.1    | Adaptabilidad            | El sistema debe ser adaptable para distintos dispositivos, incluyendo computadoras, teléfonos móviles y tablets. | Administrador, Usuario Registrado, Usuario Anónimo |

### Requisitos No Funcionales

Lista de requisitos no funcionales organizados por módulos y actores involucrados.

| **ID** | **Módulo**               | **Descripción**                                                                 | **Actores**                          |
|--------|--------------------------|---------------------------------------------------------------------------------|--------------------------------------|
| 8.1    | Rendimiento              | El sistema debe ser capaz de manejar al menos 100 usuarios concurrentes sin degradación del rendimiento. | Administrador                        |
| 8.2    | Rendimiento              | El tiempo de respuesta para la carga de datos en la aplicación no debe superar los 3 segundos en condiciones normales de uso. | Administrador, Usuario Registrado    |
| 9.1    | Seguridad                | El sistema debe implementar autenticación segura utilizando encriptación para las credenciales de usuario. | Administrador, Usuario Registrado    |
| 10.1   | Usabilidad               | La interfaz debe ser intuitiva y fácil de navegar para usuarios sin conocimientos técnicos avanzados. | Administrador, Usuario Registrado, Usuario Anónimo |
| 11.1   | Mantenimiento y Escalabilidad | El sistema debe ser modular y flexible para facilitar futuras mejoras y actualizaciones. | Administrador                        |
| 12.1   | Disponibilidad           | El sistema debe garantizar una disponibilidad del 99.5% en horario operativo.   | Administrador                        |
| 13.1   | Restricciones            | El sistema no incluirá análisis ni visualización detallada de estadísticas.    | Administrador                        |

**Marco teórico**

**Tema de investigación:**

Dificultad que tienen los finqueros en la búsqueda y obtención de
proveedores para el abastecimiento de los insumos para la producción y
mantenimiento de las granjas.

La agricultura campesina en esta comunidad está inmersa en un proceso de
composición productiva, con la gestión y ampliación de proveedores se
mejoraría la productividad de las granjas tanto en productos agrícolas,
como en granjas reproductoras de animales.

**Conceptos clave y definiciones**

**Python:** Es un lenguaje de programación de alto nivel conocido por su
sintaxis clara y legible. Es ampliamente utilizado en diversos campos,
como desarrollo web, análisis de datos, inteligencia artificial,
aprendizaje automático y más. Python fomenta una programación rápida y
eficiente con una amplia gama de bibliotecas y frameworks disponibles
para diferentes propósitos. Algunas de las bibliotecas más populares de
Python incluyen NumPy, pandas, TensorFlow, scikit-learn, Django y Flask.
Además, Python es conocido por su comunidad activa y amigable, que
proporciona abundante documentación y soporte. Es una excelente opción
tanto para principiantes como para desarrolladores experimentados debido
a su versatilidad y facilidad de uso.

**Django:** Es un framework de desarrollo web de alto nivel y de código
abierto, escrito en Python, que fomenta el desarrollo rápido y el diseño
limpio y pragmático. Se ha convertido en uno de los frameworks web más
populares para el desarrollo rápido de aplicaciones web seguras y
escalables.

**Aplicaciones web:** Son programas informáticos que se ejecutan en un
navegador web y no requieren descargas ni instalaciones adicionales en
el dispositivo del usuario. Estas aplicaciones se pueden acceder desde
cualquier dispositivo con conexión a internet y un navegador web
compatible.

**Gestión de proveedores:** Se refiere al proceso de administrar las
relaciones y actividades relacionadas con los proveedores de una
empresa. Incluye actividades como la selección y evaluación de
proveedores, la negociación de contratos, la gestión de entregas y
pagos, así como la supervisión del desempeño del proveedor. Una gestión
efectiva de proveedores puede ayudar a una empresa a optimizar sus
costos, mejorar la calidad de los productos y servicios, reducir riesgos
y fortalecer relaciones comerciales.

**Industrias agropecuarias:** Son aquellas que se dedican a la
producción, transformación y comercialización de productos agrícolas y
ganaderos. Estas industrias abarcan una amplia gama de actividades,
desde la agricultura y la ganadería hasta la agroindustria, que incluye
la transformación de materias primas agrícolas en productos alimenticios
y no alimenticios.

**Gestión de granjas agrícolas:** Incluye la optimización de la
productividad y la rentabilidad, la sostenibilidad, la gestión eficiente
de los recursos naturales y humanos, y la adaptación a los cambios en el
mercado. Ahorro de tiempo en la obtención de los insumos mediante
proveedores.

**Proyectos similares**

<table>
<colgroup>
<col style="width: 15%" />
<col style="width: 17%" />
<col style="width: 20%" />
<col style="width: 23%" />
<col style="width: 22%" />
</colgroup>
<tbody>
<tr>
<td style="text-align: center;">NOMBRE</td>
<td style="text-align: center;">APLICACIÓN EN EL CAMPO</td>
<td style="text-align: center;">HERRAMIENTA DE DESARROLLO</td>
<td style="text-align: center;">FUNCIONALIDADES</td>
<td style="text-align: center;">LOGO</td>
</tr>
<tr>
<td style="text-align: center;">Proveeagro</td>
<td style="text-align: center;">Gestión de proveedores</td>
<td style="text-align: center;"><p>Python</p>
<p>Django</p>
<p>HTML y CSS</p>
<p>DB postgreSQL</p></td>
<td style="text-align: center;">Permite el registro de granjas y
gestiona los proveedores que mejor se acomoden a las necesidades de sus
insumos.</td>
<td style="text-align: center;"><img src="https://github.com/user-attachments/assets/a49373ad-73f0-41d5-9a9b-040f4ff85bd7"
style="width:1.19093in;height:1.13884in" /></td>
</tr>
<tr>
<td style="text-align: center;">Cropio</td>
<td style="text-align: center;">Aplicación de gestión agrícola</td>
<td style="text-align: center;"><p>Python</p>
<p>Django</p>
<p>Java Scripts</p>
<p>HTML y CSS</p>
<p>DB postgreSQL</p></td>
<td style="text-align: center;">Proporciona a los agricultores
herramientas para monitorear el crecimiento de cultivos, gestionar el
riego y programar labores agrícolas.</td>
<td style="text-align: center;"><img src="https://github.com/user-attachments/assets/a210f993-7c93-4b12-8d6b-7b4e53eca961"
style="width:0.90675in;height:0.90675in" /></td>
</tr>
<tr>
<td style="text-align: center;">Agrivi</td>
<td style="text-align: center;">Aplicación de gestión agrícola</td>
<td style="text-align: center;"><p>Python</p>
<p>Django</p>
<p>JavaScript</p>
<p>HTML y CSS</p></td>
<td style="text-align: center;">Ayuda a los agricultores a planificar,
supervisar y analizar todas las actividades agrícolas, desde la siembra
hasta la cosecha.</td>
<td style="text-align: center;"><img src="https://github.com/user-attachments/assets/d7723cfa-e369-431e-a121-29509b316f32"
style="width:0.91387in;height:0.31669in" /></td>
</tr>
<tr>
<td style="text-align: center;"><p>Agroptima</p>
<p>(Aplicación móvil)</p></td>
<td style="text-align: center;">Gestión agrícola</td>
<td style="text-align: center;"><p>JavaScript</p>
<p>HTML y CSS</p>
<p>Django y Python</p></td>
<td style="text-align: center;">Los agricultores pueden gestionar sus
granjas, cultivos, inventarios y gastos, con el objetivo de mejorar la
eficiencia y rentabilidad.</td>
<td style="text-align: center;"><img src="https://github.com/user-attachments/assets/73fb89ff-97a5-4f89-98e2-c44a951c6bb6"
style="width:0.86505in;height:0.86505in" /></td>
</tr>
</tbody>
</table>