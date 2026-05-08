# Documentación Técnica: Grafo de Scoping (1_scoping.ipynb)

Este documento detalla la arquitectura y el flujo de ejecución del grafo de "Scoping Research" definido en el notebook `1_scoping.ipynb`. El objetivo de este sub-grafo es recolectar el contexto necesario del usuario antes de iniciar la fase de investigación profunda.

---

## BLOQUE 1: DICCIONARIO DE NODOS (Nivel de Detalle Extremo)

### **Estado del Grafo (AgentState)**
El estado centraliza la información compartida entre nodos.
- **messages**: `Annotated[Sequence[BaseMessage], add_messages]` - Historial de conversación.
- **research_brief**: `Optional[str]` - El resumen estructurado de la investigación a realizar.
- **supervisor_messages**: `Annotated[Sequence[BaseMessage], add_messages]` - Mensajes para la coordinación con el agente supervisor.
- **raw_notes**: `Annotated[list[str], operator.add]` - Notas sin procesar (acumulativas).
- **notes**: `Annotated[list[str], operator.add]` - Notas estructuradas (acumulativas).
- **final_report**: `str` - El reporte final generado.

---

### **1. Título del Nodo: [clarify_with_user] (Clarificación con el Usuario)**
- **Qué pasa en el código:** 
  Este nodo actúa como un guardián lógico. Utiliza un LLM configurado con salida estructurada (`ClarifyWithUser`) para analizar el historial de `messages`. El modelo decide si la petición del usuario es lo suficientemente clara para proceder.
  - Si falta información (acrónimos desconocidos, falta de límites), genera una pregunta.
  - Si hay suficiente información, genera un mensaje de verificación.
- **Evolución del Estado (State):** 
  Añade un nuevo `AIMessage` a la lista **messages**. Este mensaje contiene o la pregunta de aclaración o la confirmación de inicio.
- **Destino / Retorno:** 
  Utiliza el objeto `Command` para control de flujo dinámico:
  - `goto=END`: Si `need_clarification` es `True`. Se detiene para esperar la respuesta del usuario.
  - `goto="write_research_brief"`: Si `need_clarification` es `False`.

---

### **2. Título del Nodo: [write_research_brief] (Generación del Brief de Investigación)**
- **Qué pasa en el código:** 
  Transforma todo el historial de conversación en un objetivo de investigación formal y detallado. Utiliza salida estructurada (`ResearchQuestion`) para asegurar que el brief sea conciso y útil para el agente investigador.
- **Evolución del Estado (State):** 
  - **research_brief**: Se sobreescribe con el contenido generado por el LLM.
  - **supervisor_messages**: Se añade un nuevo `HumanMessage` que contiene el brief, notificando al supervisor que el alcance está definido.
- **Destino / Retorno:** 
  Retorna un diccionario con las actualizaciones del estado. El flujo continúa hacia el nodo `END` definido en la construcción del grafo.

---

## BLOQUE 2: CÓDIGO MERMAID

```mermaid
graph TD
    %% Definición de Estilos
    classDef start_end fill:#f9f,stroke:#333,stroke-width:2px;
    classDef node_logic fill:#fff,stroke:#333,stroke-width:1px;
    classDef decision fill:#fffbe6,stroke:#d4b106,stroke-width:2px;
    classDef interrupt fill:#fff1f0,stroke:#f5222d,stroke-width:2px;

    %% Nodos
    START((START)):::start_end
    END((END)):::start_end
    
    clarify_node[clarify_with_user<br/>Assess info sufficiency]:::node_logic
    logic_check{Decision: Need Clarification?}:::decision
    
    write_brief[write_research_brief<br/>Transform history to Brief]:::node_logic

    %% Flujo
    START --> clarify_node
    clarify_node --> logic_check

    logic_check -- "| need_clarification == True <br/> Update: messages (Question) |" --> END
    
    logic_check -- "| need_clarification == False <br/> Update: messages (Verification) |" --> write_brief

    write_brief -- "| Update: research_brief, <br/> supervisor_messages |" --> END

    %% Anotaciones de Interrupción
    subgraph Legend
        interrupt_style[Human Interaction / End Process]:::interrupt
    end
```
