# Instalar a Team Software House Claudinho

## 1. Na sua conta (vale em qualquer computador) — recomendado
1. No navegador, abra **claude.ai → Plugins → Adicionar → Adicionar marketplace**.
2. Digite `MichelRocha-Dev/claudinho-software-house` e confirme. Instale o plugin **software-house**.
3. Feche o app do Claude **por completo** (inclusive o ícone perto do relógio) e abra de novo.
4. Confira no app: abra uma sessão nova e digite `/software-house:equipe ajuda`. Deve aparecer a lista de comandos e dos 12 agentes.
   (O `claude plugin list` do terminal **não mostra** os plugins da conta; isso é normal.)

> Não instale também "para este computador": a cópia local vence a da conta.

## 2. Só neste computador (alternativa, pelo terminal)
```powershell
claude plugin marketplace add MichelRocha-Dev/claudinho-software-house
```
```powershell
claude plugin install software-house@claudinho-software-house --scope user
```

## 3. Núcleo: plugins que o time usa todo dia
Instale na conta (claude.ai → Plugins), se ainda não tiver, os **obrigatórios**, todos do catálogo oficial: superpowers, context7, playwright, frontend-design e modern-web-guidance.
Os **recomendados** e a loja de cada um estão na seção 1 do [catálogo](../plugins/software-house/skills/equipe/referencias/ferramentas.md).

> O **postgres-skills** não entra na conta: o MCP dele fica ligado o tempo todo, então ele é instalado só nos projetos que têm banco (seção 2 do catálogo).

## 4. Ferramentas por projeto
Não instale agora. Cada projeto instala o que precisar (seção 2 do [catálogo](../plugins/software-house/skills/equipe/referencias/ferramentas.md)); o comando `/software-house:equipe ferramentas` sugere e instala com a sua aprovação.

## 5. Configuração recomendada (fora do projeto)
O plugin traz todas as regras do time dentro da skill `equipe`. Mas uma skill só "acorda" quando você a chama (`/software-house:equipe ...`) ou faz um pedido que combina com ela ("como está o projeto?"). Para o Claude agir como gerente **em toda conversa de projeto de software**, acrescente ao final do seu `~/.claude/CLAUDE.md` (crie o arquivo se não existir):
```markdown
## Equipe de subagentes
- Em projetos de desenvolvimento de software (sites, apps, sistemas, APIs), siga a skill `/software-house:equipe` (plugin software-house): fluxo por marcos com aprovação, regras, memória do projeto em `docs/projeto/` e catálogo de ferramentas.
- Sempre me repasse o relatório de cada agente em linguagem simples, porque eu não vejo o que ele escreveu; decisões que ele pedir vêm para mim.
```
> Isso vale para todos os seus projetos. Se preferir que valha só num projeto, cole no `CLAUDE.md` daquele projeto (o comando `iniciar` já faz isso pelo modelo).

## 6. Configuração inicial — passo a passo
1. **Plugin do time** instalado (seção 1 ou 2) e app reaberto.
2. **Núcleo obrigatório** instalado (seção 3). Confira em claude.ai → Plugins.
3. **Configuração recomendada** colada no `~/.claude/CLAUDE.md` (seção 5), se quiser o gerente sempre ativo.
4. **Teste:** abra uma sessão nova e digite `/software-house:equipe ajuda`. Deve aparecer a lista de comandos e dos 12 agentes.
5. **Primeiro projeto:** abra a pasta dele e digite `/software-house:equipe iniciar`.

## Desinstalar
claude.ai → Plugins → software-house → remover (ou `claude plugin uninstall software-house@claudinho-software-house`). Se colou a configuração recomendada, apague a seção "Equipe de subagentes" do `CLAUDE.md`.

Desinstalar o time **não apaga** os documentos dos seus projetos (`docs/projeto/`): eles são seus.
