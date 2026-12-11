# Instalar a Team Software House Claudinho

## Onde instalar: na sua conta (claude.ai)
Instale tudo pela **conta** (claude.ai → Plugins). Só ela vale em qualquer computador, no navegador e nas sessões na nuvem. O que se instala pelo terminal fica só naquele computador.

As ferramentas ficam em três camadas (detalhes no [catálogo](../plugins/software-house/skills/equipe/referencias/ferramentas.md)):
- **Conta (geral):** o que qualquer pessoa usaria no Claude, mesmo sem programar. É seu; o time não depende disso.
- **Empresa:** o time e as ferramentas que ele usa em quase todo projeto (seções 1 e 3 abaixo).
- **Projeto:** extras que só alguns projetos usam (seção 4).

## 1. O time (na conta)
1. No navegador, abra **claude.ai → Plugins → Adicionar → Adicionar marketplace**.
2. Digite `MichelRocha-Dev/claudinho-software-house` e confirme. Instale o plugin **software-house** (o postgres-skills da mesma loja **não**: ele é por projeto).
3. Faça a seção 3 antes de reabrir o app.

> Não instale o time também pelo terminal ("para este computador"): seriam duas cópias.

## 2. Só neste computador (alternativa, pelo terminal)
Só se você não usa o claude.ai. Não vale no navegador nem em outro computador.
```powershell
claude plugin marketplace add MichelRocha-Dev/claudinho-software-house
```
```powershell
claude plugin install software-house@claudinho-software-house --scope user
```

## 3. Ferramentas da empresa (na conta, uma por uma, uma vez)
O claude.ai não tem "instalar tudo": ligue cada uma em **claude.ai → Plugins**, todas da loja oficial (já conectada):

superpowers · context7 · playwright · frontend-design · modern-web-guidance · commit-commands · claude-md-management · claude-code-setup · security-guidance · typescript-lsp

Para que serve cada uma: seção 1 do [catálogo](../plugins/software-house/skills/equipe/referencias/ferramentas.md). Depois, feche o app do Claude **por completo** (inclusive o ícone perto do relógio) e abra de novo.

> Esqueceu alguma? O gerente confere: o `/software-house:equipe ajuda` mostra "Falta ligar na conta: ...".

## 4. Ferramentas por projeto
Não instale agora. Cada projeto instala o que precisar, por área (banco, telas, animação, pagamento, publicação...): seção 2 do [catálogo](../plugins/software-house/skills/equipe/referencias/ferramentas.md). O gerente sugere no `iniciar` e no `status` e instala com a sua aprovação.

> Isso inclui o **postgres-skills** (banco) e o **impeccable** (acabamento de telas): os dois são pesados para ficar ligados em todo projeto.

## 5. Configuração recomendada (fora do projeto)
O plugin traz todas as regras do time dentro da skill `equipe`. Mas uma skill só "acorda" quando você a chama (`/software-house:equipe ...`) ou faz um pedido que combina com ela ("como está o projeto?"). Para o Claude agir como gerente **em toda conversa de projeto de software**, acrescente ao final do seu `~/.claude/CLAUDE.md` (crie o arquivo se não existir):
```markdown
## Equipe de subagentes
- Em projetos de desenvolvimento de software (sites, apps, sistemas, APIs), siga a skill `/software-house:equipe` (plugin software-house): fluxo por marcos com aprovação, regras, memória do projeto em `docs/projeto/` e catálogo de ferramentas.
- Sempre me repasse o relatório de cada agente em linguagem simples, porque eu não vejo o que ele escreveu; decisões que ele pedir vêm para mim.
```
> Isso vale para todos os seus projetos. Se preferir que valha só num projeto, cole no `CLAUDE.md` daquele projeto (o comando `iniciar` já faz isso pelo modelo).

## 6. Configuração inicial — passo a passo
1. **Plugin do time** instalado (seção 1 ou 2).
2. **Ferramentas da empresa** ligadas (seção 3) e app reaberto.
3. **Configuração recomendada** colada no `~/.claude/CLAUDE.md` (seção 5), se quiser o gerente sempre ativo.
4. **Teste:** abra uma sessão nova e digite `/software-house:equipe ajuda`. Deve aparecer a lista de comandos, dos 12 agentes e "Ferramentas da empresa: ok" (ou o que falta ligar).
5. **Primeiro projeto:** abra a pasta dele e digite `/software-house:equipe iniciar`.

## Desinstalar
claude.ai → Plugins → software-house → remover (ou `claude plugin uninstall software-house@claudinho-software-house`). Se colou a configuração recomendada, apague a seção "Equipe de subagentes" do `CLAUDE.md`.

Desinstalar o time **não apaga** os documentos dos seus projetos (`docs/projeto/`): eles são seus.
