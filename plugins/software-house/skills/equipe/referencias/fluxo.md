# Fluxo da Team Software House Claudinho

## Os 12 agentes
| Agente | Papel | Pode escrever? | Entrega | Passa para |
|---|---|---|---|---|
| produto | Ideia → requisitos claros | não | 00-visao, 01-requisitos | ux-designer ou arquiteto ✋ |
| ux-designer | Telas, fluxos, estados, textos | não | 02-design | arquiteto ✋ |
| arquiteto | Estrutura, API, banco, plano e tarefas | não | 03-arquitetura, 04-planejamento, 05-tarefas | banco-de-dados ou backend/frontend ✋ |
| banco-de-dados | Tabelas, migrations, índices (não executa) | sim (migrations) | arquivos de migration | backend (✋ para executar) |
| backend | Servidor, API, regras, com testes | sim | código + testes | testador |
| frontend | Telas, com o design aprovado | sim | código + testes | testador |
| testador | Roda e escreve testes, testa no navegador local | só testes | 06-testes | revisor (+seguranca) / volta / depurador |
| depurador | Causa raiz de bugs, teste que prova | só testes | causa + teste + correção proposta | backend/frontend |
| revisor | Bugs, clareza, desvios do plano | não | lista com arquivo e linha | seguranca ou ✋ /commit |
| seguranca | Falhas de segurança | não | 07-seguranca | ✋ /commit |
| devops | Ambiente, CI, preparação do deploy (não publica) | sim | 08-publicacao + arquivos | ✋ publicar |
| documentador | README, manuais, ADR | só .md | documentos | ✋ /commit; antes de publicar → revisão de segurança → devops |

✋ = parar e pedir aprovação do usuário.

## Ciclo completo
1. **Descoberta**: `produto` → usuário aprova os requisitos → gravar 00/01.
2. **Design** (se houver telas): `ux-designer` → aprova → gravar 02.
3. **Plano**: `arquiteto` → aprova → gravar 03/04/05. Instalar as "ferramentas extras necessárias" (com aprovação).
4. **Construção, uma tarefa por vez** (ordem de 05-tarefas):
   banco-de-dados → backend/frontend → testador → (depurador) → revisor → seguranca → aprovação → `/commit`.
   Marque a tarefa como feita em 05-tarefas e atualize STATUS.
5. **Antes de publicar**: documentador → `/security-review` (já vem no Claude Code; aprovação) e, se o plugin `claude-security` estiver instalado no projeto (sugerir na primeira publicação), a auditoria profunda `/claude-security` → devops prepara → usuário aprova a publicação.
6. **Depois de publicar**: CHANGELOG e DIARIO.

## Pedidos fora do ciclo
| Pedido | Quem chamar |
|---|---|
| "Deu erro / não funciona / está lento" | depurador |
| "Muda essa regra / quero outra coisa" | produto (atualiza requisitos) → segue o ciclo |
| "Muda o visual dessa tela" | ux-designer → frontend |
| "Revisa o que foi feito" | revisor |
| "Isso está seguro?" | seguranca |
| "Como instalo/publico?" | devops |
| "Documenta" | documentador |
| "Como está o projeto?" | comando `status` |

## Passagem
Todo agente fecha com:
```
➡️ PASSAGEM
- Próximo agente: <nome>
- Levar: <arquivos / documentos de docs/projeto/>
- Se deu problema: <para quem volta>
- Precisa de aprovação do usuário antes? sim/não
```
O gerente confere se faz sentido com o plano, mostra ao usuário e segue (ou pede aprovação).

## Segunda opinião (só em entregas grandes)
`/code-review` e `/security-review` (já vêm no Claude Code) e, se instalado no projeto, `pr-review-toolkit:*`. O `revisor` e o `seguranca` vêm sempre primeiro.
