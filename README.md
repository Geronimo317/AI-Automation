# CL Pilates · Agente de atención en n8n

Proyecto integrador del curso **AI Automation Avanzado**. Es un sistema multi-agente en n8n que atiende los mensajes de un estudio de pilates (8 camas, de 8 a 13 y de 15 a 21, con clases de yoga y tai chi). Resuelve tres tipos de consulta: **cambios de turno**, **pagos de cuotas** e **interesados nuevos**. Todo lo demás se trata como consulta general.

El proyecto crece módulo a módulo sobre el mismo flujo. Este repositorio tiene las entregas en formato JSON.

## Contenido del repositorio

| Archivo | Qué es |
|---|---|
| `checkpoint1_geronimo_pinelle.json` | Checkpoint 1: agente base con una herramienta y log de observabilidad |
| `checkpoint4_geronimo_pinelle.json` | Checkpoint 4: Manager con integraciones Gmail, Airtable y Slack |
| `Worker_CAMBIO_TURNO.json` | Sub-workflow especialista en cambios de turno |
| `Worker_PAGO_CUOTA.json` | Sub-workflow especialista en pagos de cuotas |
| `Worker_INTERESADOS.json` | Sub-workflow especialista en interesados nuevos |
| `Worker_OTRO.json` | Sub-workflow para consultas generales (fallback) |
| `capturas/` | Evidencia de las credenciales OAuth2 conectadas y del borrador generado |

## Evolución por módulo

| Módulo | Qué se sumó |
|---|---|
| 1 · Agente base | AI Agent (Tools Agent) con Gemini a temperatura 0, límite de iteraciones, system prompt modular, una herramienta que lee las pautas de atención y log en Slack |
| 2 · Multi-agente | Patrón Manager-Worker: un Router clasifica la intención con taxonomía cerrada y un Switch deriva a 4 sub-workflows especialistas. Cada worker devuelve un JSON de contingencia si falla |
| 3 · Memoria | Memoria persistente en Airtable por cliente (Session_ID), contexto inyectado en el prompt del Router con delimitadores y un Resumidor que consolida la charla cada 6 mensajes |
| 4 · Integraciones | El canal de entrada pasa a ser una casilla de **Gmail**. Se suman los guardrails de la consigna (IF anti auto-reply, limpieza y validación del payload, Look up antes del Create) y la salida queda como **borrador** para aprobación humana |

## Checkpoint 4 · Cómo funciona

```
[Gmail Trigger] ──> [If_noreply] ──(auto-reply)──> [Fin - Correo ignorado]
                        │ (correo real)
                        ▼
                 [Limpiar_email] ──> [If_email_valido] ──(inválido)──> [Fin - Email invalido]
                                            │ (válido)
                                            ▼
                                     [Buscar_memoria]  (Look up en Airtable)
                                       ┌────┴─────┐
                                   no existe     existe
                                       ▼            ▼
                               [Crear_cliente] [contar_mensajes] ──(6 mensajes)──> [Resumidor] ──> [Cargar_resumen]
                                       └────────────┴──────────────────────────────────────────────────┘
                                                    ▼
                                           [Router_Intencion] ──> [Contrato_Handoff] ──> [Switch_Intencion]
                                                                                              │
                                     ┌──────────────────┬──────────────────┬─────────────────┤
                                     ▼                  ▼                  ▼                 ▼
                               Worker TURNOS      Worker PAGOS     Worker INTERESADOS   Worker OTRO
                                     └──────────────────┴────────┬─────────┴─────────────────┘
                                                                 ▼
                                                       [If_necesita_humano] ──(sí)──> [Preparar_log] ──> [Log_Trazabilidad (Slack)]
                                                                 │                                              │
                                                                 ▼                                              │
                                                          [Respuesta_Chat] <────────────────────────────────────┘
                                                                 │
                                                                 ▼
                                                         [Crear_borrador (Gmail · Create Draft)]
```

1. **Entrada.** Llega un correo a la casilla de soporte. El correo del remitente funciona como Session_ID.
2. **Filtro y limpieza.** Se descartan las respuestas automáticas. Después se deja solo remitente, asunto y cuerpo, y se valida que no vengan vacíos.
3. **Memoria / CRM.** Se busca al cliente en Airtable. Si existe se actualiza su registro y, si no, se crea. Cada 6 mensajes se genera un resumen consolidado.
4. **Router.** Clasifica la intención con el contexto del cliente inyectado en el prompt.
5. **Workers.** El especialista consulta sus pautas en Airtable y redacta la respuesta.
6. **Salida.** Si hubo un error o hace falta una persona, se avisa por Slack. La respuesta queda como borrador en Gmail, dentro del hilo original.

