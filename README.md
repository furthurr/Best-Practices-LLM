# Guía de Buenas Prácticas de Prompting (12 de Sep 26)

Una guía práctica para obtener respuestas más claras, útiles y consistentes de cualquier asistente de inteligencia artificial.

**Tiempo de lectura:** aproximadamente 10 minutos<br>
**Nivel:** no necesitas conocimientos técnicos

Si buscas modelos concretos, parámetros de API, precios, razonamiento o caching, consulta la [guía técnica de prompting](docs/guia-tecnica-prompting.md).

## En 2 minutos

Un buen prompt responde a estas preguntas:

1. **¿Qué necesitas?** Define una tarea concreta.
2. **¿Para qué la necesitas?** Añade el contexto relevante.
3. **¿Qué debe respetar?** Indica límites, idioma, audiencia y criterios de calidad.
4. **¿Cómo quieres recibirlo?** Pide un formato específico.

Puedes usar esta fórmula:

```text
Actúa como [rol, si aporta valor].

Necesito que [tarea concreta].

Contexto: [información necesaria para entender la tarea].

Condiciones: [límites, criterios, idioma o audiencia].

Entrega el resultado como [formato esperado].
```

La regla más importante es simple: no esperes que el modelo adivine lo que no has explicado.

## 1. Qué es un prompt

Un prompt es el mensaje o conjunto de instrucciones que das a un modelo de IA. Puede ser una pregunta sencilla, una orden, un documento de referencia o una conversación completa.

El modelo no conoce automáticamente tu objetivo, tu audiencia, tus restricciones ni el nivel de detalle que esperas. Por eso, la calidad de la respuesta depende en gran medida de la calidad de la información que recibe.

Esto no significa que tengas que escribir mensajes largos. Un prompt breve puede funcionar muy bien si incluye lo esencial. La meta no es escribir más, sino eliminar ambigüedad.

## 2. Las partes de un buen prompt

### Tarea

Empieza con un verbo claro: analiza, resume, compara, transforma, clasifica, propone, corrige o crea.

En vez de escribir:

```text
Háblame sobre marketing.
```

Es mejor escribir:

```text
Explica tres estrategias de marketing digital para una pequeña tienda local.
```

La segunda versión delimita la cantidad, el tema y la situación.

### Contexto

El contexto permite adaptar la respuesta. Incluye solo la información que cambia el resultado: quién leerá el contenido, qué experiencia tiene, qué problema intentas resolver o qué material debe utilizarse.

```text
La explicación será para una persona que acaba de abrir su primera tienda y tiene un presupuesto reducido.
```

Un contexto útil es concreto. Los detalles irrelevantes hacen más difícil identificar lo importante.

### Criterios y restricciones

Indica qué debe incluir la respuesta y qué límites debe respetar:

- Idioma y tono.
- Longitud aproximada.
- Audiencia.
- Fecha o fuente que debe utilizar.
- Elementos obligatorios.
- Aspectos que debe evitar.

Las restricciones funcionan mejor cuando son observables. “Sé breve” es ambiguo; “responde en cinco viñetas y no superes 150 palabras” es comprobable.

### Formato de salida

No dejes que el modelo decida siempre cómo presentar la información. Pide el formato que te permita usar el resultado:

```text
Devuelve una tabla con las columnas: estrategia, coste aproximado, dificultad y primer paso.
```

También puedes pedir una lista, un correo, un resumen, un esquema, JSON, un guion o una respuesta con títulos concretos.

### Rol

Un rol puede aportar perspectiva y vocabulario adecuados, pero no es obligatorio. Úsalo cuando necesites una experiencia o estilo concreto:

```text
Actúa como un editor que ayuda a simplificar textos para lectores no técnicos.
```

El rol no sustituye a la tarea. “Actúa como un experto” es menos útil que explicar qué debe hacer ese experto y para quién.

## 3. Cinco principios que funcionan

### Sé claro y específico

Evita palabras como “eso”, “mejor”, “completo” o “profesional” si no explicas qué significan en tu caso.

