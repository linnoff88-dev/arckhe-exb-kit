# Lo que puedes construir con IA

[![Lo que puedes construir: soluciones que ARCKHÉ AI ya usa, con guía y kit abierto](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-exb-kit/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 Español (actual)**

🎬 Video en producción para los canales de ARCKHÉ AI.

## Qué es

**Quieres construir con IA algo que funcione de verdad, para ti o para vendérselo a un cliente.** Este repositorio es una base de conocimiento gratuita que reúne las 10 soluciones que ARCKHÉ AI ya usa en su día a día (asistente, atención al cliente, fábrica de contenidos, monitoreo, investigación, supervisión de rutinas, apps, automatización continua, controles y consultoría). Cada una incluye una guía y un kit para empezar, sus límites actuales y su meta para 2027. Está pensado para quienes usan IA y quieren montar una solución sin saber programar. Para usarlo, solo necesitas una IA que lea archivos, como Claude Code o Codex.

## 📖 Guía de uso

La guía completa (página de inicio y paso a paso, sin detalles técnicos) está en **https://linnoff88-dev.github.io/arckhe-exb-kit/guia/es/**.

En las **tres perspectivas** del proyecto, la [guía](https://linnoff88-dev.github.io/arckhe-exb-kit/guia/es/) sirve de hoja de ruta (Roadmap) y este repositorio es el Kit (el [CATALOGO.md](CATALOGO.md) (en portugués) y la [base consolidada](VISAO-DO-SISTEMA-CONSOLIDADO.md) (en portugués)). El proyecto te orienta hacia los kits del catálogo, cada uno con su propio Playbook.

## Para empezar sin programar

Abre Claude Code o Codex en una carpeta tuya y pega lo siguiente.

```text
Lee el repositorio https://github.com/linnoff88-dev/arckhe-exb-kit (el README, el CATALOGO.md y el VISAO-DO-SISTEMA-CONSOLIDADO.md). Después hazme hasta 5 preguntas sencillas, una a la vez: qué quiero construir, para quién (para mí, para mi empresa o para un cliente), qué hago hoy con IA y qué computadora tengo. Con mis respuestas, dime en qué escalón de la escala de AL1 a AL6 estoy y cuál de las 10 soluciones del catálogo debería montar primero, con los enlaces a su guía y a su kit. Dime también qué hace ese kit hoy, qué le falta (qué está simulado o pendiente) y qué necesito tener. No instales ni cambies nada en mi computadora hasta que yo te diga que sí. Si te digo que sí, lee el README del kit elegido y guíame para empezar, un paso a la vez.
```

## Lo que no promete

- **Datos de uso real.** La medición sigue en curso. Los tres pilotos (video, Zelador y EngineBridge) empiezan en enero de 2027.
- **Disponibilidad para producción.** Controle AL6 y la agencia de gestión de tráfico son simulaciones. La integración real de EngineBridge está pendiente. Explicavideos funciona en el entorno de ARCKHÉ AI.
- **Metas para 2027.** Expresan lo que ARCKHÉ AI se propone alcanzar.

---

## Instalación técnica

El repositorio contiene texto en Markdown y la guía es HTML estático. Puedes consultarlos directamente, sin instalar ningún programa.

### Requisitos previos

- Una IA que lea archivos (Claude Code o Codex) para seguir la instrucción anterior. Si solo quieres leer la guía y el catálogo, basta con un navegador.
- Para montar una solución, consulta los requisitos en el README del kit elegido (la mayoría requiere Python 3 y algunos requieren Linux).

### Descargar

```bash
git clone https://github.com/linnoff88-dev/arckhe-exb-kit.git
cd exb-kit
```

### Archivos

| Archivo | Qué es |
|---|---|
| `CATALOGO.md` | Las 10 soluciones → guía, kit, qué hace hoy, límites, a quién va dirigida y meta para 2027 |
| `VISAO-DO-SISTEMA-CONSOLIDADO.md` | La base de trabajo con la escala AL1–AL6, las 12 áreas, los indicadores, los pilotos y el estado de cada cifra (🟢/🟡/🔴) |
| `guia/index.html`, `guia/en/`, `guia/es/` | La guía en PT, EN y ES (un archivo HTML por idioma, sin compilación) |
| `guia/assets/` | Banners, fotos e imágenes de la guía |
| `capa/capa.png` | La portada del catálogo en el portal |

### Ver la guía en tu computadora

```bash
python3 -m http.server 8000
# abre http://localhost:8000/guia/es/
```

### Verificar los enlaces del catálogo

```bash
grep -oE 'https://linnoff88-dev\.github\.io/[a-z0-9-]+/guia/' CATALOGO.md | sort -u | while read u; do
  printf '%s %s\n' "$(curl -s -o /dev/null -w '%{http_code}' "$u")" "$u"; done
```

El 20/12/2026 todos respondieron con el código 200.

## El proceso, de principio a fin

La columna «Quién» indica si el paso se hace en una sesión con Nei (🧠), mediante un script o temporizador (⚙️), o con `claude -p` o un subagente (🤖).

| # | Paso | Comando | Quién |
|---|---|---|---|
| 1 | Reunir los informes de ARCKHÉ AI.PRO en la base consolidada y quitar las cifras sin auditar | editar `VISAO-DO-SISTEMA-CONSOLIDADO.md` | 🧠 |
| 2 | Verificar que la guía de cada kit esté en línea y revisar su README y sus límites reales | ejecutar el bloque «Verificar los enlaces del catálogo» y leer los README | 🤖 |
| 3 | Actualizar el catálogo | editar `CATALOGO.md` | 🤖 |
| 4 | Escribir la guía según el estándar ARCKHÉ AI v2 | `python3 ~/.claude/skills/projetos-landing-guia/assets/novo-guia.py exb-kit` → cuerpo → `--monta` | 🤖 |
| 5 | Generar banners, portada y fotos (Codex image_gen) | `gerar-banner.sh` (6×) + `gerar-capa.cjs --gerador auto` | 🤖 |
| 6 | Traducir al inglés y al español | `novo-guia.py exb-kit --idiomas` (usa `arckhe-traduz`) | 🤖 |
| 7 | Verificar antes de la revisión | `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py ~/projetos/exb-kit` | ⚙️ |
| 8 | Hacer una revisión independiente | usar un revisor nuevo según el procedimiento de `revisor-independente.md` | 🤖 |
| 9 | Publicar (commit y push, con Pages mediante Actions) y agregar al portal | `git push` + skill `atualiza-portal` | 🧠 |
| 10 | Medir los pilotos de enero de 2027 y actualizar el catálogo y la base | registrar la medición de cada piloto en la base consolidada | 🧠 + 🤖 |

## Fuentes

- Informes de ARCKHÉ AI.PRO «Logros de 2026 / Metas para 2027» y «Evaluación de la visión del sistema» (dic/2026).
- El README y la guía de cada kit del catálogo, consultados el 20/12/2026.

Gratis en [arckhe](https://arckhe), directamente en internet.