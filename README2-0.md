# Readme 2.0 - Deep Agents from Scratch (Windows 10 + DeepSeek)

Este flujo de trabajo omite los servidores locales de Jupyter y adapta el proyecto para ejecutarse directamente en VS Code, redirigiendo el tráfico del SDK de OpenAI hacia la API de DeepSeek.

### 1. Instalación del Gestor `uv` (PowerShell)

Si aún no tienes instalado el gestor de paquetes `uv`, abre PowerShell y ejecuta:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

_Verifica la instalación ejecutando `uv --version`._

### 2. Clonar el Repositorio y Sincronizar

Descarga el código y deja que `uv` construya el entorno virtual de forma aislada.

```powershell
git clone https://github.com/langchain-ai/deep-agents-from-scratch.git
cd deep-agents-from-scratch
uv sync
```

### 3. Activar el Entorno Virtual en la Terminal

Para que tu terminal muestre explícitamente que estás dentro del entorno virtual `(deep-agents-from-scratch)`, actívalo manualmente.

Si Windows te da un error de permisos (letras rojas indicando que la ejecución de scripts está deshabilitada), ejecuta esto una sola vez para darle permisos a tu usuario:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Luego, activa el entorno:

```powershell
.\.venv\Scripts\activate
```

_Tu prompt debe cambiar y verse similar a esto:_ `(deep-agents-from-scratch) PS D:\...\deep-agents-from-scratch-main>`

### 4. Configurar el Kernel en VS Code

Ya que las extensiones de Jupyter están instaladas en el editor, no es necesario levantar un servidor desde la terminal.

1. Abre la carpeta del proyecto en VS Code (`code .`).
2. Abre el notebook correspondiente (ej. `0_create_agent.ipynb`).
3. En la esquina superior derecha, haz clic en **Select Kernel** (Seleccionar Kernel).
4. Elige **Python Environments**.
5. Selecciona la ruta del intérprete que `uv` acaba de crear: **`.venv\Scripts\python.exe`**.

### 5. Configuración del Archivo `.env` (DeepSeek Hack)

Crea tu archivo de variables de entorno a partir de la plantilla:

```powershell
copy example.env .env
```

**Regla estricta:** La API de DeepSeek es compatible con el SDK de OpenAI, pero _no_ con el de Anthropic. Para no reescribir toda la lógica de LangGraph, engañaremos al entorno inyectando la URL base de DeepSeek en las variables de OpenAI.

Abre el archivo `.env` y configúralo exactamente así:

```env
# Búsqueda web (Obligatorio para los agentes de investigación)
TAVILY_API_KEY="tu_llave_de_tavily_aqui"

# Engaño para usar DeepSeek a través de la librería de OpenAI
OPENAI_API_KEY="tu_llave_de_deepseek_aqui"
OPENAI_API_BASE="https://api.deepseek.com/v1"

# ANTHROPIC_API_KEY (Ignorar o comentar, no funciona con DeepSeek)

# LangSmith (Opcional, para rastrear los tool calls)
LANGSMITH_API_KEY="tu_llave_de_langsmith_aqui"
LANGSMITH_TRACING="true"
LANGSMITH_PROJECT="deep-agents-from-scratch"
```