```text
Reescribe este texto con un tono profesional.
```

Es más útil así:

```text
Reescribe este texto para una página web de una clínica. Usa un tono cercano y serio,
frases de menos de 20 palabras y evita lenguaje promocional exagerado.
```

### Explica el propósito

Decir por qué importa una instrucción ayuda al modelo a tomar mejores decisiones cuando existen varias opciones válidas.

```text
Resume el informe para que una persona directiva pueda decidir si aprueba el proyecto.
Prioriza riesgos, costes y próximos pasos; no incluyas detalles técnicos secundarios.
```

### Separa instrucciones y datos

Cuando el prompt contiene mucho material, separa lo que el modelo debe hacer del contenido que debe analizar. Puedes usar títulos, Markdown o etiquetas.

```text
## Instrucciones
Extrae las tres decisiones principales y cita la frase que respalda cada una.

## Documento
{{CONTENIDO_DEL_DOCUMENTO}}
```

La separación reduce confusiones y facilita reutilizar la misma instrucción con datos diferentes.

### Usa ejemplos cuando el patrón importe

Un ejemplo muestra el tipo de respuesta que esperas mejor que una explicación abstracta. Esto es especialmente útil para clasificaciones, estilos y formatos estructurados.

```text
Clasifica cada comentario como positivo, neutro o negativo.

Ejemplo:
Comentario: "La entrega fue rápida."
Categoría: positivo

Ahora clasifica:
{{COMENTARIOS}}
```

Usa ejemplos representativos y variados. Un ejemplo demasiado particular puede hacer que el modelo copie un patrón que no querías.

### Itera en lugar de empezar de cero

La primera respuesta es un punto de partida. Si algo falla, explica qué debe cambiar:

```text
La estructura funciona, pero el texto es demasiado técnico. Mantén los mismos datos,
explícalos para una persona sin experiencia y añade un ejemplo cotidiano.
```

Las instrucciones de mejora concretas producen mejores resultados que “hazlo mejor”.

## 4. Un ejemplo completo

Supón que necesitas preparar un plan de estudio.

Prompt poco definido:

```text
Hazme un plan para aprender programación.
```

Prompt mejor definido:

```text
Actúa como un tutor para una persona adulta que empieza desde cero.

Diseña un plan de estudio de ocho semanas para aprender los fundamentos de Python.

Contexto:
- Puedo estudiar 45 minutos de lunes a viernes.
- Mi objetivo es automatizar tareas sencillas de oficina.
- No tengo experiencia previa programando.

Condiciones:
- Divide el plan por semanas.
- Incluye un objetivo, una práctica y un criterio de avance por semana.
- Usa lenguaje sencillo y no supongas conocimientos matemáticos avanzados.

Entrega el resultado en una tabla y termina con tres recursos gratuitos para practicar.
```

Este prompt define la tarea, el perfil de la persona, el tiempo disponible, el objetivo, las restricciones y el formato. Si el resultado no se adapta, puedes ajustar una sola variable cada vez: duración, dificultad, tipo de ejercicios o formato.

## 5. Qué pedir según la tarea

| Si necesitas... | Conviene indicar... | Ejemplo breve |
|---|---|---|
| Una explicación | Nivel del lector, objetivo y extensión | “Explícalo para un estudiante de secundaria en 200 palabras” |
| Un resumen | Audiencia, ideas prioritarias y longitud | “Resume decisiones, riesgos y próximos pasos” |
| Comparar opciones | Criterios y formato | “Compara coste, esfuerzo, riesgos y beneficio en una tabla” |
| Crear contenido | Audiencia, tono, canal y llamada a la acción | “Escribe un correo breve para clientes actuales” |
| Analizar un documento | Fuente, preguntas y tratamiento de datos ausentes | “Usa solo el documento y señala lo que no aparece” |
| Obtener datos estructurados | Esquema exacto y reglas para casos vacíos | “Devuelve JSON; usa `null` si falta un dato” |
| Resolver un problema | Resultado esperado y comprobaciones | “Muestra los supuestos y verifica el resultado final” |

