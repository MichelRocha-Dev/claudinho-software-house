# Team Software House Claudinho

Um time completo de desenvolvimento de software com IA para o [Claude Code](https://code.claude.com), **em português** e com **aprovação humana em cada marco**.

12 agentes especialistas + um gerente que guarda a memória do projeto em disco (`docs/projeto/`), para nada se perder entre uma conversa e outra.

**Para quem é:** quem está aprendendo a programar (ou não programa) e quer construir software com IA do jeito que uma empresa faz, entendendo cada passo e decidindo o que entra. Padrão: JavaScript + PostgreSQL, adaptável.

```
produto ✋ → ux-designer ✋ → arquiteto ✋
  por tarefa: banco-de-dados → backend / frontend → testador → (depurador) → revisor → seguranca → ✋ commit
antes de publicar: documentador → revisão de segurança ✋ → devops ✋
```

## O que vem no plugin `software-house`
- **12 agentes**: produto, ux-designer, arquiteto, banco-de-dados, backend, frontend, testador, depurador, revisor, seguranca, devops, documentador. Cada um com ferramentas mínimas, regras de segurança e o bloco **➡️ PASSAGEM** (quem é o próximo).
- **Skill `equipe`** (o gerente): `iniciar`, `status`, `proximo`, `registrar`, `ajuda`, `ferramentas`, `catalogo`.
- **Modelos** de `CLAUDE.md`, `STATUS.md`, `DIARIO.md`, documentos de fase, ADR e CHANGELOG.
- **Catálogo** de ferramentas (animação, 3D, vídeo, deploy, segurança, SEO): quando usar, como instalar por projeto, onde procurar novidades e como avaliar.

## Começo rápido
1. Instale pela conta (claude.ai → Plugins → Adicionar marketplace `MichelRocha-Dev/claudinho-software-house`) ou, dentro do Claude Code (versão 2.1.275 ou mais nova):
   ```
   /plugin install software-house --marketplace MichelRocha-Dev/claudinho-software-house
   ```
   Outras formas em [INSTALAR.md](INSTALAR.md).
2. Abra a pasta de um projeto no Claude Code e digite `/software-house:equipe iniciar`.
3. Depois, no dia a dia: `/software-house:equipe status` e `/software-house:equipe proximo`.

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

Manual completo: [MANUAL.md](MANUAL.md) · Ferramentas: [ferramentas.md](plugins/software-house/skills/equipe/referencias/ferramentas.md) · Aprender sem IA: [aprender/TRILHA.md](aprender/TRILHA.md)

## Estrutura
```
.claude-plugin/marketplace.json      loja (marketplace) com o plugin
plugins/software-house/
  .claude-plugin/plugin.json
  agents/                            os 12 agentes
  skills/equipe/                     SKILL.md, referencias/, modelos/
catalogo/SUGESTOES.md                ferramentas sugeridas pelos projetos, à espera de avaliação
aprender/                            trilha para aprender a profissão sem IA
docs/O-QUE-TESTAR.md                 testes que ainda faltam
```

## Requisitos
- Claude Code (app desktop, CLI ou extensão).
- Plugins obrigatórios do núcleo: superpowers, context7, playwright, postgres-skills, frontend-design, modern-web-guidance (lista com lojas no [catálogo](plugins/software-house/skills/equipe/referencias/ferramentas.md)).

> **Versão 0.1.0 (beta):** ainda não testada de ponta a ponta. Veja [docs/O-QUE-TESTAR.md](docs/O-QUE-TESTAR.md).

## Licença
[MIT](LICENSE) © 2026 MichelRocha-Dev
