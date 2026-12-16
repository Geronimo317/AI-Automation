# Asistente agéntico de mensajería en n8n

Proyecto final integrador del curso **AI Automation Avanzado** (cohorte 2026), de Gerónimo Pinelle.

Es un sistema multi-agente en n8n que atiende el bot de Telegram de un estudio de Pilates, yoga y tai chi. Recibe consultas en texto o en notas de voz y resuelve tres tipos de pedido: **cambios de turno**, **pagos de cuotas** e **interesados nuevos**. Todo lo demás se trata como consulta general. Ninguna respuesta se envía sin pasar antes por un supervisor (AI-as-a-Judge), y los casos sensibles quedan en una cola de aprobación humana en Slack.

El proyecto creció módulo a módulo sobre el mismo flujo. La versión final está en `final/`. Las versiones intermedias que se entregaron están en `checkpoints/`.

## Contenido del repositorio

| Ruta | Qué es |
|---|---|
| `Pinelle_Geronimo_ProyectoFinal_AI_Experto.pdf` | Informe final (DMSA): arquitectura, auditoría del supervisor, ROI, stack y gobernanza de datos |
| `final/checkpoint11_geronimo_pinelle.json` | Manager: entrada, memoria, router, juez, revisión humana y salida |
| `final/Worker_CAMBIO_TURNO.json` | Worker de cambios y recuperación de clases |
| `final/Worker_PAGO_CUOTA.json` | Worker de cuotas, medios de pago y comprobantes |
| `final/Worker_INTERESADOS.json` | Worker de precios, horarios y clase de prueba |
| `final/Worker_OTRO.json` | Worker de consultas generales y reclamos |
| `final/Tool_buscar_reglamento.json` | Búsqueda en el reglamento indexado en LlamaCloud, con documento y página |
| `final/SUPERVISOR_Judge.json` | Supervisor que puntúa cada respuesta con una rúbrica en JSON |
| `final/Alertas_error.json` | Error Workflow: avisa en Slack ante cualquier falla |
| `checkpoints/` | Exports de los checkpoints 1 y 4 |
| `Capturas/` | Evidencia de cada entrega; `Capturas/11` es la versión final |

## Arquitectura

![Arquitectura](Capturas/11/diagrama_arquitectura.png)

1. **Entrada asincrónica.** El Telegram Trigger responde al instante y `Acuse_recibo` confirma la recepción a la persona mientras el resto del flujo trabaja en segundo plano.
2. **Control de entrada.** `Crear_trace_id` asigna el identificador de traza y `Control_duplicados` descarta los reenvíos, usando como clave el identificador del chat y el del mensaje. `Tipo_mensaje` acepta audios de hasta 60 s y textos de hasta 1.000 caracteres. El resto recibe un aviso y queda registrado como rechazo.
3. **Normalización.** Los audios se transcriben con Groq (whisper-large-v3). Texto y audio se unifican en `Limpiar_email`.
4. **Memoria persistente.** Airtable guarda una fila por persona (Session_ID). Cada 6 mensajes, un resumidor consolida los hechos accionables.
5. **Router.** Gemini flash-lite a temperatura 0 clasifica la intención y `Contrato_Handoff` arma el paquete para el worker.
6. **Workers.** Son cuatro sub-workflows. Leen sus pautas en Airtable, consultan el reglamento y citan la página del manual. Si el dato no está documentado, responden "No sé".
7. **Supervisor.** `SUPERVISOR_Judge` devuelve `exactitud_factual`, `estado_veredicto`, `errores` y `justificacion`:
   - **ACEPTADO** (5, o 4 en consultas generales y de interesados): la respuesta se envía.
   - **CORREGIR**: el caso vuelve al worker con la crítica, como máximo dos veces.
   - **RECHAZADO** (1, reclamos, reintegros o datos de pago): la respuesta se congela y pasa a Slack con los botones Aprobar y Editar.
8. **Salida y registro.** La respuesta sale por Telegram. `Registrar_Log` escribe una fila en la tabla Logs con el trace_id, el veredicto, la latencia y la intervención humana.

El `trace_id` (`{{ $execution.id }}-{{ $now.toMillis() }}`) viaja por los workers, el juez, los avisos de Slack y las tablas Evaluaciones y Logs. Con ese valor se reconstruye el recorrido completo de cada consulta.