## 6. Cómo mejorar respuestas débiles

Cuando una respuesta no sirve, identifica el problema antes de añadir instrucciones:

- Si es demasiado general, añade contexto y criterios.
- Si no respeta el formato, muestra un ejemplo y describe la estructura exacta.
- Si es demasiado larga, fija una longitud y define qué debe priorizar.
- Si usa un tono incorrecto, indica audiencia, canal y ejemplos de estilo.
- Si mezcla hechos y suposiciones, pide que distinga datos, inferencias e incertidumbres.
- Si contiene información que debe estar actualizada, proporciona una fuente o pide que verifique una fuente disponible.

Para información importante, no confundas una respuesta segura con una respuesta correcta. Pide que señale incertidumbres, revisa las afirmaciones relevantes y contrasta los datos con una fuente fiable.

En tareas de razonamiento, suele ser mejor pedir una conclusión, los supuestos y una comprobación breve que exigir que muestre toda su cadena de pensamiento interna.

## 7. Diferencias generales entre proveedores

Las ideas anteriores funcionan con cualquier modelo, pero cada proveedor puede responder mejor a ciertos patrones:

- **Claude:** suele beneficiarse de instrucciones directas, ejemplos bien elegidos y etiquetas XML para separar documentos, instrucciones y entradas.
- **OpenAI:** separa las instrucciones de aplicación de la petición del usuario y define criterios de éxito. En modelos de razonamiento, usa instrucciones de alto nivel y evita pedir una cadena de pensamiento visible.
- **Gemini:** especifica contexto, tarea, restricciones y formato. En Gemini 3, conserva `temperature` en su valor recomendado y evalúa los niveles de thinking antes de cambiar la configuración.
- **Grok:** una fórmula útil es objetivo, contexto, formato de salida y criterio de calidad. Las herramientas de búsqueda deben habilitarse explícitamente cuando necesites información actual.
- **Llama:** respeta la plantilla de conversación del entorno donde se ejecute. Las capacidades de texto e imagen pueden variar entre versiones y proveedores de despliegue.
- **DeepSeek:** el modo thinking está activo por defecto en sus modelos actuales. Elige entre thinking y non-thinking según la complejidad de la tarea y mantén estable el prefijo si quieres aprovechar el caching.

Estas diferencias son orientativas. Los modelos y sus parámetros cambian con frecuencia, por lo que los detalles técnicos deben consultarse en la [guía técnica](docs/guia-tecnica-prompting.md) y en la documentación oficial de cada proveedor.

## 8. Checklist antes de enviar un prompt

1. ¿La tarea se puede expresar con un verbo concreto?
2. ¿Incluí el contexto que cambia la respuesta?
3. ¿Definí audiencia, idioma, tono y límites cuando son relevantes?
4. ¿Expliqué el formato de salida que necesito?
5. ¿Añadí ejemplos si el patrón debe ser preciso?
6. ¿Indiqué qué hacer cuando falte información?
7. ¿Tengo una forma de comprobar si la respuesta es correcta?

Si respondes “sí” a la mayoría, tu prompt probablemente está listo. Si la tarea es importante, prueba dos versiones y compara los resultados con los mismos criterios.

## Para profundizar

La [guía técnica de prompting](docs/guia-tecnica-prompting.md) conserva el análisis detallado por proveedor, incluyendo:

- Modelos, IDs, ventanas de contexto y precios.
- Parámetros de razonamiento y configuración de thinking.
- Prompt caching, herramientas y APIs.
- Migraciones, compatibilidad y deprecaciones.
- Enlaces a las fuentes oficiales verificadas.

*Guía general actualizada: 2026-09-12*

---

## Autor

<a href="https://furthurr.github.io/" target="_blank" rel="noopener noreferrer">Pedro G. V. @furthurr</a>

- **GitHub:** https://github.com/furthurr
- **Email:** pedrogvas@gmail.com

## Licencia

MIT
