# Aula: como fazer o trabalho do time sem IA

Esta trilha responde: **"se eu não tivesse o Claude e fosse entrar na área hoje, o que precisaria aprender e fazer?"**
Cada agente do time é uma **profissão de verdade**. Aqui está o que cada uma sabe, em que ordem estudar, como praticar e onde aprender (de graça sempre que possível).

> Como usar: siga as etapas em ordem. Em cada uma, **estude → faça o projeto prático → só então avance**. Use o time como professor: peça "me explique o que você fez", ou faça você mesmo e peça ao `revisor` para corrigir.

---

## Mapa: agente → profissão → o que você precisa saber

| Agente | Profissão | Saber principal |
|---|---|---|
| produto | Product Manager / Analista de requisitos | Entender problemas, escrever histórias de usuário, priorizar |
| ux-designer | UX/UI Designer | Fluxos, wireframes, hierarquia visual, acessibilidade |
| arquiteto | Arquiteto de software / Tech Lead | Camadas, APIs, escolher tecnologias e explicar o porquê |
| banco-de-dados | DBA / Engenheiro de dados | Modelagem, SQL, índices, migrations |
| backend | Desenvolvedor back-end | Node.js, HTTP, APIs, autenticação |
| frontend | Desenvolvedor front-end | HTML, CSS, JavaScript, acessibilidade, responsividade |
| testador | QA / Analista de testes | Testes automatizados, casos de borda, testes de navegador |
| depurador | (todo dev sênior) | Ler erros, reproduzir, isolar, achar causa raiz |
| revisor | Dev sênior em code review | Código limpo, padrões, legibilidade |
| seguranca | AppSec / Segurança de aplicações | OWASP Top 10, autenticação, validação, segredos |
| devops | DevOps / SRE | Git, Docker, CI/CD, deploy, monitoramento |
| documentador | Redator técnico | README, manuais, registro de decisões |

---

## Etapa 0 — Fundamentos (2 a 4 semanas)
**Aprender:** lógica de programação (variáveis, condições, laços, funções), como o computador e a internet funcionam (cliente, servidor, HTTP, DNS), terminal básico.
**Praticar:** 20 exercícios de lógica em JavaScript; navegar pelo terminal sem mouse.
**Onde:**
- Curso em Vídeo (Gustavo Guanabara) — Algoritmos e JavaScript, YouTube, PT-BR.
- CS50 (Harvard) — edX/YouTube, com legenda em português.
- javascript.info — tem tradução em português (pt.javascript.info).

## Etapa 1 — Git e GitHub (1 semana, e para sempre)
**Aprender:** commit, branch, merge, pull request, `.gitignore`, nunca versionar segredos.
**Praticar:** coloque todos os seus exercícios no GitHub, um commit por avanço.
**Onde:** livro Pro Git em português (git-scm.com/book/pt-br) · GitHub Skills (skills.github.com).

## Etapa 2 — Front-end (2 a 3 meses) → `frontend`
**Aprender:** HTML semântico, CSS (flexbox, grid, responsividade), JavaScript no navegador (DOM, eventos, `fetch`), acessibilidade básica.
**Praticar:** 3 páginas: uma landing page, um formulário com validação, uma lista que busca dados de uma API pública.
**Onde:** MDN Web Docs (developer.mozilla.org, boa parte em PT) · web.dev (Google) · freeCodeCamp · The Odin Project · roadmap.sh/frontend.
**Extra (animação e 3D):** documentação do GSAP (gsap.com/docs), Three.js (threejs.org/manual), View Transitions no MDN.

## Etapa 3 — Back-end com Node.js (2 a 3 meses) → `backend`
**Aprender:** Node.js, npm, Express (ou similar), rotas, JSON, status HTTP, validação de entrada, variáveis de ambiente, autenticação (sessão/JWT) e senhas com bcrypt/argon2.
**Praticar:** uma API de tarefas (criar, listar, editar, apagar) com login.
**Onde:** nodejs.org/learn · documentação do Express (expressjs.com) · roadmap.sh/backend · Rocketseat (YouTube, PT-BR).

## Etapa 4 — Banco de dados PostgreSQL (1 a 2 meses) → `banco-de-dados`
**Aprender:** modelagem (tabelas, chaves, relacionamentos), SQL (SELECT, JOIN, GROUP BY), índices, transações, migrations, consultas parametrizadas.
**Praticar:** troque o "banco em memória" da sua API por PostgreSQL, com migrations.
**Onde:** documentação oficial (postgresql.org/docs, o tutorial do começo) · SQLBolt (sqlbolt.com) · pgexercises.com.

