# Catálogo de ferramentas da Team Software House Claudinho

**Conferido em: 2026-12-10** (o `status` avisa quando passar de 30 dias; quem atualiza é o comando `catalogo`).

Fonte única: este arquivo serve ao gerente (skill `equipe`) e ao usuário. É a lista de **o que instalar e quando**: o time nunca instala nada sozinho.

**Regra de ouro: nada repetido.** Nenhuma ferramenta entra se outra (do time, desta lista, da conta ou embutida no Claude Code) já faz o mesmo, e nenhum plugin é instalado de duas lojas diferentes.

## Três camadas

| Camada | O que fica | Onde se instala |
|---|---|---|
| **Conta (geral)** | O que **qualquer pessoa** usaria no Claude, mesmo sem programar (ex.: aulas, estilo de resposta, relatório de uso). O time não depende disso e não lista aqui. | claude.ai → Plugins |
| **Empresa** (seção 1) | O time e as ferramentas que ele usa em **quase todo projeto**. | claude.ai → Plugins, uma por uma, **uma vez**. Depois aparecem sozinhas em todo computador e no navegador. |
| **Projeto** (seção 2) | Extras que só alguns projetos usam, pesados ou com MCP local. | Dentro da pasta do projeto (`--scope project`), pelo gerente, com aprovação. |

**Por que a empresa não instala tudo sozinha?** O claude.ai não tem "instalar tudo": cada plugin é ligado à parte. O time também **não guarda cópia** dos plugins dos outros (cada um se atualiza pelo próprio autor). Em troca, o gerente **confere** no `ajuda` e no `status` o que falta e mostra a lista.

**Três tipos de ferramenta** (um plugin pode trazer mais de um):
- **Skill**: instruções que o Claude lê quando precisa. Quase não gasta até ser usada.
- **MCP**: um programa ligado ao Claude (navegador, banco, GitHub...). Os locais ficam **rodando durante a sessão inteira**; por isso, MCP que só alguns projetos usam fica **por projeto**.
- **Plugin**: o pacote que entrega skills, agentes, MCPs e hooks. `claude plugin details <plugin>` mostra o que tem dentro e o custo.

## 1. Empresa (ligar na conta, uma vez)

| Plugin | Loja | Para que serve | Quem usa | Como o gerente confere nesta sessão |
|---|---|---|---|---|
| software-house | time (`MichelRocha-Dev/claudinho-software-house`) | Este time: 12 agentes e a skill `equipe` | gerente | a skill `software-house:equipe` |
| superpowers | oficial | Métodos: TDD, depuração sistemática, planos | backend, frontend, depurador | skills `superpowers:*` |
| context7 | oficial | Documentação atual de bibliotecas (MCP) | arquiteto, backend, frontend, revisor, seguranca, devops, depurador | ferramentas `mcp__plugin_context7_*` |
| playwright | oficial | Testar telas no navegador, só localhost (MCP; só abre o navegador quando usado) | testador | ferramentas `mcp__plugin_playwright_*` |
| frontend-design | oficial | Direção visual e tipografia | ux-designer, frontend | skill `frontend-design:frontend-design` |
| modern-web-guidance | oficial | HTML/CSS/JS modernos | frontend | skills `modern-web-guidance:*` |
| commit-commands | oficial | `/commit`, `/commit-push-pr` | gerente, devops | skill `commit-commands:commit` |
| claude-md-management | oficial | Manter o `CLAUDE.md` dos projetos em dia | gerente | skills `claude-md-management:*` |
| claude-code-setup | oficial | Sugerir automações para um projeto (hooks, skills, MCPs) | gerente (opcional no `iniciar`) | skill `claude-code-setup:*` |
| security-guidance | oficial | Aviso automático de segurança ao editar (hook) | todos (automático) | não aparece como skill: conferir em claude.ai → Plugins |
| typescript-lsp | oficial | "Inteligência de código" de JavaScript/TypeScript: acha erros e definições | gerente (automático) | não aparece como skill: conferir em claude.ai → Plugins |

Sem eles o time ainda funciona, mas perde as skills pré-carregadas e as ferramentas de documentação e navegador.

**Já vêm no Claude Code (não instale plugin para isso):** `/code-review` (revisão de código), `/simplify` (simplificar código) e `/security-review` (revisão de segurança antes de publicar).

## 2. Por projeto (instalar só quando o projeto precisar)

**Lojas:** "oficial" (`claude-plugins-official`) e "time" (`claudinho-software-house`) já servem para tudo abaixo que for delas. Loja de terceiro → adicionar uma vez por computador e anotar no projeto (ver "Como instalar no projeto", no fim desta seção).

