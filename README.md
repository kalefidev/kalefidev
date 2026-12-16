<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=260&color=0:050505,50:6d28d9,100:a855f7&text=KAIQUE%20CALEFI&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=38"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=24&duration=2500&pause=800&color=C084FC&center=true&vCenter=true&width=900&lines=Desenvolvedor+de+Automa%C3%A7%C3%B5es+e+IA;n8n+%7C+OpenAI+%7C+Supabase;WhatsApp+%7C+Docker+%7C+Next.js;Dispon%C3%ADvel+para+trabalho+remoto"/>

</div>

---

## Sobre

Crio automações e agentes de IA que tiram tarefas repetitivas do dia a dia de empresas: atendimento no WhatsApp, agendamento, controle de estoque e prospecção de clientes.

Desde 2024 desenvolvo sites, sistemas e automações para clientes reais. Hoje meu foco é **automação e IA**.

- 📍 Brasília, DF (remoto)
- 🕐 Disponível das 13h às 22h (horário de Brasília)
- 🔭 Estudando: IA aplicada, RAG e agentes, e inglês

---

## Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=nextjs,react,ts,js,nodejs,python,fastapi,java,spring,angular,dotnet,tailwind,threejs,supabase,postgres,mongodb,rabbitmq,docker,kubernetes,aws,grafana,git,github,vercel&perline=12"/>

<br><br>

<img src="https://img.shields.io/badge/n8n-Automa%C3%A7%C3%A3o-EA4B71?style=for-the-badge&logo=n8n&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenAI-API-412991?style=for-the-badge&logo=openai&logoColor=white"/>
<img src="https://img.shields.io/badge/Gemini-API-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white"/>
<img src="https://img.shields.io/badge/WhatsApp-Evolution%20API-25D366?style=for-the-badge&logo=whatsapp&logoColor=white"/>
<img src="https://img.shields.io/badge/Google%20Calendar-Agendamento-4285F4?style=for-the-badge&logo=googlecalendar&logoColor=white"/>

</div>

---

## Projetos de demonstração

Projetos fictícios, com código aberto, testes, CI e README em formato de case (problema, decisões e o que eu faria a seguir).

### IA aplicada

