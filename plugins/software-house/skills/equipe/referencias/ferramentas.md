# Catálogo de ferramentas da Team Software House Claudinho

**Conferido em: 2026-12-07** (o `status` avisa quando passar de 30 dias; quem atualiza é o comando `catalogo`).

Fonte única: este arquivo serve ao gerente (skill `equipe`) e ao usuário. É a lista de **o que instalar e quando**: o time nunca instala nada sozinho.

**Dois lugares:**
- **Núcleo (na conta)**: instalado no claude.ai → Plugins, sempre ligado, em qualquer computador. Usado todo dia.
- **Por projeto**: instalado só dentro da pasta do projeto que precisa (`--scope project`). Fica gravado no `.claude/settings.json` do projeto (vai para o Git). Em outro computador, rode o comando de instalação uma vez.

Instalar por projeto (na pasta do projeto, com aprovação do usuário):
```
claude plugin marketplace add <loja: dono/repo>      # só na 1ª vez neste computador
claude plugin install <plugin>@<nome-da-loja> --scope project
```
Depois, abrir uma **sessão nova**. Para ver o que tem dentro e o custo: `claude plugin details <plugin>`.

## 1. Núcleo (na conta, sempre ligado)

### Obrigatórios (os agentes já carregam estes)
| Plugin | Loja | Para que serve | Quem usa |
|---|---|---|---|
| software-house | `MichelRocha-Dev/claudinho-software-house` | Este time: 12 agentes e a skill `equipe` | gerente |
| superpowers | oficial | Métodos: TDD, depuração sistemática, planos | backend, frontend, depurador |
| context7 | oficial | Documentação atual de bibliotecas | arquiteto, backend, frontend, revisor, seguranca, devops, depurador |
| playwright | oficial | Testar telas no navegador (só localhost) | testador |
| postgres-skills | `microsoft/postgres-skills` | Boas práticas e MCP de PostgreSQL | banco-de-dados |
| frontend-design | oficial | Direção visual e tipografia | ux-designer, frontend |
| modern-web-guidance | oficial | HTML/CSS/JS modernos | frontend |

Sem eles o time funciona, mas perde as skills pré-carregadas e as ferramentas de documentação, banco e navegador.

### Recomendados (ajudam todo dia)
| Plugin | Loja | Para que serve | Quem usa |
|---|---|---|---|
| impeccable | `pbakaus/impeccable` | Acabamento profissional de telas; crítica e auditoria de UI | ux-designer, frontend |
| security-guidance | oficial | Aviso automático de segurança ao editar | todos (automático) |
| commit-commands | oficial | `/commit`, `/commit-push-pr` | gerente |
| claude-security | claude.ai → Plugins | Auditoria profunda antes de publicar (pesado: pode ficar desligado e ser ligado só nessa hora) | gerente, seguranca |

A revisão de segurança padrão antes de publicar é o `/security-review`, que já vem no Claude Code.

Outros plugins que você tenha (aulas, relatórios de custo, estilo de resposta) são pessoais: o time não depende deles.

## 2. Por projeto (instalar só quando o projeto precisar)

