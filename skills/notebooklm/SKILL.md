---
name: notebooklm
description: >-
  Gestiona cuadernos y fuentes en Google Gemini Notebook (NotebookLM) mediante el
  servidor MCP oficial (notebook.googleapis.com/mcp). Úsalo cuando el usuario pida
  listar, crear o renombrar cuadernos en NotebookLM, enviar URLs, videos de YouTube
  o textos/Markdown como fuentes, o verificar si las fuentes terminaron de procesarse.
---

# Gemini Notebook (NotebookLM) — Guía Operativa MCP

Este skill utiliza las 7 herramientas expuestas por el servidor MCP oficial de Google (`https://notebook.googleapis.com/mcp`):

## Herramientas disponibles
1. `list_notebooks`: Lista los cuadernos accesibles por la cuenta autenticada.
2. `get_notebook`: Obtiene los metadatos de un cuaderno específico por su `name` (`notebooks/...`).
3. `create_notebook`: Crea un nuevo cuaderno con el título indicado. Guarda siempre el identificador `name` devuelto.
4. `update_notebook`: Cambia el nombre visible de un cuaderno existente.
5. `create_source`: Añade una fuente a un cuaderno:
   - Páginas web públicas (sin muro de pago ni login).
   - Videos de YouTube públicos o no listados que tengan subtítulos.
   - Texto plano o Markdown (hasta 500,000 palabras / 1 MB).
6. `list_sources`: Lista el inventario de fuentes de un cuaderno.
7. `get_source`: Consulta el detalle y estado de procesamiento de una fuente (`PROCESSING`, `ACTIVE` o `FAILED`).

## Reglas y buenas prácticas
- **Procesamiento asíncrono**: Al agregar fuentes con `create_source`, el estado inicial es `PROCESSING`. Verifica con `get_source` o `list_sources` que pasen a `ACTIVE` e informa al usuario si alguna quedó en `FAILED`.
- **Límite de tasa**: No envíes más de 20 llamadas por minuto a `create_source`; si el usuario pide cargar una lista grande, agrúpalas con pausas breves.
- **Enlaces de Google Drive / Docs**: La API actual rechaza enlaces directos de `docs.google.com` o `drive.google.com` como URL web. Si tienes el contenido disponible vía `gdrive`, extráelo a Markdown/texto primero y súbelo como fuente de texto en `create_source`.
- **Alcance actual del servidor oficial**: El servidor MCP oficial en Public Preview no expone herramientas para borrar cuadernos/fuentes, subir binarios PDF por MCP, generar Audio Overviews ni hacer preguntas de chat al cuaderno.
