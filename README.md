# Gemini Notebook (NotebookLM) Plugin para Google Antigravity

Plugin para conectar **Google Antigravity** con el servidor MCP remoto oficial de **Gemini Notebook / NotebookLM** (`https://notebook.googleapis.com/mcp`).

## Requisitos previos
1. **Cuenta personal de Google (`@gmail.com`)** (durante la *Public Preview* las cuentas de Google Workspace aún no están soportadas en esta API gratuita).
2. Haber iniciado sesión al menos una vez en [notebook.google.com](https://notebook.google.com) con esa cuenta.
3. Un proyecto en [Google Cloud Console](https://console.cloud.google.com/) con **Gemini Notebook API** habilitada y un cliente OAuth 2.0 tipo **Web application** con el Redirect URI:
   - `https://antigravity.google/oauth-callback`

## Instalación en Antigravity
1. Abre **Customizations → Plugins → + Install from URL** e ingresa la URL de este repositorio.
2. En **Customizations → Installed**, activa **Gemini Notebook (NotebookLM)** e introduce tus 3 variables (`GCP_PROJECT_ID`, `OAUTH_CLIENT_ID`, `OAUTH_CLIENT_SECRET`).
3. Haz clic en **Authenticate**, autoriza tu cuenta de Google en el navegador e inicia una nueva conversación.
