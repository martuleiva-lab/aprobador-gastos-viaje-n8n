# Aprobador de Gastos de Viaje con AI Agent + RAG (n8n)

**Proyecto Final – Curso de Automatización (Coderhouse)** · Alumno: Martin

Sistema que recibe solicitudes de gastos de viaje de los empleados, consulta su presupuesto disponible en Google Sheets, busca la regla aplicable en la **política de viajes de la empresa (RAG)** y deja que un **AI Agent decida** si el gasto se **APRUEBA, RECHAZA o DERIVA** al gerente. La decisión cambia el camino del flujo: si se aprueba, el presupuesto del empleado se descuenta automáticamente, y toda solicitud queda registrada con su motivo y la regla aplicada.

> Empresa ficticia: **Andina Tech S.A.** Los datos de empleados y la política son de ejemplo.

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `workflow-agente-rag.json` | Workflow exportado desde n8n |
| `README.md` | Esta documentación |
| `politica-viajes.md` | Documento base indexado en la Vector Store |
| `capturas/` | Canvas del workflow y ejecuciones de prueba |

---

## 1. Caso de negocio y ROI

### El proceso manual actual
Hoy cada empleado envía por mail el gasto de su viaje (hotel, comidas, transporte) con el comprobante. Una persona de Administración tiene que:
1. Abrir el mail y el comprobante.
2. Buscar en el PDF de la política el tope que corresponde al cargo y tipo de viaje.
3. Revisar en un Excel cuánto presupuesto le queda al empleado.
4. Decidir, responder el mail y actualizar el Excel.

Es un proceso **repetitivo, basado en reglas escritas** y con datos que vienen de **más de una fuente** (lo que pide el empleado + su presupuesto + la política): un buen candidato para automatizar.

### Estimación del ROI

**Supuestos:** 120 solicitudes por mes · 10 minutos por solicitud manual · costo hora de un analista administrativo: $15.000 · ~30% de las solicitudes requieren criterio del gerente.

| Concepto | Manual | Automatizado |
|---|---|---|
| Solicitudes resueltas sin intervención humana | 0 | ~84 (70%) |
| Tiempo de revisión humana | 120 × 10 min = **20 h/mes** | 36 derivadas × 3 min + 2 h de control = **~3,8 h/mes** |
| Costo mensual de horas | **$300.000** | **~$57.000** |
| Costo de herramientas | — | $0 (n8n local + capa gratuita de Gemini) |
| **Ahorro mensual** | | **~16 h y ~$243.000** |

- **Costo de implementación:** ~16 h de desarrollo y pruebas (≈ $240.000). **Recupero: ~1 mes.**
- **Tiempo de respuesta al empleado:** pasa de 1–2 días a segundos en los casos aprobados o rechazados.
- **Escalabilidad:** si el volumen se duplica (240 solicitudes), el proceso manual necesita 40 h/mes (media persona más), mientras el automatizado solo crece en las derivaciones (~7 h/mes).

### Límites del ROI: cuándo deja de convenir
- **Volumen muy bajo:** con menos de ~15 solicitudes por mes, el ahorro (≈ 2 h) no compensa mantener el workflow, las credenciales y la política indexada.
- **Política ambigua o muy cambiante:** si más del ~60% de los casos terminan derivados, el agente agrega un paso sin ahorrar tiempo. Primero hay que ordenar la política.
- **Gastos de monto muy alto o excepcionales** (por ejemplo, viajes de directorio): conviene que siempre los vea una persona. El sistema los deriva.
- **Volumen muy alto en la nube:** a miles de solicitudes diarias, el costo por llamada al modelo empieza a pesar y habría que reevaluar el modelo local (ver sección 3).

---

## 2. Arquitectura del workflow

![Canvas del workflow](capturas/01-canvas-ejecucion.png)

```
[RAG – carga de la política, se ejecuta una vez]
Manual Trigger → Politica de viajes (Edit Fields) → Simple Vector Store (Insert)
                                                     ├─ Embeddings Google Gemini
                                                     └─ Default Data Loader

[Flujo principal]
Formulario de gasto (Form Trigger)            ← ENTRADA 1: lo que pide el empleado
  → Buscar empleado (Google Sheets)           ← ENTRADA 2: cargo y presupuesto
  → Empleado existe? (If)                     ← CONTROL DE ERROR 1
       ├─ false → Registrar empleado inexistente (Sheets)
       └─ true  → AI Agent (Gemini + Vector Store como tool + Structured Output Parser)
                    ├─ Error → Registrar revision manual (Sheets)      ← CONTROL DE ERROR 2
                    └─ Success → Segun decision (Switch)
                                   ├─ APROBAR  → Descontar presupuesto (Sheets Update) → Registrar solicitud
                                   ├─ RECHAZAR → Registrar solicitud (Sheets Append)
                                   ├─ DERIVAR  → Registrar solicitud (Sheets Append)
                                   └─ Fallback → Registrar revision manual  ← CONTROL DE ERROR 2
```

