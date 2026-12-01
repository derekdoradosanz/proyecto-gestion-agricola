# 3. Alcance del proyecto

## 3.1. Alcance funcional

El proyecto se centrará en el diseño de una plataforma web para facilitar la gestión agrícola y económica de una explotación.

### Funcionalidades incluidas

- Registro y consulta de parcelas agrícolas.
- Gestión de cultivos asociados a las parcelas.
- Registro de actividades y tratamientos agrícolas.
- Registro de gastos e ingresos.
- Consulta de costes y resultados económicos.
- Organización centralizada de la información.

### Funcionalidades excluidas inicialmente

- Sustitución del Cuaderno Digital de Explotación Agrícola oficial.
- Tramitación automática de procedimientos administrativos.
- Integración con maquinaria y sensores agrícolas.
- Sistemas avanzados de predicción o inteligencia artificial.
- Gestión de grandes cooperativas o empresas agrícolas.

Estas funcionalidades podrían estudiarse como ampliaciones futuras, pero no forman parte del alcance inicial.

## 3.2. Alcance técnico

Se plantea desarrollar una aplicación web con una arquitectura cliente-servidor, utilizando una base de datos para almacenar la información de las explotaciones.

Desde el punto de vista de ASIR, se estudiarán los siguientes elementos:

- Instalación y configuración del sistema operativo del entorno de trabajo.
- Administración de una base de datos.
- Despliegue y configuración de los servicios necesarios para la aplicación.
- Configuración de la red y acceso a los servicios.
- Aplicación de medidas de seguridad, copias de respaldo y mantenimiento.

### Plataforma de virtualización

Se propone utilizar **Docker** para desplegar y gestionar los servicios del proyecto mediante contenedores.

Esta elección permitirá separar los diferentes componentes, facilitar su configuración y reproducir el entorno de trabajo. Además, resulta adecuada para practicar la administración de servicios y aplicaciones dentro del ciclo ASIR.

La elección definitiva de tecnologías y herramientas se concretará durante el desarrollo.

## 3.3. Alcance temporal

El proyecto se organizará en las siguientes fases:

| Fase | Actividades principales |
|---|---|
| 1. Análisis | Definición del reto, contexto y requisitos. |
| 2. Diseño | Diseño de la arquitectura, base de datos e infraestructura. |
| 3. Preparación | Configuración del entorno y despliegue de servicios. |
| 4. Desarrollo | Implementación de las funcionalidades principales. |
| 5. Pruebas | Comprobación del funcionamiento y seguridad. |
| 6. Documentación | Elaboración de la memoria y presentación del proyecto. |

Las fechas concretas y los hitos se ajustarán al calendario establecido para el Proyecto Intermodular.

## 3.4. Recursos necesarios

Para desarrollar el proyecto se prevén los siguientes recursos:

**Recursos humanos:**
- Un estudiante responsable del análisis, diseño, configuración, desarrollo y documentación.

**Recursos de hardware:**
- Un ordenador personal capaz de ejecutar herramientas de virtualización y contenedores.

**Recursos de software:**
- Sistema operativo Linux para el entorno de trabajo.
- Docker para el despliegue de servicios.
- Sistema gestor de bases de datos.
- Herramientas de desarrollo y documentación.
- Git y GitHub para el control de versiones y almacenamiento del proyecto.

**Presupuesto:**

Se intentará utilizar herramientas gratuitas o de código abierto, por lo que inicialmente no se prevé un presupuesto económico específico. Los principales recursos serán el equipo informático y el tiempo dedicado al desarrollo.
