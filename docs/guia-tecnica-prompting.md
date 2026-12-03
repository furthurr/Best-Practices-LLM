# Guía técnica de Buenas Prácticas de Prompting (3 de diciembre de 2026)

Referencia compilada de guías oficiales de los principales proveedores de LLMs.

**Fuentes:** Anthropic (Claude), OpenAI (GPT), Google (Gemini), xAI (Grok), Meta (Llama y Muse), DeepSeek

**Fecha de consulta de los catálogos:** 2026-12-03

> Este documento contiene el detalle técnico de la guía. Para una lectura general de unos 10 minutos, consulta el [README principal](../README.md).

---

## Índice

1. [Principios universales](#principios-universales)
2. [Anthropic — Claude](#anthropic--claude)
3. [OpenAI — GPT](#openai--gpt)
4. [Google — Gemini](#google--gemini)
5. [xAI — Grok](#xai--grok)
6. [Meta — Llama y Muse](#meta--llama-y-muse)
7. [DeepSeek](#deepseek)
8. [Comparativa rápida](#comparativa-rápida)
9. [Reglas prácticas transversales](#reglas-prácticas-transversales)

---

## Principios universales

Estos principios aplican a TODOS los modelos:

1. **Sé claro y específico** — no asumas que el modelo infiere tu intención
2. **Usa ejemplos (few-shot)** — 3-5 ejemplos mejoran la consistencia dramáticamente
3. **Estructura tu prompt** — usa secciones, headers, XML tags o markdown para separar instrucciones, contexto y datos
4. **Da contexto/motivo** — explica POR QUÉ una instrucción importa, no solo QUÉ hacer
5. **Especifica el formato de salida** — JSON, tabla, markdown, longitud, idioma
6. **Asigna un rol** — "Eres un experto en..." mejora el enfoque del modelo
7. **Itera** — prompting es un proceso, no un evento único. Refina basándote en outputs

---

## Anthropic — Claude

Fuentes: [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) y [modelos](https://platform.claude.com/docs/en/models/overview) (oficiales)

### Modelos destacados

| Modelo (ID de Claude API) | Uso | USD por millón de tokens (entrada / salida) |
|---|---|---:|
| Fable 5.2 (`claude-fable-5-2`) | Razonamiento exigente y agentes de largo alcance | $8 / $40 |
| Opus 5.5 (`claude-opus-5-5`) | Programación agentiva y trabajo profesional complejo | $4 / $20 |
| Sonnet 5.5 (`claude-sonnet-5-5`) | Equilibrio entre calidad y velocidad | $2 / $10 |
| Haiku 5.5 (`claude-haiku-5-5`) | Clasificación, extracción y enrutamiento de alto volumen | Desde $0.10 / $0.50 |

Los cuatro tienen 1M de contexto y hasta 128K de salida síncrona. Los IDs de Claude API son snapshots fijos aunque no incluyan fecha. Consulta los IDs específicos si usas otro proveedor de despliegue y revisa las [tarifas vigentes](https://platform.claude.com/docs/en/about-claude/pricing).

### Principios clave

- **Regla de oro:** Muestra tu prompt a un colega con mínimo contexto. Si se confunde, Claude también.
- **Sé directo** — da instrucciones explícitas en lugar de insinuaciones
- **"Ve más allá" cuando quieras excelencia** — si no lo pides explícitamente, Claude da respuestas estándar

### Estructura de prompts largos

1. **Identity** — propósito y estilo del asistente
2. **Instructions** — reglas y comportamiento
3. **Examples** — ejemplos de entrada/salida (3-5, diversos)
4. **Context** — datos adicionales, documentos de referencia

### Técnica específica: XML tags

Claude responde muy bien a XML para estructurar prompts complejos:

```xml
<instructions>
Tu tarea es analizar...
</instructions>

<context>
{{DATOS}}
</context>

<examples>
<example>
<input>...</input>
<output>...</output>
</example>
</examples>
```

### Contexto largo (>20k tokens)

- **Pon los documentos AL INICIO** del prompt, arriba de las instrucciones
- **La query va AL FINAL** — mejora la respuesta hasta 30%
- **Usa `<document>` tags** con metadata (`<source>`, `<index>`)
- **Pide citas antes de análisis** — "Primero cita las partes relevantes, luego analiza"

### Formato de salida

- Para reducir markdown: describe el estilo deseado en positivo ("escribe en prosa fluida con párrafos completos")
- Para formatos específicos: usa XML format indicators
- La forma del prompt influencia la forma de la respuesta
- Los modelos Claude actuales usan LaTeX por defecto para matemáticas — desactívalo con instrucciones explícitas si prefieres texto plano

### Verbosidad

- Los modelos Claude actuales son más concisos por defecto que versiones anteriores
- Si quieres más detalle, pídelo: "proporciona un resumen después de cada tool call"
- Los modelos más nuevos omiten verbalizaciones innecesarias

### Tool Use

- **Instrucciones explícitas:** Si quieres que Claude tome acción, sé explícito: "Cambia esta función" en lugar de "¿Puedes sugerir cambios?"
- **Parallel tool calling:** Claude (4.6+) ejecuta múltiples herramientas en paralelo automáticamente. Puedes guiar este comportamiento con prompts.
- **Proactividad:** Puedes hacer que Claude sea más proactivo o más conservador mediante system prompts.

### Thinking, Reasoning y parámetro `effort`

Con **adaptive thinking**, el modelo decide cuánto razonamiento dedicar a cada tarea. Está siempre habilitado en Fable 5.2 y Opus 5.5. En Messages API, [`output_config.effort`](https://platform.claude.com/docs/en/build-with-claude/effort) controla el esfuerzo e influye en todo el presupuesto de respuesta, incluidas las llamadas a herramientas.

- **Por defecto:** `medium` en Opus 5.5 y Haiku 5.5; `high` en Fable 5.2 y Sonnet 5.5.
- Empieza con el valor predeterminado. Sube el esfuerzo si mejora tus evaluaciones; bájalo si necesitas menos latencia y mantienes la calidad.
- No trates `effort` como un presupuesto fijo. Comprueba los niveles permitidos por el modelo y ajusta `max_tokens` por separado.

```python
client.messages.create(
    model="claude-opus-5-5",
    max_tokens=4096,
    output_config={"effort": "medium"},
    messages=[{"role": "user", "content": "..."}],
)
```

> **Tip Claude Code:** el modo `ultracode` = `effort: xhigh` + permiso para lanzar workflows multi-agente; no es un nivel de `effort` adicional del API.

### Agentic Systems

- **Long-horizon reasoning:** Claude mantiene orientación en sesiones extendidas
- **Context awareness:** Los modelos rastrean su ventana de contexto restante
- **Multi-context workflows:** Usa diferentes prompts para la primera ventana de contexto
- **State management:** Usa formatos estructurados (JSON) para datos de estado, git para tracking

### Migración a modelos Claude recientes

1. **Sé específico sobre comportamiento deseado**
2. **Elimina los prefilled responses** — ya no se soportan desde Claude 4.6 (devuelven error 400)
3. **Ajusta el anti-laziness prompting** — los modelos recientes son más proactivos
4. **Migra de `budget_tokens` a `output_config.effort`** — revisa las opciones de thinking del modelo de destino.
5. **Sube el `effort` antes de "promptear alrededor"** — si ves razonamiento superficial en problemas complejos, sube el nivel en vez de añadir instrucciones

---

## OpenAI — GPT

Fuentes: [Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering), [razonamiento](https://developers.openai.com/api/docs/guides/reasoning) y [modelos](https://developers.openai.com/api/docs/models) (oficiales)

### Modelos destacados

| Modelo (ID de API) | Uso | USD por millón de tokens (entrada / salida) |
|---|---|---:|
| GPT-6.2 Astra (`gpt-6.2-astra`) | Razonamiento complejo y programación | $8 / $40 |
| GPT-6.2 Sol (`gpt-6.2-sol`) | Trabajo general con equilibrio entre calidad, costo y latencia | $2 / $10 |
| GPT-6.1 Terra (`gpt-6.1-terra`) | Razonamiento visual y tareas sensibles a la latencia | $1 / $5 |
| GPT-6 Luna (`gpt-6-luna`) | Tareas acotadas de alto volumen | $0.10 / $0.50 |

Los cuatro tienen 1.05M de contexto y hasta 128K de salida. Los precios son los mostrados en el catálogo; verifica las [tarifas vigentes](https://developers.openai.com/api/docs/pricing) para contexto largo, caché u otras modalidades.

### Estructura de mensajes

OpenAI usa roles jerárquicos:

- **developer** — instrucciones de la aplicación, con mayor prioridad que `user`
- **user** — input del usuario
- **assistant** — respuestas del modelo

El parámetro `instructions` también permite enviar instrucciones de alto nivel para la generación actual. Piensa en `developer` como la función y `user` como los argumentos.

### Componentes del prompt

1. **Identity** — propósito, estilo de comunicación, objetivos
2. **Instructions** — reglas, qué hacer y qué no hacer
3. **Examples** — inputs deseados con outputs esperados
4. **Context** — datos adicionales, documentos, código relevante

### Técnica: Markdown + XML

- **Markdown headers** para secciones lógicas y jerarquía
- **XML tags** para delimitar contenido de referencia (documentos, datos)
- **XML attributes** para metadata sobre el contenido

### Prompt caching

- Pon el contenido estable y repetido al INICIO del prompt
- Mantén estables el modelo, las herramientas, los mensajes `developer` y la configuración relevante
- Esto ahorra costo y latencia en requests repetidas

### Retiro de prompts reutilizables: versiona en código

El [calendario oficial de deprecaciones](https://developers.openai.com/api/docs/deprecations) fija el **30 de noviembre de 2026** como fecha de retiro de `/v1/prompts` y de los objetos de prompt reutilizables del dashboard. No inicies integraciones que dependan de ellos.

- **Recomendación actual:** versiona tus prompts **en tu propio código/repositorio**, no como objetos en el dashboard
- Trátalos como código: control de versiones, code review, evals automatizadas
- Usa plantillas/placeholders propios (ej: `{{customer_name}}`) e inyéctalos desde tu aplicación

### Control de razonamiento (`reasoning.effort`)

- Los modelos de razonamiento generan tokens internos; son especialmente útiles para tareas complejas y multi-paso
- En Responses API, controla la profundidad con **`reasoning: {"effort": ...}`**. En Chat Completions, el parámetro equivalente es **`reasoning_effort`**.
  - Los valores soportados son **dependientes del modelo**: `none`, `minimal`, `low`, `medium`, `high`, `xhigh` y `max`.
  - GPT-6.2 Astra y Sol admiten desde `low` hasta `max`; GPT-6.1 Terra y GPT-6 Luna también admiten `none`. Comprueba el valor por defecto del modelo y ajusta según tus evaluaciones.
  - `none` / `minimal` / `low` → respuestas rápidas y económicas para tareas simples
  - `high` / `xhigh` / `max` → razonamiento profundo para problemas difíciles (más lento y caro)
- Los modelos de razonamiento suelen funcionar mejor con instrucciones directas y de alto nivel; evita pedir una cadena de pensamiento visible
- Sé explícito con el formato y los criterios de éxito; evita CoT manual redundante (ya razonan internamente)

### Agentic Tasks

Para tareas agenticas y de largo alcance con GPT-6.2 Astra:

- **Planificación y persistencia:** Instruye al modelo a resolver completamente la query antes de ceder control
- **Preambles para transparencia:** Pide al modelo que explique por qué llama a una herramienta
- **Progress tracking con TODOs:** Usa herramientas de lista TODO para tracking estructurado

### Frontend Engineering

Para construir frontends complejos con GPT-6.2 Astra:

- **Librerías recomendadas:** Tailwind CSS, shadcn/ui, Radix Themes (styling), Lucide/Material Symbols (icons), Motion (animación)
- **Zero-to-one web apps:** Puede generar apps completas desde un solo prompt
- **Integración con codebases grandes:** Instrucciones sobre principios, UI/UX, estructura, componentes

### Versionado

- Fija una versión o snapshot documentado en producción cuando exista, en lugar de depender de aliases que puedan cambiar
- Construye evals para medir comportamiento de tus prompts
- Monitorea performance al cambiar modelos

---

## Google — Gemini

Fuentes: [estrategias de prompt](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/prompts/prompt-design-strategies), [guía de prompting para thinking](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/thinking/prompting-guide), [Get started with Gemini 3](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/start/get-started-with-gemini-3) y [catálogo de modelos](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/google-models) (oficiales)

### Modelos destacados

| Modelo (ID de Gemini API) | Uso |
|---|---|
| Gemini 4 Carbon (`gemini-4-carbon`) | Trabajo complejo y razonamiento profundo |
| Gemini 4 Neon (`gemini-4-neon`) | Programación y razonamiento multietapa con baja latencia |
| Gemini 4 Hydrogen (`gemini-4-hydrogen`) | Programación cotidiana y agentes con énfasis en velocidad y eficiencia |

Los tres tienen 1M de contexto según el [catálogo de Gemini API](https://ai.google.dev/gemini-api/docs/models). Si migras desde Gemini 4 Argon, Google lo marca como deprecado y recomienda actualizar el ID a Carbon o evaluar Neon si priorizas la latencia.

### Parámetros de Gemini 3 y Gemini 4

- **Gemini 3:** conserva `temperature` en su valor recomendado de `1.0` para razonamiento. Para reducir latencia, prueba un nivel de thinking bajo si el modelo lo admite.
- **Gemini 4:** empieza con la configuración predeterminada. Consulta la [guía oficial de thinking](https://ai.google.dev/gemini-api/docs/thinking) antes de cambiar niveles; verifica el modelo y la API usados, en vez de copiar la configuración de Gemini 3.

### Verbosidad

- Por defecto Gemini 3 es **directo y poco verboso**.
- Si necesitas un tono conversacional, **debes pedirlo explícitamente**, p.ej.:
  > `Explain this as a friendly, talkative assistant.`

### Estructura del prompt

- Separa con claridad el contexto, la tarea, las restricciones y el formato de salida.
- Usa instrucciones de sistema para el comportamiento estable y el mensaje de usuario para la tarea concreta.
- En contexto largo, incluye el material relevante completo, indica cómo debe utilizarse y valida el orden de las instrucciones con evals; no hay una regla universal sobre colocar siempre la consulta al final.

### Deducción e información externa (oficial)

Cuando la tarea requiera cálculos o deducciones, indica que debe basarse estrictamente en el material proporcionado y que no debe introducir información externa.

### Grounding: el contexto como única fuente de verdad

Para hipótesis que contradicen el mundo real, declara explícitamente que el contexto proporcionado es la **única** fuente de verdad de la sesión. Pide que no introduzca información externa ni haga suposiciones; si el dato no aparece, debe indicarlo.

### Persona e instrucciones

Define el rol, la tarea y los límites de la respuesta sin ambigüedades. Para extracción o clasificación, especifica que no debe explicar ni ampliar los términos y define el formato exacto de salida.

> `You are a data extractor. You are forbidden from clarifying, explaining, or expanding terms. Output text exactly as it appears. Do not explain why.`

### Elementos útiles

Combina según la tarea: persona, objetivo, contexto, restricciones, ejemplos y formato de salida. No existe una plantilla única obligatoria.

Usa tags XML-style o Markdown para delimitar secciones, mantén la estructura consistente y define términos ambiguos. Usa instrucciones directas (`Crea una lista...`) cuando necesites una acción concreta.

---

## xAI — Grok

Fuentes: [modelos](https://docs.x.ai/docs/models) y [reasoning](https://docs.x.ai/docs/guides/reasoning) (oficiales)

### Modelo destacado

[**Grok 4.7** (`grok-4.7`)](https://docs.x.ai/developers/models/grok-4.7) es el modelo principal para programación y uso de herramientas. Tiene 500K de contexto, admite texto e imagen como entrada y genera texto. Su ficha muestra tarifas de $2 de entrada y $6 de salida por millón de tokens; verifica las condiciones aplicables a tu solicitud. Para otras variantes, consulta el catálogo antes de asumir que comparten IDs o parámetros.

### Para coding y tareas agenticas

1. **Proveer contexto necesario:** Selecciona código específico, especifica file paths, project structures
2. **Establecer metas explícitas:** Define objetivos y problemas específicos
3. **Refinar continuamente:** Itera rápido aprovechando velocidad y costo
4. **Usa native tool calling** — diseñado para esto, mejor que XML-based
5. **System prompt detallado:** Describe tarea, expectativas, casos edge
6. **Optimiza para cache hits** — un prefix estable se recupera de cache automáticamente

### Fórmula de 4 partes

1. **Goal** — objetivo exacto en una oración
2. **Context** — audiencia, inputs, restricciones, paths de archivos
3. **Output Format** — estructura, tabla, JSON, longitud, estilo de código
4. **Quality Bar** — qué incluir, qué evitar, cómo manejar incertidumbre

### Características y notas de API

- **Sin restricción en el orden de roles:** `system`, `user` y `assistant` pueden ir en cualquier orden
- **Datos en tiempo real:** requiere habilitar **Web Search / X Search** explícitamente (no es automático)
- **Razonamiento (Grok 4.7):** admite `low`, `medium`, `high` y `xhigh`; el valor predeterminado es `high`. En Responses API se configura con `reasoning.effort` y el modelo devuelve `reasoning.encrypted_content` incluso si no se pide en `include`. En Chat Completions se configura con `reasoning_effort`; no esperes el campo cifrado de Responses en ese formato.
- **Restricción en modelos razonadores:** `presencePenalty`, `frequencyPenalty` y `stop` **no se pueden usar** con modelos de razonamiento (la petición devuelve error)
- **`logprobs` / `top_logprobs` no están soportados** en `grok-4.20` y posteriores (se ignoran silenciosamente si se envían)
- **Herramientas nativas** sobre XML para mejor performance

### Errores comunes

| ❌ Mal prompt | ✅ Buen prompt | Por qué mejora |
|---|---|---|
| "Crea un food tracker" | "Crea un food tracker que muestre consumo calórico diario por nutriente, con overview y tendencias, output como dashboard interactivo" | Agrega contexto, formato y detalles |
| "Fix my code" | "Agrega error handling a @sql.ts usando códigos de @errors.ts; incluye bloques try-catch" | Especifica archivos y requisitos |

### Evitar vaguedad

Grok penaliza más que otros modelos los prompts vagos. Siempre especifica.

---

## Meta — Llama y Muse

Fuentes: [catálogo de Meta](https://www.llama.com/models/), [tarjeta de Llama 4](https://github.com/meta-llama/llama-models/blob/main/models/llama4/MODEL_CARD.md), [tarjeta de Llama 3.3](https://github.com/meta-llama/llama-models/blob/main/models/llama3_3/MODEL_CARD.md) y [Llama Cookbook](https://github.com/meta-llama/llama-cookbook) (oficiales)

*Las técnicas siguientes son model-agnostic; el chat template mostrado corresponde a Llama 3.x.*

### Modelos Llama de referencia

- **Llama 4 Maverick** — Modelo multimodal (17B activados / 400B totales), 1M de contexto y el más capaz de la familia Llama 4. Knowledge cutoff: agosto de 2024.
- **Llama 4 Scout** — Variante multimodal más eficiente (17B activados / 109B totales), 10M de contexto. Knowledge cutoff: agosto de 2024.
- **Llama 3.3** — Modelo de texto de 70B, 128K de contexto y ampliamente soportado. Knowledge cutoff: diciembre de 2023.

> Llama 4 (Maverick/Scout) es multimodal de forma nativa. Para detalles de plantilla de chat de Llama 4, consulta la documentación del proveedor (los tokens difieren de Llama 3.x).

### Muse

Meta presenta **Muse Spark 1.3** para programación y agentes de largo alcance, y **Muse Spark Open** como modelo de pesos abiertos. Usa la documentación del modelo y del entorno de ejecución para configurar roles, herramientas y formatos. Los ejemplos de Llama de esta sección no son plantillas para Muse.

### Formato de chat template (Llama 3.x)

```
<|begin_of_text|><|start_header_id|>system<|end_header_id|>

You are a helpful AI assistant<|eot_id|><|start_header_id|>user<|end_header_id|>

What can you help me with?<|eot_id|><|start_header_id|>assistant<|end_header_id|>
```

### Técnicas principales

- **Zero-shot** para tareas simples
- **Few-shot** (1-3 ejemplos) para tareas que necesitan guía
- **Chain-of-thought (CoT)** — "Piensa paso a paso antes de responder"
- **Task decomposition** — divide tareas complejas en subtareas
- **Meta prompting** — estructuras lógicas abstractas (Step 1, Step 2, Step 3)

### Parámetros de inferencia

- **Temperature (0-1):** bajo (0.1) para factual, alto (0.7) para creativo
- **Top-k:** bajo para enfoque, alto para diversidad
- **Top-p:** Controla opciones de token basado en probabilidad
- **Stop sequences:** `<|start_header_id|>`, `<|end_header_id|>`, `<|eot_id|>`
- **Minimiza tokens:** itera prompts, divide tareas, acorta outputs

### Limitaciones

- Sin memoria persistente entre sesiones — gestiona contexto manualmente
- Para salidas estructuradas: pide JSON, tablas, markdown explícitamente
- Llama 4 acepta texto e imágenes de entrada; Llama 3.3 es un modelo solo de texto

### Chat de múltiples turnos

- Re-enuncia contexto clave en conversaciones largas
- Pide formatos específicos: tablas, bloques de código, markdown
- Separa lógicamente cada subtarea

---

## DeepSeek

Fuentes: [Modelos y precios](https://api-docs.deepseek.com/quick_start/pricing), [Thinking Mode](https://api-docs.deepseek.com/guides/thinking_mode) y [Context Caching](https://api-docs.deepseek.com/guides/kv_cache) (oficiales)

### Modelos destacados

La API actual ofrece **dos nombres de modelo**. Ambos admiten modos thinking y non-thinking, con thinking activo por defecto:

| | `deepseek-flash` | `deepseek-v4-pro` |
|---|---|---|
| Modelo servido | DeepSeek-V4.1-Flash-1017 | DeepSeek-V4-Pro-0813 |
| Uso | Alto volumen, rápido y económico | Máxima capacidad |
| Contexto | 1M tokens | 1M tokens |
| Max output | 384K tokens | 384K tokens |
| Vision | Sí | No |
| Precio input cache-hit (off-peak / peak) | $0.003 / $0.006 por 1M | $0.022 / $0.044 por 1M |
| Precio input cache-miss (off-peak / peak) | $0.15 / $0.30 por 1M | $0.66 / $1.32 por 1M |
| Precio output (off-peak / peak) | $0.60 / $1.20 por 1M | $1.98 / $3.96 por 1M |

> **Compatibilidad:** `deepseek-v4-flash` y `deepseek-v4-flash-vision-exp` siguen encaminando solicitudes a DeepSeek-V4.1-Flash-1017 y se facturan con la tarifa de Flash. Para nuevas integraciones, usa `deepseek-flash`.

### Thinking: toggle y `reasoning_effort`

- **Thinking activo por defecto** (`enabled`, con esfuerzo `high`). Conmútalo con:
  ```json
  { "thinking": { "type": "enabled" } }
  ```
  Para desactivarlo, usa `{"thinking": {"type": "disabled"}}`.
- **`reasoning_effort`** acepta `low`, `high` y `max`. Los valores se mapean así: `minimal` → `low`; `medium` y `xhigh` → `high`; `ultra` → `max`.
- ⚠️ **Con thinking activo** `temperature`, `presence_penalty` y `frequency_penalty` no tienen efecto. `top_p` sí funciona, pero se limita a un mínimo de `0.95`; en non-thinking se fija en `1.0`.
- La cadena de pensamiento se expone en el campo **`reasoning_content`**.
- **Tool calls** y **JSON** funcionan en ambos modos; **FIM** (fill-in-the-middle) solo sin thinking.

### Reglas fundamentales

1. **Elige el modelo por costo/capacidad** (flash vs pro) y **activa/desactiva thinking** según la tarea (razonamiento complejo → thinking on; structured output simple/baja latencia → thinking off)
2. **Name the artifact** — especifica EXACTAMENTE qué quieres: diff, JSON, tabla, resumen de 200 palabras, archivo pytest. No pidas "ayuda" o "explica"
3. **Less is more con thinking activo** — elimina system prompts elaborados, few-shot y "think step by step"; el modelo razona internamente y el scaffolding externo interfiere

### Con thinking activo

- Prompt mínimo: solo el problema, sin instrucciones de razonamiento ni ejemplos de CoT
- No fijes `temperature`, `presence_penalty` ni `frequency_penalty` (se ignoran); `top_p` sí funciona, pero se limita a un mínimo de `0.95`
- Nombra el artefacto de salida claramente

### Sin thinking (modo directo)

- System prompts detallados y persona instructions sí funcionan
- `temperature` es ajustable; `top_p` se fija en `1.0` y se ignora el valor enviado
- Estructura con secciones explícitas; **los prompts con XML** funcionan excepcionalmente bien
- Óptimo para structured outputs, herramientas y FIM

### Context Caching (automático)

DeepSeek cachea prefixes repetidos a nivel de API. En Flash, un cache-hit cuesta 50x menos que un cache-miss; en Pro, 30x menos. Los precios dependen de si la solicitud cae en horario peak u off-peak.

- Coloca system prompts y contenido estable **al inicio** para maximizar cache hits

---

## Comparativa rápida

| Aspecto | Claude 5.x | GPT-6.x | Gemini 4 | Grok 4.7 | Meta (Llama / Muse) | DeepSeek V4.x |
|---|---|---|---|---|---|---|
| Estructura preferida | XML tags | Markdown + XML | Secciones claras + XML/MD | 4-part formula | Plantilla del modelo | Minimal (thinking) / Estructurado |
| Ejemplos | 3-5, diversos | 3-5 | 1+ | Incluir explícitos | 1-3 (few-shot) | Evitar con thinking on |
| Contexto largo | Docs al inicio, query al final | Prefix cacheable al inicio | Contexto relevante + instrucciones claras | Context upfront | Depende del modelo y del despliegue | Prefix estable al inicio |
| Rol/Persona | System prompt | developer role | System instructions + persona según tarea | Roles según API | Según la plantilla | System prompt (thinking off) |
| Formato salida | Prosa o XML | Markdown + XML | Especificar formato y esquema | Especificar explícitamente | Especificar explícitamente | Name the artifact |
| Thinking/Reasoning | Adaptive thinking + `output_config.effort` | `reasoning.effort` en Responses | Niveles según modelo y API | `reasoning.effort` en Responses; `reasoning_effort` en Chat Completions | Sin ajuste común documentado aquí | Toggle `thinking` + `reasoning_effort` |
| Parámetros | `effort` afecta todos los tokens | Niveles de esfuerzo según modelo | No trasladar ajustes de Gemini 3 sin verificarlos | Comprueba compatibilidad por modelo y API | Según el entorno | Sin `temperature` con thinking activo |
| Errores comunes | Ser vago; usar prefill (400) | Saltar estructura | Copiar configuración de otro modelo | Confundir APIs | Reutilizar la plantilla de otro modelo | Usar thinking innecesariamente |

---

## Reglas prácticas transversales

### Para TODOS los modelos

1. **Sé explícito sobre formato de salida** — no dejes que el modelo decida
2. **Usa 3-5 ejemplos** cuando el output debe seguir un patrón específico
3. **Separa instrucciones de datos** con tags/secciones
4. **Especifica restricciones claras** — idioma, longitud, tono, audiencia
5. **Itera** — primer prompt rara vez es óptimo; refina según resultados

### Para agentes y automatización

1. **Asigna rol en system prompt** — no en el user message
2. **Define comportamiento de edge cases** — qué hacer cuando no hay información suficiente
3. **Usa chain-of-thought solo cuando sea necesario** — no todos los modelos lo necesitan (DeepSeek thinking mode lo hace internamente)
4. **Versiona tus prompts** — trátalos como código
5. **Construye evals** — mide si tus prompts funcionan consistentemente

### Para reducir costos

1. **Prompt caching** — contenido repetido al inicio del prompt (el cache-hit de DeepSeek Flash puede ser hasta 50x más barato que un cache-miss; en Pro, hasta 30x)
2. **Modelos eficientes para tareas simples** — para resúmenes básicos, prueba Haiku, Luna, Hydrogen o DeepSeek Flash y comprueba que cumplen tus criterios.
3. **Baja el `effort`/`reasoning_effort`** para tareas simples o sensibles a latencia
4. **Salidas concisas** — pide "responde en máximo X líneas"
5. **Evita system prompts gigantes** — solo incluye lo necesario

### Errores universales

1. ❌ Ser vago y esperar que el modelo adivine
2. ❌ No dar ejemplos cuando el output debe ser consistente
3. ❌ Mezclar instrucciones con datos en el mismo bloque
4. ❌ No especificar formato de salida
5. ❌ Usar el modelo más caro para todo
6. ❌ Usar thinking mode innecesariamente (DeepSeek)
7. ❌ No aprovechar prompt caching

---

*Catálogos consultados: 2026-12-03 | Fuentes oficiales: Anthropic, OpenAI, Google, xAI, Meta, DeepSeek*

---

## Autoría y licencia

- **Autor:** Pedro G. V. [@furthurr](https://github.com/furthurr)
- **GitHub:** https://github.com/furthurr
- **Email:** pedrogvas@gmail.com
- **Licencia:** Apache-2.0
