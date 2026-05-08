# TODO List: index-2-research-agent.html

## 1. Extracción y Preparación de Datos (Pilar 1)
- [ ] Definir `nodeData` para los nodos del Research Agent:
    - [ ] `START`: Entrada desde scoping.
    - [ ] `llm_call`: Detalle de Claude 3.5 Sonnet, herramientas vinculadas y actualización de `researcher_messages`.
    - [ ] `tool_node`: Ejecución de `tavily_search` y `think_tool`, actualización de mensajes.
    - [ ] `should_continue` (Decision): Lógica de inspección de `tool_calls`.
    - [ ] `compress_research`: Uso de GPT-4.1, generación de `compressed_research` y `raw_notes`.
    - [ ] `END`: Salida final.
- [ ] Asegurar formato HTML (<b>, <code>, <pre>) en los contenidos.

## 2. Generación de Mermaid Source (Pilar 2)
- [ ] Crear `mermaidSource` basado en el archivo `.md`.
- [ ] Añadir etiquetas descriptivas en las flechas (ej. "Update: researcher_messages").
- [ ] Aplicar clases para estilos (start_end, decision).

## 3. Estructura y Estilos (Pilar 3)
- [ ] Implementar `#app-container`, `#header`, `#graph-container` y `#tooltip`.
- [ ] Aplicar CSS de accesibilidad (alto contraste).
- [ ] Configurar `mermaidConfig` con `theme: 'base'` y colores forzados.

## 4. Lógica de Renderizado y Zoom (Pilar 4)
- [ ] Configurar D3.js para Pan & Zoom.
- [ ] Implementar prevención de "Pantallazo Negro" usando `viewBox`.
- [ ] Asegurar persistencia del estado de zoom (`currentTransform`) entre re-renderizados.
- [ ] Implementar `renderId` dinámico para evitar caché.

## 5. Interactividad y UX (Pilar 5)
- [ ] Configurar botones de control (Aumentar/Disminuir texto, Reset Zoom).
- [ ] Implementar detección de nodos mediante Event Delegation y Regex para IDs de Mermaid.
- [ ] Programar Tooltip "Cuadrante-Consciente" (ajuste automático a bordes de pantalla).
- [ ] Implementar "Puente de Hover" (300ms delay) para poder scrollear dentro del tooltip.

## 6. Validación Final
- [ ] Verificar que sea autocontenido (un único archivo HTML).
- [ ] Comprobar legibilidad de los bloques de código en los tooltips.
- [ ] Validar que no haya errores de consola en la inicialización.