| Projeto | O que faz | Stack |
|---|---|---|
| 🤖 **[Atendente com IA](https://github.com/kalefidev/atendente-ia)** · [painel no ar](https://atendente-ia-coral.vercel.app) | Atendente de WhatsApp para uma loja: responde políticas citando a fonte (RAG), consulta produtos e pedidos por um servidor MCP próprio, só grava pedido depois do "sim" do cliente e passa a conversa para uma pessoa no painel. Medido por evals automatizados. | TypeScript, Vercel AI SDK, MCP, Next.js, Supabase (pgvector, Auth, RLS), Hono, n8n, Evolution API, Vitest, Playwright |

### Full stack com TypeScript

| Projeto | O que faz | Stack |
|---|---|---|
| 🕯️ **[Loja de pedidos](https://github.com/kalefidev/loja-pedidos)** · [no ar](https://loja-pedidos-opal.vercel.app) | Loja com catálogo, carrinho, login, checkout, "meus pedidos" e painel de admin com controle de estoque. | React 19, Express 5, Prisma, PostgreSQL, JWT, Storybook, Vitest, Playwright, Docker, Vercel |

### Python e dados

| Projeto | O que faz | Stack |
|---|---|---|
| 📈 **[Coletor de preços](https://github.com/kalefidev/coletor-precos)** · [painel](https://coletor-precos.vercel.app/painel/) | Coleta catálogos todo dia, guarda o histórico de preço e publica numa API com painel de gráficos. | Python, Playwright, FastAPI, SQLAlchemy 2, Alembic, PostgreSQL, pytest, Docker, Ubuntu |

### Java, Angular e .NET

| Projeto | O que faz | Stack |
|---|---|---|
| 🎫 **[Helpdesk](https://github.com/kalefidev/helpdesk-java)** | Chamados de TI com SLA por prioridade, eventos em fila e worker que registra notificações. | Java 21, Spring Boot, Angular, .NET, RabbitMQ, PostgreSQL, Prometheus, Grafana, Docker, Kubernetes (kind) |

### Sistema de clínica (quatro projetos que se conectam)

| Projeto | O que faz | Stack |
|---|---|---|
| 🩺 **[API de agendamentos](https://github.com/kalefidev/clinica-api)** · [no ar](https://clinica-api-theta.vercel.app/docs) | Pacientes, profissionais e consultas, com bloqueio de reserva dupla. | Node.js, Express, MongoDB, Zod, Jest |
| ☁️ **[API serverless](https://github.com/kalefidev/clinica-api-serverless)** | A mesma agenda sem servidor fixo, com upload de documentos. | AWS Lambda, API Gateway, DynamoDB, S3, SAM |
| 💬 **[Assistente com RAG](https://github.com/kalefidev/clinica-rag-assistant)** | Responde com base nos documentos da clínica, citando a fonte, e consulta horários livres. | Python, FastAPI, LangChain, Gemini, ChromaDB |
| 🤖 **[Robô de importação](https://github.com/kalefidev/clinica-rpa)** | Lê agendamentos de planilha ou PDF, valida e envia para a API, com relatório. | Python, openpyxl, pdfplumber, pytest |

---

## Projetos para clientes e pessoais

| Projeto | O que é |
|---|---|
| 🩺 **Bot de atendimento para clínica** | Bot de WhatsApp para uma clínica real, com n8n, RAG, Supabase e OpenAI. Responde pacientes, agenda no Google Calendar e transfere para um atendente humano quando necessário. |
| 🎯 **Prospector automático** | Busca leads no Google Maps (Docker/Linux), envia mensagens personalizadas pelo WhatsApp com n8n e trata objeções. Rodando com leads reais. |
| 🧴 **[Casa Smell](https://casa-smell.casa-smell.workers.dev)** | Catálogo de perfumes para um cliente, com estoque (mais de 70 itens) atualizado por automação no WhatsApp. |
| 🏢 **Neovian OS** | CRM sob medida para uma empresa real, com back-end em Supabase. |
| 🔎 **[Neofy](https://neofy.pages.dev)** | SaaS em desenvolvimento que acha negócios sem site e entrega o lead com a mensagem pronta. Usa Gemini. |
| 🧰 **[Dev Tools Library](https://biblioteca.kaiquecalefi.online/)** · [código](https://github.com/kalefidev/biblioteca-dev) | Catálogo de 300 ferramentas para devs, com métricas do GitHub e do npm, busca e comparação. Em desenvolvimento. |
| 🏙️ **[Site imobiliário 3D](https://site-ap-alpha.vercel.app)** | Demonstração: fachada interativa que abre até a planta em 3D de cada unidade. |
| 🌐 **[Portfólio 3D](https://site.kaiquecalefi.online)** | Arquivo interativo de estudos e projetos, feito com Next.js, Three.js e GSAP. |
| ✂️ **[Ferro & Fio](https://github.com/kalefidev/BASE-Barbearias)** | Demonstração: site de barbearia fictícia com agendamento pelo WhatsApp. |

---

## Contato

<div align="center">

<a href="https://www.linkedin.com/in/kaiquecalefi">
<img src="https://img.shields.io/badge/LinkedIn-8A2BE2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>
<a href="https://site.kaiquecalefi.online/">
<img src="https://img.shields.io/badge/Portf%C3%B3lio-6D28D9?style=for-the-badge&logo=vercel&logoColor=white"/>
</a>
<a href="mailto:kaiquecalefi.dev@gmail.com">
<img src="https://img.shields.io/badge/Email-8A2BE2?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>
<a href="https://wa.me/5561994028229">
<img src="https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white"/>
</a>

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&color=0:050505,50:6d28d9,100:a855f7"/>
