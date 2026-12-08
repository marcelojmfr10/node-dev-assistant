# AGENTS.md — NodeDevAssistant

Asistente CLI de documentación técnica con RAG, function calling y Claude API.

## Stack

- TypeScript 5.9.3
- OpenAI SDK 6.32.0
- Anthropic SDK 0.80.0

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm run dev` | `tsx src/index.ts` |
| `pnpm start` | `tsx src/index.ts` |
| `pnpm run review` | `tsx src/exercises/code-reviewer.ts` |
| `pnpm run ingest` | `tsx src/rag/ingest.ts` |
| `pnpm run demo` | `tsx src/agent/demo.ts` |
| `pnpm run build` | `tsc` |
| `pnpm run typecheck` | `tsc --noEmit` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/chat/` | CLI y conversación |
| `src/llm/` | Cliente Anthropic, prompts, streaming |
| `src/rag/` | chunker, embeddings, ingest, retriever, vector-store |
| `src/agent/ · src/tools/` | Agente, registro y ejecución de herramientas |
| `src/security/` | Guardrails |
| `data/` | Base vectorial `sqlite-vec` |

## Arquitectura

- Ingesta: documentos → chunks → embeddings OpenAI → SQLite vectorial.
- Consulta: retriever → contexto → Claude, con bucle de herramientas.

## Convenciones

- ESM + TypeScript ejecutado con tsx.
- Herramienta nueva: definición + ejecutor.

## Precauciones

- Ejecutar `ingest` antes de preguntar sobre documentos.
- Variables de entorno: `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `MODEL_PROVIDER`, `ANTHROPIC_MODEL`, `OPENAI_MODEL`, `OPENAI_EMBEDDING_MODEL`, `DOCS_PATH`, `DB_PATH`, `RAG_TOP_K`. No versionar valores reales.

Más detalle en [README.md](./README.md).
