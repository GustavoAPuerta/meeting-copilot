# Copiloto de reuniones conectado al proyecto

> 🚧 **En desarrollo activo.** Este repositorio es el brief del producto: problema, visión, arquitectura y hoja de ruta. El código es privado mientras el núcleo toma forma. · [English version](README.md)

**Un copiloto de reuniones que ya conoce tu proyecto.** Se conecta a las herramientas donde vive el proyecto (backlog, documentos, repositorios, calendario y reuniones anteriores) para preparar cada reunión, traer el contexto correcto en el momento justo y convertir lo acordado en trabajo con seguimiento.

## Por qué

Las reuniones de proyecto dependen de un contexto repartido entre herramientas y en la cabeza de las personas.

- **Antes:** prepararse implica abrir cinco herramientas para reconstruir cómo van las cosas.
- **Durante:** alguien pregunta «¿qué decidimos sobre esto?» o «¿ese ticket está bloqueado?», y la reunión se frena o decide sin el panorama completo.
- **Después:** los acuerdos quedan en notas personales. Las tareas llegan tarde al backlog, o nunca, y el seguimiento depende de la memoria.

Los asistentes de reuniones genéricos transcriben y resumen, pero no conocen el proyecto. No saben que un «cambio pequeño» toca una dependencia marcada como riesgo hace dos sprints.

## Para quién

Product owners, gerentes de proyecto, líderes técnicos y consultores que dirigen reuniones recurrentes (planeación, refinamiento, revisiones, comités, seguimiento con clientes) y responden por lo que sale de ellas.

## Cómo funciona

| Antes de la reunión | Durante la reunión | Después de la reunión |
|---|---|---|
| Un brief con el objetivo, los pendientes, las decisiones por tomar, los riesgos y lo acordado la última vez | Transcripción en vivo. Cuando surge un tema, aparece la tarjeta de contexto correcta en un panel privado: un ticket, una decisión, un documento o una métrica, con su fuente | Acta, decisiones y tareas con responsable y fecha, que se escriben en el backlog y los documentos **cuando el usuario las aprueba** |

## Arquitectura

```mermaid
flowchart TD
    subgraph S["Ecosistema del proyecto"]
        direction LR
        J["Gestor de tareas<br/>Jira · Azure DevOps"] ~~~ W["Documentos<br/>Confluence · SharePoint · Drive"] ~~~ G["Repositorios<br/>GitHub"] ~~~ K["Calendario y<br/>reuniones anteriores"]
    end
    S --> I["Ingesta e indexación<br/>embeddings · metadatos"]
    I --> P["Tarjetas de contexto<br/>preparadas antes de cada reunión"]
    M["Audio en vivo"] --> T["Voz a texto<br/>y detección de temas"]
    P --> R["Recuperación por embeddings<br/>y priorización"]
    T --> R
    R --> O["Panel privado<br/>tipo teleprompter"]
    T --> X["Decisiones, tareas<br/>y riesgos extraídos"]
    X --> A{"¿Lo aprueba<br/>el usuario?"}
    A -->|sí| WB["Se escribe en el<br/>backlog y los documentos"]
```

## Decisiones de diseño

- **Preparar antes, recuperar durante.** Las tarjetas de contexto se generan antes de la reunión; durante la llamada el copiloto solo recupera y prioriza: rápido, barato y predecible. La generación queda para el brief y el acta.
- **Anclado en las fuentes del proyecto.** La recuperación se hace sobre los artefactos del proyecto, y cada tarjeta enlaza al ticket, documento o reunión de donde salió.
- **Un panel que solo ves tú.** Un overlay tipo teleprompter mantiene el ritmo de la conversación, en lugar de un bot que la interrumpe.
- **Con una persona en el circuito.** Nada se escribe en las herramientas del proyecto sin aprobación.
- **Privacidad desde el diseño.** La transcripción ocurre con conocimiento de los participantes, y los datos del proyecto se quedan en las herramientas y cuentas de la propia organización.

## Hoja de ruta

| Fase | Alcance | Estado |
|---|---|---|
| 0 · Núcleo en tiempo real | Tarjetas de contexto pregeneradas, recuperación por embeddings, overlay privado, transcripción en vivo | 🟡 En curso |
| 1 · Conectores del proyecto | Gestor de tareas, documentos, repositorios, calendario | ⚪ Planeada |
| 2 · Cerrar el ciclo | Acta, bitácora de decisiones y tareas que se escriben con aprobación | ⚪ Planeada |
| 3 · Métricas del equipo | Carga de reuniones, tiempo de decisión, cumplimiento de acuerdos | ⚪ Planeada |

## Cómo se mide el éxito

- Tiempo de preparación por reunión
- Porcentaje de tareas que llegan al backlog en menos de 24 horas
- Tiempo entre una decisión y su ticket
- Utilidad de las tarjetas de contexto (tarjetas usadas sobre tarjetas mostradas)
- Latencia de la recuperación durante la llamada

## Autor

**Gustavo Puerta** · Technical Product Owner · Ciencia de Datos e IA · [LinkedIn](https://www.linkedin.com/in/gustavopuerta) · [GitHub](https://github.com/GustavoAPuerta)

Visión de producto, diseño y desarrollo.
