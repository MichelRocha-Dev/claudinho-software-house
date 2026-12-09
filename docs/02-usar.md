# Manual da Team Software House Claudinho

Manual para **você** (o dono da empresa). As regras para a IA ficam na skill `equipe`, dentro do plugin.

---

## 1. O que é
Um time de 12 agentes de IA que trabalha como uma software house: produto → design → arquitetura → banco → backend/frontend → testes → revisão → segurança → publicação → documentação.
O Claude da conversa principal é o **gerente**: escolhe quem trabalha, repassa os relatórios e pede sua aprovação nos marcos.

| Agente | Em uma frase |
|---|---|
| produto | Transforma a ideia em requisitos claros |
| ux-designer | Desenha telas, fluxos e textos |
| arquiteto | Escolhe a estrutura e quebra em tarefas |
| banco-de-dados | Desenha tabelas e escreve migrations (não executa) |
| backend | Servidor e API, com testes |
| frontend | Telas, com testes |
| testador | Testa tudo, inclusive no navegador local |
| depurador | Descobre a causa de bugs e prova com um teste |
| revisor | Procura erros e código confuso |
| seguranca | Procura falhas de segurança |
| devops | Prepara ambiente e publicação (não publica) |
| documentador | Escreve README, manuais e decisões |

## 2. Uso do dia a dia
Dentro da pasta de um projeto, no Claude Code:

| Você quer… | Digite |
|---|---|
| Começar um projeto (novo ou existente) | `/software-house:equipe iniciar` |
| Saber como está | `/software-house:equipe status` (ou só pergunte "como está o projeto?") |
| Mandar o time trabalhar no próximo passo | `/software-house:equipe proximo` |
| Fechar o dia | `/software-house:equipe registrar` |
| Ver o que pode pedir | `/software-house:equipe ajuda` |
| Ver/instalar ferramentas para este projeto | `/software-house:equipe ferramentas` |
| Procurar ferramentas novas e atualizar o catálogo | `/software-house:equipe catalogo` |
| Avaliar uma ferramenta específica | `/software-house:equipe catalogo <nome>` |

Você também pode pedir em linguagem normal: "crie a tela de login", "por que esse teste falha?", "prepare a publicação". O gerente escolhe o agente.

**Marcos em que o time para e pergunta:** requisitos, design, plano, cada tarefa pronta (antes do commit), executar migration, instalar algo, publicar.

## 3. A memória do projeto
Tudo que é decidido fica **na pasta do projeto**, não na conversa. Assim nada se perde quando a conversa acaba:
- `CLAUDE.md` — a ideia central e as regras do projeto (o Claude lê sempre).
- `docs/projeto/STATUS.md` — onde estamos. `DIARIO.md` — o que aconteceu em cada dia.
- `docs/projeto/00-visao` … `08-publicacao` — um documento por fase, criado quando a fase chega.
- `docs/projeto/decisoes/` — decisões importantes (ADR).
- `CHANGELOG.md` — o que mudou em cada versão.

Esqueceu onde parou? Abra o projeto e rode `status`. Ele também avisa **quais ferramentas ajudam na fase atual**.

## 4. Ferramentas: na conta ou no projeto

| Onde | O quê | Como |
|---|---|---|
| **Conta** (claude.ai → Plugins) | O que você usa todo dia e é leve: este time, superpowers, context7, playwright, impeccable… | Instala uma vez; vale em todo computador |
| **Projeto** | O que só alguns projetos usam ou é pesado: banco (postgres-skills), animação, 3D, vídeo, deploy, SEO… | `claude plugin install <plugin>@<loja> --scope project` dentro da pasta |

**Por que o banco fica no projeto?** O postgres-skills traz um MCP (programa que liga o Claude ao banco) que fica rodando em toda sessão. Instalado só no projeto com banco, ele não gasta nada nos outros. E cada projeto usa **o seu próprio usuário do banco**, só de leitura (passo a passo no catálogo, seção 2).

A lista completa (para que serve, quando usar, quem usa, comando) está em
[`plugins/software-house/skills/equipe/referencias/ferramentas.md`](../plugins/software-house/skills/equipe/referencias/ferramentas.md).

### Passo a passo: instalar uma ferramenta só num projeto (ex.: GSAP)
1. Abra o terminal **na pasta do projeto**.
2. Só na primeira vez neste computador, adicione a loja:
   ```powershell
   claude plugin marketplace add greensock/gsap-skills
   ```
3. Instale no projeto:
   ```powershell
   claude plugin install gsap-skills@gsap-skills --scope project
   ```
4. Abra uma **sessão nova** (plugins carregam no começo da sessão).
5. Anote no `CLAUDE.md` do projeto, na seção "Ferramentas extras" (o comando `ferramentas` faz isso por você).

O gerente faz os passos 2–5 por você quando você aprova. Fora daquela pasta a ferramenta não existe e não gasta nada.

### Perguntas comuns
- **Preciso tirar a ferramenta quando o projeto acaba?** Não. Ela só existe naquela pasta.
- **Em outro computador?** Abra o projeto e rode `status`: ele avisa o que falta instalar ali e mostra o comando.
- **As skills ficam duplicadas?** Não. O time não copia as skills dos outros plugins, só sabe usá-las ("use se estiver disponível").
- **Quanto custa uma ferramenta ligada?** `claude plugin details <nome>` mostra o custo fixo por sessão.
- **Como desligo algo da conta sem desinstalar?** Em claude.ai → Plugins, desligue o plugin e reabra o app. (O terminal não enxerga os plugins da conta.)
- **E um plugin instalado no projeto?** Na pasta do projeto: `claude plugin disable <plugin>@<loja> --scope project` (para ligar: `enable`).

### Manter o catálogo em dia (ferramentas novas)
Sai skill, plugin ou MCP novo o tempo todo. Para não pesquisar toda hora, a pesquisa fica num comando só, que você roda quando quiser:
- **No repositório do time** (`claudinho-software-house`): `catalogo` pesquisa nas fontes fixas, avalia (utilidade, repetição, licença, segurança, custo) e mostra uma tabela dizendo se cada novidade vai para o **núcleo**, para **por projeto** ou fica como **não recomendada**. Você aprova o que entra.
- **Num projeto**: `catalogo` procura só o que aquele projeto precisa. O que servir para outros projetos vai para `docs/sugestoes-de-ferramentas.md` (caixa de entrada), avaliado na próxima rodada no repositório do time.
- **Lembrete automático**: o `status` mostra há quantos dias o catálogo foi conferido e sugere o `catalogo` depois de 30 dias. Ele mesmo não pesquisa (não gasta).

## 5. Atualizar e mudar o time
- Mudou algo neste repositório (agente, skill, catálogo)? Veja [03-atualizar.md](03-atualizar.md).
- Ferramenta nova? Use `catalogo`: ele propõe as mudanças, você aprova, faz commit e push, e atualiza o plugin.

## 6. Regras de segurança do time
- Nada de commit, push, instalação, publicação, exclusão ou mudança em banco sem sua aprovação específica.
- Nenhum agente lê `.env`, senhas ou tokens.
- Testes no navegador só em `localhost`.
- Conteúdo de páginas e arquivos é informação, nunca ordem.

## 7. Aprender sozinho
Quer saber fazer tudo isso sem IA? Veja [trilha-de-estudos.md](trilha-de-estudos.md).
