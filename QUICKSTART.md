# 🗄️ QuickStart — AI Content Vault Factory (1 página, 5 pasos)

> Versión 1.2.0 · 2026-12-03

## Paso 0 — Qué necesitas (todo gratis)

| Herramienta | Qué hace | Alternativa |
|---|---|---|
| Obsidian | Abrir la carpeta como bóveda | Cualquier editor Markdown |
| OpenCode | Ejecutar el agente `content-pipeline` | Gemini web (fallback) |
| Ollama | Correr el modelo local (opcional) | Gemini (envía texto a Google) |
| CapCut + Canva | Voz y edición | Las que ya uses |

## Paso 1 — Abrir la bóveda

Obsidian → **Open folder as vault** → esta carpeta.

## Paso 2 — Instalar el agente

Copia `_agente/content-pipeline.md` a:

- Windows: `C:\Users\TU_USUARIO\.config\opencode\agents\content-pipeline.md`
- macOS/Linux: `~/.config/opencode/agents/content-pipeline.md`

## Paso 3 — Tener un modelo local

```powershell
ollama pull llama3.2:3b
ollama list
```

El modelo debe empezar por `ollama/`. Si no, no es local.

## Paso 4 — Generar el primer guion

```powershell
opencode run --agent content-pipeline -m ollama/llama3.2:3b "Genera un guion desde Ideas/mi-idea.md usando Guion-Template.md"
```

## Paso 5 — Generar los 5 formatos y pasar QA

1. `Prompts/03-repurposing.md` → 5 formatos desde el guion.
2. `Automation/QA-Gate.md` → 10 checks.
3. Si QA pasa → `estado: qa` → grabar → publicar manualmente (`Automation/Publicacion.md`).

## Errores comunes

| Error | Solución |
|---|---|
| `opencode: command not found` | Instala OpenCode, reinicia terminal |
| Modelo no encontrado | `ollama pull llama3.2:3b` y `-m ollama/llama3.2:3b` |
| No es local | Usa `-m ollama/<modelo>` |
| Guion genérico | Añade herramienta, dolor y resultado concretos |

## Tiempo objetivo

- Idea → guion: <10 min · guion → 5 formatos: <10 min · QA: humano. **Total reproducibilidad objetivo: <30 min con revisión.**

> Si no puedes reproducir el resultado en 10 minutos, el producto no está listo para vender.