### Banco de dados
| Ferramenta | Para que serve | Sugerir quando | Quem usa | Loja | Instalar |
|---|---|---|---|---|---|
| postgres-skills | Boas práticas de PostgreSQL (skill) e leitura do banco local (MCP). Da Microsoft, vem pela loja do time e se atualiza sozinho | **Projeto com banco PostgreSQL** | banco-de-dados, backend, seguranca | time | `postgres-skills@claudinho-software-house` (ver 2.1) |
| neon / supabase | PostgreSQL na nuvem, escolha **um** (MCP, pede conta) | Publicação com banco | banco-de-dados, devops | oficial | `neon@claude-plugins-official` (etc.) |

### Telas e design
| Ferramenta | Para que serve | Sugerir quando | Quem usa | Loja | Instalar |
|---|---|---|---|---|---|
| impeccable | Acabamento profissional de telas; crítica e auditoria de UI (5 agentes e hooks: por isso fica no projeto) | Projeto com telas que precisa de cara profissional | ux-designer, frontend | `pbakaus/impeccable` | `impeccable@impeccable` |
| ui-ux-pro-max | Paletas, fontes e estilos por tipo de produto | Começo do design, sem identidade visual | ux-designer | `nextlevelbuilder/ui-ux-pro-max-skill` | `ui-ux-pro-max@ui-ux-pro-max-skill` |
| figma | Ler/criar telas no Figma (MCP, pede conta) | Projeto com Figma | ux-designer, frontend | oficial | `figma@claude-plugins-official` |

### Animação, 3D e vídeo
| Ferramenta | Para que serve | Sugerir quando | Quem usa | Loja | Instalar |
|---|---|---|---|---|---|
| gsap-skills | Animações de site: entrada de elementos, rolagem, timelines | Site com movimento, landing page | frontend | `greensock/gsap-skills` | `gsap-skills@gsap-skills` |
| emil | Microanimações e transições bem feitas (Emil Kowalski) | Interface caprichada, app | frontend, ux-designer | `emilkowalski/skill` | `emil@emilkowalski` |
| 3dviz-pro-max | Cenas 3D com Three.js (experimental) | Site com 3D, produto em 3D | frontend | `viettranx/3dviz-pro-max` | `3dviz-pro-max@3dviz-pro-max` |
| hyperframes | Gerar VÍDEO (MP4) a partir de HTML | Vídeo de fundo, demonstração, anúncio | frontend | oficial | `hyperframes@claude-plugins-official` |

### Testes e qualidade
| Ferramenta | Para que serve | Sugerir quando | Quem usa | Loja | Instalar |
|---|---|---|---|---|---|
| postman | Testar e documentar a API; simular a API antes de pronta (pede conta) | Projeto com API | testador, backend | oficial | `postman@claude-plugins-official` |
| chrome-devtools-mcp | Desempenho e investigação no Chrome (MCP) | Tela lenta, bug estranho de página | testador, depurador | oficial | `chrome-devtools-mcp@claude-plugins-official` |
| example-skills | Testes de app web (`webapp-testing`) | Testes de tela avançados | testador | `anthropics/skills` | `example-skills@anthropic-agent-skills` |
| pr-review-toolkit | Segunda opinião especializada: falhas silenciosas, cobertura de testes, comentários | Entrega grande, antes de publicar | gerente | oficial | `pr-review-toolkit@claude-plugins-official` |

### Segurança
| Ferramenta | Para que serve | Sugerir quando | Quem usa | Loja | Instalar |
|---|---|---|---|---|---|
| claude-security | Auditoria profunda com equipe de agentes (pesado) | Primeira publicação; mudança grande em login, permissões ou pagamento | gerente, seguranca | oficial | `claude-security@claude-plugins-official` |
| trailofbits | Segurança avançada (insecure-defaults, supply-chain-risk-auditor, static-analysis, property-based-testing…): instale só o plugin necessário | Login, pagamento, antes de publicar | seguranca, testador, revisor, depurador | `trailofbits/skills` | `insecure-defaults@trailofbits` (etc.) |
| semgrep | Varredura automática de segurança (pede conta/CLI) | Antes de publicar | seguranca | oficial | `semgrep@claude-plugins-official` |

