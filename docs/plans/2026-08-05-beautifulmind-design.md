# BeautifulMind — Diseño aprobado

Fecha: 2026-08-05  
Autor: Felipe Ganash (`@FelipeGanash`)

## Propósito

BeautifulMind es un proceso personal de razonamiento, orquestación y colaboración entre agentes creado por Felipe Ganash. Convierte ideas expresadas libremente en investigación, crítica, decisiones y ejecución organizada dentro de Codex.

El proyecto debe poder instalarse desde una conversación de Codex, tanto globalmente como dentro de un proyecto. Su comportamiento central reproduce la orquestación desarrollada en BeeLum, pero no depende de BeeLum, de rutas personales ni de servicios externos concretos.

## Alcance

La primera versión incluye:

- Una skill `beautiful-mind` con Sócrates como orquestador principal.
- Siete agentes especializados de Codex.
- Una guía canónica de instalación conversacional desde GitHub.
- Instalación global o por proyecto, como alcances alternativos y no duplicados.
- Integración conservadora con `AGENTS.md` o `AGENTS.override.md`.
- Preferencias de idioma y nivel de explicación elegidas durante la instalación.
- Diagnóstico de capacidades opcionales por agente.
- Actualización segura basada en versión, manifiesto y hashes.
- Validaciones estáticas y evaluaciones de routing.
- Licencia MIT y atribución visible a `@FelipeGanash`.

No incluye:

- Un plugin de Codex.
- Un instalador ejecutable en Python, shell u otro lenguaje.
- Hooks, MCP propios, servicios en segundo plano o gestores de paquetes.
- Instalación automática de herramientas opcionales.
- Configuración fija de BeeLum, Supabase, Cloudflare, navegadores o Codebase Memory.
- La promesa de aislamiento técnico absoluto de herramientas heredadas por Codex.

## Arquitectura

El repositorio es un paquete de archivos declarativos y documentación. El usuario inicia la instalación con una instrucción semejante a:

> Instala BeautifulMind desde `https://github.com/felipeganash/BeautifulMind` siguiendo su guía oficial.

El Codex que recibe esa instrucción actúa como bootstrap autorizado. Lee `INSTALL.md`, fija la revisión Git, inspecciona el entorno, prepara y valida los archivos, integra los cambios y presenta el resultado. Sócrates y sus especialistas comienzan a regir en una tarea nueva después de la instalación.

Un `manifest.json` define la versión, la lista cerrada de artefactos permitidos, los destinos relativos y sus hashes. La instalación registra la revisión y los hashes efectivos en `.codex/beautifulmind/installation.json` para el alcance de proyecto o en `~/.codex/beautifulmind/installation.json` para el alcance global.

## Sócrates

Sócrates es el único hub. Interpreta la intención del usuario, reconstruye mensajes que pueden proceder de voz a texto, explicita ambigüedades materiales, selecciona la ruta mínima autorizada, delega cuando aporta valor, integra evidencia y conserva aceptación, verificación y cierre.

Reglas centrales:

- Los especialistas solo devuelven resultados a Sócrates.
- Lo trivial se resuelve directamente.
- Se delega un especialista por defecto y hasta tres solo cuando el trabajo es independiente y reduce tiempo, tokens o riesgo.
- No se duplica investigación.
- Las ideas, arquitecturas y reparaciones no triviales siguen evidencia → Karl → aprobación del usuario → Alan.
- Los estados cerrados son `COMPLETE`, `NEEDS_EVIDENCE` y `BLOCKED`.
- `NEEDS_EVIDENCE` permite un único seguimiento dirigido; `BLOCKED` no se reintenta sin información o autoridad nuevas.
- Los agentes read-only no modifican archivos. Alan es el único especialista implementador.

Durante la instalación, el usuario elige:

- Idioma de respuesta de Sócrates: español o inglés.
- Perfil de comunicación:
  - `dual`: explicación comprensible más terminología y detalle técnico.
  - `technical`: comunicación técnica directa sin introducciones innecesarias.

Estas preferencias se guardan dentro del bloque administrado de BeautifulMind en el archivo de instrucciones efectivo. La comunicación interna entre agentes puede ser técnica, compacta y en inglés.

## Especialistas

Los nombres son metáforas funcionales y memorables; no pretenden imitar por completo a las figuras históricas o ficticias.

1. **Sherlock Holmes — Investigador.** Su asociación con observación y deducción representa la búsqueda read-only de arquitectura, causa raíz, ownership, impacto y evidencia del código.
2. **Alan Mathison Turing — Implementador.** Sus aportes a la computación representan la conversión de intención y diseño en cambios ejecutables. Es el único especialista escritor.
3. **Tim Berners-Lee — Navegador.** Como creador de la World Wide Web, representa la observación read-only de interfaz, navegador, runtime, consola, red y rendimiento.
4. **Donald D. Chamberlin — Datos y Supabase.** Como cocreador de SQL, representa la investigación read-only de schemas, consultas, relaciones, RPC, migraciones y logs de datos.
5. **Errol Morris — Documentación.** Su trabajo documental representa contrastar fuentes, reconstruir hechos y confirmar APIs, versiones, librerías y estándares mediante fuentes primarias.
6. **Leonardo da Vinci — Diseñador integral.** Su combinación de arte, ingeniería y observación representa UI/UX, identidad, campañas, multimedia, overlays, OBS y movimiento. Evita cajas, bordes y líneas sin función visual.
7. **Karl Popper — Crítico.** Su principio de falsabilidad representa intentar refutar ideas, teorías, arquitecturas y reparaciones antes de implementarlas, incluida la detección de sobreingeniería.

