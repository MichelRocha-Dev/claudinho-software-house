# Modelos dos documentos de fase (docs/projeto/)
Crie cada arquivo só quando a fase chegar, copiando o esqueleto abaixo. Linguagem simples.

## 00-visao.md (produto)
# Visão
## Problema · ## Para quem (público e personas) · ## Objetivo e como medir sucesso · ## Concorrentes ou alternativas · ## Restrições (prazo, orçamento, tecnologia)

## 01-requisitos.md (produto)
# Requisitos
## Histórias de usuário ("Como <quem>, quero <o quê>, para <por quê>") · ## Regras de negócio · ## Critérios de pronto (por história) · ## Fora do escopo · ## Requisitos não funcionais (desempenho, segurança, acessibilidade, LGPD) · ## Perguntas em aberto

## 02-design.md (ux-designer)
# Design
## Mapa de telas e navegação · ## Por tela: objetivo, wireframe em texto, estados (vazio, carregando, erro, sucesso), textos · ## Identidade visual (cores, fontes, tom) · ## Acessibilidade · ## Responsividade

## 03-arquitetura.md (arquiteto)
# Arquitetura
## Visão geral (diagrama em texto) · ## Camadas e pastas · ## Bibliotecas escolhidas (prós/contras) · ## Contratos da API (rota, entrada, saída, erros, permissão) · ## Modelo de dados (tabelas e relações) · ## Segurança (autenticação, autorização, validação) · ## Decisões (links para ADRs)

## 04-planejamento.md (arquiteto)
# Planejamento
## Etapas (marcos) e ordem · ## Dependências entre tarefas · ## Riscos e como reduzir · ## Ferramentas extras necessárias (plugin, para quê, em qual etapa) · ## Definição de pronto do projeto

## 05-tarefas.md (arquiteto cria, gerente atualiza)
# Tarefas
| # | Tarefa | Agente | Depende de | Status (a fazer / fazendo / revisão / feito) | Commit |
|---|---|---|---|---|---|

## 06-testes.md (testador)
# Testes
## Estratégia (unidade, integração, ponta a ponta) · ## Como rodar · ## Resultados por tarefa (data, passou/falhou, observações) · ## O que não é testado e por quê

## 07-seguranca.md (seguranca)
# Segurança
## Revisões (data, escopo, achados, severidade, status) · ## Pendências · ## Checklist antes de publicar (OWASP Top 10, segredos, dependências, backups)

## 08-publicacao.md (devops)
# Publicação
## Ambientes (local, teste, produção) · ## Hospedagem escolhida · ## Variáveis de ambiente (nomes, NUNCA valores) · ## Passo a passo de deploy · ## Como voltar atrás (rollback) · ## Monitoramento e backups

## GLOSSARIO.md
# Glossário
| Termo | Significado no projeto |
|---|---|
