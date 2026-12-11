# Problemas comuns

| Sintoma | Causa provável | Solução |
|---|---|---|
| `/software-house:equipe` não aparece | O app não foi reiniciado depois de instalar | Feche o Claude **por completo** (inclusive o ícone perto do relógio) e abra de novo |
| `claude plugin list` no terminal não mostra o software-house, mas no app ele funciona | Os plugins da conta ficam numa pasta do app; o terminal não os enxerga | É normal. Confira no app: o que vale é o agente/skill aparecer na sessão |
| Os agentes aparecem **duas vezes** (`arquiteto` e `software-house:arquiteto`) | Ainda existem agentes antigos em `~/.claude/agents/` | Mova os arquivos antigos para a Lixeira (os do plugin substituem) |
| A ferramenta que acabei de instalar não aparece | Plugins só carregam no começo da sessão | Abra uma **sessão nova** |
| O agente não usa uma ferramenta extra instalada (ex.: impeccable, gsap) | Versão antiga do plugin, sem a ferramenta `Skill` nos agentes (corrigido na 0.2.0) | Atualize o plugin (claude.ai → Plugins → software-house) e reabra o app |
| O gerente não segue o fluxo sozinho | A skill só "acorda" quando chamada ou quando o pedido combina com ela | Use `/software-house:equipe ...` ou cole a "Configuração recomendada" no `CLAUDE.md` ([01-instalar.md](01-instalar.md), seção 5) |
| Um agente diz que falta uma skill (TDD, design...) | Ferramenta da empresa não ligada na conta | Rode `/software-house:equipe ajuda`: ele mostra o que falta. Ligue em claude.ai → Plugins ([01-instalar.md](01-instalar.md), seção 3) |
| O `banco-de-dados` não consegue ler o banco ou diz que falta a skill de PostgreSQL | O postgres-skills não está instalado **neste projeto**, ou falta o perfil de conexão neste computador | Rode `/software-house:equipe ferramentas`: ele mostra os comandos (catálogo, seção 2) |
| Ferramenta instalada num projeto não existe em outro computador | Instalação `--scope project` grava a escolha no projeto, mas cada PC baixa uma vez | Rode `/software-house:equipe status`: ele mostra o comando que falta |
| Mudei um agente aqui e nada mudou no Claude | O Claude usa a cópia instalada, não esta pasta | Commit, push e atualizar o plugin ([03-atualizar.md](03-atualizar.md)) |
| `claude plugin validate .` dá aviso de "version" ou "icon" | É de propósito: sem versão, cada commit conta como versão nova; ícone só importa para o diretório oficial | Pode ignorar |
