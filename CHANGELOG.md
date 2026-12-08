# Changelog

## [0.2.0] - 2026-12-08 (beta)
### Corrigido
- Os agentes não conseguiam usar as "Ferramentas extras" (skills instaladas fora do cabeçalho deles): faltava a ferramenta `Skill` na lista `tools`. Acrescentada nos 12 agentes.
### Alterado
- Documentação reorganizada em `docs/`, numerada na ordem de leitura: `01-instalar`, `02-usar` (era o MANUAL), `03-atualizar`. A trilha de estudos e a caixa de sugestões de ferramentas também foram para `docs/`.
- README virou a porta de entrada: para quem é, desenho do fluxo, os 12 agentes e o mapa "quero… → abra…".
### Adicionado
- `docs/04-problemas-comuns.md` e `docs/05-glossario.md`.
- Resultados dos primeiros testes em `docs/o-que-testar.md`.

## [0.1.0] - 2026-12-07 (beta, ainda não testada de ponta a ponta)
### Adicionado
- Plugin `software-house` com 12 agentes: os 11 originais do time pessoal + o novo `depurador`.
- Em todos os agentes: seções "Documentos do projeto", "Ferramentas extras (use se estiverem disponíveis)" (só ferramentas por projeto) e o bloco padrão **➡️ PASSAGEM**.
- `seguranca` ganhou o context7.
- Skill `equipe` (gerente) com `iniciar`, `status`, `proximo`, `registrar`, `ajuda`, `ferramentas` e `catalogo`, referências (fluxo e catálogo) e modelos de documentos.
- Catálogo de ferramentas com núcleo (obrigatórios e recomendados), ferramentas por projeto, onde procurar novidades e critérios de avaliação; `status` avisa quando o catálogo passa de 30 dias sem conferência.
- Caixa de entrada de ferramentas sugeridas pelos projetos.
- MANUAL (substitui o antigo GUIA-DA-EQUIPE), INSTALAR (com configuração inicial passo a passo e o trecho recomendado para o `CLAUDE.md`), ATUALIZAR e trilha de aprendizado.
- Revisão de segurança padrão antes de publicar: `/security-review`; `/claude-security` como auditoria opcional.