### Pagamento e e-mail
| Ferramenta | Para que serve | Sugerir quando | Quem usa | Loja | Instalar |
|---|---|---|---|---|---|
| stripe | Pagamentos e assinaturas (pede conta; usar só chaves de teste no desenvolvimento) | Loja, assinatura, cobrança | backend, seguranca | oficial | `stripe@claude-plugins-official` |
| resend | Enviar e-mails do sistema: confirmação de cadastro, troca de senha (pede conta) | Sistema com cadastro ou avisos por e-mail | backend | oficial | `resend@claude-plugins-official` |

### Publicação
| Ferramenta | Para que serve | Sugerir quando | Quem usa | Loja | Instalar |
|---|---|---|---|---|---|
| vercel / netlify-skills / render / railway / cloudflare | Publicar o sistema, escolha **uma** (pede conta) | Fase de publicação | devops | oficial | `vercel@claude-plugins-official` (etc.) |
| github | Issues, Pull Requests, Actions (MCP, pede token seu) | Projeto com equipe ou CI | devops, gerente | oficial | `github@claude-plugins-official` |

### Monitoramento
| Ferramenta | Para que serve | Sugerir quando | Quem usa | Loja | Instalar |
|---|---|---|---|---|---|
| sentry | Erros em produção (MCP, pede conta) | Depois de publicar | devops, depurador | oficial | `sentry@claude-plugins-official` |
| posthog | Medir o uso do site: visitas, funis, testes A/B (MCP, pede conta) | Depois de publicar, para melhorar o produto | produto, devops | oficial | `posthog@claude-plugins-official` |

### Produto, marketing e documentação
| Ferramenta | Para que serve | Sugerir quando | Quem usa | Loja | Instalar |
|---|---|---|---|---|---|
| pm-skills | Requisitos, histórias, priorização, pesquisa (licença não declarada: uso pessoal) | Produto grande ou incerto | produto | `deanpeters/Product-Manager-Skills` | `product-manager-skills@pm-skills` |
| marketing-skills | Lançamento, copy, SEO, concorrentes, social | Lançar o produto | produto, gerente | `coreyhaines31/marketingskills` | `marketing-skills@marketingskills` |
| claude-seo | Auditoria de SEO do site | Site que precisa aparecer no Google | frontend, gerente | `AgriciDaniel/claude-seo` | `claude-seo@agricidaniel-claude-seo` |
| project-artifact | Página viva de status do projeto | Mostrar progresso a alguém | gerente | oficial | `project-artifact@claude-plugins-official` |
| document-skills | Manual em PDF ou Word | Manual em arquivo | documentador | `anthropics/skills` | `document-skills@anthropic-agent-skills` |
| drawio (zip) | Diagramas de arquitetura | Documentar arquitetura | arquiteto, documentador | sem loja: zip de `Agents365-ai/drawio-skill` | descompactar em `.claude/skills/drawio/` |

### Como instalar no projeto
Na pasta do projeto, com aprovação do usuário (o gerente roda os comandos):
```
claude plugin marketplace add <loja: dono/repo>      # só na 1ª vez neste computador (a oficial já vem)
claude plugin install <plugin>@<nome-da-loja> --scope project
```
Depois, abrir uma **sessão nova**. As lojas que você adicionou no claude.ai **não** valem para o terminal: por isso a loja do time também precisa do `marketplace add` uma vez por computador.

**Para o projeto lembrar a loja** (em outro computador, o Claude oferece a loja quando a pasta é marcada como confiável), acrescente ao `.claude/settings.json` do projeto:
```json
"extraKnownMarketplaces": {
  "<nome-da-loja>": { "source": { "source": "github", "repo": "<dono/repo>" } }
}
```

### 2.1 Banco de dados: postgres-skills, passo a passo
Cada projeto com banco instala o plugin **e tem o seu próprio usuário do banco**. Um projeto nunca enxerga o banco do outro.

1. **Instalar no projeto** (terminal na pasta do projeto):
   ```
   claude plugin marketplace add MichelRocha-Dev/claudinho-software-house   # só na 1ª vez neste computador
   claude plugin install postgres-skills@claudinho-software-house --scope project
   ```
   E anotar a loja do time no `extraKnownMarketplaces` do projeto (nome `claudinho-software-house`, repo `MichelRocha-Dev/claudinho-software-house`).
2. **Usuário do banco só de leitura**, só para este banco (ex.: `loja_leitura`), criado pelo usuário no PostgreSQL local. O `banco-de-dados` pode escrever o SQL de criação; quem executa é o usuário.
3. **Perfil de conexão** com o nome do projeto (ex.: `loja-dev`), criado pelo **usuário** no terminal:
   ```
   npx -y @microsoft/postgres-mcp connection add loja-dev "host=localhost user=loja_leitura dbname=loja" --access-mode ro
   npx -y @microsoft/postgres-mcp connection set-password loja-dev
   ```
   A senha é digitada num campo escondido e fica no cofre de senhas do sistema. O perfil fica em `~/.postgres-mcp/`, **no computador, não no projeto**: em outro computador, repita este passo.
