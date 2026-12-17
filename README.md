![Miguel Pastén · Ingeniería en Informática](banner.svg)

Estudio **Ingeniería en Informática** en Duoc UC. Me apasionan las **bases de datos**, avanzo hacia la **ciencia de datos** y quiero construir **sistemas con múltiples agentes** que trabajen sobre información confiable.

## Proyectos destacados

| Proyecto | De qué trata | Tecnologías |
|---|---|---|
| [MPAZ PRO 2.0](https://github.com/miguelpastenm-web/acad-MPAZ-PRO-2-App) | App de apoyo didáctico para 2.º Básico, con su backend | Kotlin · Compose · Spring Boot · MySQL |
| [Sistema de Gestión Fronteriza](https://github.com/miguelpastenm-web/acad-sgf-fullstack-duoc) | Plataforma de microservicios para procesos fronterizos | Java 21 · Spring Cloud · Kafka · Oracle · Docker |

## Competencias en formación

Basadas en el [perfil de egreso de Ingeniería en Informática de Duoc UC](https://www.duoc.cl/carreras/ingenieria-en-informatica/), con el lugar donde las practico:

| Competencia | En la práctica |
|---|---|
| Software de calidad en todo su ciclo de vida | Microservicios con pruebas JUnit 5 y Mockito |
| Bases de datos relacionales y no relacionales | Relacionales: Oracle, MySQL, H2 y Room. No relacionales: MongoDB |
| Análisis de datos y estadística | Python, pandas y matplotlib: análisis de 22.563 matrículas de educación superior |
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
