# O que ainda precisa ser testado (atualizado em 10/12/2026)

| # | Teste | Por quê | Como |
|---|---|---|---|
| 1 | Instalar pela conta e ver os agentes `software-house:*` e a skill `/software-house:equipe` | Confirmar a instalação de verdade | claude.ai → adicionar marketplace; `claude plugin list`; abrir sessão e digitar `/software-house:equipe ajuda` |
| 2 | Agente do plugin usar MCP de outro plugin (context7, playwright) | A documentação não diz se o `tools` de um agente de plugin aceita MCP de outro plugin | Pedir ao `testador` para abrir `http://localhost` e ao `arquiteto` para consultar o context7 |
| 3 | Skills pré-carregadas de outros plugins (`superpowers:...`, `postgres-skills:...`) | Confirmar que o campo `skills:` funciona entre plugins, e o que acontece se um plugin da empresa **faltar** (o agente dá erro ou só trabalha sem a skill?) | Chamar o `backend` e ver se ele segue o TDD; depois desligar o `superpowers` numa sessão de teste e chamar de novo |
| 4 | ~~Campo `dependencies` no `plugin.json`~~ **descartado na 0.4.0** | A documentação confirma: pelo claude.ai ele não instala as dependências e, se faltar uma, o time inteiro não carrega. Trocado pelo "Conferir a empresa" do gerente | Ver teste 9 |
| 5 | Instalação `--scope project` de uma ferramenta (ex.: gsap-skills) | Confirmar o fluxo do comando `ferramentas` | Num projeto de teste |
| 6 | Agente enxerga uma skill instalada no projeto que **não** está no cabeçalho dele | Toda a ideia de "Ferramentas extras (use se estiverem disponíveis)" depende disso | Depois do teste 5, pedir ao `frontend` uma animação e ver se ele usa a skill do gsap |
| 7 | Comando `catalogo` nos dois lugares | Confirmar que acha o repositório do time e grava em `docs/sugestoes-de-ferramentas.md` | Rodar no repositório do time e num projeto de teste |
| 8 | postgres-skills instalado **só no projeto**, usado pelo app desktop | O app desktop precisa carregar o plugin do `.claude/settings.json` do projeto, e o `banco-de-dados` precisa achar as ferramentas do MCP e o perfil de conexão | Num projeto de teste com PostgreSQL local: instalar com `--scope project`, criar um perfil só de leitura, abrir sessão nova no app e pedir ao `banco-de-dados` para listar as tabelas. Só depois tirar o postgres-skills da conta |

| 9 | "Conferir a empresa" no `ajuda` | O gerente precisa reconhecer o que está ligado e o que falta | Rodar `/software-house:equipe ajuda` com tudo ligado (deve dizer "ok") e depois de excluir um plugin da empresa numa conta de teste |
| 10 | postgres-skills pela loja do time (fonte `git-subdir`) | Confirmar que o claude.ai e o terminal aceitam o plugin vindo do repositório da Microsoft | No teste 8, instalar com `postgres-skills@claudinho-software-house` |

## Resultados
| # | Resultado |
|---|---|
| 1 | ✅ No app: os 12 agentes `software-house:*` e a skill `/software-house:equipe` aparecem. O `claude plugin list` do terminal mostra só parte dos plugins da conta (o software-house não aparece) e se atualiza quando o Claude roda no terminal; o que vale é o app. |
| 2 | ✅ O `arquiteto` usou o context7 (MCP de outro plugin) e recebeu o ID da biblioteca. |
| 3 | ✅ O `frontend` recebeu o conteúdo das 3 skills do cabeçalho. Skill faltando: a documentação diz que ela é pulada com um aviso (o agente não quebra). |
| 6 | ✅ (reteste 08/12) Na 1ª vez (07/12) falhou: faltava a ferramenta `Skill` na lista `tools`. Depois da correção na 0.2.0, o `frontend` achou o `impeccable:impeccable` (instalado na conta, fora do cabeçalho dele) e carregou a skill. |
| 9 | ✅ (10/12) Depois de limpar a conta e reabrir o app, o `ajuda` da 0.4.0 mostrou "Ferramentas da empresa: ok" (9 conferidas na sessão; security-guidance e typescript-lsp conferidos na pasta da conta). |

Faltam os testes 5, 7, 8 e 10. Quando os testes 1–3 e 5–10 passarem, mudar a versão para 1.0.0 no CHANGELOG.
