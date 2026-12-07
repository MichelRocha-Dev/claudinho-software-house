# O que ainda precisa ser testado (07/12/2026)

| # | Teste | Por quê | Como |
|---|---|---|---|
| 1 | Instalar pela conta e ver os agentes `software-house:*` e a skill `/software-house:equipe` | Confirmar a instalação de verdade | claude.ai → adicionar marketplace; `claude plugin list`; abrir sessão e digitar `/software-house:equipe ajuda` |
| 2 | Agente do plugin usar MCP de outro plugin (context7, playwright, postgres) | A documentação não diz se o `tools` de um agente de plugin aceita MCP de outro plugin | Pedir ao `testador` para abrir `http://localhost` e ao `arquiteto` para consultar o context7 |
| 3 | Skills pré-carregadas de outros plugins (`superpowers:...`, `postgres-skills:...`) | Confirmar que o campo `skills:` funciona entre plugins, e o que acontece se um plugin do núcleo **faltar** (o agente dá erro ou só trabalha sem a skill?) | Chamar o `backend` e ver se ele segue o TDD; depois desligar o `superpowers` numa sessão de teste e chamar de novo |
| 4 | Campo `dependencies` no `plugin.json` | Faria o time instalar o núcleo sozinho, mas se uma dependência falhar o plugin **não carrega**; e não se sabe se funciona na instalação pela conta | Testar numa branch, instalando pelo terminal e pela conta |
| 5 | Instalação `--scope project` de uma ferramenta (ex.: gsap-skills) | Confirmar o fluxo do comando `ferramentas` | Num projeto de teste |
| 6 | Agente enxerga uma skill instalada no projeto que **não** está no cabeçalho dele | Toda a ideia de "Ferramentas extras (use se estiverem disponíveis)" depende disso | Depois do teste 5, pedir ao `frontend` uma animação e ver se ele usa a skill do gsap |
| 7 | Comando `catalogo` nos dois lugares | Confirmar que acha o repositório do time e grava em `SUGESTOES.md` | Rodar no repositório do time e num projeto de teste |

Quando os testes 1–6 passarem, mudar a versão para 1.0.0 no CHANGELOG.

Depois dos testes 1–3: apagar os agentes antigos de `~/.claude/agents/` e o `~/.claude/GUIA-DA-EQUIPE.md` (com aprovação) e atualizar a regra 12 do `CLAUDE.md` global para apontar para `/software-house:equipe`.
