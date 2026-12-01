# 4. Requisitos del proyecto

## 4.1. Requisitos funcionales (RF)

Los requisitos funcionales describen las operaciones que deberá permitir realizar la plataforma.

| Código | Requisito |
|---|---|
| RF01 | Permitir registrar y consultar parcelas agrícolas. |
| RF02 | Permitir asociar cultivos a las parcelas. |
| RF03 | Permitir registrar actividades y tratamientos agrícolas. |
| RF04 | Permitir registrar gastos relacionados con la explotación. |
| RF05 | Permitir registrar los ingresos obtenidos. |
| RF06 | Mostrar información económica organizada por parcela y cultivo. |
| RF07 | Permitir consultar un resumen de gastos, ingresos y resultados económicos. |

## 4.2. Requisitos no funcionales (RNF)

Describen las características de calidad y funcionamiento que deberá cumplir la solución.

| Código | Requisito |
|---|---|
| RNF01 | La interfaz deberá ser sencilla e intuitiva. |
| RNF02 | La plataforma deberá permitir el acceso mediante un navegador web. |
| RNF03 | Los datos deberán almacenarse de forma organizada y persistente. |
| RNF04 | El acceso a la información deberá estar protegido mediante mecanismos de autenticación. |
| RNF05 | Se deberán realizar copias de seguridad para evitar la pérdida de información. |
| RNF06 | La arquitectura deberá permitir ampliar las funcionalidades en el futuro. |

## 4.3. Requisitos de negocio (RN)

Representan las necesidades y objetivos que justifican el proyecto.

| Código | Requisito |
|---|---|
| RN01 | Facilitar la organización de la información agrícola de las explotaciones. |
| RN02 | Centralizar la gestión agrícola y económica en una misma plataforma. |
| RN03 | Facilitar el seguimiento de los gastos e ingresos. |
| RN04 | Ayudar a comprender los costes y la rentabilidad de parcelas y cultivos. |
| RN05 | Ofrecer una solución accesible para pequeños y medianos agricultores. |

## 4.4. Requisitos relacionados con los módulos de ASIR

El proyecto permitirá aplicar conocimientos de diferentes módulos del ciclo:

| Módulo | Aplicación en el proyecto |
|---|---|
| Administración de Sistemas Gestores de Bases de Datos (ASGBD) | Diseño, creación, administración y mantenimiento de la base de datos. |
| Administración de Sistemas Operativos (ASO) | Instalación, configuración y administración del sistema operativo del servidor. |
| Implantación de Aplicaciones Web (IAW) | Despliegue y configuración de la aplicación web. |
| Servicios de Red e Internet | Configuración de los servicios de red necesarios para acceder a la plataforma. |
| Seguridad y Alta Disponibilidad | Protección de accesos, copias de seguridad y medidas para mantener la disponibilidad de los servicios. |

## 4.5. Matriz de trazabilidad

La siguiente matriz relaciona los requisitos funcionales con los módulos del ciclo que permitirán llevarlos a cabo.

| Requisito | ASGBD | ASO | IAW | Servicios de Red | Seguridad y Alta Disponibilidad |
|---|:---:|:---:|:---:|:---:|:---:|
| RF01. Gestión de parcelas | X | | X | | |
| RF02. Gestión de cultivos | X | | X | | |
| RF03. Registro de actividades | X | | X | | |
| RF04. Registro de gastos | X | | X | | |
| RF05. Registro de ingresos | X | | X | | |
| RF06. Información económica | X | | X | | |
| RF07. Resumen económico | X | | X | | |
| RNF02. Acceso web | | X | X | X | |
| RNF03. Persistencia de datos | X | X | | | |
| RNF04. Protección de acceso | X | | X | | X |
| RNF05. Copias de seguridad | X | X | | | X |
| RNF06. Ampliación futura | X | X | X | X | |

Esta matriz establece una relación inicial entre las funcionalidades de la plataforma y los conocimientos técnicos que se aplicarán durante su desarrollo. Las relaciones podrán concretarse y ampliarse conforme avance el proyecto.
