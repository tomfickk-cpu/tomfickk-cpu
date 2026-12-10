# Wellington Carlos Fick

### Desenvolvedor de Software · Arquitetura Backend · AI-Native Engineering

[![LinkedIn](https://img.shields.io/badge/LinkedIn-conectar-0A66C2)](https://www.linkedin.com/in/wellington-carlos-fick-416111431)
[![GitHub](https://img.shields.io/badge/GitHub-tomfickk--cpu-181717)](https://github.com/tomfickk-cpu)

Desenvolvedor focado em **backend, arquitetura de sistemas distribuídos e engenharia orientada a IA**. Projeto e mantenho em produção sistemas reais — não protótipos: uma plataforma de orquestração multiagente e um serviço de visão computacional para operação de restaurantes.

Trabalho diariamente com o que o mercado chama de *AI-native development*: **context engineering, MCP, subagentes tipados, orquestração multiagente e spec-first** — como sistema real em operação, com rigor, testes e autonomia.

---

## 🧠 [ORCHESTRATOR](https://github.com/tomfickk-cpu/orchestrator)

**966 agentes de IA · 1.367 testes · 90,6% de cobertura · v4.70.0**

![Orchestrator](projetos/orchestrator/assets/cover.png)

**O motor rodando de verdade** — health check, roteamento de checkout Pix, fila durável e ledger de custo:

![Demo do Orchestrator no terminal](projetos/orchestrator/assets/demo-terminal.gif)

Plataforma de orquestração neural multiagente em produção:

- **Roteamento por intenção** com confiança explícita e fallback 3+1 camadas
- **DAG waves** — delegação paralela com subagentes validados por registry
- **Tiering cognitivo** — modelo econômico primeiro, escalonamento automático via avaliador de qualidade
- **Fila durável** SQLite com leases, retry, idempotência e resume
- **Ledger append-only** com replay completo de cada execução
- **Governança de custo** — 4 tetos de budget com metering real
- **Observabilidade** — Prometheus + 21 dashboards Grafana
- **Compliance nativa** — LGPD, eMAG e verticais brasileiras (Pix/BACEN, licitações)

📊 **Métricas de produção:** 157 runs no ledger · 90,4% de sucesso · roteamento < 1s · 70 releases versionadas

🧠 **Por que é essencial:** cérebro agnóstico à interface que centraliza inteligência e controle da execução — transforma consumo bruto de tokens em operação cirúrgica, entrega ~90% de paridade com o estado da arte com custo previsível e soberania técnica. É a camada de otimização de custos para automação pesada.

🌐 **Vitrine comercial:** [meupack.dev](https://meupack.dev) — o Orchestrator empacotado como produto

---

## 📦 MEUPACK — o Orchestrator como produto SaaS

**966 agentes especializados · instalação 1-clique · 67x de economia medida em produção**

![MeuPack](projetos/meupack/assets/cover.png)

![MeuPack — Visão de Águia, meupack.dev](projetos/meupack/assets/visao-de-aguia.png)

O Orchestrator entregue como produto — não só engenharia, mas distribuição real:

- **Catálogo unificado** — dev · cloud · IA · segurança · automação, roteado por PolicyEngine com confiança explícita
- **25 profissões executadas** — engenharia, jurídico, saúde, hotelaria e mais, via DAG em waves
- **Fila durável SQLite** — leases, retry, idempotência, resume após crash; ledger append-only com replay
- **PlayMode anti-alucinação** — explora a codebase real antes de gerar código
- **Licenças HMAC-SHA256** + webhook de pagamento validado — distribuição comercial pronta
- **Motor compilado em Nuitka** — Windows, Linux e macOS

**O motor rodando de verdade** — health check, roteamento de checkout Pix, fila durável e extrato de custo:

![Demo do motor MeuPack no terminal](projetos/meupack/assets/demo-terminal.gif)

### Sistema de distribuição self-service

O cliente entra, escolhe o plano e compra sozinho — sem vendas manual:

- **Checkout integrado Mercado Pago** — assinatura mensal com cancelamento quando quiser, ou pagamento único (30 dias)
- **Licença nova a cada cobrança** — chave HMAC entregue por e-mail automaticamente após aprovação do webhook
- **Webhooks validados** — entrega fail-closed: só libera licença com pagamento confirmado

#### Planos — iguais ao site

![Planos MeuPack — DEMO, ESSENTIAL, PRO, INTERPRISE e VITALÍCIO](projetos/meupack/assets/planos.png)

| Plano | Preço | Capacidade | Destaque |
|---|---|---|---|
| 🎁 **DEMO** | Grátis | ~0,5% — 5 agents | Teste a instalação, setup guiado |
| **ESSENTIAL** | R$17/mês | ~5% — 46 agents | Todas as plataformas (OpenCode, Cursor, VS Code, Windsurf) |
| **PRO** | R$67/mês | 50% — 458 agents nível STANDARD | Web/mobile/backend — sem Orchestrator |
| 🃏 **INTERPRISE** | ~~R$247~~ **R$147/mês** (40% OFF) | 100% — 966 agents + Orchestrator | Delegação automática, IA/ML, Cloud, IoT, suporte VIP |
| ♾️ **INTERPRISE VITALÍCIO** | **R$3.500 único** | 100% — idêntico ao Interprise | Paga uma vez só: atualizações e suporte VIP **para sempre**, licença transferível |

![Checkout MeuPack — assinatura e pagamento único via Mercado Pago](projetos/meupack/assets/checkout.png)

🌐 **[meupack.dev](https://meupack.dev)** · cartão de visita: [meupack.dev/cartao.html](https://meupack.dev/cartao.html) · assinar: [meupack.dev/assinar.html](https://meupack.dev/assinar.html)

---

## 🛡️ GERENTE GUARDIÃO

**Visão computacional real · 41 testes · 19 checks E2E · separação ReID medida**

![Gerente Guardião](projetos/gerente-guardiao/assets/cover.svg)

Serviço anti-evasão para restaurantes — detecta saídas sem pagamento em tempo real:

- **ReID por aparência sem reconhecimento facial** — OSNet x1_0 (ONNX) + cor + altura + trajetória → LGPD-friendly por design
- **POS como fonte de verdade, fail-closed** — integração por polling + webhook; indisponibilidade nunca libera uma conta
- **Multi-câmera com re-identificação** — limiar calibrável por câmera, por tenant
- **Loop de aprendizado auditado** — feedback do gerente ajusta o modelo; toda mudança de configuração tem trilha de auditoria e rollback em 1 clique
- **Alerta que chega** — WebSocket no dashboard + WhatsApp/webhook, com deduplicação persistida e retry — alarme confiável, não spam
- **CI containerizado que prova a ponta** — a simulação de visão precisa gerar um alerta real consultável na API para o pipeline passar

**Stack:** NestJS · PostgreSQL + pgvector · Python/ONNX/OpenCV · Next.js · Socket.IO · Docker

📂 **[Case completo →](projetos/gerente-guardiao/)** — screenshots do produto em operação, métricas ReID medidas e [arquitetura detalhada](projetos/gerente-guardiao/docs/ARQUITETURA.md)

---


## 🤖 MEUAGENT / FRANCISCA — Agente de IA em produção no WhatsApp

**Agente conversacional real · TTS neural · roteamento multi-provider com fallback**

Assistente de voz e texto operando 24/7 no WhatsApp — não é demo, é o sistema que me atende:

- **Roteamento LLM multi-provider** — cadeia de fallback automática entre providers (Anthropic/OpenAI/locais) com timeout adaptativo e failover medido em produção
- **TTS neural PT-BR** — resposta por áudio com voz neural + texto, via Evolution API (sendMedia)
- **Anti-loop por design** — deduplicação de mensagens self-chat via ledger de IDs enviados
- **Self-healing** — watchdog monitora latência de provider e alerta antes da degradação virar falha
- **Diagnóstico em produção** — rastrei causa raiz de respostas degradadas (timeout de provider vs. modelo 3B de fallback) via métricas do banco, não achismo

**Stack:** Node.js · Python · Docker · SQLite ledger · Evolution API · Whisper/TTS neural

---

## 🔀 OMNIRoute — Gateway LLM multi-provider

**491 modelos catalogados · 9+ providers · fallback automático medido**

Gateway de roteamento entre providers de LLM com:

- Health-check e circuit breaker por provider
- Rotação de credenciais lida do vault a cada chamada
- Métricas de latência/falha por modelo — base real para tiering cognitivo do Orchestrator

---

## 🧾 CONTACERTA — contabilidade inteligente por IA

**O assistente fiscal-contábil que executa sozinho — com base legal citada em cada ação**

![ContaCerta](projetos/contacerta/assets/hero.png)

- **PGDAS-D, DEFIS, NF-e automática e SPED** — a IA executa tarefas que levariam 40+ horas/mês, em segundos
- **Cross-check fiscal diário** — cruza PDV × NF-e × EFD × PGDAS-D × eSocial e encontra divergências antes do fisco
- **Simulação tributária** — compara MEI vs Simples vs Presumido vs Real com carga efetiva real
- **Anti-alucinação** — RAG em fontes legais verificadas; se não tem certeza, diz "consulte seu contador"
- **LGPD total** — AES-256, 2FA + biometria, ROPA documentado, DPO designado

![ContaCerta — resumo de impacto](projetos/contacerta/assets/resumo.png)

**Resultado:** 40+ horas economizadas/mês · 15+ obrigações monitoradas · R$ 0 em multas por esquecimento

![ContaCerta — tour pela plataforma](projetos/contacerta/assets/demo-contacerta.gif)

---

## 🏢 NEOERP LUX — ERP completo on-premise

**Seus dados ficam na sua máquina — sem mensalidade de nuvem**

![NeoERP Lux](projetos/neoerp/assets/hero.png)

- **Dashboard em tempo real** — vendas do dia, faturamento, produtos parados, alertas
- **PDV** — ponto de venda com Pix, cartão e dinheiro; venda finalizada em segundos
- **Estoque com alerta de mínimo** — avisa antes de faltar produto
- **NF-e, financeiro, compras, clientes, relatórios** (exporta CSV/PDF) — a operação inteira num painel
- **Insights com IA local** — LLM on-premise, zero dado saindo da empresa

![NeoERP — dashboard real](projetos/neoerp/assets/dashboard.png)

![NeoERP — PDV](projetos/neoerp/assets/pdv.png)

![NeoERP — navegação real pelo sistema](projetos/neoerp/assets/demo-neoerp.gif)

---

## 🍽️ KDS RESTAURANTE — do pedido ao prato, em tempo real

**Kitchen Display System + PDV + gestão de mesas + pagamentos — software registrado no INPI**

![KDS Restaurante](projetos/kds/assets/hero.png)

- **Display de cozinha em tempo real** — pedidos por tempo, prioridade e estação; atraso pisca em vermelho
- **Tempo real de verdade** — pedido fechado no caixa aparece na cozinha instantaneamente (WebSocket)
- **Pix nativo** — integração direta, sem intermediários
- **Funciona offline** — tablet na cozinha, PC no caixa, celular do gestor, tudo sincronizado
- **Registro INPI** — software protegido

![KDS — display de cozinha](projetos/kds/assets/display.png)

![KDS — o software rodando de verdade](projetos/kds/assets/demo-kds.gif)

---

## 🪔 [ALADIM SOLUÇÕES](https://github.com/tomfickk-cpu/aladim-solucoes) — site institucional da operação

Lâmpada mágica em software: landing completa com SEO técnico, casos reais dos produtos
(Orchestrator, ContaCerta, NeoERP, KDS) e CTA direto pro WhatsApp — a vitrine comercial
que conecta clientes aos sistemas acima.

🌐 **[aladim-solucoes.vercel.app](https://aladim-solucoes.vercel.app)** — HTML/CSS/JS vanilla, zero framework, Lighthouse-friendly

![Aladim Soluções — hero](projetos/aladim/assets/hero.png)

![Aladim Soluções — casos reais embutidos](projetos/aladim/assets/cases.png)

![Aladim Soluções — navegação completa do site](projetos/aladim/assets/demo-aladim.gif)

https://github.com/user-attachments/assets/2038884b-e31b-466a-a632-6f3c7cc0214f

---

## 🏗️ Produtos SaaS em produção — um engenheiro, várias frentes

| Produto | Domínio | Stack | Estado |
|---|---|---|---|
| **Speedsand** | E-commerce | Next.js · checkout Pix · páginas de status de pedido | 🟢 [speedsand.com.br](https://speedsand.com.br) no ar |
| **POS de Balcão** | Restaurantes (ponto de venda) | TypeScript · Node · React | Em operação |
| **KDS** | Kitchen Display System | TypeScript · Node · React · tempo real | Em operação |
| **ContaCerta AI** | Contabilidade inteligente | Python · FastAPI · TypeScript | Em operação |
| **MeuPack** | Orquestrador multiagente SaaS | Orchestrator · 966 agents · fila durável · licenças HMAC | 🟢 [meupack.dev](https://meupack.dev) no ar |
| **Aladim Soluções** | Site institucional | HTML/CSS/JS vanilla · SEO · casos reais · CTA WhatsApp | 🟢 [aladim-solucoes.vercel.app](https://aladim-solucoes.vercel.app) no ar |
| **CyberGuardian** | Scanner de segurança | Python · dashboard · CI próprio | Em produção |

---

## ⚖️ O que isso significa na prática — comparação honesta

| | Dev sênior tradicional | Eu + sistema de orquestração |
|---|---|---|
| **Frentes simultâneas** | 1–2 projetos | 7+ sistemas em produção mantidos por 1 pessoa |
| **Execução** | Sequencial, limitada a horas | DAG waves — subagentes em paralelo, delegação tipada |
| **Cobertura de stack** | Especializa em 1–2 | Backend + frontend + IA + visão + DevOps + dados |
| **Qualidade** | Depende de energia do dia | 1.367 testes, coverage gates, ledger auditável — o sistema não cansa |
| **Custo de entrega** | Salário de equipe | Fração — tiering cognitivo usa modelo econômico primeiro |
| **Observabilidade** | Ferramenta terceira | Construída por mim: Prometheus + 21 dashboards + replay |

> O ponto não é "IA substitui dev" — é que **um engenheiro que constrói seu próprio sistema de orquestração opera com a capacidade de uma squad**. Eu continuo responsável por cada decisão arquitetural; o sistema multiplica a execução.


## 📐 Complexidade dos projetos vs. portfólio típico de dev sênior

| Classe de engenharia | O que aparece em portfólios comuns | O que eu construí (em produção) |
|---|---|---|
| **Sistemas distribuídos** | Tutorial de microserviços, docker-compose de exemplo | Orchestrator: DAG waves, fila durável com leases/idempotência, ledger append-only com replay, 966 agentes registrados |
| **IA aplicada** | Chatbot com 1 chamada de API de LLM | MeuAgent: roteamento multi-provider com fallback medido, TTS neural, anti-loop, self-healing em produção 24/7 |
| **Infra de IA** | (raro) | OmniRoute: gateway próprio — 491 modelos, circuit breaker, tiering cognitivo por custo/qualidade |
| **Visão computacional** | Demo de OpenCV em vídeo local | Gerente Guardião: ReID multi-câmera sem facial (LGPD by design), ONNX, fail-closed com POS real |
| **Produto que cobra dinheiro** | Landing page estática | Speedsand no ar com checkout Pix real + POS + KDS + ContaCerta — sistemas que processam operação de verdade |
| **Testes e evidência** | "coverage: alguns testes" | 1.367 testes no Orchestrator, coverage gate, CI que exige efeito observável (não só exit 0) |
| **Observabilidade** | Print de dashboard de terceiros | Prometheus + 21 dashboards Grafana + replay completo de runs — construídos por mim |
| **Compliance** | Mencionado no currículo | LGPD/eMAG implementados como requisito arquitetural, não como promessa |

**Resumo para quem avalia:** a diferença não é só quantidade — é *classe de problema*. A maioria dos portfólios mostra CRUDs e clones. Este perfil mostra sistemas distribuídos, agentes de IA em produção, visão computacional e produtos que faturam — todos auditáveis no código e nas métricas publicadas nos repositórios.


## 📊 Em números — este perfil vs. perfil típico de dev sênior no GitHub

| Métrica | Perfil sênior típico no GitHub | Este perfil |
|---|---|---|
| Sistemas distribuídos próprios publicados | 0–1 (geralmente fork ou demo) | **2** (Orchestrator + OmniRoute gateway) |
| Agentes de IA em produção 24/7 | 0 | **1** (MeuAgent/Francisca — WhatsApp + TTS + fallback medido) |
| Produtos SaaS cobrando cliente real | 0–1 | **6** (Speedsand, POS, KDS, ContaCerta, MeuPack, CyberGuardian) |
| Testes automatizados no projeto flagship | ~10–100 | **1.367** no Orchestrator + coverage gate |
| Agentes/skills no catálogo de orquestração | n/a | **966** registrados e roteados por intenção |
| Dashboards de observabilidade próprios | 0 (usa Datadog/Grafana Cloud pronto) | **21** Grafana + Prometheus self-hosted |
| Visão computacional em operação real | raro | ReID multi-câmera LGPD-friendly em restaurante |
| Execução paralela auditável | CI de terceiros | DAG waves + ledger append-only com replay de cada run |
| Compliance implementada (não citada) | checkbox | LGPD + eMAG como requisito arquitetural |
| Métricas publicadas com fonte | claims no README | Ledger/banco — números verificáveis, não estimativa |

> **Leitura honesta:** não é "dev vs. dev" — é dev vs. dev-que-construiu-sua-própria-plataforma-de-engenharia. As métricas acima estão nos repositórios e nos dashboards; convido qualquer avaliador a pedir o replay de uma run.

## 🌍 Contribuições open source

Uso diariamente a infra que a comunidade mantém — então contribuo de volta com fixes encontrados em produção real:

| Projeto | Contribuição | Status |
|---|---|---|
| [evolution-api](https://github.com/evolution-foundation/evolution-api) (WhatsApp API) | [PR #2822](https://github.com/evolution-foundation/evolution-api/pull/2822) — fix: `findMessages` ignorava o filtro `fromMe=false` em dois code paths (count + result) | ✅ Aprovada — aguardando merge |
| [typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk) (MCP oficial) | [PR #3277](https://github.com/modelcontextprotocol/typescript-sdk/pull/3277) — docs: troubleshooting do `inputSchema` gerado vazio quando o schema vem na forma errada | ✅ Aguardando review |

> Ambos os achados vieram de bugs que bateram em **produção minha** — o MeuAgent roda sobre Evolution API e o Orchestrator fala MCP. Quando o problema é da dependência, eu subo o fix pra todo mundo.

## Competências técnicas

| Área | Stack |
|---|---|
| **Backend** | Python (avançado), Node.js/TypeScript, NestJS, Express |
| **Arquitetura** | Clean/Hexagonal, DDD, event sourcing, sagas, filas duráveis, multi-tenant |
| **IA aplicada** | Orquestração multiagente, MCP, context engineering, avaliadores de qualidade, RAG |
| **Visão computacional** | OpenCV, ONNX Runtime, ReID (OSNet), tracking multi-câmera |
| **Dados** | PostgreSQL + pgvector, SQLite, Redis, JSONL append-only, JSON Schema como contrato |
| **Qualidade** | Jest, pytest, TDD, coverage gates, smoke E2E, code review |
| **DevOps** | Docker, GitHub Actions, CI/CD, releases semânticas, Prometheus/Grafana, Linux |
| **Frontend** | React, Next.js, Vue, HTML/CSS responsivo |
| **Compliance** | LGPD, eMAG/WCAG, OWASP |

## Como eu trabalho

- **Verificação antes de afirmação** — métricas de produção vêm do ledger/banco, não de estimativa
- **CI que prova comportamento** — pipeline não passa com exit 0; passa quando o efeito real é observável
- **Fail-closed em dinheiro e segurança** — dúvida nunca libera recurso
- **Auditabilidade** — decisões automatizadas deixam trilha reversível
- **Documentação viva** — contratos e ADRs atualizados junto com o código

---

*Código-fonte dos projetos é proprietário. Este repositório é a vitrine técnica unificada: arquitetura, decisões e evidências de produção — sem expor implementação. Demos e detalhes sob NDA.*
