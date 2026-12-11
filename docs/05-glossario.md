# Glossário

| Termo | O que é | Analogia |
|---|---|---|
| **Agente** (subagent) | Um "especialista" com instruções próprias e ferramentas limitadas. O gerente o chama para uma tarefa e recebe um relatório. | Um funcionário com crachá e manual |
| **Gerente** | A conversa principal com o Claude, seguindo a skill `equipe`. Escolhe o agente, repassa relatórios e pede sua aprovação. | O chefe de projeto |
| **Skill** | Um manual de procedimentos que o Claude lê quando precisa (ex.: `equipe`, `impeccable`). | Um manual na estante |
| **Plugin** | Um pacote que junta agentes, skills e outras peças para instalar de uma vez. | Uma caixa com manuais e funcionários |
| **Marketplace** (loja) | Um repositório que lista plugins para instalar. Este repositório é uma loja com um plugin. | A vitrine da loja |
| **MCP** | Uma "tomada" que liga o Claude a outro programa ou serviço (ex.: context7 para documentação, playwright para o navegador). | Um adaptador de tomada |
| **Ferramentas da empresa** | Plugins que o time usa em quase todo projeto, ligados uma vez na sua conta. | Ferramentas da bancada fixa |
| **Conta (geral)** | Plugins seus, que qualquer pessoa usaria no Claude, mesmo sem programar. O time não depende deles. | Seus objetos pessoais |
| **Dependência** | Uma ferramenta de que outra precisa para funcionar. | A tomada que o aparelho exige |
| **Por projeto** (`--scope project`) | Plugin instalado só dentro de uma pasta de projeto. Fora dela, não existe nem gasta nada. | Ferramenta que fica na obra |
| **Cabeçalho** (frontmatter) | As linhas entre `---` no topo de um agente ou skill: nome, quando usar, ferramentas, modelo. | A etiqueta do crachá |
| **PASSAGEM** | O bloco no fim do relatório de cada agente dizendo quem trabalha depois. | Passar o bastão no revezamento |
| **Marco** ✋ | Ponto em que o time para e pede sua aprovação. | Assinatura do cliente |
| **`docs/projeto/`** | A memória do projeto em arquivos: status, diário, requisitos, design, plano, decisões. | O caderno da obra |
| **ADR** | Registro de uma decisão importante: o que, por quê e alternativas. | Ata de reunião |
| **Migration** | Arquivo que muda a estrutura do banco de dados de forma controlada. | Planta de reforma |
| **Commit / push** | Salvar uma versão no Git / enviar para o GitHub. | Tirar foto / guardar na nuvem |
| **Token** | Unidade de "consumo" da IA. Mais texto carregado = mais tokens gastos. | O combustível |