## Etapa 5 — Testes (1 mês, depois sempre junto) → `testador`
**Aprender:** teste de unidade, de integração e de ponta a ponta; TDD (escrever o teste antes); casos de borda.
**Praticar:** cubra a API com testes; um teste de navegador do fluxo de login.
**Onde:** documentação do Vitest ou do Jest · Playwright (playwright.dev) · Testing Library (testing-library.com).

## Etapa 6 — Depuração e code review → `depurador` e `revisor`
**Aprender:** ler a mensagem de erro inteira, usar o depurador do navegador e do Node, reproduzir antes de corrigir; código limpo (nomes, funções pequenas, sem duplicação).
**Praticar:** a cada bug, escreva o teste que prova o bug antes de corrigir. Revise um Pull Request de um projeto aberto.
**Onde:** Chrome DevTools (developer.chrome.com/docs/devtools) · livro "Código Limpo" (Robert C. Martin) · refactoring.guru (tem PT).

## Etapa 7 — Segurança (1 mês e revisões constantes) → `seguranca`
**Aprender:** OWASP Top 10 (injeção, XSS, CSRF, falhas de autenticação e de controle de acesso…), LGPD básica, gestão de segredos.
**Praticar:** os laboratórios gratuitos da PortSwigger; ataque (com permissão) a sua própria API de teste.
**Onde:** OWASP Top 10 (owasp.org) · OWASP Cheat Sheet Series · PortSwigger Web Security Academy (gratuito).

## Etapa 8 — DevOps e publicação (1 a 2 meses) → `devops`
**Aprender:** Docker e docker-compose, scripts, CI com GitHub Actions, deploy numa hospedagem, logs, backups, domínio e HTTPS.
**Praticar:** publique sua API + banco + front com CI rodando os testes a cada push.
**Onde:** Docker "Get started" (docs.docker.com) · GitHub Actions (docs.github.com/actions) · roadmap.sh/devops · documentação da hospedagem escolhida.

## Etapa 9 — Produto, UX e arquitetura → `produto`, `ux-designer`, `arquiteto`
**Aprender:** entrevistar usuários, escrever histórias e critérios de aceite, priorizar; wireframes, hierarquia visual, heurísticas de usabilidade; camadas, APIs REST, quando separar serviços, registrar decisões (ADR).
**Praticar:** antes do próximo projeto, escreva visão, requisitos, telas e arquitetura **sozinho** e depois compare com o que o time faria.
**Onde:** Nielsen Norman Group (nngroup.com, artigos gratuitos) · Laws of UX (lawsofux.com) · Figma Learn · martinfowler.com · livro "Designing Data-Intensive Applications" (avançado).

## Etapa 10 — Documentação → `documentador`
**Aprender:** README que ensina a instalar e usar, documentação de API, ADR, CHANGELOG.
**Onde:** makeareadme.com · keepachangelog.com/pt-BR · adr.github.io.

---

## Tempo total e ordem sugerida
Estudando ~2 h por dia: **6 a 12 meses** até um nível júnior full stack. Não precisa ser perfeito em uma etapa para começar a próxima; volte sempre que precisar.
Portfólio mínimo para vagas: 3 projetos completos no GitHub (com README, testes e publicados), um deles com login e banco.

## Como se manter atualizado
- **Roteiros:** roadmap.sh (atualizado pela comunidade).
- **Notícias semanais (e-mail):** JavaScript Weekly, Node Weekly, Frontend Focus.
- **PT-BR:** Filipe Deschamps (YouTube e TabNews), Rocketseat, podcast Hipsters Ponto Tech, DIO (bootcamps gratuitos).
- **Pesquisas anuais:** State of JS, State of CSS, Stack Overflow Developer Survey.
- **Fontes oficiais:** blogs do MDN, web.dev, Node.js, PostgreSQL e o changelog do GitHub.
- **Comunidades:** Stack Overflow em Português, TabNews, Dev.to, grupos locais de meetup.
- **IA no trabalho:** documentação do Claude Code (code.claude.com) e Anthropic Academy.

## Como usar o time para aprender (em vez de só pedir pronto)
1. **Modo aprendiz:** "faça a tarefa, mas antes me peça para tentar e depois compare com a sua".
2. **Explique o porquê:** peça o relatório e pergunte sobre cada decisão.
3. **Inverta os papéis:** escreva o código e chame o `revisor` e o `seguranca` para revisar você.
4. **Registre:** anote o que aprendeu num caderno seu (arquivo, app de notas ou um plugin pessoal, como um "professor"). O `registrar` do time lembra você no fim do dia.

> **Desafio:** antes de ler a Etapa 3, tente responder com suas palavras: o que acontece, passo a passo, quando você clica em "Entrar" numa tela de login? Depois compare com o que aprender nas etapas 3, 4 e 7.