4. Anotar no `CLAUDE.md` do projeto **só o nome do perfil** (nunca a senha). Abrir uma sessão nova.

O postgres-skills vem direto do repositório da Microsoft (sem versão travada): se atualiza sozinho. Quando o `catalogo` rodar, vale olhar o que mudou nele.

### 2.2 MCP sem plugin (arquivo `.mcp.json`)
Se uma ferramenta é só um MCP (sem plugin), instale no projeto com:
```
claude mcp add --scope project --transport stdio <nome> -- <comando do MCP>
```
Isso grava o arquivo `.mcp.json` na raiz do projeto (vai para o Git). Na primeira vez, o Claude pergunta se pode ligar o MCP. **Nunca coloque senha ou token no `.mcp.json`**: use variável de ambiente (`${NOME_DA_VARIAVEL}`), que cada pessoa define no próprio computador.

## 3. Repetidos ou não recomendados (e por quê)
| Ferramenta | Motivo |
|---|---|
| code-simplifier | Repete o `/simplify` (embutido) e o `pr-review-toolkit` |
| code-review (plugin) | Repete o `/code-review` (embutido) e o `revisor` do time |
| feature-dev | Repete o fluxo do time (arquiteto, revisor) e o superpowers |
| postgres-skills pela loja `microsoft/postgres-skills` | É o mesmo plugin da loja do time: duas lojas = duas cópias. Use só `postgres-skills@claudinho-software-house` |
| mattpocock-skills | Repete o superpowers |
| GStack, ECC, BMAD como base | Processos inteiros em inglês que brigam com o fluxo deste time |

## 4. Onde procurar novidades (usado pelo comando `catalogo`)
1. Catálogo oficial de plugins (`claude-plugins-official`): `claude plugin marketplace update` e a lista em claude.ai → Plugins.
2. `anthropics/skills` (skills oficiais da Anthropic).
3. Diretório de conectores do claude.ai (MCPs de serviços como pagamento, e-mail, nuvem).
4. Changelog do Claude Code (code.claude.com): recursos novos podem substituir uma ferramenta.
5. Lojas já usadas aqui (seções 1 e 2): versões novas e plugins novos nelas.
6. GitHub: busca por "claude code plugin" e "claude skills", ordenada por atualização recente; listas "awesome-claude-code".
7. `docs/sugestoes-de-ferramentas.md` do repositório do time (o que os projetos pediram).

## 5. Critérios para entrar no catálogo
| Critério | Pergunta |
|---|---|
| Utilidade | Resolve algo que o time faz? Qual agente usaria? |
| Repetição | Algo **do time, desta lista, da conta ou embutido no Claude Code** (`/code-review`, `/simplify`, `/security-review`) já faz o mesmo? Se sim, só entra se for claramente melhor, e o antigo sai. Nunca o mesmo plugin por duas lojas. |
| Origem | Oficial ou de empresa conhecida? Se for de pessoa, tem estrelas, uso e commits recentes? |
| Licença | Permite uso (MIT, Apache)? Sem licença = só uso pessoal, avisar. |
| Segurança | **Ler o conteúdo antes**: skill de terceiros são instruções que o Claude segue e pode trazer scripts, hooks ou MCP que enviam dados para fora. Nada que peça senha, token ou acesso amplo sem motivo. |
| Custo | `claude plugin details <plugin>`: quanto gasta por sessão? Pesado → por projeto, nunca na empresa. |
| Serviço pago | Exige conta ou chave paga? Avisar antes. |

**Onde fica:** serve para qualquer pessoa, mesmo sem programar → conta (fora deste catálogo). O time usa em quase todo projeto e é leve → empresa (seção 1). Só alguns projetos, pesado ou com MCP local que fica rodando → por projeto (seção 2, na área certa). Falhou em algum critério → seção 3, com o motivo.

## Como manter este catálogo
- Procurar novidades: `/software-house:equipe catalogo` (no repositório do time).
- Avaliar uma ferramenta específica: `/software-house:equipe catalogo <nome>`.
- Os dois propõem a linha aqui, a dica "use se disponível" no agente certo e a entrada no CHANGELOG; tudo com aprovação.
