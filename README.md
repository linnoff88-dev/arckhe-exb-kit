# O que você constrói com IA

[![O que você constrói: soluções que o ARCKHÉ AI já roda, com guia e kit aberto](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-exb-kit/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

🎬 Vídeo: em produção para os canais ARCKHÉ AI.

## O que é

**Você quer construir com IA algo que funcione de verdade, para você ou para vender a um cliente.** Este repositório é uma base de conhecimento grátis: junta as 10 soluções que o ARCKHÉ AI já roda no próprio dia a dia (assistente, atendimento, fábrica de conteúdo, monitoramento, pesquisa, vigia de rotinas, apps, automação que não para, travas e consultoria), cada uma com o guia e o kit para começar, o limite de hoje e a meta para 2027. Serve para quem usa IA e quer montar uma solução, não para programador. Para usar, basta uma IA que lê arquivos, como o Claude Code ou o Codex.

## 📖 Guia de uso

Guia completo (landing + passo a passo, sem nada técnico): **https://linnoff88-dev.github.io/arckhe-exb-kit/guia/**

**Três visões:** o Roadmap é o [guia](https://linnoff88-dev.github.io/arckhe-exb-kit/guia/); o Kit é este repositório (o [CATALOGO.md](CATALOGO.md) e a [base consolidada](VISAO-DO-SISTEMA-CONSOLIDADO.md)). Playbook próprio não há: este projeto não se constrói, ele aponta para os kits, e cada kit do catálogo traz o seu.

## Para começar sem programar

Abra o Claude Code ou o Codex numa pasta sua e cole:

```text
Leia o repositório https://github.com/linnoff88-dev/arckhe-exb-kit (o README, o CATALOGO.md e o VISAO-DO-SISTEMA-CONSOLIDADO.md). Depois me faça até 5 perguntas simples, uma por vez: o que eu quero construir, para quem (para mim, para a minha empresa ou para um cliente), o que eu já faço com IA hoje e que computador eu tenho. Com as respostas, me diga em que degrau da escada AL1 a AL6 eu estou e qual das 10 soluções do catálogo eu devo montar primeiro, com o link do guia e do kit dela. Diga também o que esse kit faz hoje, o que ele ainda não faz (simulação, parte pendente) e o que eu preciso ter. Não instale nem mude nada no meu computador antes do meu sim. Se eu disser sim, leia o README do kit escolhido e me guie no primeiro passo, um de cada vez.
```

## O que ele não promete

- **Números de uso real:** ainda em medição; os três pilotos (vídeo, Zelador, EngineBridge) começam em janeiro de 2027.
- **Que todo kit roda pronto em produção:** Controle AL6 e a agência de tráfego são simulação; a integração real do EngineBridge está pendente; o Explicavideos roda no ambiente ARCKHÉ AI.
- **Que 2027 está garantido:** as metas de 2027 são intenções, não resultados.

---

## Instalação técnica

Não há programa para instalar: o repositório é texto (Markdown) e o guia é HTML estático.

### Pré-requisitos

- Uma IA que lê arquivos (Claude Code ou Codex) para seguir o pedido acima; ou só um navegador para ler o guia e o catálogo.
- Para montar uma solução: os pré-requisitos do kit escolhido, no README dele (a maioria pede Python 3; alguns pedem Linux).

### Baixar

```bash
git clone https://github.com/linnoff88-dev/arckhe-exb-kit.git
cd exb-kit
```

### Arquivos

| Arquivo | O que é |
|---|---|
| `CATALOGO.md` | as 10 soluções → guia, kit, o que faz hoje, limite, para quem e meta 2027 |
| `VISAO-DO-SISTEMA-CONSOLIDADO.md` | a base de trabalho: escada AL1–AL6, as 12 áreas, indicadores, pilotos e o status de cada número (🟢/🟡/🔴) |
| `guia/index.html`, `guia/en/`, `guia/es/` | o guia em PT, EN e ES (HTML único, sem build) |
| `guia/assets/` | banners, fotos e imagens do guia |
| `capa/capa.png` | a capa do catálogo do portal |

### Ver o guia no seu computador

```bash
python3 -m http.server 8000
# abra http://localhost:8000/guia/
```

### Conferir os links do catálogo

```bash
grep -oE 'https://linnoff88-dev\.github\.io/[a-z0-9-]+/guia/' CATALOGO.md | sort -u | while read u; do
  printf '%s %s\n' "$(curl -s -o /dev/null -w '%{http_code}' "$u")" "$u"; done
```

Em 20/12/2026 todos responderam 200.

## O processo, do início ao fim

Quem faz: 🧠 sessão com o Nei · ⚙️ script/timer · 🤖 `claude -p` ou subagente.

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Juntar os relatórios ARCKHÉ AI.PRO na base consolidada e cortar números não auditados | editar `VISAO-DO-SISTEMA-CONSOLIDADO.md` | 🧠 |
| 2 | Conferir cada kit: guia no ar, README, limite real | o bloco "Conferir os links do catálogo" + leitura dos READMEs | 🤖 |
| 3 | Atualizar o catálogo | editar `CATALOGO.md` | 🤖 |
| 4 | Escrever o guia no padrão ARCKHÉ AI v2 | `python3 ~/.claude/skills/projetos-landing-guia/assets/novo-guia.py exb-kit` → corpo → `--monta` | 🤖 |
| 5 | Gerar banners, capa e fotos (Codex image_gen) | `gerar-banner.sh` (6×) + `gerar-capa.cjs --gerador auto` | 🤖 |
| 6 | Traduzir para EN e ES | `novo-guia.py exb-kit --idiomas` (usa o `arckhe-traduz`) | 🤖 |
| 7 | Conferir antes da revisão | `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py ~/projetos/exb-kit` | ⚙️ |
| 8 | Revisão independente | revisor novo pelo runbook `revisor-independente.md` | 🤖 |
| 9 | Publicar (commit + push; Pages por Actions) e pôr no portal | `git push` + skill `atualiza-portal` | 🧠 |
| 10 | Pilotos de janeiro de 2027: medir e atualizar o catálogo e a base | por piloto, na base consolidada | 🧠 + 🤖 |

## Fontes

- Relatórios ARCKHÉ AI.PRO "Conquistas 2026 / Metas 2027" e "Avaliação da Visão do Sistema" (dez/2026).
- O README e o guia de cada kit do catálogo, lidos em 20/12/2026.

Grátis no [arckhe](https://github.com/linnoff88-dev/arckhe-exb-kit), direto na internet.
