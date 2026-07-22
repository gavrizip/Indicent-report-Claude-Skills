# incident-report

Skill de Claude para generar informes profesionales de incidentes de ciberseguridad, listos para sistemas de ticketing, plataformas SIEM o informes ejecutivos.

## ¿Qué problema resuelve?

Cuando un analista de seguridad recibe una alerta (de un IDS, un SIEM, un EDR, etc.), normalmente tiene que:

1. Revisar los datos del evento (logs, IOCs, contexto).
2. Decidir si es un **falso positivo** o un **incidente real**.
3. Redactar un informe con un formato consistente para dejarlo documentado.

Esta skill automatiza los pasos 2 y 3: analiza la información que le proporcionas y entrega directamente un informe redactado, clasificado y listo para pegar en tu sistema de ticketing o SIEM.

## Cómo funciona (flujo interno)

Cuando se invoca la skill con los datos de un evento, Claude sigue este proceso:

### 1. Análisis y clasificación

Claude examina toda la información proporcionada (logs, alertas, IOCs, fuente de detección, contexto adicional) y decide por sí mismo si el evento es:

- **Falso positivo**
- **Incidente de seguridad confirmado**

Importante: **la skill clasifica el evento por sí misma**. Esa decisión la toma Claude en base a la evidencia disponible (patrones benignos conocidos, ausencia de indicios maliciosos, presencia de TTPs/IOCs confirmados, etc.), incluso si la información es limitada. La responsabilidad de **la decisión final siempre recae en la persona que investiga cada incidente**.

Solo en el caso extremo de que no haya ningún dato concreto del evento (por ejemplo, una pregunta genérica sin logs ni contexto), Claude no adivina: indica qué información falta y la solicita.

### 2. Razonamiento de clasificación

Antes de redactar el informe, Claude muestra un bloque breve de **"Classification Reasoning"** (3-5 puntos como máximo) explicando qué evidencia concreta justificó la clasificación elegida. Esta decisión de diseño se aplicó para ofrecer transparencia sobre el porqué de la decisión sin ser un análisis completo. El análisis detallado va dentro del informe.

### 3. Generación del informe

Según la clasificación, Claude genera uno de estos dos formatos:

#### Si es Falso Positivo

Un informe de **exactamente dos párrafos**:

- **Párrafo 1**: qué ocurrió, fecha y hora de detección, sistemas involucrados, fuente de detección, contexto relevante.
- **Párrafo 2**: por qué se considera benigno, evidencia que lo respalda, por qué no hay actividad maliciosa, y cómo debe documentarse/cerrarse el evento.

#### Si es Incidente Confirmado

Un informe estructurado en 4 secciones:

1. **Description**: resumen en un solo párrafo (qué pasó, cuándo, qué sistemas, naturaleza del incidente).
2. **Analysis**: causa raíz o vector de ataque, línea temporal, TTPs identificables, IOCs, evidencia recolectada. Si falta información, Claude lo marca explícitamente como `[Data unavailable – requires verification]` en vez de inventarla.
3. **Potential Impact**: impacto en confidencialidad, integridad y disponibilidad, además del impacto operativo, regulatorio y reputacional.
4. **Mitigation Measures**: acciones de contención, erradicación y recuperación, ordenadas por prioridad (inmediatas, a medio plazo, y preventivas a largo plazo).

### 4. Cierre del informe

Al final de cualquier informe, Claude pregunta si el reporte debe ajustarse, ampliarse o reclasificarse para permitir iterar sin tener que reescribir todo desde cero.

## Reglas que sigue siempre

- **Nunca inventa información.** Si un dato no está disponible, lo indica explícitamente en vez de rellenarlo con suposiciones
- **Tono técnico, objetivo y profesional**, con terminología adecuada para un informe SIEM/ticketing
- **La clasificación es la tarea de Claude**, no una pregunta que se le devuelve al usuario
- **La decisión final es responsabilidad del usuario**, no es responsabilidad de la IA

## Estructura del repositorio

```
incident-report/
├── SKILL.md                          # Definición de la skill (instrucciones que sigue Claude)
├── template.md                       # Plantilla base del informe (estructura vacía)
├── examples/
│   ├── confirmed-incident.md        # Ejemplo real de informe de incidente confirmado
│   └── false-positive.md            # Ejemplo real de informe de falso positivo
└── README.md
```

- **`SKILL.md`** contiene las instrucciones que Claude sigue paso a paso (el "prompt" de la skill).
- **`template.md`** define el esqueleto que debe tener cualquier informe generado.
- **`examples/`** sirve como referencia de estilo: muestra cómo debería sonar un informe terminado, tanto para un falso positivo como para un incidente confirmado.

## Cómo usarla

Esta skill está pensada para usarse con Claude (claude.ai, Claude Code, o vía API) colocando la carpeta `incident-report/` en el directorio de skills correspondiente de tu entorno (por ejemplo `/mnt/skills/user/`).

El frontmatter de `SKILL.md` incluye `disable-model-invocation: true`, lo que significa que **la skill no se activa automáticamente** solo porque menciones "incidente" o "seguridad" en una conversación, pues hay que invocarla explícitamente (por ejemplo, indicando que quieres usar la skill `incident-report` o pegando los datos del evento junto con la petición de generar el informe).

### Ejemplo de uso

Le proporcionas a Claude algo como:

> Usa la skill incident-report. IDS detectó tráfico anómalo desde SRV-APP-02 el 2026-07-01 a las 10:45 UTC por TCP/9092 hacia un broker Kafka interno, superando el baseline esperado. Se validó con el equipo de infraestructura: corresponde a replicación programada. Sin IOCs ni payloads maliciosos.

Y Claude responde con el bloque de razonamiento de clasificación + el informe de falso positivo en el formato de dos párrafos.

## ⚠️ Advertencia: cuidado con la información que introduces

Esta skill procesa los datos que le pegues (logs, IOCs, IPs, nombres de host, capturas de tráfico, etc.) a través de un modelo de IA. Antes de usarla, ten en cuenta:

- **No introduzcas información sensible innecesaria.** Evita pegar credenciales, tokens, claves API, datos personales de empleados/clientes, o cualquier dato que no sea estrictamente necesario para clasificar el evento.
- **Anonimiza o enmascara cuando sea posible.** Sustituye IPs internas, nombres de host reales, usuarios o dominios corporativos por identificadores genéricos (`HOST-01`, `10.x.x.x`, `usuario_A`) si el contexto no requiere el dato exacto para el análisis.
- **Revisa la política de datos de tu organización** antes de pegar información de incidentes reales en cualquier herramienta de IA, especialmente si el proveedor no está homologado para manejar datos confidenciales o si el incidente involucra información regulada (PII, datos de salud, secretos comerciales, etc.).
- **Ten en cuenta que, dependiendo de cómo se use la IA** (interfaz de consumo, API, herramienta interna, etc.), los datos introducidos pueden almacenarse temporal o permanentemente según la configuración y política de retención del proveedor. Verifica esto con tu equipo legal/compliance antes de un uso rutinario con datos reales.
- **Esta skill no sustituye el criterio del analista.** Es una herramienta de apoyo para acelerar la redacción y clasificación inicial; la validación final del incidente y de la información sensible que se maneja sigue siendo responsabilidad del equipo de seguridad.

En resumen: trata cualquier dato que introduzcas en la IA como si pudiera salir del entorno controlado de tu organización, y actúa en consecuencia.

## Licencia

MIT — ver [`LICENSE`](../LICENSE).
