# Danilo Portilho

Estudante de **Engenharia da Computação no UNISAL** (conclusão prevista para dez/2028), em Campinas, SP. Assistente Operacional na ProAventura desde set/2026, acompanhando a operação de e-commerce no Mercado Livre e na Amazon, do pedido à expedição.

Meu foco é **automação e dados**: pegar um problema real (de uma empresa, da minha família, da minha comunidade) e transformar em um sistema que as pessoas usam de verdade.

## Sistemas em uso, com vídeo de cada um

Cinco sistemas rodando de verdade, com problema, prints e vídeo de menos de 1 minuto: **[github.com/daniloptoledo/sistemas-em-uso](https://github.com/daniloptoledo/sistemas-em-uso)**


**Resultados em uso real:**
- **Catálogo B2B e Hub (ProAventura):** cotação para revendedor de **mais de 1 hora para 10 a 15 minutos**, e pré e pós-venda e assistência técnica fora das planilhas.
- **Chamada da Crisma:** registrar a presença de um encontro de **10 a 15 minutos para 2 minutos**.
- **Financeiro Familiar:** cerca de **1 hora passando gastos para planilha** virou sincronização **automática**, e a família acompanha as contas por um **agente no WhatsApp**.
- **AP Consultório:** chamar os pacientes no WhatsApp de **cerca de 30 minutos para 2 minutos**, com agenda e pagamentos sob controle.
- **Rango de Casa:** a família marca quem come em casa, quem leva marmita e quem come fora, e o número de pratos se ajusta sozinho.

**Como eu trabalho:** desenvolvo em co-participação com agentes de IA. O Claude Code implementa em uma branch, o Codex revisa o código e eu reviso cada alteração, rodo os testes e só então autorizo o commit. Levanto os requisitos com quem vai usar, defino critérios de aceite e documento a arquitetura de cada projeto.

## Projetos em uso

### Catálogo B2B e Hub — ProAventura
**Problema:** a equipe comercial mandava PDF para cada revendedor que queria cotar um produto (mais de 1 hora por cotação), e o pré e pós-venda e a assistência técnica eram controlados em planilhas.
**Solução:** dois sites no mesmo sistema. O **catálogo** dos revendedores tem login, filtros, carrinho de cotação e proposta em PDF. O **Hub** da equipe tem Assistência técnica (ordens e documentos de OS), Pré e Pós-venda com importação automática dos pedidos da loja virtual pela API da Tray, gestão do catálogo e permissões por sistema.
**Resultado:** a cotação caiu de **mais de 1 hora para 10 a 15 minutos** (cerca de 80% menos tempo), e o pré e pós-venda saiu da planilha para o Hub.
**Arquitetura:** dois Cloudflare Workers (catálogo e Hub) sobre um banco D1. Revendedor e equipe têm contas separadas, e toda rota confere sessão e permissão no servidor; o revendedor nunca vê estoque nem dados internos. Integrações: ERP Bling (estoque, só leitura), Tray (pedidos) e BotConversa (aviso de proposta no WhatsApp). Mensagens a clientes só saem por ação humana.
**Qualidade:** testes automatizados de API cobrindo permissões, catálogo, pré e pós-venda e importações.
**Stack:** JavaScript, SQL (Cloudflare D1), Cloudflare Workers. Custo de infraestrutura zero.
**Status:** em produção · código privado · [página pública do projeto](https://github.com/daniloptoledo/catalogo-proaventura)

![Hub ProAventura, início com o que está parado em cada setor (dados fictícios)](https://raw.githubusercontent.com/daniloptoledo/sistemas-em-uso/main/imagens/hub-inicio.png)

https://github.com/user-attachments/assets/12425e26-c12e-4ac8-a0d8-22cf42ebe63d

### Sistema de Chamada da Crisma
**Problema:** a presença dos jovens em encontros e missas era controlada em planilha, e cada chamada levava de 10 a 15 minutos.
**Solução:** app para a equipe de catequistas registrar presença, com indicadores de faltas por tipo de evento, alerta conforme a regra da coordenação e importação do histórico em Excel (com prévia e sem duplicatas).
**Resultado:** a chamada caiu de **10 a 15 minutos para 2 minutos**, com 102 jovens em 5 grupos já no sistema.
**Arquitetura:** backend em JavaScript no Cloudflare com banco SQL (D1); PIN guardado com PBKDF2, sessão em cookie HttpOnly e permissões checadas no servidor a cada rota, com auditoria. Privacidade é requisito central (dados de menores).
**Qualidade:** 55 testes de API, regras e banco rodando no GitHub Actions a cada pull request.
**Stack:** React, JavaScript, SQL (Cloudflare D1).
**Status:** em uso desde out/2026 · código privado

![Chamada da Crisma, grupos e chamada no celular (dados fictícios)](https://raw.githubusercontent.com/daniloptoledo/sistemas-em-uso/main/imagens/crisma-grupos.png)

https://github.com/user-attachments/assets/49e68bdc-7f5b-4633-b379-af00d0a2383a

### Financeiro Familiar
**Problema:** organizar as finanças da casa exigia cerca de 1 hora passando gastos e dados bancários para uma planilha.
**Solução:** sincronização bancária diária via Open Finance, conciliação entre contas PF e PJ, detecção de transferências internas e duplicidades e projeção de fluxo de caixa. Um agente no WhatsApp avisa as contas, pergunta o que não conseguiu ligar sozinho e responde perguntas livres ("posso comprar?"), sem ninguém precisar abrir o app.
**Resultado:** o lançamento manual de cerca de **1 hora virou automático**.
**Arquitetura:** o navegador só calcula o que exibe; escritas críticas (baixa de pagamento, parcelas) são funções atômicas no PostgreSQL, protegidas por RLS; integrações bancárias e notificações rodam em rotas de servidor na Vercel. No WhatsApp, o webhook confere a assinatura da Meta e só aceita números da família; a IA (Claude) só lê, os valores são calculados no código e nada é gravado sem a pessoa tocar em "Sim". Nenhuma credencial bancária é armazenada.
**Qualidade:** 282 testes automatizados e CI no GitHub Actions; backup diário cifrado.
**Stack:** TypeScript, Next.js, PostgreSQL (Supabase), Vercel, WhatsApp Cloud API, Claude API.
**Status:** em uso pela família · código privado

![Financeiro Familiar, tela Hoje com a previsão do mês (dados fictícios)](https://raw.githubusercontent.com/daniloptoledo/sistemas-em-uso/main/imagens/financeiro-hoje.png)

https://github.com/user-attachments/assets/84d5cb4a-4f25-46dc-8d8c-1d8728031013

### AP Consultório
**Problema:** a psicóloga se perdia na agenda e levava cerca de 30 minutos para chamar os pacientes da semana.
**Solução:** app instalável (PWA) de agenda, pacientes e financeiro, com lembrete por notificação push e atalho para chamar o paciente no WhatsApp.
**Resultado:** chamar os pacientes caiu de **cerca de 30 minutos para 2 minutos**; a agenda ficou organizada e dá para ver quem já pagou.
**Arquitetura:** RLS por dono em todas as tabelas; envio de notificações por Edge Function protegida por segredo.
**Stack:** React, TypeScript, PostgreSQL (Supabase), Web Push.
**Status:** em uso · código privado (dados de saúde)

![AP Consultório, agenda em página de caderno (dados fictícios)](https://raw.githubusercontent.com/daniloptoledo/sistemas-em-uso/main/imagens/consultorio-inicio.png)

https://github.com/user-attachments/assets/ca4419e4-7e1a-43fe-a328-dc2c20a64791

### Rango de Casa
**Problema:** numa casa em que cada um come num horário, ninguém sabe quantos pratos fazer, quem leva marmita nem o que acabou na despensa.
**Solução:** app em que cada um marca se come em casa, leva marmita ou come fora. O número de pratos se ajusta, a lista do mercado separa cada item no setor certo e o cardápio da semana fica à vista de todos. No domingo, a Panelinha, mascote 3D do app, conta a retrospectiva da semana.
**Arquitetura:** React e TypeScript no Cloudflare Workers, com banco SQL (D1). A mascote foi modelada no Blender e as cenas rodam como vídeo, para não travar no celular.
**Stack:** React, TypeScript, Cloudflare Workers, SQL (D1).
**Status:** em uso desde dez/2026 · código privado · [vídeo e prints](https://github.com/daniloptoledo/sistemas-em-uso#rango-de-casa)

![Rango de Casa, tela Hoje com quem come em casa, marmita ou fora (dados fictícios)](https://raw.githubusercontent.com/daniloptoledo/sistemas-em-uso/main/imagens/rango-hoje.png)

https://github.com/user-attachments/assets/ce7a3f93-f093-48a8-815a-a5740bfc7c5f

## Pausado

### Pipeline de Pedidos de Marketplace
**O que é:** pipeline ETL em **Python** que lê pedidos do Mercado Livre e da Amazon (com formatos diferentes), limpa e valida os dados com **Pandas** e grava num **PostgreSQL** rodando em **Docker**. Linhas inválidas vão para uma tabela de rejeitados, com o motivo.
**Destaques:** constraints e chaves no banco como segunda barreira de validação; carga idempotente (rodar duas vezes não duplica); testes com pytest. Dados 100% sintéticos.
**Próximas etapas:** KPIs com SQL, API REST com FastAPI e login JWT, CI no GitHub Actions.
**Status:** pausado na etapa 1 enquanto foco em outro projeto · [código](https://github.com/daniloptoledo/pipeline-pedidos-marketplace)

## Outros projetos

### Sinalizador de Câmeras de Estúdio
Sinalização luminosa que mostra ao apresentador qual câmera está no ar, lendo a mesa de corte Blackmagic ATEM Mini Pro. Projeto Integrador do 4º semestre, feito para o estúdio da Comunidade Católica Pantokrator; próxima etapa sem fio com ESP32 (iniciação científica 2027).
**Stack:** Python, C/C++ (Arduino), ESP32. **Status:** protótipo funcional · [vídeo de demonstração](https://youtu.be/DR60vTPyErs) · [site](https://sinalizador-cameras-site.pages.dev) · [código](https://github.com/daniloptoledo/sinalizador-cameras-estudio)

[![Sinalizador de Câmeras — vídeo de demonstração do Projeto Integrador](https://i.ytimg.com/vi/DR60vTPyErs/hqdefault.jpg)](https://youtu.be/DR60vTPyErs)

## Habilidades

- **IA aplicada:** desenvolvimento com agentes de IA (Claude Code, Codex), engenharia de prompts, revisão e teste do que a IA produz
- **Dados:** SQL (PostgreSQL, SQLite), modelagem relacional, importação e validação de dados
- **Integrações:** APIs REST, webhooks, OAuth 2.0, autenticação JWT
- **Linguagens:** JavaScript/TypeScript; Python em desenvolvimento no projeto de pedidos
- **Ferramentas:** Git/GitHub (branches, pull requests, GitHub Actions), Docker, Excel, ERP Bling
- **Processo:** SDLC (requisitos, testes, documentação, manutenção) e definição de KPIs

## Procurando

Estágio em **IA aplicada, automação, dados, produto ou QA**, para aprender e contribuir em problemas reais.
