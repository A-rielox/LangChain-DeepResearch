# Documentación Técnica del Grafo: Research Agent

Este documento describe el flujo de ejecución del agente de investigación implementado en el notebook `2_research_agent.ipynb`. El agente utiliza un bucle de razonamiento y uso de herramientas para recolectar y sintetizar información web.

---

## BLOQUE 1: DICCIONARIO DE NODOS (Nivel de Detalle Extremo)

### 1. [llm_call] (Razonamiento y Toma de Decisiones)

- **Qué pasa en el código:** Este es el nodo central de inteligencia. Invoca al modelo `anthropic:claude-sonnet-4-20250514` (vinculado con las herramientas `tavily_search` y `think_tool`). Utiliza el `research_agent_prompt` para guiar al modelo a decidir si necesita más información o si ya puede responder.
- **Evolución del Estado (State):** Añade un nuevo mensaje de tipo `AIMessage` a la lista **researcher_messages**. Este mensaje puede contener `tool_calls` o una respuesta final en texto.
- **Destino / Retorno:** El flujo se dirige hacia el borde condicional `should_continue`.

### 2. [tool_node] (Ejecución de Herramientas)

- **Qué pasa en el código:** Recupera las llamadas a herramientas (`tool_calls`) del último mensaje del LLM. Itera sobre ellas y las ejecuta utilizando `tools_by_name`.
    - `tavily_search`: Realiza búsquedas web, extrae contenido y lo resume.
    - `think_tool`: Registra una reflexión estratégica del agente.
- **Evolución del Estado (State):** Añade una lista de `ToolMessage` a **researcher_messages**, cada uno con el `observation` (resultado) de la herramienta correspondiente.
- **Destino / Retorno:** Retorna forzosamente al nodo `llm_call` para que el modelo procese los nuevos resultados.

### 3. [compress_research] (Sintetización Final)

- **Qué pasa en el código:** Se ejecuta cuando el LLM decide que tiene suficiente información. Utiliza un modelo más económico o especializado (`openai:gpt-4.1` con un límite alto de tokens) para procesar toda la trayectoria de la investigación. Emplea `compress_research_system_prompt` y `compress_research_human_message` para generar un resumen ejecutivo.
- **Evolución del Estado (State):**
    - Actualiza **compressed_research** con el resumen generado.
    - Concatena todos los contenidos de los mensajes de herramientas y del AI en una sola cadena y la añade a la lista **raw_notes**.
- **Destino / Retorno:** Finaliza la ejecución del grafo (`END`).

### 4. [should_continue] (Router Condicional)

- **Qué pasa en el código:** Una función lógica que inspecciona el último mensaje en **researcher_messages**.
- **Lógica:**
    - Si el mensaje contiene `tool_calls` -> Va a `tool_node`.
    - Si no contiene `tool_calls` -> Va a `compress_research`.
- **Evolución del Estado (State):** No muta el estado, solo decide la dirección del flujo.

---

## BLOQUE 2: CÓDIGO MERMAID

```mermaid
graph TD
    %% Definición de Nodos
    Start(("START"))
    End(("END"))

    LLM_Call["llm_call<br/>(Claude Sonnet + Tools)"]

    Decision{"¿Necesita más<br/>información?"}

    Tool_Node["tool_node<br/>(tavily_search, think_tool)"]

    Compress["compress_research<br/>(GPT-4.1 Summary)"]

    Pause["think_tool<br/>(Interrupción Lógica)"]

    %% Conexiones y Flujo
    Start --> LLM_Call

    LLM_Call --> Decision

    Decision -- tool_calls existentes --> Tool_Node
    Decision -- No hay tool_calls --> Compress

    Tool_Node -->|Update: researcher_messages| LLM_Call

    Compress -->|Update: compressed_research, raw_notes| End
    %% Estilización (Opcional pero ayuda a la claridad)
    style Start fill:#f9f,stroke:#333,stroke-width:2px
    style End fill:#f9f,stroke:#333,stroke-width:2px
    style Decision fill:#fff4dd,stroke:#d4a017,stroke-width:2px
    style Tool_Node fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    style Compress fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```