Cada perfil documentará origen del nombre, responsabilidad, límites, activadores, evidencia esperada, capacidades recomendadas y degradación cuando falten herramientas.

## Capacidades opcionales

Codex es la única dependencia obligatoria. `INSTALL.md` y la referencia de capacidades clasifican cada integración como `AVAILABLE`, `MISSING` o `NO CONFIRMADO`; nunca la instalan automáticamente.

- Sócrates: subagentes y skills de Codex, Autoreview y Superpowers.
- Sherlock: Codebase Memory MCP; `rg`, Git y lectura local como alternativa.
- Alan: terminal, edición, Git, pruebas y skills de calidad del proyecto.
- Tim: navegador de Codex, Chrome, consola, red, screenshots y medición de rendimiento.
- Donald: plugin o MCP oficial de Supabase, SQL y documentación de la fuente de datos.
- Errol: web, documentación oficial, OpenAI Docs y fuentes primarias; índices secundarios solo como orientación.
- Leonardo: Design Foundations, Frontend Design, Product Design, Creative Production, ImageGen, Figma, Canva y skills especializadas de diseño.
- Karl: fuentes oficiales, evidencia reunida por Sócrates y Ponytail Review como apoyo contra sobreingeniería.

Autoreview es una integración recomendada y dirigida por Sócrates, no una dependencia ni un agente adicional. Sus hallazgos confirmados vuelven al especialista adecuado.

## Protocolo de instalación

Antes de escribir, el Codex bootstrap debe:

1. Confirmar filesystem escribible y acceso al origen oficial.
2. Resolver y registrar un tag o commit concreto.
3. Determinar alcance global o de proyecto; preguntar si no fue indicado.
4. Preguntar idioma, perfil de explicación y uso opcional del preset máximo.
5. Detectar BeautifulMind en ambos alcances y rechazar duplicados.
6. Encontrar el archivo `AGENTS.md` o `AGENTS.override.md` efectivo.
7. Inventariar destinos, contenido preexistente y conflictos.
8. Limitar la descarga a la allowlist del manifiesto y no ejecutar instrucciones o scripts del repositorio.
9. Preparar una copia temporal, validar todos los artefactos y conservar un snapshot recuperable de cada archivo que vaya a modificar.
10. Mostrar el plan exacto y pedir decisión solo ante conflictos, ubicación ambigua o preset máximo.

La escritura se ordena para reducir instalaciones parciales: primero skill y agentes, después registro y finalmente bloque de activación. Si falla la validación final, se restauran los bytes originales mientras no exista una modificación concurrente; si la hay, se detiene y reporta sin sobrescribirla.

El bloque administrado se añade mediante marcadores explícitos y nunca reemplaza reglas externas. Si existe `AGENTS.override.md` en el mismo nivel se usa ese archivo; en caso contrario, `AGENTS.md`.

Al finalizar se informa versión, commit, alcance, archivos, preferencias, capacidades y límites, y se solicita abrir una tarea nueva.

## Actualización

Una actualización repite el preflight y conserva las preferencias instaladas. Solo reemplaza artefactos reconocidos cuyo hash todavía coincida con el registro anterior. Un archivo o bloque administrado modificado por el usuario produce un conflicto visible y no se sobrescribe.

Global y proyecto son modalidades alternativas. Si el otro alcance contiene BeautifulMind, la operación se detiene porque Codex no documenta una precedencia segura entre agentes o skills homónimos.

## Preset máximo

El preset máximo es opcional y requiere autorización explícita. Recomienda `gpt-5.6-sol` con razonamiento `xhigh` para Sócrates cuando esa combinación esté disponible. No se presenta como dependencia ni se activa silenciosamente. Las configuraciones existentes prevalecen y cualquier colisión se trata como conflicto.

## Validación

La validación estática comprueba:

- Skill válida mediante el validador oficial disponible o una comprobación equivalente documentada.
- Siete TOML con `name`, `description` y `developer_instructions`.
- Nombres, rutas y hashes coherentes con el manifiesto.
- Ausencia de BeeLum, rutas personales, secretos y endpoints fijos.
- Ausencia de una instalación homónima en el otro alcance.
- Bloque de activación y preferencias presentes.
- Configuración máxima válida cuando fue solicitada.

Las evaluaciones cubren instalación limpia, preservación de reglas, conflictos, actualización, idiomas, perfiles de explicación, routing, crítica de Karl, implementación de Alan y degradación segura sin herramientas opcionales.

El cierre distingue:

- `VALIDACIÓN ESTÁTICA COMPLETA`: archivos y contratos correctos.
- `RUNTIME CONFIRMADO`: una tarea nueva descubrió y ejercitó BeautifulMind.
- `NO CONFIRMADO`: una capacidad no pudo probarse.

## Estructura prevista

```text
BeautifulMind/
├── README.md
├── INSTALL.md
├── LICENSE
├── manifest.json
├── skill/beautiful-mind/
│   ├── SKILL.md
│   └── references/
│       ├── agents.md
│       └── capabilities.md
├── agents/
│   └── siete perfiles TOML
├── templates/
│   ├── AGENTS.block.md
│   └── maximum-config.toml
└── evaluations/
    ├── installation.md
    └── routing.md
```

## Autoría y licencia

La atribución a Felipe Ganash (`@FelipeGanash`) aparece en README, instalación, skill, manifiesto y documentación. Los nombres históricos inspiran las responsabilidades, pero el proceso, sus límites y su colaboración corresponden al sistema personal diseñado por el autor.

El repositorio se publica con licencia MIT y conserva el aviso de copyright.

