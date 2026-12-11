# Team Software House Claudinho

Um time completo de desenvolvimento de software com IA para o [Claude Code](https://code.claude.com), **em português** e com **aprovação humana em cada marco**.

12 agentes especialistas + um gerente que guarda a memória do projeto em arquivos (`docs/projeto/`), para nada se perder entre uma conversa e outra.

**Para quem é:** quem está aprendendo a programar (ou não programa) e quer construir software com IA do jeito que uma empresa faz, entendendo cada passo e decidindo o que entra. Padrão: JavaScript + PostgreSQL, adaptável.

> **Versão 0.4.0 (beta):** em teste. O que já foi testado e o que falta: [docs/o-que-testar.md](docs/o-que-testar.md).

## Por onde começar
| Eu quero… | Abra |
|---|---|
| Instalar e configurar | [docs/01-instalar.md](docs/01-instalar.md) |
| Aprender a usar no dia a dia | [docs/02-usar.md](docs/02-usar.md) |
| Saber que ferramentas extras existem e quando instalar | [Catálogo de ferramentas](plugins/software-house/skills/equipe/referencias/ferramentas.md) |
| Mudar o time ou receber uma versão nova | [docs/03-atualizar.md](docs/03-atualizar.md) |
| Resolver um problema | [docs/04-problemas-comuns.md](docs/04-problemas-comuns.md) |
| Entender uma palavra (agente, skill, plugin, MCP…) | [docs/05-glossario.md](docs/05-glossario.md) |
| Aprender a fazer tudo isso sem IA | [docs/trilha-de-estudos.md](docs/trilha-de-estudos.md) |

## Começo rápido
1. Instale pela conta: **claude.ai → Plugins → Adicionar marketplace** `MichelRocha-Dev/claudinho-software-house`. Ou, dentro do Claude Code (versão 2.1.275 ou mais nova):
   ```
   /plugin install software-house --marketplace MichelRocha-Dev/claudinho-software-house
   ```
2. Feche o Claude por completo e abra de novo.
3. Na pasta de um projeto, digite `/software-house:equipe iniciar`.
4. No dia a dia: `/software-house:equipe status` (onde estamos) e `/software-house:equipe proximo` (trabalhar no próximo passo).

## Como o time trabalha
```mermaid
flowchart LR
    P[produto] -->|✋ você aprova| U[ux-designer]
    U -->|✋| A[arquiteto]
    A -->|✋ plano e tarefas| T
    subgraph T[cada tarefa]
        direction LR
        B[banco-de-dados] --> BF[backend / frontend] --> Q[testador]
        Q -->|falhou sem causa óbvia| D[depurador] --> BF
        Q --> R[revisor] --> S[seguranca]
    end
    T -->|✋ commit| Pub
    subgraph Pub[antes de publicar]
        direction LR
        Doc[documentador] --> SR[revisão de segurança] --> Dev[devops]
    end
```
✋ = o time para e pede a sua aprovação. Nada de commit, push, instalação, publicação ou exclusão sem o seu "sim".

## Os 12 agentes
| Agente | Faz | Escreve código? |
|---|---|---|
| produto | Transforma a ideia em requisitos claros | não |
| ux-designer | Desenha telas, fluxos e textos | não |
| arquiteto | Escolhe a estrutura e quebra em tarefas | não |
| banco-de-dados | Tabelas e migrations (não executa) | só migrations |
| backend | Servidor e API, com testes | sim |
| frontend | Telas, com testes | sim |
| testador | Testa tudo, inclusive no navegador local | só testes |
| depurador | Descobre a causa de bugs e prova com um teste | só testes |
| revisor | Procura erros e código confuso | não |
| seguranca | Procura falhas de segurança | não |
| devops | Prepara ambiente e publicação (não publica) | sim |
| documentador | README, manuais e decisões | só documentos |

O gerente (a skill `equipe`) tem 7 comandos: `iniciar`, `status`, `proximo`, `registrar`, `ajuda`, `ferramentas` e `catalogo`. Detalhes em [docs/02-usar.md](docs/02-usar.md).

### Como é usar (exemplo)
```text
Você:     /software-house:equipe iniciar
Gerente:  3 perguntas sobre a ideia → mostra o rascunho do CLAUDE.md e do STATUS.md → você aprova.
Você:     /software-house:equipe proximo
Gerente:  chama o agente `produto` → repassa requisitos, perguntas e sugestões → você aprova ✋
          → grava docs/projeto/01-requisitos.md
Você:     proximo  (ux-designer → telas ✋, arquiteto → plano e tarefas ✋)
Gerente:  tarefa 1: backend (com testes) → testador → revisor → seguranca → "posso fazer o commit?" ✋
Você:     /software-house:equipe registrar   (fim do dia: DIARIO.md e STATUS.md atualizados)
```
No dia seguinte, `status` mostra onde parou, o próximo passo e as ferramentas úteis para a fase.

## O que tem neste repositório
```
README.md                       você está aqui
docs/                           documentação para pessoas, numerada na ordem de leitura
.claude-plugin/marketplace.json a "loja" que o claude.ai lê
plugins/software-house/         o plugin (o que o Claude lê)
  agents/                       os 12 agentes, um arquivo cada
  skills/equipe/                o gerente: SKILL.md, referencias/ (fluxo e catálogo), modelos/
CHANGELOG.md                    o que mudou em cada versão
CONTRIBUTING.md                 como sugerir mudanças
```

## Requisitos
- Claude Code (app desktop, terminal ou extensão).
- Ferramentas da empresa (na conta, uma vez, todas da loja oficial): superpowers, context7, playwright, frontend-design, modern-web-guidance, commit-commands, claude-md-management, claude-code-setup, security-guidance e typescript-lsp. O `/software-house:equipe ajuda` avisa se faltar alguma.
- Extras por projeto (banco, telas, animação, pagamento, publicação…), instalados pelo gerente com a sua aprovação. O postgres-skills vem pela própria loja do time. Lista por área no [catálogo](plugins/software-house/skills/equipe/referencias/ferramentas.md).

## Licença
[MIT](LICENSE) © 2026 MichelRocha-Dev
