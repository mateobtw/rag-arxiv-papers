# Sistema RAG sobre arXiv Paper Abstracts

Examen final — **ICCD753 Recuperación de Información** (2026-A)
Escuela Politécnica Nacional · Facultad de Ingeniería de Sistemas
Prof. Iván Carrera

**Estudiante:** Mateo Cumbal · Paralelo GR1CC

---

## Aplicación desplegada

🔗 **[https://huggingface.co/spaces/mateobtw18/arxiv-rag-search](https://huggingface.co/spaces/mateobtw18/arxiv-rag-search)**

> Las consultas deben formularse **en inglés**. El sistema es monolingüe: tanto el
> modelo de embeddings como el cross-encoder de re-ranking están entrenados
> exclusivamente en inglés.

## Contenido de este repositorio

| Archivo | Descripción |
|---|---|
| `examenIIB_MateoCumbal.ipynb` | Notebook entregable. Contiene el desarrollo completo del sistema, con al menos un bloque de markdown y uno de código por cada requerimiento (A–I) del enunciado. |

El índice vectorial (`chroma_db/`, ~500 MB) y el código de la aplicación desplegada
(`app.py`, `rag_core.py`) **no se incluyen en este repositorio**: se publican por
separado en Hugging Face (ver sección de arquitectura). El notebook contiene, mediante
celdas `%%writefile`, la fuente única de ese código.

## Resumen del sistema

Pipeline RAG en dos fases sobre el corpus **arXiv Paper Abstracts** (38.985
documentos únicos, tras deduplicación):

**Indexación (offline):**

```
Corpus (Kaggle) → limpieza y deduplicación → embeddings (BAAI/bge-small-en-v1.5)
                → índice vectorial (ChromaDB, HNSW, espacio coseno)
```

**Consulta (online):**

```
Pregunta → recuperación densa (top-500 → top-100)
         → re-ranking con cross-encoder (ms-marco-MiniLM-L-6-v2) → top-5
         → umbral de suficiencia (τ = 0.5)
              ├─ no supera τ → "el corpus no contiene información suficiente"
              └─ supera τ    → generación con Gemini (gemini-3.1-flash-lite)
         → respuesta con citas [n] + panel de evidencias
```

### Decisiones de diseño principales

- **Sin fragmentación (chunking):** el 99,96 % de los documentos cabe íntegro en la
  ventana del encoder; fragmentar degradaría el 99,96 % del corpus para atender al
  0,04 % restante.
- **Recuperación en dos etapas:** un bi-encoder no discrimina bien entre candidatos
  relevantes (rango de similitud ≈ 0,05); un cross-encoder amplía ese rango ≈17×,
  lo que permite fijar un umbral de suficiencia confiable.
- **Umbral $\tau = 0{,}5$:** corresponde a $\sigma(0)$, la frontera de decisión propia
  del cross-encoder — no un valor ajustado a las consultas de prueba.
- **`rag_core.py` como fuente única:** el mismo módulo se usa en la evaluación del
  notebook y en la aplicación desplegada, para que la sección de evaluación (I)
  describa exactamente el sistema que el usuario consulta.
- **Índice publicado por separado:** por límites de almacenamiento de los
  repositorios de Space en Hugging Face, `chroma_db/` se aloja en un repositorio de
  *dataset* y se descarga al arrancar el contenedor.

Cada decisión está justificada con evidencia medida en la sección correspondiente
del notebook (histogramas, tablas de recall, calibración de umbral, latencia).