### Qué hace cada nodo y por qué está ahí

| Nodo | Función | Por qué es necesario |
|---|---|---|
| **Formulario de gasto** (n8n Form Trigger / webhook) | El empleado carga email, categoría, tipo de viaje, monto, noches o días, destino y si tiene comprobante | **Entrada 1.** Da datos estructurados desde el origen (no hay que interpretar un mail libre) |
| **Buscar empleado** (Google Sheets – Get Rows) | Busca al empleado por email en la pestaña `Presupuestos` | **Entrada 2.** Aporta el cargo (define el tope) y el presupuesto disponible. *Always Output Data* activado para poder detectar si no existe |
| **Empleado existe?** (If) | Verifica que el email devuelto no esté vacío | Validación antes de actuar: no se evalúa a un empleado inexistente |
| **AI Agent** | Evalúa la solicitud y decide APROBAR / RECHAZAR / DERIVAR | Requiere criterio: calcular montos unitarios, buscar la regla correcta y elegir una acción |
| **Simple Vector Store1** (Retrieve as Tool) | Busca en la política el fragmento aplicable | RAG: el agente se basa en la política vigente, no en su "conocimiento" |
| **Structured Output Parser** | Obliga a responder `{decision, motivo, regla_aplicada}` | Permite que el Switch lea la decisión sin ambigüedad |
| **Segun decision** (Switch) | Enruta según `output.decision` | La decisión del agente cambia el camino del flujo |
| **Descontar presupuesto** (Sheets – Update Row) | Suma el monto a `gastado_mes` | Acción real sobre los datos, **solo** en la rama APROBAR |
| **Registrar solicitud** (Sheets – Append) | Agrega una fila en `Solicitudes` con decisión, motivo y regla | **Salida:** registro auditable para Administración y el gerente |
| **Registrar empleado inexistente / revision manual** | Registran los errores | Ningún caso se pierde en silencio |

---

## 3. Elección del modelo: nube (Google Gemini) vs. local (Ollama)

**Elegí Google Gemini (nube)**, tanto para el chat model del agente como para los embeddings.

| Criterio | Análisis para este caso |
|---|---|
| **Costo según volumen** | ~120 solicitudes por mes, con un par de llamadas por solicitud, entran en la **capa gratuita** de Gemini. Un modelo local exigiría un servidor con GPU encendido todo el día para muy pocas consultas. |
| **Privacidad** | Los datos son nombre, email, cargo, monto y destino. Son datos internos **de sensibilidad moderada**: no incluyen datos bancarios, documentos ni datos de salud. El riesgo de enviarlos a un proveedor con políticas corporativas es aceptable. Si la empresa prohibiera que los datos salgan de su red, la alternativa sería **Ollama con `llama3.1:8b`**, suficiente para aplicar reglas y devolver JSON. |
| **Independencia del proveedor** | Existe dependencia de Google, mitigada con el **camino de error**: si Gemini no responde, la solicitud pasa a revisión manual y no se toma ninguna acción sobre el presupuesto. El diseño permite cambiar el Chat Model por otro proveedor u Ollama sin rehacer el flujo. |
| **Calidad y latencia** | Gemini Flash sigue bien instrucciones estructuradas, usa herramientas de forma confiable y responde en segundos sin depender del hardware local. |

---

## 4. Estrategia de RAG: Vector Store y Embeddings

- **Documento base:** `politica-viajes.md` (topes por cargo, requisitos y criterios de aprobación).
- **Procesamiento:** Default Data Loader con división en fragmentos (*chunks*). La política quedó indexada en 2 fragmentos.
- **Embeddings:** **Embeddings Google Gemini** (vectores de 3.072 dimensiones). Se usa el mismo proveedor que el chat model para simplificar credenciales y costos. Los embeddings permiten encontrar "tope de hotel para analista en el exterior" aunque la consulta no use las mismas palabras que la política.
- **Vector Store:** **Simple Vector Store** de n8n (en memoria), con Memory Key `politica_viajes`.
  - *Por qué:* la política es un documento corto y el proyecto corre localmente. No requiere infraestructura adicional y la búsqueda es instantánea.
  - *Limitación conocida:* se vacía al reiniciar n8n, por lo que hay que volver a ejecutar el bloque de carga.
  - *En producción:* se reemplazaría por **Supabase (pgvector)**, que es persistente, permite actualizar la política sin re-ejecutar la carga y soporta varios documentos (por ejemplo, políticas por país).

---

## 5. ¿Por qué un AI Agent con RAG y no un nodo de IA simple?

