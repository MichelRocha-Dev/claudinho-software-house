# Changelog

## [0.1.0] - 2026-12-07 (beta, ainda não testada de ponta a ponta)
### Adicionado
- Plugin `software-house` com 12 agentes: os 11 originais do time pessoal + o novo `depurador`.
- Em todos os agentes: seções "Documentos do projeto", "Ferramentas extras (use se estiverem disponíveis)" (só ferramentas por projeto) e o bloco padrão **➡️ PASSAGEM**.
- `seguranca` ganhou o context7.
- Skill `equipe` (gerente) com `iniciar`, `status`, `proximo`, `registrar`, `ajuda`, `ferramentas` e `catalogo`, referências (fluxo e catálogo) e modelos de documentos.
- Catálogo de ferramentas com núcleo (obrigatórios e recomendados), ferramentas por projeto, onde procurar novidades e critérios de avaliação; `status` avisa quando o catálogo passa de 30 dias sem conferência.
- `catalogo/SUGESTOES.md`: caixa de entrada de ferramentas sugeridas pelos projetos.
- MANUAL (substitui o antigo GUIA-DA-EQUIPE), INSTALAR (com configuração inicial passo a passo e o trecho recomendado para o `CLAUDE.md`), ATUALIZAR e trilha de aprendizado.
- Revisão de segurança padrão antes de publicar: `/security-review`; `/claude-security` como auditoria opcional.
