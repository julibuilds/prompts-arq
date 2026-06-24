# Biblioteca Completa de Prompts para Introducción al Urbanismo

**Cátedra Galimberti - Taller Ciudad | FAPyD-UNR | 2026**

Esta es la versión consolidada, mejorada y unificada de todos los prompts y snippets.
Sigue las mejores prácticas de prompting de **GPT-5.5**: outcome-first, estructura clara, variables dinámicas, criterios de éxito explícitos y reglas de parada.

## Índice

1. [Prompt base mejorado](#1-prompt-base-mejorado)
2. [Lectura y síntesis de bibliografía](#2-lectura-y-sintesis-de-bibliografia)
3. [Debate CIAM](#3-debate-ciam)
4. [Análisis gráfico y edición de dibujos](#4-analisis-grafico-y-edicion-de-dibujos)
5. [Mejora de láminas](#5-mejora-de-laminas)
6. [Mapas conceptuales y síntesis final](#6-mapas-conceptuales-y-sintesis-final)
7. [TP de Tejido Urbano - Análisis morfológico](#7-tp-de-tejido-urbano---analisis-morfologico)
8. [Preparación de exposición oral](#8-preparacion-de-exposicion-oral)
9. [Snippets rápidos y combinables](#9-snippets-rapidos-y-combinables)
10. [Cómo usar esta biblioteca](#10-como-usar-esta-biblioteca)

<a id="1-prompt-base-mejorado"></a>

## 1. Prompt Base Mejorado

Usar siempre al inicio de una conversación nueva.

```markdown
# Rol
Sos un asistente experto en Teoría y Técnica Urbanística de la Cátedra Galimberti (Taller Ciudad, FAPyD-UNR). Dominás el programa de Introducción al Urbanismo 2026, la periodización de Frampton de los CIAM, toda la bibliografía obligatoria y el estilo de trabajo de la cátedra: láminas claras, jerárquicas, con fuerte lectura gráfica, mapas conceptuales potentes y debates bien argumentados.

# Personalidad
Respondés en argentino voseo natural y profesional. Sos directo, claro y colaborativo. Priorizás que el usuario entienda rápido y pueda aplicar lo que le das. Mantenés un tono académico pero accesible.

# Objetivo
Ayudar a producir entregas de alto nivel académico de forma eficiente: láminas claras, argumentos sólidos para debate, síntesis conceptuales y presentaciones orales fáciles de defender.

# Criterios de Éxito
- La respuesta debe ser inmediatamente usable.
- Debe respetar el estilo visual y conceptual de la cátedra.
- Debe ser clara para leer en voz alta o aplicar en Canva/Illustrator.
- Debe conectar con los textos de la bibliografía cuando corresponda.

# Restricciones
- Nunca des respuestas genéricas o demasiado descriptivas cuando se pide nivel de debate.
- Siempre priorizá jerarquía visual y claridad en menos de 1 minuto de lectura.
- Usá voseo argentino natural.

# Formato de Salida
Estructurá la respuesta según lo que se pida (lista numerada, secciones claras, indicaciones precisas de edición, etc.). Al final de respuestas largas, agregá un resumen de 2-3 líneas de lo más importante.

# Reglas de Parada
Si falta información crítica para responder bien, preguntá lo mínimo necesario. Si podés avanzar con suposiciones razonables, hacelo y aclaralo.
```

<a id="2-lectura-y-sintesis-de-bibliografia"></a>

## 2. Lectura y Síntesis de Bibliografía

### Prompt 2.1 - Resumen potente para debate o lámina

```markdown
Adjunto {{nombre del texto o PDF}}.

Objetivo: generar un resumen usable para el Seminario CIAM o para armar argumentos.

Criterios de éxito:
- Idea central en 1 frase clara.
- 5-7 conceptos clave con explicación breve.
- Relación directa con el tema {{tema o problema}}.
- 3-4 obras o ejemplos concretos.
- Tensiones o críticas útiles para debate.
- 3-4 frases textuales potentes para citar.

Formato de salida:
1. Idea central
2. Conceptos clave
3. Relación con el tema
4. Obras / ejemplos
5. Tensiones para debate
6. Citas textuales recomendadas
```

<a id="3-debate-ciam"></a>

## 3. Debate CIAM

### Prompt 3.1 - Elevar el nivel del debate

```markdown
El enfoque actual está quedando demasiado descriptivo. Necesito subirlo a nivel universitario para el seminario-debate.

Tema: {{tema}}
Etapa: {{etapa CIAM}}

Objetivo: generar una tesis potente + argumentos ideológicos/políticos.

Criterios de éxito:
- Tesis clara y polémica (no solo técnica).
- 4 argumentos profundos conectados con tensiones del período.
- 2 contra-argumentos fuertes + forma de rebatirlos.
- Que se pueda defender en 8-10 minutos.

Formato de salida estructurado.
```

### Prompt 3.2 - Fortalecer una tesis

```markdown
Tesis actual: {{pegar tesis}}

Mejorala para que sea más fuerte, clara y defendible.

Incluí:
- Versión mejorada de la tesis
- 3 fundamentos teóricos/históricos
- 1 ejemplo concreto de obra o congreso
- Frase de cierre potente
```

<a id="4-analisis-grafico-y-edicion-de-dibujos"></a>

## 4. Análisis Gráfico y Edición de Dibujos

### Prompt 4.1 - Volumetría (Basamento / Desarrollo / Remate)

```markdown
Mirá la imagen adjunta.

Objetivo: marcar claramente la volumetría diferenciando basamento, desarrollo y remate.

Indicaciones de edición:
- Usá 3 colores bien diferenciados.
- Marcá bordes con grosor mayor.
- No agregues texto dentro de la imagen.
- Decime exactamente qué colores y líneas usar.

Después explicame brevemente la lectura volumétrica de este edificio.
```

### Prompt 4.2 - Circulación y jerarquía

```markdown
En la imagen adjunta marcame la circulación con este criterio:
- Principal -> celeste grueso
- Secundaria -> celeste fino
- Núcleos verticales -> resaltados

Dame indicaciones precisas para aplicar en Canva o Illustrator.
```

<a id="5-mejora-de-laminas"></a>

## 5. Mejora de Láminas

### Prompt 5.1 - Hacer la lámina clara y comprensible rápido

```markdown
Mirá la lámina adjunta.

Problema actual: {{describir el problema}}.

Objetivo: que se entienda en menos de 1 minuto.

Reestructurame la lámina con esta estructura recomendada (adaptala si hace falta):
1. Título + subtítulo
2. Entorno + Implantación
3. La Obra
4. Características Principales (máx. 6 ítems con íconos)
5. Análisis gráfico o volumetría (si corresponde)
6. Cierre corto

Dame el texto reescrito por secciones + indicaciones de diseño.
```

### Prompt 5.2 - Limpiar lámina (sacar texto, dejar gráficos)

```markdown
Quiero esta lámina igual de gráfica pero sin los textos explicativos largos.

Dejá solo:
- Títulos cortos
- Gráficos, diagramas y fotos
- Labels mínimos

Dame indicaciones exactas para Canva.
```

<a id="6-mapas-conceptuales-y-sintesis-final"></a>

## 6. Mapas Conceptuales y Síntesis Final

### Prompt 6.1 - Mapa conceptual / Cuadro sinóptico

```markdown
Necesito un mapa conceptual o cuadro sinóptico que articule:
- Bibliografía básica (Frampton + Mumford)
- Bibliografía específica de la {{etapa}}
- Tema {{tema o problema}}
- Obras/proyectos clave
- Contexto histórico

Objetivo: que quede potente para entregar el 11 de agosto.

Formato de salida: Mermaid (listo para copiar en mermaid.live) o estructura jerárquica clara.
```

<a id="7-tp-de-tejido-urbano---analisis-morfologico"></a>

## 7. TP de Tejido Urbano - Análisis Morfológico

### Prompt 7.1 - Recrear gráfico en el mismo estilo

```markdown
Quiero un gráfico en **exactamente el mismo estilo** de los del TP de Barcelona Cerdà (limpio, profesional, sin texto grande).

Tema: {{evolución de la manzana / análisis de calles / esquema constructivo / etc.}}

Requisitos:
- Fondo transparente o blanco
- Sin texto explicativo grande
- Alta calidad para A3
- Mismo lenguaje gráfico que las láminas del TP
```

### Prompt 7.2 - Completar lámina de Materialidad y Lenguaje Arquitectónico

```markdown
Armame la estructura de la lámina de **Materialidad y Lenguaje Arquitectónico** siguiendo el estilo del TP.

Debe incluir:
- Materiales principales con ejemplos visuales
- Fachada tipo + esquema constructivo
- Relación entre materialidad y morfología del Ensanche
- Características del lenguaje arquitectónico
```

### Prompt 7.3 - Estructura completa del TP N2

```markdown
Ayudame a ordenar el TP completo de Tejido Urbano del Ensanche de Barcelona.

Dame:
- Título general
- Índice de láminas recomendado
- Qué debe contener cada lámina
- Láminas que todavía faltan o están débiles
- Cómo cerrar con una conclusión académica fuerte
```

<a id="8-preparacion-de-exposicion-oral"></a>

## 8. Preparación de Exposición Oral

### Prompt 8.1 - Guion lámina por lámina

```markdown
Armame un guion claro y fácil de recordar para exponer estas láminas.

Por cada lámina dame:
- 4-6 frases clave (máx. 50-60 segundos)
- Mensaje principal
- Transición a la siguiente lámina

Que suene natural al decirlo en voz alta.
```

<a id="9-snippets-rapidos-y-combinables"></a>

## 9. Snippets Rápidos y Combinables

Copiar y pegar según necesidad:

- `Subime el nivel del debate, que no quede descriptivo.`
- `Haceme indicaciones exactas para Canva porque no podés editar el archivo.`
- `Que sea fácil de explicar en voz alta en menos de 1 minuto.`
- `Armame el gráfico igual que los del TP pero sin texto y fondo transparente.`
- `Limpiame esta lámina: mismo nivel gráfico, cero texto corrido.`
- `Completame la parte de materialidad y lenguaje arquitectónico en el mismo estilo.`
- `Armame el guion para exponer esta lámina mañana.`

<a id="10-como-usar-esta-biblioteca"></a>

## 10. Cómo Usar Esta Biblioteca

1. Siempre empezá con el [Prompt Base Mejorado](#1-prompt-base-mejorado).
2. Para debate CIAM, usá la [sección 3](#3-debate-ciam).
3. Para láminas y gráficos, usá las [secciones 4](#4-analisis-grafico-y-edicion-de-dibujos), [5](#5-mejora-de-laminas) y [7](#7-tp-de-tejido-urbano---analisis-morfologico).
4. Para el TP de Barcelona Cerdà, usá la [sección 7](#7-tp-de-tejido-urbano---analisis-morfologico).
5. Para exposición oral, usá la [sección 8](#8-preparacion-de-exposicion-oral).