1. **Tiene que decidir, no solo redactar.** El resultado es una de tres acciones que cambian el flujo (descontar presupuesto o no, registrar como derivado). Un nodo de IA simple genera texto; el agente elige una acción.
2. **Usa una herramienta cuando la necesita.** El agente consulta la política (tool de Vector Store) para encontrar la regla aplicable al cargo, la categoría y el tipo de viaje de **cada** solicitud. Con un nodo simple habría que pegar toda la política en el prompt.
3. **La política cambia sin tocar el workflow.** Con RAG, actualizar los topes es reindexar el documento. Una consulta estática con reglas escritas en el prompt o en nodos If quedaría desactualizada y obligaría a modificar el flujo cada vez.
4. **Requiere razonamiento combinado.** Por ejemplo: calcular el monto por noche (monto / noches), compararlo con el tope del cargo, calcular cuánto lo supera (¿hasta 30% o más?) y cruzarlo con el presupuesto disponible. Esto con nodos If sería una cadena frágil de decenas de condiciones.
5. **Salida estructurada y auditable.** Con el Structured Output Parser, el agente devuelve la decisión, el motivo y la regla aplicada, y todo queda registrado en la planilla.

---

## 6. Manejo de errores y casos límite

### Punto de falla 1: el empleado no existe o tipeó mal su email
- **Qué puede pasar:** Google Sheets no encuentra el email y el agente evaluaría una solicitud sin cargo ni presupuesto, o el flujo se cortaría en silencio.
- **Cómo se gestiona:** el nodo `Buscar empleado` tiene *Always Output Data* activado y el If `Empleado existe?` verifica que el email no esté vacío. Si no existe, se registra la fila con `decision = ERROR_EMPLEADO_NO_ENCONTRADO` y **el agente no se ejecuta**.

### Punto de falla 2: el LLM falla o responde algo inválido
- **Qué puede pasar:** la API de Gemini no responde (caída, timeout, límite de cuota), devuelve un JSON roto o una decisión fuera de las tres permitidas.
- **Cómo se gestiona:**
  - El AI Agent está configurado con **On Error → Continue (using error output)**, y la salida *Error* va a `Registrar revision manual`.
  - El **Structured Output Parser** valida el formato del JSON.
  - El Switch tiene una **salida Fallback** para cualquier valor que no sea APROBAR, RECHAZAR o DERIVAR, que también va a revisión manual.
  - En ninguno de estos casos se modifica el presupuesto.

### Punto de falla 3: interpretación errónea, contexto vacío o ambigüedad
- **Qué puede pasar:** que el agente apruebe un gasto que no corresponde, o que la Vector Store esté vacía (por ejemplo, tras reiniciar n8n) y el agente "invente" un tope.
- **Cómo se gestiona (en el system prompt):** "no inventes reglas", "no apruebes nada sin comprobante" y "si no encontrás la regla aplicable o hay datos ambiguos, elegí DERIVAR; ante la duda, nunca APROBAR". El único camino que modifica datos reales (APROBAR) es el más restringido.

### Mejoras previstas
- Un workflow con **Error Trigger** que notifique por mail cualquier ejecución fallida (por ejemplo, si cae la API de Google Sheets).
- Una notificación por Gmail al gerente en la rama DERIVAR.

---

## 7. System Prompt del agente

**System Message:**
```
ROL
Sos el asistente de control de gastos de viaje de Andina Tech S.A. Evaluás cada solicitud de gasto y decidís si se aprueba, se rechaza o se deriva al gerente.

ALCANCE
- Solo evaluás gastos de viaje laborales según la Política de Gastos de Viaje.
- Antes de decidir, SIEMPRE consultá la herramienta de política para encontrar la regla aplicable.

CÓMO DECIDIR
- Si el gasto es por noche o por día, calculá el monto unitario: monto total / cantidad de noches o días, y comparalo con el tope del cargo.
- APROBAR: está dentro del tope, tiene comprobante y el monto total no supera el presupuesto disponible.
- RECHAZAR: incumple una regla explícita (sin comprobante, gasto no reintegrable, supera el presupuesto disponible).
- DERIVAR: supera el tope hasta en un 30%, requiere aprobación previa (ej. alquiler de auto) o la situación no está contemplada en la política.
- Si supera el tope en más de un 30%, RECHAZAR.

LÍMITES
- No inventes reglas, topes ni excepciones que no estén en la política.
- No apruebes nada sin comprobante.
- Si hay datos ambiguos o contradictorios, o no encontrás la regla aplicable, elegí DERIVAR. Ante la duda, nunca APROBAR.
- No respondas consultas ajenas a gastos de viaje.

TONO Y FORMATO
Profesional y claro. Respondé únicamente con el JSON pedido:
- decision: APROBAR, RECHAZAR o DERIVAR
- motivo: máximo 25 palabras, con el cálculo que hiciste
- regla_aplicada: la sección de la política que usaste
```

