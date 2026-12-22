# Visão do Sistema ARCKHÉ AI — documento consolidado

> **Documento de trabalho, publicado aberto (20/12/2026).** É a base de conhecimento do guia [O que você constrói](https://linnoff88-dev.github.io/arckhe-exb-kit/guia/). Números marcados 🟡 ou 🔴 na §3 **não foram auditados** e não devem ser citados como fato; as colunas de 2027 são metas. O catálogo das soluções com os kits está em [CATALOGO.md](CATALOGO.md).

20/12/2026. Junta os 6 PDFs (IA_2027, Relatório 2026–2027, Soluções 2026–2027, Mapa 2027, Avaliação do plano, Conquistas 2026 / Metas 2027) e o plano anterior da Visão do Sistema. É a base única: as páginas, os relatórios e as visões de cada sistema saem daqui.

**Status:** plano **aprovado com ajustes** pela Avaliação. Os números ainda **não foram auditados**; cada um tem um status na §3.

---

## 0. ★ Eixo principal: o que o sistema ajuda VOCÊ a construir (Nei, 20/12/2026)

> "Mais do que sabermos nossos dados, é o que nosso sistema consegue ajudar as pessoas a construir."

**Os 2 últimos PDFs mostram isso? Só em parte.**
- **Conquistas §5** lista serviços que o membro pode oferecer, mas de forma **genérica** ("assistente virtual", "automação de processos"). Não cita **nenhum kit real**, não diz o que a pessoa monta, em quanto tempo, nem com o quê.
- **Conquistas §6** e **Avaliação §4** descrevem o formato (Roadmap, Playbook, Kit, Business Case), mas como promessa ("cada projeto deverá…"), sem um exemplo pronto.
- **Avaliação §6** dá nota **7/10 para "aplicação para os membros"**, e as três perguntas-piloto medem **o ARCKHÉ AI** (custo por vídeo, falhas resolvidas, troca de motor), não **o que o membro constrói**.
- **Não aparece:** que já existem **centenas de projetos com guia público** (contagem a auditar) (`github.io/.../guia`) que qualquer pessoa pode abrir e montar.

**Mudança no documento:** o eixo deixa de ser "o que o ARCKHÉ AI tem" e passa a ser **"o que você constrói com isso"**. Os nossos dados viram a **prova** de que funciona, não o assunto.

Cada área (§5) e cada Visão (§6) passa a responder primeiro:
1. **O que você constrói:** a coisa concreta, com o kit real e o link.
2. **Para quem:** você mesmo, a sua empresa ou o seu cliente.
3. **De onde você parte:** o degrau AL em que precisa estar e o tempo para montar.
4. **O que entrega e quanto vale:** o resultado e o Business Case.
5. **Prova:** o ARCKHÉ AI roda isso aqui, e os números mostram.

**Exemplos que já existem (mapa inicial, conferir cada um):**

| Você constrói | Kit real | Área | Para quem vende |
|---|---|---|---|
| Um vigia que confere suas automações de madrugada | `zelador` | Zelador | empresa com rotinas e agentes |
| Um consultor de IA que atende clientes (diagnóstico pago, pacote em 1 h) | `consultoria-evolucao` | Negócios | PMEs |
| Uma agência de tráfego pago com travas de dinheiro | `agencia-japa` | Negócios | anunciantes |
| Um agente montado por peças (canal, memória, regras, verificador) | `agente-por-pecas-kit` | Agentes | qualquer função digital |
| Um Jarvis aberto que opera o seu PC | `hover`, `opensky-local` | Jarvis | uso próprio, suporte |
| Uma fábrica de vídeo explicativo com avatar | `explicavideos` | Conteúdo/Vídeos | criadores, marcas |
| Vídeos automáticos a partir de dados públicos (alerta de tempo) | `eventosextremospub` | Motores | mídia local, prefeituras |
| Uma IA que cita a lei certa | `acervo-reforma` | Pesquisa/Conhecimento | contadores, escritórios |
| Rotinas da IA salvas e reaproveitadas | `fluxo-salvo` | Memória | quem repete tarefas |
| Travas para o agente não fazer besteira | `freio-do-agente`, `portao-5-perguntas`, `controle-al6` | Segurança/AL6 | empresas que vão delegar |
| Um app em peças trocáveis | `refaz-por-modulos` | Desenvolvimento | software house, freelancer |
| Uma troca automática de motor quando a cota acaba | `enginebridge` | EngineBridge | quem roda bots |

**Efeito nos pilotos (§8):** cada piloto ganha uma **segunda pergunta, voltada ao membro**: "uma pessoa de fora consegue montar isso com o kit, em quanto tempo, e o que entrega?" O teste é alguém (ou um agente zerado) seguir o guia do zero.

---

## 1. A tese, numa frase

> **Você pode construir com IA o que o ARCKHÉ AI já roda aqui:** vigias, agentes, fábricas de vídeo, consultorias e travas, cada um com kit, guia e prova de que funciona. Em 2026 aprendemos a construir sistemas que trabalham sozinhos (AL3–AL5). Em 2027 queremos que eles melhorem sozinhos, de forma controlada (AL6), e que você leve isso para o seu negócio ou para o seu cliente.

Lema: *Descobrir · Compreender · Experimentar · Construir · Compartilhar.*

## 2. Uma base, três públicos

| Visão | Pergunta que responde | Usa principalmente |
|---|---|---|
| **Interna** | O que temos, como funciona, onde precisamos melhorar? | provas, limites, indicadores, falhas |
| **Membro ARCKHÉ AI.PRO** | O que posso aprender, construir e oferecer aos meus clientes? | Roadmap, Playbook, Kit, serviços |
| **Empresarial** | Qual problema resolve, quanto custa, que resultado entrega? | Business Case, custo, retorno |

Fluxo: **ecossistema → coleta de evidências → base validada → as três visões**.

## 3. Números: o que dizemos e o que está comprovado

| Indicador (como aparece nos PDFs) | Status | O que eu vi hoje | Ação |
|---|---|---|---|
| Mais de 500 projetos | 🟡 conservador | o índice interno de projetos tem 1.385 registros (1.172 locais e no GitHub, 157 só locais, 56 só no GitHub) | definir o que é "projeto" (com guia? com commit nos últimos 90 dias?) e contar |
| Mais de 80 sistemas simultâneos | 🟡 a definir | 125 timers e dezenas de serviços `--user` ativos | definir "sistema" (timer, serviço ou motor) e contar |
| Mais de 100 vídeos por dia | 🔴 **não sustentado pelo yt-pubx** | yt-pubx em 30 dias: **208 vídeos em 16 canais, cerca de 7 por dia**, pico de 108 num dia | somar as outras saídas (Metricool/TikTok/IG, Telegram, fila ES, renders sem publicação) antes de repetir o número |
| Mais de 50 canais | 🟡 a medir | o yt-pubx publicou em 16 canais em 30 dias | contar os canais de todas as redes |
| 7 VPS + 1 DGX Spark | 🟢 provável | não conferido | listar no mapa de infraestrutura |
| 18 horas por dia de pesquisa | ⚪ declaração | não se mede por log | manter como declaração, sem chamar de métrica |
| Autonomia de 11% para 61% em 90 dias | 🟢 tem fonte | medição do `nivel-ia` de 13/11/2026 | refazer em janeiro de 2027 com a mesma régua |
| "Investimos em assinaturas e tokens" | ⚠️ conflito | a regra dura é usar só a assinatura, sem API | trocar por "assinaturas e infraestrutura própria": o custo fixo é uma vantagem |

**Regra:** nenhum número vai para página pública com status 🔴 ou 🟡.

## 4. Escada de autonomia AL1–AL6

| Nível | Capacidade | Situação (Conquistas) |
|---|---|---|
| AL1 | Conhecer a IA | Consolidado |
| AL2 | Utilizar | Consolidado |
| AL3 | Construir soluções, agentes e motores | Consolidado |
| AL4 | Delegar com validação humana | Em operação |
| AL5 | Executar com autonomia, operação contínua | Em expansão |
| AL6 | Autoaperfeiçoar: testar, comparar, incorporar ou reverter | Pesquisa e desenvolvimento |

**Critério de AL6 (é o mesmo nos PDFs):** o sistema testa uma mudança, compara com o desempenho anterior, incorpora só se melhorou e **sempre pode voltar** à versão anterior. Ciclo: objetivo humano → execução → monitoramento → avaliação → melhoria → experimento → *melhorou?* Se sim, incorpora; se não, reverte e registra.

## 5. As 12 áreas: hoje, prova e 2027

As 12 do Mapa são a espinha. As 16 áreas genéricas do Conquistas encaixam nelas (entre parênteses).

| Área | Sistema real | Hoje (2026) | Prova a coletar | 2027 |
|---|---|---|---|---|
| **Vigia** (monitoramento) | `continua`, `rtex-vigia` | detecta interrupções, retoma de onde parou | número de retomadas e taxa de sucesso | antecipar falhas |
| **Zelador** (autocorreção) | `zelador` | ronda de madrugada e pauta semanal | registro de consertos do Zelador: **vazio hoje**, ver §8 | eliminar causas recorrentes |
| **Observador** (pesquisa de melhorias) | a localizar (curso "IA local com observador") | identifica melhorias | definir o sistema e o registro | experimentar e validar melhorias |
| **EngineBridge** (independência tecnológica) | `enginebridge` v1.5.3 | escolhe o motor e a conta, sem IA; **integração real pendente** | banco local do EngineBridge: suspensões e trocas | otimizar custo, qualidade e desempenho |
| **Jarvis** (assistentes) | openpcbotv3, inemaccbot | recebe comandos, painel, troca de motor | pedidos atendidos e taxa de conclusão | gerenciar operações completas |
| **Memória** | memória Claude, `recall`, handoffs, FALHAS, LIMITES | registra experiências | registros por mês e reincidência | compartilhar lições entre sistemas (inteligência coletiva) |
| **Agentes** | subagentes, conselho, revisor independente | executam missões | missões e notas do revisor | formar equipes conforme a demanda |
| **Motores** (automação, desenvolvimento) | r7ex, rtex, explicavideos, inemavox, fila ES | automatizam processos | execuções por motor e tempo humano | criar e otimizar motores |
| **Conteúdo / Vídeos** | yt-pubx, Metricool, Telegram, portal | produz e publica (208 vídeos/30 dias no YouTube) | `yt-pubx/historico.jsonl` + Metricool | medir resultados e ajustar estratégia |
| **Pesquisa** | agent-reach, web-research, kits do portal | descobre novidades | kits publicados por mês | testar e incorporar tecnologias |
| **Negócios** | agencia-japa, consultoria-evolucao | automação operacional (simulações) | casos reais com cliente: **nenhum documentado ainda** | negócios autônomos com metas de resultado |
| **Infraestrutura** (IA local, multimodal, dispositivos) | máquina local + GPU, 7 VPS, DGX Spark | distribui a execução | inventário + vagas da GPU | ajustar recursos à demanda |

## 6. Modelo da Visão de cada sistema (8 blocos)

1. **A dor**, numa frase, falando com "você" (D20).
2. **Degrau AL** em que o sistema está.
3. **Capacidade hoje, com prova:** o comando, o log ou o número, e quando foi medido.
4. **Como funciona:** o processo do início ao fim (🧠 / ⚙️ / 🤖).
5. **Evolução 2027.**
6. **Limites atuais**, curtos e honestos.
7. **Quatro recursos:** Roadmap (para onde) · Playbook (como fazer) · Kit (o que usar) · **Business Case** (que valor gera e como vender).
8. **Indicadores**, os da §7 que se aplicam.

**Business Case** (novo; a Avaliação deu nota 6/10 para visão comercial): problema, perfil do cliente, conhecimentos necessários, prazo de implantação, custo de operação e manutenção, forma de cobrança, receita recorrente possível, riscos, limitações e evidência de resultado.

## 7. Indicadores de 2027 (os 10 que valem para todos)

| # | Indicador | Avalia |
|---|---|---|
| 1 | Horas humanas economizadas | produtividade |
| 2 | Custo por tarefa concluída | eficiência |
| 3 | % de intervenção humana (meta: autonomia > 90%) | autonomia |
| 4 | Taxa de sucesso das execuções | confiabilidade |
| 5 | Reincidência de erros | aprendizado |
| 6 | Tempo de recuperação de falhas | resiliência |
| 7 | Qualidade das entregas (nota do revisor e aprovação do Nei) | resultado |
| 8 | Tempo para implantar em outro cliente | escala |
| 9 | Custo de manutenção mensal | viabilidade comercial |
| 10 | Retorno financeiro comprovado | valor empresarial |

## 8. Três pilotos antes de ampliar (recomendação da Avaliação)

| Piloto | Pergunta | Fonte dos dados | O que já se vê |
|---|---|---|---|
| **1. Produção audiovisual** | Quanto tempo humano e quanto custa cada vídeo aprovado? | `yt-pubx/historico.jsonl`, filas, Metricool, aprovações no bot | 208 vídeos em 30 dias no YouTube, em 16 canais; falta separar os aprovados, medir tempo humano e somar as outras redes |
| **2. Zelador** | Quantas falhas foram resolvidas sem ninguém e quantas voltaram? | histórico, consertos e pautas do Zelador e `FALHAS.md` | **Registro de consertos vazio.** Hoje ele **diagnostica e propõe**; quem conserta é o Nei com a IA. A frase "corrige automaticamente" precisa ser ajustada ou comprovada |
| **3. EngineBridge** | Em uso real, a troca de motor mantém o trabalho andando? A que custo? | registros de troca e de cota do EngineBridge | o próprio README diz "integração com os sistemas reais ainda pendente"; o piloto precisa de uma rotina real ligada a ele |

Cada piloto termina com a sua Visão (8 blocos) e um Business Case. Validado o modelo, a coleta é automatizada e a análise passa para as outras áreas.

## 9. Motor de atualização contínua (o passo que aproxima do AL6)

Projetos → **coleta automática** (timer diário, como o `projetos-indice`) → análise de desempenho → validação das evidências (revisor independente) → **atualiza as visões** → saídas: portal, guias e materiais, relatórios de evolução, oportunidades de negócio. A mesma análise aponta onde fazer o próximo experimento controlado.

Para contar como AL6, o motor precisa provar que **a mudança melhorou o indicador** e que **foi possível reverter**. Só atualizar relatórios não basta.

## 10. O que os membros podem oferecer

| Já dá para desenvolver | Pretendemos viabilizar em 2027 |
|---|---|
| Assistente virtual para empresas | Funcionário digital especializado |
| Automação de atendimento | Departamento de atendimento inteligente |
| Produção automatizada de conteúdo | Agência digital altamente automatizada |
| Monitoramento de concorrentes | Inteligência estratégica |
| Relatórios automáticos | Análise contínua de oportunidades |
| Sistemas de gestão personalizados | Gestão operacional assistida por agentes |
| Automação de processos | Operações empresariais autônomas |
| Consultoria em IA | Acompanhamento contínuo |
| Desenvolvimento de aplicações | Manutenção e evolução autônoma de aplicações |
| Treinamento de equipes | Formação de gestores de agentes |

Modelo recorrente: diagnóstico → mapeamento → objetivos → construção → treinamento → contrato de acompanhamento → avaliação → novas oportunidades.

## 11. Cronograma 2027

| Período | Prioridade |
|---|---|
| Jan 2027 (antes do T1) | **3 pilotos** + números da §3 auditados + visão-mãe publicada |
| 1º tri | consolidar o AL5, autonomia > 90%, medir e documentar as soluções |
| 2º tri | AL6 com teste e reversão; mais autocorreção; assistentes multimodais |
| 3º tri | equipes de agentes + aprendizado compartilhado (inteligência coletiva) |
| 4º tri | negócios autônomos com metas de resultado |
| 2028 | inovação contínua |

O planejamento é revisto conforme a tecnologia, os custos e os resultados.

## 12. Riscos e ajustes de texto antes de publicar

- **Não prometer o que os dados não mostram:** "100+ vídeos/dia", "Zelador corrige automaticamente" e "EngineBridge alterna fornecedores em produção" precisam de prova ou de outra redação.
- **As previsões do IA_2027 são de outro autor e especulativas.** Apresentar como previsões dele, com a tabela "previsão × experiência ARCKHÉ AI", e não como resultado do ARCKHÉ AI.
- **Contradição de custo:** "tokens" × assinatura (§3).
- **Visão comercial e automação da atualização** foram as notas mais baixas da Avaliação (6/10). Os blocos Business Case (§6) e o motor de atualização (§9) existem para fechar isso.

## 13. Próximos passos

1. 🧠 Nei aprova este consolidado (ou corta).
2. 🤖 Auditar os números da §3 (contagens definidas por comando, anotadas ao lado).
3. 🤖 Rodar os 3 pilotos: medir, escrever a Visão (8 blocos) + Business Case de cada um e passar pelo revisor independente.
4. 🧠 Nei revisa os pilotos.
5. 🤖 Visão-mãe + pilotos viram página (padrão `projetos-landing-guia`, PT/EN/ES) e card no portal; os PDFs são refeitos com os números conferidos.
6. 🤖 Motor de atualização contínua (timer) para as outras áreas.
