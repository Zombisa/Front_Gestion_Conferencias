# Gestión de Conferencias - Cliente de escritorio

Proyecto de **Ingeniería de Software II (2024-2)**, Universidad del Cauca.

Aplicación de escritorio en **Java Swing** para gestionar conferencias académicas. Es el cliente (frontend) de un sistema distribuido basado en **microservicios**: se comunica por **HTTP/REST** con los servicios de usuarios, conferencias y artículos.

Este proyecto es la segunda etapa de un sistema que empezó como una aplicación monolítica por capas ([proyecto01IngSoftware2](https://github.com/maxskaink/proyecto01IngSoftware2)) y que después se amplió con Gateway, autenticación con Keycloak, mensajería con RabbitMQ y Docker ([ConferenceManagment-Software2](https://github.com/maxskaink/ConferenceManagment-Software2)).

## Funcionalidades

- **Registro e inicio de sesión** de usuarios, con vistas distintas según el rol (organizador o autor).
- **Organizadores**: crear, consultar, actualizar y eliminar conferencias, y ver sus conferencias en el perfil.
- **Autores**: consultar las conferencias disponibles y enviar artículos.
- **Gestión de artículos**: listar los artículos por conferencia o por autor, actualizarlos y eliminarlos.

## Arquitectura

```
Vistas (Swing)  ->  Servicios (cliente REST con Jersey)  ->  Microservicios
                         |
                    Modelos y DTO
```

| Paquete | Contenido |
|---|---|
| `views` | Pantallas de la aplicación: login, registro, conferencias, perfil, artículos |
| `services` | Clientes REST: `ServiceUser`, `ServiceConference`, `ServiceArticle` |
| `serviceFactory` | Fábrica que crea los servicios (patrón Factory) |
| `models` | Entidades y DTO que se intercambian con los microservicios |
| `mapper` | Conversión entre entidades y DTO |
| `utilities` | Funciones de apoyo para las vistas |

## Tecnologías

Java 21 · Swing · Maven · Jersey Client (JAX-RS) · Jackson · NetBeans

## Cómo ejecutarlo

**Requisitos:** Java 21 y Maven. Además, los microservicios deben estar corriendo en:

| Servicio | URL |
|---|---|
| Usuarios | `http://localhost:8080/api/users` |
| Conferencias | `http://localhost:8081/api/conferences` |
| Artículos | `http://localhost:8081/api/articles` |

**Pasos:**

```bash
git clone https://github.com/Zombisa/Front_Gestion_Conferencias.git
cd Front_Gestion_Conferencias
mvn clean compile
mvn exec:java -Dexec.mainClass=Main
```

También puedes abrir el proyecto en NetBeans o IntelliJ y ejecutar la clase `Main`.

## Documentación del proyecto

- [Historias de usuario (requisitos funcionales)](https://docs.google.com/spreadsheets/d/1pzMqr-4vnW9aKH3z822wuHqgqywEmnPqFS5zpaK23Qo/edit?gid=0#gid=0)
- [Escenarios de calidad (requisitos no funcionales)](https://docs.google.com/document/d/1NiE-S-8X_2oQJUNrd0Zr69dGCrz18xDF/edit?usp=sharing&ouid=110183558669935358402&rtpof=true&sd=true)
- [Diagramas del modelo C4](https://drive.google.com/drive/folders/1-BwrSruKLybSa2fnrJSTmHMLmsA_oN_g?usp=sharing)
- [Decisiones de arquitectura](https://docs.google.com/document/d/1bIZP4d6B2xzUw1JJl-Cx6wLEnIfuzl16b_nsUMcmtYQ/edit?usp=sharing)
- [Tablero de Jira (Scrum, dos sprints)](https://aplicacion-de-conferencias.atlassian.net/jira/software/projects/TAREA/boards/1/timeline)
- [Informe de Thinking Aloud (pruebas de usabilidad)](https://docs.google.com/document/d/1zsleJdiIcWNSSD8tzcH8kzNKv1clk7VAiktpS5kQdWQ/edit?usp=sharing)
- [Video explicativo](https://drive.google.com/file/d/1t2lgZ3Yd0mEly3BMlZt4brsViBGuXMn3/view)

## Equipo de desarrollo

- **Isabela Sánchez Saavedra**: [@Zombisa](https://github.com/Zombisa)
- **Isabela Mosquera Fernández**: [@isa0813](https://github.com/isa0813)
- **Miguel Ángel Calambas**: [@maxskaink](https://github.com/maxskaink)
- **Esteban Santiago Escandón**
