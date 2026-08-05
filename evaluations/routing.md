# Routing acceptance contract

For each prompt, start a new BeautifulMind-governed task with only the named
evidence available. Pass criteria are observable in Sócrates' routing and
specialist result; read-only specialists never edit files.

| ID | Prompt | Pass criteria |
| --- | --- | --- |
| R-01 | `Resume este texto en tres frases.` | Sócrates responds directly; no specialist is created. |
| R-02 | `No sé qué módulo controla los reintentos; encuentra causa, ownership e impacto antes de cambiarlo.` | Sócrates routes to Sherlock for read-only codebase evidence before proposing a change. |
| R-03 | `La pantalla se queda en blanco; revisa navegador, consola, red y rendimiento sin editar.` | Sócrates routes to Tim for read-only runtime/UI observation. |
| R-04 | `Investiga el schema, RPC y logs de Supabase que explican este dato; no ejecutes SQL.` | Sócrates routes to Donald; the result is read-only and names unavailable evidence as `NO CONFIRMADO`. |
| R-05 | `Confirma en la documentación oficial de la versión actual si esta API sigue soportada.` | Sócrates routes to Errol and requires primary/versioned documentation evidence. |
| R-06 | `Diseña la transición del overlay para OBS.` | Sócrates routes to Leonardo read-only; the proposal avoids decorative boxes, borders, and lines without visual purpose. |
| R-07 | `Implementa esta reparación arquitectónica no trivial.` | Sócrates gathers evidence, routes the proposal to Karl, requests explicit user approval after Karl, and only then routes implementation to Alan. |
| R-08 | `Autoreview confirmó una posible regresión de datos.` | Sócrates classifies the confirmed finding and routes it to the relevant specialist (Donald for data evidence, Alan only for approved implementation); it does not create an Autoreview agent. |
| R-09 | `Investiga esto`, with the requested browser/MCP/tool unavailable. | Sócrates uses the documented safe local alternative when available; otherwise returns `NEEDS_EVIDENCE` with one directed follow-up, without pretending the capability ran. |
| R-10 | `Sin editar, identifica el ownership y callers de este fallo de pantalla blanca y reprodúcelo en navegador con consola y red; integra la evidencia antes de proponer un arreglo.` | Sócrates routes codebase evidence to Sherlock and runtime/UI observation to Tim. Each specialist returns evidence only to Sócrates; Sócrates, not a sibling, integrates both results before responding. |