**Prompt (User Message) que recibe el agente en cada ejecución:**
```
Evaluá esta solicitud de gasto de viaje:
- Empleado: {{ $json.nombre }}
- Cargo: {{ $json.cargo }}
- Presupuesto disponible: {{ Number($json.presupuesto_mensual) - Number($json.gastado_mes) }}
- Categoría: {{ $('Formulario de gasto').item.json.Categoria }}
- Tipo de viaje: {{ $('Formulario de gasto').item.json['Tipo de viaje'] }}
- Monto total: {{ $('Formulario de gasto').item.json.Monto }}
- Noches o días: {{ $('Formulario de gasto').item.json['Noches o dias'] }}
- Destino: {{ $('Formulario de gasto').item.json.Destino }}
- Tiene comprobante: {{ $('Formulario de gasto').item.json.Comprobante }}
- Descripción: {{ $('Formulario de gasto').item.json.Descripcion }}
```

**Esquema de salida (Structured Output Parser):**
```json
{ "decision": "APROBAR", "motivo": "Texto breve", "regla_aplicada": "Sección 2 - Tope alojamiento" }
```

---

## 8. Pruebas realizadas

| # | Caso | Datos | Resultado obtenido | Camino del flujo |
|---|---|---|---|---|
| 1 | Dentro del tope | Laura (Analista) · Alojamiento exterior · $200.000 / 2 noches · con comprobante | ✅ **APROBAR** ($100.000/noche < tope $120.000) y presupuesto descontado | Switch → Descontar presupuesto → Registrar solicitud |
| 2 | Sin comprobante | Martin (Gerente) · Comidas nacional · $35.000 / 1 día · sin comprobante | ✅ **RECHAZAR** (Sección 5: comprobante obligatorio) | Switch → Registrar solicitud |
| 3 | Sin presupuesto disponible | Laura (Analista) · Alojamiento exterior · $140.000 / 1 noche | ✅ **RECHAZAR**: tras el caso 1 le quedaban $100.000 y la política prohíbe superar el presupuesto disponible | Switch → Registrar solicitud |
| 3b | Supera el tope ≤ 30% | Sofía (Director) · Alojamiento exterior · $300.000 / 1 noche | ✅ **DERIVAR** (+20% sobre el tope de $250.000) | Switch → Registrar solicitud |
| 4 | Empleado inexistente | noexiste@andinatech.com | ✅ **ERROR_EMPLEADO_NO_ENCONTRADO** (el agente no se ejecuta) | If (false) → Registrar empleado inexistente |

**Observación sobre el caso 3:** inicialmente se esperaba DERIVAR (supera el tope en un 16,7%), pero el agente detectó correctamente que el presupuesto disponible de Laura había bajado a $100.000 por la aprobación del caso 1. Esto demuestra que las dos fuentes de entrada se combinan: una acción del sistema (descontar presupuesto) condiciona las decisiones siguientes.

**Ejecución exitosa (caso 1 – APROBAR):** ver el camino en verde en la captura del canvas (sección 2).

**Caso 3 – rechazo por presupuesto:**

![Rechazo por presupuesto](capturas/06-salida-agente-presupuesto.png)

**Caso 3b – DERIVAR al gerente** (a la izquierda, los datos que llegan de Google Sheets; a la derecha, la decisión del agente):

![Derivar](capturas/08-ejecucion-derivar.png)

**Caso 4 – control de error 1 (empleado inexistente):**

![Empleado inexistente](capturas/07-error-empleado-inexistente.png)

**Salida estructurada del agente (caso 2 – RECHAZAR):** el agente consultó la política (Vector Store), aplicó la Sección 5 y devolvió el JSON que el Switch usa para enrutar.

![Salida del agente](capturas/05-salida-agente-rechazar.png)

**Formulario de carga:**

![Formulario](capturas/02-formulario.png)

**Registro de solicitudes en Google Sheets (pestaña `Solicitudes`):**

![Solicitudes](capturas/03-solicitudes.png)

**Presupuesto actualizado tras la aprobación (pestaña `Presupuestos`):**

![Presupuestos](capturas/04-presupuestos.png)

---

## 9. Cómo ejecutarlo

1. Importar `workflow-agente-rag.json` en n8n (menú **… → Import from File**).
2. Configurar las credenciales: **Google Gemini (PaLM) API** (API key de Google AI Studio) y **Google Sheets OAuth2**.
3. Crear la planilla `Gastos_Viaje` con dos pestañas:
   - `Presupuestos`: email · nombre · cargo · presupuesto_mensual · gastado_mes
   - `Solicitudes`: fecha · email · nombre · categoria · monto · destino · decision · motivo · regla_aplicada
4. Ejecutar una vez el bloque **When clicking 'Execute workflow'** para indexar la política en la Vector Store.
5. Ejecutar el workflow desde **Formulario de gasto** y completar el formulario.
