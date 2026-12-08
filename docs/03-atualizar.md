# Atualizar o time

## Mudei algo neste repositório
1. Edite (ou peça ao Claude, com aprovação): agentes em `plugins/software-house/agents/`, skill em `plugins/software-house/skills/equipe/`.
2. Valide:
   ```powershell
   claude plugin validate .
   ```
3. Anote no `CHANGELOG.md`.
4. Commit e push (com `/commit` e aprovação).
5. Receba a atualização:
   - **Conta:** claude.ai → Plugins → software-house → atualizar (ou aguarde a sincronização) e reabra o app.
   - **Terminal:** `claude plugin marketplace update claudinho-software-house` e depois `claude plugin update software-house@claudinho-software-house`. Reinicie a sessão.

O `plugin.json` não tem campo `version`: cada commit novo conta como versão nova. Os números do CHANGELOG são para você acompanhar.

## Ferramenta nova
Use `/software-house:equipe catalogo` (procurar novidades) ou `catalogo <nome>` (avaliar uma). Ele propõe a linha no catálogo, a dica no agente certo e a entrada no CHANGELOG.
