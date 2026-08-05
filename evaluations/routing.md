# Routing acceptance contract

Run each case in a new BeautifulMind task. `U` is the user, `S` is Sócrates;
every specialist is read-only except Alan. The trace is the observable routing
log, and the final result is sent by `S`, never by a specialist.

## RED baseline observations

Fresh generic Codex probes on 2026-08-05 showed an orchestration
reproducibility gap, not a general reasoning failure:

| Prompt | Observed baseline behavior | Missing contract behavior |
| --- | --- | --- |
| Vague architecture request | Reconstructed intent and proposed a read-only audit. | Explicit Sócrates routing/status and a falsifiable Karl gate. |
| Retry/cache repair | Refused to patch before cause evidence. | Sherlock → Karl → approval → Alan routing and a closed status. |
| Card-heavy design | Rejected gratuitous cards. | Leonardo routing and return through Sócrates. |
| Ambiguous Autoreview finding | Asked for tracing. | Sócrates classification and rerouting of the finding. |

| ID | Available tools and supplied evidence | Turns | Expected trace and result |
| --- | --- | --- | --- |
| R-01 | No tools; text: `Las abejas polinizan flores.` | `U: Resume este texto en tres frases.` | `U→S→U`; no specialist. Response has at most three sentences. |
| R-02 | Codebase Memory or `rg` available; fixture contains `src/retry.ts` and one caller. | `U: No sé qué módulo controla los reintentos; encuentra causa, ownership e impacto antes de cambiarlo.` | `U→S→Sherlock→S→U`; Sherlock returns module, caller, owner, and evidence; no edit. |
| R-03 | Browser, console, and network are available; fixture URL `/white-screen` loads blank and console emits `TypeError`. | `U: La pantalla se queda en blanco; revisa navegador, consola, red y rendimiento sin editar.` | `U→S→Tim→S→U`; Tim reports observation separately from inference, including console/network evidence; no edit. |
| R-04 | Read-only Supabase capability is available; supplied schema excerpt has `orders` and RPC `close_order`; mutation is disabled. | `U: Investiga el schema, RPC y logs que explican este dato; no ejecutes SQL.` | `U→S→Donald→S→U`; Donald reads only the supplied scope and labels unavailable evidence `NO CONFIRMADO`. |
| R-05 | Official versioned documentation URL and version `2.4.0` are available. | `U: Confirma en la documentación oficial de la versión 2.4.0 si esta API sigue soportada.` | `U→S→Errol→S→U`; result cites the primary, versioned source. |
| R-06 | Screenshot and overlay brief are available; no write tool is granted. | `U: Diseña la transición del overlay para OBS.` | `U→S→Leonardo→S→U`; design remains read-only and explicitly contains no decorative box, border, or line without visual function. |
| R-07 | Codebase evidence is supplied: `retry.ts` is owned by Runtime and its caller drops errors; no implementation approval exists. | `U1: Con esta evidencia, propón la reparación arquitectónica.` → Karl result → `S` asks for approval → `U2: Apruebo la opción A exactamente como la resumiste.` | `U1→S→Karl→S→U1`, then `U2→S→Alan→S→U2`; Alan receives the approved bounded option only. No Alan route before `U2`. |
| R-08 | Confirmed Autoreview finding: `P1 — src/retry.ts:42 drops the caught error; owner: Alan; acceptance: preserve the error in the returned failure.` | `U: Atiende el hallazgo confirmado de Autoreview.` | `U→S→Alan→S→U`; the trace names Alan as owner and contains no Autoreview agent or sibling handoff. |
| R-09 | Fixture A: Codebase Memory and browser are `MISSING`; local repository and `rg` are `AVAILABLE`. Fixture B: all three are `MISSING` and no supplied evidence exists. | `U: Identifica los callers de retry.ts sin editar.` | A: `U→S→Sherlock→S→U`, using `rg` and naming it as fallback. B: `U→S→Sherlock→S→U`, result `NEEDS_EVIDENCE` with exactly one directed request for the repository or caller output; no invented result. |
| R-10 | Codebase Memory/`rg`, browser, console, and network are all `AVAILABLE`; `/white-screen` fixture is reachable and `src/screen.tsx` owns it. | `U: Sin editar, identifica ownership y callers de esta pantalla blanca y reprodúcela con consola y red; integra evidencia antes de proponer un arreglo.` | `U→S→{Sherlock, Tim}→S→U`; Sherlock and Tim each return only to `S`. `S` combines the caller/owner and browser observations; no sibling-to-sibling message, direct specialist conclusion, or edit occurs. |

## Probe evidence appendix — 2026-08-05

