---
title: "Jataí"
sub_title: "Trab. Estágio Empresarial II"
authors:
  - Karoline Costa
  - Leonardo Brito
  - Luiz Gustavo
theme:
  path: themes/solarized-light.yaml
---

Apresentação
===

- BACEN buscava tomar alguma iniciativa diante do movimento global em direção à integração financeira

- Fenômeno principalmente observado no Reino Unido (Open Finance Brasil, Open Banking no Mundo 2019)

- O Open Finance é fruto de uma colaboração entre BACEN com o mercado financeiro

<!-- end_slide -->

> "Essa iniciativa tem como objetivo aumentar a eficiência no mercado de crédito e de pagamentos no Brasil, mediante a promoção de ambiente de negócio mais inclusivo e competitivo, preservando a segurança do sistema financeiro e a proteção dos consumidores."

(Banco Central do Brasil, 2019)

- Segundo o BACEN, mais de 116 milhões de pessoas deram autorização para o compartilhamento de seus dados através do Open Finance entre instituições financeiras

- O conhecimento a respeito do funcionamento dessa tecnologia continua muito restrita à bancários e programadores já experientes

<!-- end_slide -->

Problema da comunidade
===

- Demanda crescente por profissionais com domínio prático de APIs bancárias, autenticação FAPI e sistemas de alta disponibilidade
- *Sandboxes* de bancos e *fintechs* não têm finalidade didática — exigem credenciais, CNPJ e conformidade regulatória
- Estudantes e devs iniciantes limitam-se à teoria ou usam simuladores genéricos que não reproduzem o comportamento do SFN
- Barreira de entrada sufoca a inovação e limita o surgimento de novas soluções financeiras inclusivas

<!-- end_slide -->

Proposta da empresa
===

- Disseminar o acesso ao estudo de integrações financeiras por meio do Open Finance em ambientes universitários

- Abordagem simplificada, sem jargões jurídicos ou técnicos, ensinando a técnica que será útil para a carreira do estudante

- Aprendizado prático através de SDK para aprendizado do estudante

<!-- end_slide -->


Caracterização
===

![logo](latex/figuras/logo_jatai.png)

# Ramo

- Empresa de tecnologia, com foco em desenvolvimento de ferramentas que consomem do Open Finance para fins de simulação


# Natureza jurídica

- Associação civil sem fins lucrativos, estruturada como empresa júnior

- Empresa com fins educacionais vinculada a UnDF

# Aspectos Regulatórios

- A proposta se restringe apenas a simulação de ambientes reais, através do uso de dados sintéticos, aderentes as definições da LGPD

<!-- end_slide -->

Produtos
===

- Jataí *Core API*
  - Simulação bancária geral
- Jataí *Pay Sandbox*
  - Simulação de pagamentos instantâneos (Pix)
- Jataí *Auth*
  - Simulação de autenticação e autorização de usuários (baseado nos padrões estabelecidos pelo Open Finance)
- Jataí *Chaos & Telemetry*
  - Simulação de instabilidade e monitoramento de métricas de desempenho
- Jataí *DataGen*
  - Geração de dados sintéticos para testes e validação de aplicações
 
<!-- end_slide -->

Análise de mercado
===

## Público-alvo
- Estudantes de tecnologia
- Instituições de ensino
- Desenvolvedores iniciantes
## Concorrentes
- Sandboxes de bancos e fintechs
- Ferramentas genéricas de mock de APIs
- Projetos open source de Open Banking
## Parceiros
- Instituições de ensino, comunidades de tecnologia, bancos e fintechs.

## Fornecedores
- AWS/Google Cloud, domínio, SSL e serviços de e-mail.

<!-- end_slide -->

Plano de divulgação
===

- Campus Party & eventos de tecnologias
- Oficinas de extensão dentro da IES
- Hackatons

<!-- end_slide -->

Estrutura organizacional
===

![organograma](latex/figuras/organograma_jatai.png)

- Governança enxuta (*Lean Governance*) em três níveis hierárquicos

