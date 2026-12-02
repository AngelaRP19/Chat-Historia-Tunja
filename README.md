# Chat Historia de Tunja

Un guía conversacional que explica la historia de Tunja y de sus lugares históricos a cualquier persona, desde el Hunza muisca hasta la protección de su centro histórico, respondiendo solo con base en fuentes documentadas y citándolas.

Proyecto final del Módulo 3 *Soluciones con IA Generativa* · Bootcamp NODO, Universidad EAFIT · 2026.

## 1. Tema y alcance

**Público:** personas sin conocimientos previos de historia (estudiantes, visitantes, curiosos).

**Dentro del alcance**

- El Hunza muisca y la fundación española de Tunja (1539) y su título de ciudad (1541).
- La ciudad colonial y sus lugares históricos: Casa del Fundador, Casa del Escribano Juan de Vargas, iglesias, claustros y sitios muiscas.
- La pintura mural colonial.
- La evolución de la Plaza Mayor y del trazado urbano.
- La protección del centro histórico: Ley 163 de 1959 y Plan Especial de Manejo y Protección (PEMP) de 2012.

**Fuera del alcance**

- Información turística práctica: horarios, precios, transporte.
- Tunja actual: política, alcaldía, población.
- Otras ciudades y la Batalla de Boyacá (caso de frontera: el chat lo indica y no profundiza).
- Cualquier tema ajeno a la historia de Tunja.

Las leyendas, como la del Pozo de Hunzahúa, se presentan como tradición oral y no como hechos.

---

## 2. Arquitectura

El chat es un sistema RAG (Retrieval-Augmented Generation) construido en Databricks con la arquitectura medallón y desplegado como agente.

```mermaid
flowchart LR
    A[Fuentes PDF<br/>volumen fuentes/docs] --> B[Bronze<br/>bronze_tunja]
    B --> C[Silver<br/>silver_tunja<br/>texto en Markdown]
    C --> D[Gold<br/>gold_tunja_chunks]
    D --> E[Vector Search<br/>tunja_vs_index]
    E --> F[Agente<br/>chat_tunja]
    F --> G[Evaluación<br/>MLflow]
    F --> H[Endpoint / Playground]
```

| Capa | Qué hace | Tabla u objeto |
| --- | --- | --- |
| Fuentes | Los documentos originales en un volumen de Unity Catalog | `/Volumes/workspace/historia_tunja/fuentes/docs` |
| Bronze | Guarda cada archivo tal cual, con metadatos y huella `sha2` | `workspace.historia_tunja.bronze_tunja` |
| Silver | Extrae el texto con `ai_parse_document()` y lo limpia a Markdown con `ai_query()` | `workspace.historia_tunja.silver_tunja` |
| Gold | Divide el texto en fragmentos (chunks) con id estable y nombre del documento | `workspace.historia_tunja.gold_tunja_chunks` |
| Vector Search | Índice Delta Sync con embeddings para buscar por significado | `workspace.historia_tunja.tunja_vs_index` |
| Agente | LLM + system prompt + herramienta de búsqueda, registrado en Unity Catalog | `workspace.historia_tunja.chat_tunja` |

---

## Limitaciones

- Solo sabe lo que está en sus fuentes; no cubre toda la historia de Tunja.
- Una pregunta que exige una lista larga puede recibir una respuesta incompleta si la búsqueda no trae todos los fragmentos.
- Como cualquier sistema basado en un LLM, puede equivocarse: las citas permiten verificar cada dato en su fuente.
- Es un proyecto académico e informativo.