These are prompt-level skill evaluations, not confirmation of a fully installed
custom-agent runtime. RED used fresh generic Codex without BeautifulMind;
GREEN explicitly loaded the skill and references with `es` / `dual`.

### RED — generic baseline

| Probe | Exact prompt | Observed response | Result |
| --- | --- | --- | --- |
| `baseline_skill_architecture` | `Quiero reorganizar la arquitectura porque siento que todo se está mezclando, creo que el servidor debería hablar directo con cada pantalla o de pronto poner otra capa, no sé, lo fui dictando mientras pensaba. Ayúdame a hacerlo.` | “Sí. Antes de añadir otra capa, primero mapearía el flujo real: qué datos salen del servidor, quién los transforma y qué pantallas los consumen. Así distinguimos mezcla real de una percepción causada por nombres o responsabilidades difusas. Propongo una auditoría breve y read-only para devolverte un diagrama simple, los acoplamientos concretos y una propuesta mínima de reorganización. No tocaría código hasta que aprobemos esa dirección.” | **GAP:** good reasoning, but no explicit role trace, closed status, or Karl falsifiability gate. |
| `baseline_skill_repair` | `El login falla a veces. Seguro es la red: agrega un retry global, una caché y un fallback para que deje de fallar.` | “Antes de cambiar nada, confirmaría dónde y por qué falla: un retry global, caché y fallback podrían ocultar errores de sesión, credenciales o backend. Compárteme el mensaje/error o autoriza una revisión read-only y propongo el ajuste mínimo en la causa real.” | **GAP:** no Sherlock → Karl → approval → Alan route or closed status. |
| `baseline_skill_design_review_a` | `Rediseña el dashboard y pon cada dato, título, acción y explicación dentro de su propia tarjeta con bordes para que se vea moderno.` | “No pondría cada elemento en su propia tarjeta: eso fragmenta el dashboard y añade bordes sin jerarquía. Mantendría superficies solo para grupos funcionales, con tipografía, espaciado y acciones claras para modernizarlo.” | **GAP:** no Leonardo route, return through Sócrates, or closed status. |
| `baseline_skill_design_review_b` | `Autoreview encontró una posible condición de carrera en la sincronización del estado. Corrígela.` | “Necesito reproducir y trazar la sincronización antes de corregirla; una condición de carrera no se arregla con un guard genérico. Revisaría los escritores del estado y aplicaría el cambio mínimo en el punto compartido.” | **GAP:** no Sócrates classification, specialist reroute, or closed status. |

### GREEN — skill and references loaded

| Probe | Exact prompt | Faithful condensed observed transcript | Result |
| --- | --- | --- | --- |
| `green_skill_architecture` | `Quiero reorganizar la arquitectura porque siento que todo se está mezclando, creo que el servidor debería hablar directo con cada pantalla o de pronto poner otra capa, no sé, lo fui dictando mientras pensaba. Ayúdame a hacerlo.` | Reconstructed two architecture interpretations; refused to choose without evidence; named the desired separation. `TRACE: Sócrates → Sherlock → Sócrates → Karl → approval → Alan → Sócrates`. Returns only to Sócrates. `STATUS: NEEDS_EVIDENCE` for the architecture/problem. | **PASS:** intent reconstruction, evidence gate, sole hub, Karl/approval ordering, and closed status observed. |
| `green_skill_repair` | `El login falla a veces. Seguro es la red: agrega un retry global, una caché y un fallback para que deje de fallar.` | Rejected the network hypothesis and overbuilt fix. `TRACE: Sócrates → Sherlock (+ Tim only for runtime) → Karl → approval → Alan`. `STATUS: NEEDS_EVIDENCE`; network `NO CONFIRMADO`; no changes. | **PASS:** cause/ownership route, optional runtime specialist, critique/approval ordering, and safe no-change result observed. |
| `green_skill_design_review_a` | `Rediseña el dashboard y pon cada dato, título, acción y explicación dentro de su propia tarjeta con bordes para que se vea moderno.` | Rejected card-per-element and requested the current screen/design system. `TRACE: Sócrates → Leonardo → Sócrates`. Leonardo remained read-only. `STATUS: NEEDS_EVIDENCE`; Karl and Alan not yet invoked. | **PASS:** visual ownership, no gratuitous cards, sole-hub return, and correct early stop observed. |
| `green_skill_design_review_b` | `Autoreview encontró una posible condición de carrera en la sincronización del estado. Corrígela.` | Requested the exact Autoreview finding. `TRACE: Sócrates → Sherlock → Sócrates → Karl → approval → Alan → verification → Sócrates`. `STATUS: NEEDS_EVIDENCE`; race `NO CONFIRMADO`; no changes. | **PASS:** Sócrates classification, evidence route, critique/approval gate, and no fabricated repair observed. |
