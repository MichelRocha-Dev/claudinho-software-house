# Changelog

## [0.4.0] - 2026-12-10 (beta)
### Adicionado
- A loja do time traz o **postgres-skills** (da Microsoft, direto do repositório deles, atualizando sozinho). Não é mais preciso adicionar a loja da Microsoft: instale com `postgres-skills@claudinho-software-house`, só no projeto.
- Comando "Conferir a empresa" no `ajuda` e no `status`: o gerente mostra quais ferramentas da empresa faltam ligar na conta.
- Regra "nada repetido" no gerente e nos critérios do catálogo.
- Catálogo: stripe, resend, postman, posthog, netlify-skills, cloudflare e pr-review-toolkit; dicas "use se disponível" no backend, testador, devops e produto.
### Alterado
- Ferramentas em **três camadas**: conta (geral, de qualquer pessoa), empresa (o time e o que ele usa em quase todo projeto) e projeto (extras).
- Empresa: entram commit-commands, claude-md-management, claude-code-setup, security-guidance e typescript-lsp.
- **impeccable** e **claude-security** passam a ser por projeto (pesados: agentes e hooks).
- Seção 2 do catálogo organizada por área (banco, telas, animação, testes, segurança, pagamento, publicação, monitoramento, produto).
- `01-instalar`: tudo pela conta (vale em todo computador e no navegador), lista das ferramentas da empresa.
- Segunda opinião usa os comandos embutidos (`/code-review`, `/security-review`); `feature-dev`, `code-review` (plugin) e `code-simplifier` ficam como repetidos.
### Corrigido
- `02-usar` dizia que dá para desligar plugin da conta: no claude.ai só existe Excluir.

## [0.3.0] - 2026-12-08 (beta)
### Alterado
- `postgres-skills` saiu do núcleo e passou a ser **por projeto**: o MCP dele fica rodando a sessão inteira e só serve em projeto com banco. Cada projeto usa o seu próprio usuário do banco, só de leitura, por um perfil de conexão (catálogo, seção 2.1).
- `banco-de-dados` só conecta no perfil anotado no `CLAUDE.md` do projeto e trabalha só com arquivos quando o MCP não está instalado.
- `iniciar` sugere o postgres-skills quando o projeto tem banco; `ferramentas` explica MCP sem plugin (`.mcp.json`) e a `extraKnownMarketplaces`.
- Modelo do `CLAUDE.md` do projeto: coluna "Tipo" nas ferramentas extras e seção "Banco de dados".
- Catálogo explica os três tipos de ferramenta (skill, MCP, plugin).
### Corrigido
- `01-instalar` dizia que o `claude plugin list` mostra os plugins da conta (não mostra); a conferência agora é no app.
- `02-usar` tinha um comando não verificado para desligar plugin da conta; agora é pelo claude.ai.
- `fluxo.md`: ordem de antes de publicar igual em todo lugar (documentador → revisão de segurança → devops).
- O plugin pessoal `professor` não é mais citado como parte do time.
- `o-que-testar`: teste 6 aprovado no reteste; novo teste 8 (postgres por projeto no app desktop).

## [0.2.0] - 2026-12-08 (beta)
### Corrigido
- Os agentes não conseguiam usar as "Ferramentas extras" (skills instaladas fora do cabeçalho deles): faltava a ferramenta `Skill` na lista `tools`. Acrescentada nos 12 agentes.
### Alterado
- Documentação reorganizada em `docs/`, numerada na ordem de leitura: `01-instalar`, `02-usar` (era o MANUAL), `03-atualizar`. A trilha de estudos e a caixa de sugestões de ferramentas também foram para `docs/`.
- README virou a porta de entrada: para quem é, desenho do fluxo, os 12 agentes e o mapa "quero… → abra…".
### Adicionado
- `docs/04-problemas-comuns.md` e `docs/05-glossario.md`.
- Resultados dos primeiros testes em `docs/o-que-testar.md`.

## [0.1.0] - 2026-12-07 (beta, ainda não testada de ponta a ponta)
### Adicionado
- Plugin `software-house` com 12 agentes: os 11 originais do time pessoal + o novo `depurador`.
- Em todos os agentes: seções "Documentos do projeto", "Ferramentas extras (use se estiverem disponíveis)" (só ferramentas por projeto) e o bloco padrão **➡️ PASSAGEM**.
- `seguranca` ganhou o context7.
- Skill `equipe` (gerente) com `iniciar`, `status`, `proximo`, `registrar`, `ajuda`, `ferramentas` e `catalogo`, referências (fluxo e catálogo) e modelos de documentos.
- Catálogo de ferramentas com núcleo (obrigatórios e recomendados), ferramentas por projeto, onde procurar novidades e critérios de avaliação; `status` avisa quando o catálogo passa de 30 dias sem conferência.
- Caixa de entrada de ferramentas sugeridas pelos projetos.
- MANUAL (substitui o antigo GUIA-DA-EQUIPE), INSTALAR (com configuração inicial passo a passo e o trecho recomendado para o `CLAUDE.md`), ATUALIZAR e trilha de aprendizado.
- Revisão de segurança padrão antes de publicar: `/security-review`; `/claude-security` como auditoria opcional.