## Criterios de aceptación

| Criterio | Dónde se cumple |
|---|---|
| Webhook con respuesta inmediata y proceso asincrónico | Telegram Trigger + `Acuse_recibo` en paralelo |
| Supervisor obligatorio antes de consolidar | `SUPERVISOR_Judge` en todas las ramas; respuesta y log después del veredicto |
| Despacho a un canal externo | Telegram para la persona, Slack para el equipo |
| Arquitectura modular Manager-Worker | 7 sub-workflows con contrato fijo |
| RAG con citas de metadatos reales y "No sé" | `Tool_buscar_reglamento` devuelve documento, páginas y fragmento; regla de "No sé" en los workers |
| Reintentos y fallas sin duplicar | `Control_duplicados`, tope de 2 correcciones, salidas de error en Groq, workers y juez |
| Alertas ante caídas de APIs | `Alertas_error` asignado a los 8 workflows, más `Slack_juez_caido` |

## Instalación

1. Importar los 8 JSON de `final/` en n8n 2.x. Primero los sub-workflows y después el Manager.
2. Crear las credenciales en el gestor de n8n:
   - Telegram (token del bot)
   - Google Gemini (clave de API)
   - Airtable (OAuth2)
   - Slack (OAuth2)
   - Groq (encabezado `Authorization: Bearer`)
   - LlamaCloud (encabezado `Authorization: Bearer`)
3. Volver a elegir en cada nodo `Call_*` el sub-workflow que corresponde. También hay que elegir la base y las tablas de Airtable y el canal de Slack.
4. En la configuración de cada workflow, elegir `Alertas_error` como Error Workflow.
5. Definir `WEBHOOK_URL` con la URL pública de la instancia, para que Telegram pueda llamar al webhook.

**Tablas de Airtable**

- **Memoria:** Session_ID, Nombre, Fecha de Actualización, Resumen Consolidado, Estado del Caso, Datos Clave, Cant_Mensajes.
- **Pautas:** Tipo, Datos necesarios, Derivar cuando, Pautas.
- **Evaluaciones:** Fecha, Session_ID, Intent, Pregunta, Respuesta, Exactitud, Veredicto, Errores, Justificacion, Intento, traceId.
- **Logs:** traceId, timestamp, Session_ID, workflow, nodeName, intencion, canal, toolOutput, systemPromptSnapshot, confidenceScore, veredicto, intentos, tokens_in, tokens_out, coste_usd, latencia_s, hitl, estado y error_detalle.

## Seguridad

Los JSON no contienen claves: n8n exporta las credenciales solo por nombre. Antes de publicar se hicieron tres cambios en los exports:

- se borraron los datos de prueba fijados (pin data);
- se reemplazó el identificador de chat de prueba por ceros;
- se quitó el nombre comercial del estudio de los prompts.

## Evolución por módulo

| Módulo | Qué se sumó |
|---|---|
| 1 · Agente base | AI Agent con Gemini a temperatura 0, system prompt modular, herramienta de pautas y log en Slack |
| 2 · Multi-agente | Patrón Manager-Worker: un router con taxonomía cerrada y 4 sub-workflows con JSON de contingencia |
| 3 · Memoria | Memoria persistente en Airtable por Session_ID y un resumidor cada 6 mensajes |
| 4 · Integraciones | Credenciales OAuth2 (Gmail, Airtable, Slack), guardrails de entrada y salida como borrador |
| 5 · RAG | Reglamento indexado en LlamaCloud (top_k 3, corte 0,3) y respuesta "No sé" |
| 6 · Voz | Entrada por Telegram con notas de voz transcritas con Groq |
| 7 · Diseño | Red de agentes, metas de negocio y plan de despliegue |
| 8 · Supervisor | `SUPERVISOR_Judge`, reintentos con crítica y escalado a Slack con Aprobar/Editar |
| 9 · Gobernanza | trace_id, tabla Logs, panel de KPIs y análisis de TCO |
| 10 · Propuesta comercial | Brochure técnico-comercial con ROI y roadmap |
| 11 · Final | Texto y audio en un solo flujo, acuse inmediato, idempotencia, Error Workflow, citas con página, supervisor en todas las ramas y salida solo en texto |
