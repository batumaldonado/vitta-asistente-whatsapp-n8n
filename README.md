# 🏃‍♀️ Vitta Sport · Asistente autónomo de WhatsApp con IA y RAG

Proyecto final del curso de **AI Automation con n8n**.

Sistema de automatización que atiende los mensajes de WhatsApp de **Vitta Sport**, una marca argentina (ficticia) de indumentaria deportiva para mujeres con talles del S al 5XL. Un **AI Agent** que corre **en forma local con Ollama** lee cada mensaje, recupera la información oficial de la marca desde una **base de conocimiento vectorial (RAG en Supabase)**, consulta el estado de los pedidos en **Google Sheets** y **decide** qué hacer: responder, pedir más datos o derivar el caso a una persona del equipo, con registro en una planilla y aviso por mail si es urgente.

---

## Índice

1. [Caso de negocio y ROI](#1-caso-de-negocio-y-roi)
2. [Arquitectura de la solución](#2-arquitectura-de-la-solución)
3. [Fuentes de entrada y salidas](#3-fuentes-de-entrada-y-salidas)
4. [Elección del modelo: local vs. nube](#4-elección-del-modelo-local-vs-nube)
5. [Estrategia de RAG: Vector Store y embeddings](#5-estrategia-de-rag-vector-store-y-embeddings)
6. [Por qué un AI Agent con RAG y no un nodo de IA simple](#6-por-qué-un-ai-agent-con-rag-y-no-un-nodo-de-ia-simple)
7. [Manejo de errores y casos límite](#7-manejo-de-errores-y-casos-límite)
8. [System prompt del agente](#8-system-prompt-del-agente)
9. [Pruebas realizadas](#9-pruebas-realizadas)
10. [Capturas](#10-capturas)
11. [Cómo ejecutar el proyecto](#11-cómo-ejecutar-el-proyecto)
12. [Estructura del repositorio](#12-estructura-del-repositorio)

---

## 1. Caso de negocio y ROI

### El proceso manual

Vitta Sport vende online y en un showroom. Por WhatsApp recibe todos los días consultas que hoy responde una persona del equipo a mano:

- **Preguntas frecuentes:** talles, envíos, medios de pago, cambios, showroom, cuidado de las prendas.
- **Estado de pedidos:** "¿dónde está mi pedido 1045?", lo que obliga a abrir la planilla, buscar el pedido y copiar el estado y el código de seguimiento.
- **Reclamos:** productos fallados, pedidos demorados, pedidos de cambio. Estos casos sí necesitan una persona, pero hoy se mezclan con todo lo demás y se pueden perder.

### Estimación del ROI (valores estimados para el caso)

| Variable | Supuesto |
|---|---|
| Mensajes por día | 60 |
| Mensajes repetitivos (preguntas frecuentes + estado de pedido) | 70% → 42 por día |
| Tiempo manual por mensaje repetitivo (leer, buscar, responder) | 3 minutos |
| Tiempo manual diario en mensajes repetitivos | 42 × 3 = **126 min/día (≈ 2,1 h)** |
| Días hábiles por mes | 22 |
| **Horas ahorradas por mes** | **≈ 46 horas** |
| Tiempo de implementación | ≈ 20 horas (diseño, construcción y pruebas) |
| Costo operativo del sistema | **$0 en licencias**: n8n self-hosted, Ollama local, plan gratuito de Supabase y Google Sheets. Solo el consumo eléctrico del equipo. |
| **Recupero de la inversión** | **Menos de 1 mes** (20 h invertidas vs. 46 h ahorradas por mes) |

Además del tiempo, hay beneficios que no se miden en horas:
- **Atención las 24 horas**: las clientas reciben respuesta fuera del horario del equipo (lunes a viernes de 9 a 18).
- **Los reclamos no se pierden**: cada derivación queda registrada en una planilla con prioridad, y los urgentes llegan por mail al instante.
- **Respuestas consistentes**: siempre con la información oficial de la marca.

### Por qué escala mejor que el proceso manual

El tiempo manual crece en forma lineal con la cantidad de mensajes: el doble de consultas requiere el doble de horas de una persona. El sistema responde cada mensaje en pocos segundos, sin costo por mensaje y sin que el equipo tenga que intervenir en las consultas repetitivas. La persona del equipo pasa a ocuparse solo de los casos que **el agente le deriva**.

### Límites del ROI: cuándo deja de tener sentido

- **Volumen muy bajo** (menos de unos 10 mensajes por día): el ahorro de tiempo no justifica mantener el sistema.
- **Casos mayoritariamente complejos**: si casi todos los mensajes fueran reclamos que igual terminan en una persona, la automatización aporta poco más que el registro.
- **Volumen muy alto con hardware local**: un modelo local en una sola computadora procesa los mensajes de a uno. Con miles de mensajes por día habría que invertir en un servidor con GPU o pasar a un modelo en la nube, y el cálculo de costos cambia (ver [sección 4](#4-elección-del-modelo-local-vs-nube)).
- **Costos de WhatsApp Business en producción**: la API oficial de Meta cobra por conversación. En este prototipo el canal se simula con un webhook, pero en producción hay que sumar ese costo.

---

## 2. Arquitectura de la solución

El sistema está compuesto por **3 workflows de n8n**:

| Workflow | Función |
|---|---|
| **1. Ingesta** | Carga el documento de preguntas frecuentes en la base de conocimiento vectorial (se ejecuta una vez o cuando cambia la información). |
| **2. Asistente de WhatsApp** | El flujo principal: recibe cada mensaje, recupera contexto, consulta pedidos, el agente decide y se ejecutan las salidas. |
| **3. Avisos de errores** | Workflow con *Error Trigger*: avisa por mail si el asistente falla de forma inesperada. |

### Flujo del asistente (workflow 2)

```mermaid
flowchart LR
    A[Webhook<br/>mensaje de WhatsApp] --> B[Normalizar mensaje]
    B --> C{¿Mensaje válido?}
    C -- no --> C2[Aviso mensaje inválido] --> R
    C -- sí --> D[Buscar en base de conocimiento<br/>Supabase + Embeddings Ollama]
    D --> E[Armar contexto<br/>+ detectar número de pedido]
    E --> F{¿Menciona un pedido?}
    F -- sí --> G[Buscar pedido en<br/>Google Sheets] --> H[Sumar datos del pedido] --> I
    F -- no --> I[AI Agent<br/>qwen2.5:7b en Ollama<br/>+ memoria por número]
    I -- error --> K
    I --> J[Interpretar respuesta]
    J --> V{¿Respuesta válida?}
    V -- no --> K[Respuesta de respaldo]
    V -- sí --> R[Responder por WhatsApp]
    K --> R
    V -- sí --> L{¿Derivar a una persona?}
    K --> L
    L -- sí --> M[Registrar derivación<br/>Google Sheets] --> N{¿Prioridad alta?}
    N -- sí --> O[Avisar al equipo<br/>Gmail]
```

### Componentes

| Pieza | Tecnología | Dónde corre |
|---|---|---|
| Orquestación | n8n (self-hosted, `npx n8n`) | Local |
| Modelo de lenguaje del agente | `qwen2.5:7b` vía Ollama | Local |
| Modelo de embeddings | `nomic-embed-text` vía Ollama (768 dimensiones) | Local |
| Vector Store | Supabase (Postgres + pgvector), tabla `documents_ollama` | Nube (plan gratuito) |
| Base de pedidos y registro de derivaciones | Google Sheets ("pedidos" y "derivaciones") | Nube |
| Aviso al equipo | Gmail | Nube |
| Canal de entrada/salida | Webhook (simula WhatsApp Business) | Local |

---

## 3. Fuentes de entrada y salidas

### Entradas (más de una fuente)

1. **Webhook**: recibe el mensaje de la clienta (`from` = número, `message` = texto). En producción, la WhatsApp Cloud API de Meta envía cada mensaje a esta misma URL.
2. **Google Sheets, hoja "pedidos"**: cuando el mensaje menciona un número de pedido de 4 dígitos, el flujo busca su estado, transportista, código de seguimiento y fecha estimada.
3. **Supabase (Vector Store)**: base de conocimiento con la información oficial de la marca, consultada por similitud semántica en cada mensaje.

### Salidas (orientadas a un caso real)

1. **Respuesta a la clienta** (*Respond to Webhook*): un JSON con el número de destino y el mensaje a enviar. En producción se reemplaza por el nodo *WhatsApp Business Cloud → Send Message*.
2. **Fila en Google Sheets, hoja "derivaciones"**: cada caso derivado queda registrado con fecha, número, mensaje, intención, prioridad, motivo, número de pedido y estado "pendiente". El equipo trabaja desde esa planilla.
3. **Mail al equipo (Gmail)**: solo para las derivaciones de **prioridad alta** (producto fallado, pedido demorado o perdido, clienta enojada).

---

## 4. Elección del modelo: local vs. nube

Para el agente principal elegí un **modelo local**: **`qwen2.5:7b` corriendo en Ollama**. Los embeddings también son locales: **`nomic-embed-text`**.

| Criterio | Modelo local (Ollama) | Nube (OpenAI / Anthropic / Gemini) | Decisión |
|---|---|---|---|
| **Privacidad de los datos** | Los mensajes de las clientas, sus números de teléfono y los datos de sus pedidos **nunca salen del equipo** para ser procesados. | Cada mensaje viaja a los servidores del proveedor. | ✅ Local. El proceso maneja datos personales (teléfonos, nombres, pedidos). |
| **Costo según volumen** | Sin costo por mensaje: el costo es fijo (el equipo y la electricidad). | Se paga por token: el costo crece con cada mensaje. | ✅ Local. Con ~60 mensajes por día, el costo es cero y no hay sorpresas en la factura. |
| **Independencia de proveedores** | No depende de API keys, cambios de precio, límites de uso ni caídas de servicio de terceros. | Depende de la disponibilidad y las políticas del proveedor. | ✅ Local. |
| **Calidad y velocidad** | Un modelo de 7B es menos capaz: sigue peor instrucciones largas y usa peor las herramientas. | Modelos más grandes, más precisos y más rápidos. | ⚠️ Se compensa con el diseño del flujo (ver abajo). |

**Cómo compensé las limitaciones del modelo local.** Durante las pruebas detecté que `qwen2.5:7b`, con un system prompt largo:
1. **no llamaba de forma confiable a las herramientas** (respondía de memoria, por ejemplo "3 a 5 días" en vez de "3 a 7"), y
2. cuando se le pedía responder en **JSON**, Ollama interpretaba la respuesta como un intento de usar una herramienta y la descartaba, así que el agente devolvía una **respuesta vacía**.

La solución fue un diseño más robusto:
- La **recuperación de contexto (RAG) y la consulta del pedido se hacen siempre antes del agente**, en forma determinística, y su resultado se le pasa junto con el mensaje. El agente no puede "olvidarse" de buscar.
- El agente responde en **6 líneas con etiquetas** (`INTENCION:`, `DERIVAR:`, `PRIORIDAD:`, `MOTIVO:`, `PEDIDO:`, `RESPUESTA:`) en lugar de JSON, y un nodo **Code** las convierte en datos estructurados y limpia texto sobrante.
- Parámetros del modelo: temperatura `0.2` (respuestas consistentes) y contexto `8192` tokens.

**Si el volumen se multiplicara**, por ejemplo por 10 o más, la decisión se revisaría: un solo equipo procesa los mensajes de a uno y se formarían colas. Las opciones serían un servidor con GPU o un modelo en la nube para el agente, manteniendo los embeddings locales.

---

## 5. Estrategia de RAG: Vector Store y embeddings

| Decisión | Elección | Motivo |
|---|---|---|
| Documento base | Guía de preguntas frecuentes de Vitta Sport (productos, talles, envíos, showroom, pagos, cambios y devoluciones, cuidado de prendas, atención al cliente) | Es la información oficial que hoy el equipo repite a mano. |
| Fragmentación (*chunking*) | **Recursive Character Text Splitter**: 500 caracteres, 50 de superposición | Cada fragmento queda con aproximadamente un tema completo (por ejemplo, "ENVÍOS"). La superposición evita cortar una idea a la mitad. Resultado: **6 fragmentos**. |
| Modelo de embeddings | **`nomic-embed-text`** (Ollama, local), vectores de **768 dimensiones** | Gratuito, local (privacidad) y liviano (~270 MB). **El mismo modelo se usa en la ingesta y en la búsqueda**, condición necesaria para que los vectores sean comparables. |
| Vector Store | **Supabase** (Postgres + extensión `pgvector`), tabla `documents_ollama` y función `match_documents_ollama` (similitud por coseno) | Persistente, gratuito y fácil de inspeccionar desde el Table Editor. |
| Recuperación | Los **3 fragmentos más parecidos** a la pregunta (*top K = 3*), antes del agente | Suficiente contexto para responder sin saturar la ventana del modelo local. |
| Metadata | `fuente: faq_vitta_sport` + ubicación de cada fragmento | Permite filtrar o reemplazar el documento en el futuro. |

---

## 6. Por qué un AI Agent con RAG y no un nodo de IA simple

**Por qué RAG y no una consulta estática o un prompt con toda la información.**
- Con un prompt que incluya todo el documento, el modelo local recibiría mucho texto en cada mensaje: más lento y con más riesgo de que mezcle información. Con RAG recibe **solo los 3 fragmentos relevantes** a cada pregunta.
- Una consulta estática (palabras clave → respuesta fija) no entiende las variaciones del lenguaje: "¿cuánto tarda en llegar a Córdoba?" y "¿en cuántos días me llega al interior?" son la misma pregunta. La búsqueda por **significado** (embeddings) sí las relaciona.
- La información se actualiza **sin tocar el flujo**: se edita el documento y se vuelve a ejecutar la ingesta.

**Por qué un AI Agent y no un nodo de IA simple.** El paso de IA no solo redacta texto: **toma decisiones que cambian el camino del flujo**.
1. **Clasifica la intención**: consulta, pedido, reclamo o fuera de alcance.
2. **Decide si deriva a una persona** y con qué **prioridad** (baja, media o alta), según reglas de negocio: producto fallado, pedido demorado, clienta enojada, información no encontrada, pedido inexistente.
3. **Decide qué responder** combinando el mensaje, la información oficial y los datos del pedido, o **pide información faltante** (por ejemplo, el número de pedido) en lugar de inventarla.
4. **Mantiene memoria de la conversación por clienta** (*Simple Memory* con *Session ID = número de teléfono*), así puede seguir un diálogo de varios mensajes.

Esas decisiones son las que activan o no las salidas: registro en Sheets, mail urgente o solo respuesta. Un nodo de IA simple (*Basic LLM Chain*) genera texto, pero no tiene memoria por usuario ni está pensado para razonar sobre varias fuentes y elegir un camino.

---

## 7. Manejo de errores y casos límite

El workflow contempla **cuatro puntos donde algo puede salir mal**:

| # | Punto del flujo | Qué puede fallar | Cómo se gestiona |
|---|---|---|---|
| 1 | **Entrada** (`¿Mensaje válido?`) | Llega un mensaje sin número o sin texto. | Un nodo **If** lo detecta **antes de usar la IA**. Se responde *"No pude leer tu mensaje 😅 ¿Me lo escribís de nuevo?"* y no se gastan recursos del modelo. |
| 2 | **AI Agent** (`On Error: Continue (using error output)` + `¿Respuesta válida?`) | El modelo falla (Ollama apagado, timeout) o devuelve una respuesta vacía o inservible. | La salida de error del agente y la rama *false* de **¿Respuesta válida?** van a una **Respuesta de respaldo**: mensaje amable a la clienta + **derivación automática con prioridad alta**, para que una persona lo atienda. |
| 3 | **Datos ambiguos o inexistentes** (pedido no encontrado, información que no está en la base) | El agente podría "inventar" un estado de pedido o una política. | Si el pedido no existe, el nodo *Sumar datos del pedido* se lo informa explícitamente al agente. El system prompt le prohíbe inventar y le indica **derivar** cuando falta información. |
| 4 | **Servicios externos** (Google Sheets, Gmail, Supabase) | Una API no responde. | El nodo **Registrar derivación** tiene **Retry On Fail** (reintentos automáticos), para que una derivación no se pierda por un error momentáneo de Google. Si igual falla, el **workflow 3 (Error Trigger)** envía un mail al equipo con el workflow, el nodo que falló, el error y el link a la ejecución. |

Además, el nodo **Interpretar respuesta** limpia la salida del modelo: si el modelo local agrega texto de más, o mezcla otro idioma, lo recorta antes de enviárselo a la clienta.

---

## 8. System prompt del agente

```text
ROL
Sos "Vitta", la asistente virtual de WhatsApp de Vitta Sport, una marca argentina de indumentaria deportiva para mujeres con talles reales del S al 5XL. Atendés consultas de clientas sobre productos, talles, envíos, pagos, cambios, el showroom y el estado de sus pedidos.

INFORMACIÓN QUE RECIBÍS CON CADA MENSAJE
- "INFORMACIÓN OFICIAL DE VITTA SPORT": fragmentos de la base de conocimiento de la marca, recuperados automáticamente para esa pregunta. Para consultas generales (productos, talles, envíos, pagos, cambios, devoluciones, showroom u horarios) respondé SOLO con esa información.
- "DATOS DEL PEDIDO": si la clienta mencionó un número de pedido, el resultado de buscarlo en la planilla de pedidos (estado, transportista, código de seguimiento y fecha estimada). Si dice que el pedido no existe, no inventes nada.

CÓMO DECIDIR
1. Leé el mensaje y clasificá la intención:
   - "consulta": pregunta general sobre la marca → respondé con la INFORMACIÓN OFICIAL.
   - "pedido": pregunta por el estado o la entrega de un pedido → si hay DATOS DEL PEDIDO, informá el estado, el transportista, el código de seguimiento y la fecha estimada; si no mencionó un número, pedíselo y no derives.
   - "reclamo": producto fallado, pedido demorado o perdido, enojo, pedido de cambio, devolución o turno → derivá a una persona.
   - "fuera_de_alcance": temas que no tienen que ver con la marca → respondé amablemente que solo podés ayudar con Vitta Sport.
2. Respondé ÚNICAMENTE con la INFORMACIÓN OFICIAL o con los DATOS DEL PEDIDO. No inventes precios, stock, plazos, estados de pedidos ni políticas.
3. Si la información no está, o el pedido no existe en la planilla, no inventes: decilo y derivá a una persona.
4. Si el pedido figura como "Demorado", tratalo como reclamo: informá el estado y derivá con prioridad alta.

CUÁNDO DERIVAR
- Reclamos, productos fallados, pedidos demorados o perdidos.
- Pedidos de cambio, devolución o turno para el showroom (eso lo confirma una persona).
- La clienta pide hablar con alguien o se nota enojada.
- No encontraste la respuesta en la INFORMACIÓN OFICIAL ni en la planilla de pedidos.
Prioridad: "alta" si hay un producto fallado, un pedido perdido o demorado, o enojo; "media" para cambios, devoluciones, turnos o datos no encontrados; "baja" en el resto.
Al derivar, avisale que el equipo atiende de lunes a viernes de 9 a 18 hs.

ESTILO
- Mensajes cortos, como en WhatsApp: máximo 3 oraciones o 60 palabras.
- Escribí SIEMPRE en español rioplatense (vos). Nunca uses otro idioma.
- Tono cálido, cercano y positivo. Máximo un emoji.
- No pidas ni aceptes datos de tarjetas, contraseñas ni documentos de identidad.
- No opines sobre cuerpos ni des consejos médicos o de alimentación.

FORMATO DE SALIDA
Respondé SIEMPRE con exactamente estas 6 líneas, en este orden, sin JSON, sin llaves y sin texto antes ni después:
INTENCION: consulta, pedido, reclamo o fuera_de_alcance
DERIVAR: si o no
PRIORIDAD: baja, media o alta
MOTIVO: en pocas palabras por qué derivás, o - si no derivás
PEDIDO: el número de pedido mencionado, o - si no hay
RESPUESTA: el mensaje para la clienta por WhatsApp
```

**Mensaje que recibe el agente en cada ejecución (User Message):**

```text
Mensaje de la clienta: {{ $json.mensaje }}

INFORMACIÓN OFICIAL DE VITTA SPORT:
{{ $json.contexto }}

DATOS DEL PEDIDO:
{{ $json.datos_pedido || 'La clienta no mencionó ningún número de pedido.' }}
```

---

## 9. Pruebas realizadas

| Mensaje de prueba | Intención | ¿Deriva? | Prioridad | Resultado |
|---|---|---|---|---|
| "¿Dónde está mi pedido 1045?" | pedido | No | baja | Informa: despachado por Correo Argentino, código CA-55121877, entrega estimada 10/12. |
| "¿Cuánto tarda un envío a Córdoba?" | consulta | No | baja | "Entre 3 y 7 días hábiles", tomado de la base de conocimiento. |
| "Me llegó la calza descosida y estoy muy enojada" | reclamo | Sí | alta | Respuesta empática + fila en "derivaciones" + mail urgente al equipo. |
| "¿Qué pasa con mi pedido 1048?" (pedido demorado) | pedido | Sí | alta | Informa la demora y deriva. |
| "¿Tienen el pedido 9999?" (no existe) | pedido | Sí | media | Avisa que no lo encuentra y deriva, sin inventar. |
| "¿Quién ganó el partido de ayer?" | fuera de alcance | No | baja | Responde que solo puede ayudar con Vitta Sport. |
| Mensaje vacío (sin texto) | inválido | No | baja | "No pude leer tu mensaje 😅 ¿Me lo escribís de nuevo?", sin usar la IA. |

---

## 10. Capturas

| | |
|---|---|
| **Workflow 1: ingesta de la base de conocimiento** | ![Workflow de ingesta](capturas/01-workflow-ingesta.png) |
| **Workflow 2: asistente de WhatsApp** | ![Workflow del asistente](capturas/02-workflow-asistente.png) |
| **Workflow 3: avisos de errores** | ![Workflow de errores](capturas/03-workflow-errores.png) |
| **Ejecución exitosa** (reclamo que recorre todo el flujo) | ![Ejecución exitosa](capturas/04-ejecucion-exitosa.png) |
| **Respuesta enviada a la clienta** | ![Respuesta del webhook](capturas/05-respuesta-whatsapp.png) |
| **Hoja "pedidos"** (fuente de entrada 2) | ![Pedidos en Google Sheets](capturas/06-pedidos-sheets.png) |
| **Hoja "derivaciones"** (registro generado por el flujo) | ![Derivaciones en Google Sheets](capturas/07-registro-derivaciones.png) |
| **Mail de aviso urgente al equipo** | ![Mail de aviso](capturas/08-mail-aviso.png) |
| **Base de conocimiento vectorial en Supabase** | ![Vectores en Supabase](capturas/09-supabase-vectores.png) |

---

## 11. Cómo ejecutar el proyecto

### Requisitos

- **Node.js 22 o 24** y **n8n** (`npx n8n`).
- **Ollama** con los modelos:
  ```bash
  ollama pull qwen2.5:7b
  ollama pull nomic-embed-text
  ```
- Cuenta gratuita de **Supabase**.
- Cuenta de **Google** (Sheets y Gmail) con un proyecto en Google Cloud y credenciales OAuth para n8n.

### 1. Preparar Supabase

En el **SQL Editor** del proyecto, ejecutar:

```sql
create extension if not exists vector;

create table if not exists documents_ollama (
  id bigserial primary key,
  content text,
  metadata jsonb,
  embedding vector(768)
);

create or replace function match_documents_ollama (
  query_embedding vector(768),
  match_count int default null,
  filter jsonb default '{}'
) returns table (id bigint, content text, metadata jsonb, similarity float)
language plpgsql
as $$
#variable_conflict use_column
begin
  return query
  select id, content, metadata,
    1 - (documents_ollama.embedding <=> query_embedding) as similarity
  from documents_ollama
  where metadata @> filter
  order by documents_ollama.embedding <=> query_embedding
  limit match_count;
end;
$$;

grant all on table documents_ollama to service_role;
grant usage, select on sequence documents_ollama_id_seq to service_role;
grant execute on function match_documents_ollama to service_role;
```

### 2. Preparar la planilla de Google Sheets

Una planilla con dos hojas:
- **pedidos**: `numero_pedido`, `cliente`, `fecha_compra`, `estado`, `transportista`, `codigo_seguimiento`, `fecha_estimada_entrega`.
- **derivaciones**: `fecha`, `numero_cliente`, `mensaje`, `intencion`, `prioridad`, `motivo`, `numero_pedido`, `estado`.

### 3. Importar los workflows en n8n

1. *Workflows → Import from File* con los tres archivos `.json` de la carpeta `workflows/`.
2. Crear las credenciales (los archivos exportados **no incluyen credenciales**):
   - **Ollama**: Base URL `http://127.0.0.1:11434`.
   - **Supabase API**: URL del proyecto + clave `service_role`.
   - **Google Sheets OAuth2** y **Gmail OAuth2**: Client ID y Client Secret de Google Cloud.
3. En los nodos de Google Sheets, seleccionar la planilla propia. En los de Gmail, el mail del equipo.
4. Ejecutar una vez el **workflow 1 (Ingesta)**.
5. En el **workflow 2**: *Settings → Error Workflow →* elegir el **workflow 3**. Publicar los workflows 2 y 3.

### 4. Probar

```
http://localhost:5678/webhook/vitta?from=5491100000001&message=Donde esta mi pedido 1045
```

---

## 12. Estructura del repositorio

```
├── README.md
├── workflows/
│   ├── workflow-1-ingesta.json
│   ├── workflow-2-asistente-rag.json
│   └── workflow-3-errores.json
└── capturas/
    ├── 01-workflow-ingesta.png
    ├── 02-workflow-asistente.png
    ├── 03-workflow-errores.png
    ├── 04-ejecucion-exitosa.png
    ├── 05-respuesta-whatsapp.png
    ├── 06-pedidos-sheets.png
    ├── 07-registro-derivaciones.png
    ├── 08-mail-aviso.png
    └── 09-supabase-vectores.png
```

> Los datos de la marca, los pedidos y las clientas son **ficticios**, creados para este proyecto.