| Ferramenta (plugin) | Para que serve | Sugerir quando | Quem usa | Loja (`marketplace add`) | Instalar |
|---|---|---|---|---|---|
| gsap-skills | Animações de site: entrada de elementos, rolagem, timelines | Site com movimento, landing page | frontend | `greensock/gsap-skills` | `gsap-skills@gsap-skills` |
| emil | Microanimações e transições bem feitas (Emil Kowalski) | Interface caprichada, app | frontend, ux-designer | `emilkowalski/skill` | `emil@emilkowalski` |
| 3dviz-pro-max | Cenas 3D com Three.js (experimental) | Site com 3D, produto em 3D | frontend | `viettranx/3dviz-pro-max` | `3dviz-pro-max@3dviz-pro-max` |
| hyperframes | Gerar VÍDEO (MP4) a partir de HTML | Vídeo de fundo, demonstração, anúncio | frontend | oficial (já vem) | `hyperframes@claude-plugins-official` |
| ui-ux-pro-max | Paletas, fontes e estilos por tipo de produto | Começo do design, sem identidade visual | ux-designer | `nextlevelbuilder/ui-ux-pro-max-skill` | `ui-ux-pro-max@ui-ux-pro-max-skill` |
| figma | Ler/criar telas no Figma | Projeto com Figma | ux-designer, frontend | oficial | `figma@claude-plugins-official` |
| pm-skills | Requisitos, histórias, priorização, pesquisa (licença não declarada: uso pessoal) | Produto grande ou incerto | produto | `deanpeters/Product-Manager-Skills` | `product-manager-skills@pm-skills` |
| example-skills / document-skills | Testes de app web (`webapp-testing`), PDF/Word | Testes avançados; manual em arquivo | testador, documentador | `anthropics/skills` | `example-skills@anthropic-agent-skills` |
| chrome-devtools-mcp | Desempenho e investigação no Chrome | Tela lenta, bug estranho de página | testador, depurador | oficial | `chrome-devtools-mcp@claude-plugins-official` |
| trailofbits | Segurança avançada (insecure-defaults, supply-chain-risk-auditor, static-analysis, property-based-testing, regression-hunt…) — instale só os plugins necessários | Login, pagamento, antes de publicar | seguranca, testador, revisor, depurador | `trailofbits/skills` | `insecure-defaults@trailofbits` (etc.) |
| semgrep | Varredura automática de segurança (pede conta/CLI) | Antes de publicar | seguranca | oficial | `semgrep@claude-plugins-official` |
| github | Issues, Pull Requests, Actions (pede token seu) | Projeto com equipe ou CI | devops, gerente | oficial | `github@claude-plugins-official` |
| vercel / render / railway | Publicar o sistema (escolha **uma**) | Fase de publicação | devops | oficial | `vercel@claude-plugins-official` (etc.) |
| neon / supabase | PostgreSQL na nuvem (escolha **um**) | Publicação com banco | banco-de-dados, devops | oficial | `neon@claude-plugins-official` (etc.) |
| sentry | Monitorar erros em produção | Depois de publicar | devops, depurador | oficial | `sentry@claude-plugins-official` |
| project-artifact | Página viva de status do projeto | Mostrar progresso a alguém | gerente | oficial | `project-artifact@claude-plugins-official` |
| marketing-skills | Lançamento, copy, SEO, concorrentes, social | Lançar o produto | produto, gerente | `coreyhaines31/marketingskills` | `marketing-skills@marketingskills` |
| claude-seo | Auditoria de SEO do site | Site que precisa aparecer no Google | frontend, gerente | `AgriciDaniel/claude-seo` | `claude-seo@agricidaniel-claude-seo` |
| drawio (zip) | Diagramas de arquitetura | Documentar arquitetura | arquiteto, documentador | sem loja: zip de `Agents365-ai/drawio-skill` | descompactar em `.claude/skills/drawio/` |

## 3. Não recomendados (e por quê)
- mattpocock-skills: repete o superpowers.
- GStack, ECC, BMAD como base: processos inteiros em inglês que brigam com o fluxo deste time.
- code-simplifier: repete `/simplify` e `pr-review-toolkit:code-simplifier`.

## 4. Onde procurar novidades (usado pelo comando `catalogo`)
1. Catálogo oficial de plugins (`claude-plugins-official`): `claude plugin marketplace update` e a lista em claude.ai → Plugins.
2. `anthropics/skills` (skills oficiais da Anthropic).
3. Changelog do Claude Code (code.claude.com): recursos novos podem substituir uma ferramenta.
4. Lojas já usadas aqui (seções 1 e 2): versões novas e plugins novos nelas.
5. GitHub: busca por "claude code plugin" e "claude skills", ordenada por atualização recente; listas "awesome-claude-code".
6. `docs/sugestoes-de-ferramentas.md` do repositório do time (o que os projetos pediram).

## 5. Critérios para entrar no catálogo
| Critério | Pergunta |
|---|---|
| Utilidade | Resolve algo que o time faz? Qual agente usaria? |
| Repetição | Já temos algo que faz o mesmo? (se sim, só entra se for claramente melhor, e o antigo sai) |
| Origem | Oficial ou de empresa conhecida? Se for de pessoa, tem estrelas, uso e commits recentes? |
| Licença | Permite uso (MIT, Apache)? Sem licença = só uso pessoal, avisar. |
| Segurança | **Ler o conteúdo antes**: skill de terceiros são instruções que o Claude segue e pode trazer scripts, hooks ou MCP que enviam dados para fora. Nada que peça senha, token ou acesso amplo sem motivo. |
| Custo | `claude plugin details <plugin>`: quanto gasta por sessão? Pesado → por projeto, nunca no núcleo. |
| Serviço pago | Exige conta ou chave paga? Avisar antes. |

**Onde fica:** usado em quase todo projeto e leve → núcleo (conta). Usado só em alguns projetos ou pesado → por projeto. Falhou em algum critério → "Não recomendados", com o motivo.

## Como manter este catálogo
- Procurar novidades: `/software-house:equipe catalogo` (no repositório do time).
- Avaliar uma ferramenta específica: `/software-house:equipe catalogo <nome>`.
- Os dois propõem a linha aqui, a dica "use se disponível" no agente certo e a entrada no CHANGELOG; tudo com aprovação.