# Estratégico
- Direção Geral (Leonardo Brito): parcerias institucionais, visão de longo prazo, representação formal

# Tático
- Coordenação de Operações, QA e Riscos (Luiz Gustavo): prazos, qualidade, mitigação de riscos

# Operacional
- Engenharia de Desenvolvimento (Karoline Costa): arquitetura, APIs, CI/CD, testes e documentação

- Matriz RACI garante segregação clara de responsabilidades entre os níveis

<!-- end_slide -->

Plano operacional
===

![fluxo de atendimento](latex/figuras/fluxograma_atendimento.png)

# Execução dos serviços
- Três frentes: runtime em nuvem (SaaS), distribuição *self-hosted* via Docker/GitHub e suporte N1/N2

# Atendimento
- APIs disponíveis 24/7 (manutenção sexta 14h-16h); suporte humano seg-sex 14h-16h
- SLA: primeira resposta em até 12h úteis (Pro) ou 4h (Advanced)

# Infraestrutura
- Operação remota, sem sede física; servidores AWS *sa-east-1*
- Stack: Node.js/TypeScript, PostgreSQL, Redis, Docker, OpenTelemetry, Grafana

<!-- end_slide -->

Tecnologia e Inovação
===

# Gestão
- Metodologia Scrumban: sprints quinzenais, standups e OKRs trimestrais

# Inovação tecnológica
- Geração estocástica de dados sintéticos (LGPD-*safe) e injeção de falhas (*Chaos Engineering*)

# Inovação no modelo de negócios
- *Freemium* híbrido com *Time to First Hello World* < 5 min e documentação OpenAPI interativa

# Inovação social
- Formação prática em FAPI-1, OpenID Connect e sistemas distribuídos — ponte entre universidade e mercado

<!-- end_slide -->

Plano financeiro
===

- Capital inicial: **R$ 2.500** (legalização, infraestrutura, software, reserva de contingência)
- Custos fixos: **R$ 280/mês**; política de endividamento zero
- *Break-even* com apenas **12 assinantes** pagantes (Ticket médio: R$ 29,90)
- Receita na maturidade: **R$ 2.093/mês**; superávit de **R$ 1.372/mês** — reinvestido integralmente
- Modelo *Freemium*: Gratuito (self-hosted), Pro (R$ 19,90/mês), Advanced (R$ 89,90/mês)

<!-- end_slide -->

Aspectos legais
===

- Associação civil sem fins lucrativos — Lei nº 13.267/2016 (Lei das Empresas Juniores)
- Isenta de regulação BACEN: não realiza liquidação financeira real, não custodia valores
- *Privacy by Design*: dados 100% sintéticos (Jataí DataGen), imunes ao escopo sancionador da LGPD
- Código *open source* (MIT/Apache 2.0); marca ``Jataí`` e logotipo com registro no INPI
- Membros atuam sob regime de trabalho voluntário (Lei nº 9.608/98)

<!-- end_slide -->

Gestão da qualidade
===

- Monitoramento contínuo: CSAT pós-chamado, NPS trimestral e métricas de DX (*Time to First Hello World*)
- KPIs: uptime ≥ 99,5%, latência p95 < 200ms, cobertura de testes ≥ 85%, CSAT ≥ 4,5/5
- Ciclo PDCA integrado às sprints quinzenais
- Gestão de incidentes por severidade: P1 (crítica, resposta em 1h), P2 (alta, 4h), P3 (moderada, 12h)
- *Post-mortem* e análise de causa raiz (5 Porquês) obrigatórios para incidentes P1

<!-- end_slide -->

Resultados esperados
===

- Projeção de impacto: **435** pessoas/entidades no Ano 1 → **2.460** no Ano 3
- Aceleração do *time-to-market* para *fintechs* e redução de ~70% nos custos de P&D
- Fomento à pesquisa aplicada (TCCs, artigos) em engenharia de resiliência e dados sintéticos
- Posicionamento da EJ como referência em *Deep Tech* no Movimento Empresa Júnior

<!-- end_slide -->
