![Miguel Pastén · Ingeniería en Informática](banner.svg)

Estudio **Ingeniería en Informática** en Duoc UC y mi foco son los **datos**: modelar bases de datos y elegir el motor según la necesidad, apoyar decisiones con **estadística** y, a futuro, crear **agentes** que consulten datos y expliquen sus conclusiones.

## Proyectos destacados

| Proyecto | De qué trata | Tecnologías |
|---|---|---|
| [ITUS · Gestión académica](https://github.com/miguelpastenm-web/acad-itus-arquitectura-poliglota) (principal, en equipo) | Modelo en 3FN; cupos y choques de horario en PL/SQL, resistentes a concurrencia; sincronización de Oracle a MongoDB | Oracle · PL/SQL · MongoDB · Docker |
| [Matrículas en Los Ríos](https://github.com/miguelpastenm-web/acad-estadistica-matriculas-los-rios) | Análisis estadístico de la educación superior con datos abiertos | Python · pandas · matplotlib |
| [Gestión Fronteriza](https://github.com/miguelpastenm-web/acad-gestion-fronteriza) (en equipo) | Microservicios para procesos fronterizos | Java 21 · Spring Cloud · Kafka · Oracle · Docker |
| [MPAZ PRO](https://github.com/miguelpastenm-web/acad-mpaz-pro) (en equipo) | App de apoyo didáctico para 2.º Básico, con su backend | Kotlin · Compose · Spring Boot · MySQL |

## Cómo evolucionan

Un repositorio por proyecto; cada mejora sale como versión con sus notas ([ITUS](https://github.com/miguelpastenm-web/acad-itus-arquitectura-poliglota/releases), [Matrículas](https://github.com/miguelpastenm-web/acad-estadistica-matriculas-los-rios/releases), [Gestión Fronteriza](https://github.com/miguelpastenm-web/acad-gestion-fronteriza/releases), [MPAZ](https://github.com/miguelpastenm-web/acad-mpaz-pro/releases)). Planificado para ITUS (sin hacer): sincronización por eventos, capa de análisis y Redis.

## Lenguajes

| Uso | Lenguajes |
|---|---|
| **Principal** | Python |
| **Backend y apps** | Java · Kotlin |
| **En la base de datos** | SQL · PL/SQL |
| **Me interesan** | C · C++ |

## Bases de datos

| Tipo | Motores |
|---|---|
| **SQL** | Oracle · MySQL · PostgreSQL · SQLite |
| **NoSQL** | MongoDB |

## Competencias en formación

Con el lugar donde las practico:

| Competencia | En la práctica |
|---|---|
| Software de calidad en todo su ciclo de vida | Microservicios con pruebas JUnit 5 y Mockito |
| Diseño de bases de datos | Modelado en 3FN y persistencia políglota en ITUS |
| Análisis de datos y estadística | Python, pandas y matplotlib: análisis de 27.571 registros de matrícula de educación superior |
| Ingeniería de requisitos | Diagnóstico del problema y definición de un MVP |
| Gestión de proyectos, tradicional y ágil | Trabajo en equipo con Trello y GitHub |
| Aplicaciones móviles | Android con Kotlin y Jetpack Compose |

## Hacia dónde voy

Un equipo de agentes que responda preguntas sobre datos y revise su propio trabajo:

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    P([Pregunta]) --> O{Orquestador}
    O --> S[Agente SQL]
    S <--> D[(Base de datos)]
    S --> A[Agente analista]
    A --> V[Agente revisor]
    V -- corregir --> O
    V --> R([Respuesta verificada])
```

---

<sub>Cómo leer mis repositorios: <code>acad-</code> son proyectos académicos y <code>per-</code> son personales.</sub>