### Dónde se cumple cada criterio de la rúbrica

| Criterio | Dónde se ve en el flujo |
|---|---|
| **Conectividad segura (OAuth2)** | Gmail (`Gmail Trigger`, `Crear_borrador`), Airtable (`Buscar_memoria`, `Crear_cliente`, `contar_mensajes`, `Cargar_resumen` y la tool de pautas de los Workers) y Slack (`Log_Trazabilidad`) usan credenciales OAuth2 |
| **Mínimo privilegio** | Gmail solo lee correos entrantes y crea borradores, nunca envía. Airtable tiene solo los scopes `data.records:read`, `data.records:write` y `schema.bases:read`, con acceso a una única base. Slack solo publica en el canal de operaciones. Cada worker recibe únicamente el mensaje original y el resumen |
| **Bucle de auto-respuestas** | `If_noreply` (modo OR, sin distinguir mayúsculas): asunto con *Auto-reply*, *Out of office*, *Undeliverable*, *Respuesta automática* o *Fuera de la oficina*, o remitente con *no-reply@*, *noreply* o *no-responder@*. Si se cumple alguna, el flujo termina sin responder |
| **Error 400 (payload mal formado)** | `Limpiar_email` deja solo los campos necesarios y `If_email_valido` corta si el remitente no tiene "@" o si el cuerpo está vacío |
| **Error 409 (duplicados)** | `Buscar_memoria` busca por Session_ID antes de escribir: `If_cliente_existe` deriva a `Crear_cliente` (Create) o a `contar_mensajes` (Update) |
| **Limpieza antes de Slack** | `Preparar_log` arma un payload mínimo (sesión, intención, worker, estado, resumen y el mensaje recortado a 500 caracteres) |
| **Human-in-the-loop** | `Crear_borrador` usa la operación **Create Draft**: una persona del estudio revisa el borrador, lo edita si hace falta y recién ahí lo envía |

El lienzo tiene notas (sticky notes) que explican cada bloque: recorrido, conectividad, contención, Router, Workers y handoff, Resumidor y Human-in-the-loop.

## Stack

- **n8n** 2.x (self-hosted)
- **Google Gemini** (`gemini-3.1-flash-lite`, temperatura 0) para el Router, el Resumidor y los Workers. La credencial es una API key guardada en el panel de credenciales de n8n
- **Gmail** como canal de entrada y salida (borradores)
- **Airtable** como CRM y memoria de clientes (tabla `Memoria`) y como base de pautas de atención (tabla `Pautas`)
- **Slack** como canal de operaciones y log de trazabilidad

## Cómo importarlo

1. En n8n, importar primero los 4 `Worker_*.json` (**Workflows → Import from File**).
2. Importar `checkpoint4_geronimo_pinelle.json`.
3. Crear y asignar las credenciales: Gmail OAuth2, Airtable OAuth2, Slack OAuth2 y Google Gemini (API key). Los JSON no traen tokens: n8n solo exporta el nombre de cada credencial.
4. En los nodos `Call_*`, volver a elegir el Worker correspondiente, porque los IDs de workflow cambian al importar.
5. En los nodos de Airtable, apuntar a una base con las tablas `Memoria` (Session_ID, Nombre, Fecha de Actualización, Resumen Consolidado, Estado del Caso, Datos Clave, Cant_Mensajes) y `Pautas` (Tipo, Datos necesarios, Derivar cuando, Pautas).
6. Probar con **Test step** en cada nodo antes de activar el flujo.

## Pruebas realizadas

| Prueba | Resultado esperado |
|---|---|
| Correo con asunto "Out of office" | Termina en `Fin - Correo ignorado`, sin borrador |
| Pedido de cambio de turno desde un correo nuevo | Crea el cliente en Airtable y deja un borrador de respuesta en el hilo |
| Segundo correo del mismo remitente | Va por la rama Update (`contar_mensajes`), sin duplicar el registro |
| Reclamo por doble cobro de cuota | El worker marca `requiere_humano`, llega el log a Slack y se crea el borrador |
