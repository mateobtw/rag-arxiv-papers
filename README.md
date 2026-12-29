# RAG sobre papers de arXiv

Haces una pregunta en inglés y el sistema responde con citas a los artículos que la sustentan. Si el corpus no tiene información suficiente, lo dice en vez de inventar.

[Demo en Hugging Face](https://huggingface.co/spaces/mateobtw18/arxiv-rag-search)

## Cómo funciona

```mermaid
flowchart LR
    A[Pregunta] --> B[Búsqueda densa<br>bge-small + ChromaDB]
    B -->|100 candidatos| C[Re-ranking<br>cross-encoder]
    C -->|5 mejores| D{¿Supera el umbral?}
    D -->|Sí| E[Respuesta con citas<br>Gemini]
    D -->|No| F[No hay información suficiente]
```

- **Corpus:** 38.985 resúmenes únicos de arXiv, después de quitar 12.789 duplicados.
- **Sin fragmentar:** solo 16 documentos superan los 512 tokens del modelo, así que cada resumen se indexa entero.
- **Dos etapas:** la búsqueda densa casi no distingue lo relevante de lo que no lo es (rango de 0,055 en los 100 candidatos). El cross-encoder abre ese rango a 0,877 y permite poner un umbral.
- **Umbral:** 0,5, la frontera propia del cross-encoder. No se ajustó con las preguntas de prueba.

## Resultados

Evaluación manual mía, de 1 a 5, sobre 11 preguntas: 8 del dominio y 3 ajenas al corpus.

| Dimensión | Promedio |
|---|---|
| Fidelidad a las evidencias | 4,88 |
| Corrección | 4,50 |
| Integración de varios documentos | 4,50 |
| Relevancia | 4,38 |
| Reconoce que no tiene información | 5,00 |

**Límites conocidos:** solo funciona en inglés, tarda unos 7 segundos por pregunta en 2 vCPU, y puede dar una respuesta engañosa cuando el corpus trata un tema solo de forma marginal.

## Qué hay en el repositorio

`examenIIB_MateoCumbal.ipynb` tiene el desarrollo completo, con la justificación de cada decisión. El índice y la app desplegada están en Hugging Face.

---

Proyecto final de Recuperación de Información, Escuela Politécnica Nacional, 2026.
