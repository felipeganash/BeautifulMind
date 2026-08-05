# BeautifulMind

BeautifulMind instala un proceso portátil para que Codex convierta trabajo no trivial en evidencia, crítica, decisiones y ejecución con ownership claro. Fue creado por Felipe Ganash (`@FelipeGanash`); los ocho nombres son metáforas de rol, no agentes históricos.

```text
Instala BeautifulMind desde https://github.com/felipeganash/BeautifulMind siguiendo su guía oficial.
```

Sigue el [protocolo oficial de instalación](INSTALL.md). El bootstrap instala una revisión fijada, valida hashes y nunca ejecuta scripts del repositorio.

## Alcance y preferencias

Elige un único alcance:

- `project`: instala la skill y perfiles dentro de un proyecto concreto.
- `global`: instala la skill y perfiles en el hogar de Codex.

Los alcances son alternativos: una instalación conocida en el otro alcance se considera duplicada y se detiene. Durante la instalación debes escoger idioma (`es` o `en`) y explicación (`dual` o `technical`). El preset máximo, con `gpt-5.6-sol` y `xhigh`, es opcional: requiere un `sí` explícito y compatibilidad comprobada; nunca reemplaza una configuración conflictiva.

## Las ocho mentes

Sócrates orquesta. Sherlock investiga; Alan implementa; Tim observa runtime; Donald investiga datos y Supabase sin mutar; Errol confirma documentación; Leonardo diseña; Karl intenta refutar propuestas antes de implementarlas. Alan es el único especialista que escribe archivos; los demás devuelven evidencia exclusivamente a Sócrates.

Consulta los contratos completos en [agentes](skill/beautiful-mind/references/agents.md), las [capacidades opcionales](skill/beautiful-mind/references/capabilities.md) y las evaluaciones de [instalación](evaluations/installation.md) y [routing](evaluations/routing.md). Codex es el único requisito; BeautifulMind diagnostica capacidades opcionales como `AVAILABLE`, `MISSING` o `NO CONFIRMADO`, sin instalarlas.

## Actualizaciones y primer uso

Actualiza invocando de nuevo el prompt con una revisión concreta. El protocolo compara hashes del registro previo, conserva preferencias y se detiene ante archivos propios modificados, colisiones o marcadores inválidos; no sobrescribe trabajo del usuario.

Una instalación satisfactoria solo entrega validación estática. El runtime de V1 **NO ESTÁ CONFIRMADO** hasta que abras una tarea nueva y BeautifulMind se descubra y se ejerza allí.

Diseño aprobado: [diseño](docs/plans/2026-08-05-beautifulmind-design.md). Plan de implementación: [plan](docs/plans/2026-08-05-beautifulmind-implementation.md). Licencia: [MIT](LICENSE).
