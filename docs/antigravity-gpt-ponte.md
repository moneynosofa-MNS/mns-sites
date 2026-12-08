# Ponte Muse ↔ Antigravity ↔ GPT — Money no Sofá

## GPT (OpenAI) — conectado e verificado em 2026-12-07
- Conexão `custom.openai` criada, chave salva no cofre seguro.
- Teste verificado: `GET /v1/models` retornou a lista de modelos, incluindo `gpt-5` e `gpt-4o`.
- Bloqueio atual: a conta OpenAI está sem créditos. Chamadas de texto retornam 429 `insufficient_quota` / `credit_balance_exhausted`.
- Para liberar: adicionar créditos em https://platform.openai.com/settings/organization/billing/
- Depois disso, o comando é: `python3 ~/workspace/custom-connectors/custom.openai/bin/openai.py ask "prompt" gpt-4o`
- Conector documentado em `workspace/custom-connectors/custom.openai/CONNECTOR.md`.

## Antigravity — ponte pelo GitHub
O Antigravity não tem uma API pública para o Muse plugar direto nele. A ponte é o repositório compartilhado:
- Repo: https://github.com/moneynosofa-MNS/mns-sites
- Pastas: `home-landing` e `landing-pt`, mais `index.html` e `README.md` na raiz.
- Fluxo: Muse prepara estratégia, brief e código. Antigravity abre o mesmo repo no IDE e executa a implementação. Tudo sincroniza por commit no GitHub, sem copiar e colar entre janelas.

### No Antigravity
1. Abrir / clonar o repo `moneynosofa-MNS/mns-sites`.
2. No painel do agente, abrir MCP Servers e instalar o servidor GitHub da loja MCP, para o Antigravity ler e escrever no repo com a sua conta.
3. Manter no repo um arquivo de contexto (`AGENTS.md` / `GEMINI.md`) com: identidade Money no Sofá, estilo MNS LAB (escuro, cinematográfico, dourado, HDR, serifado), preços (NOVA $10/ano, Trilogia $9.99, Combo $14.99) e meta de US$ 1 milhão até dezembro de 2029.

### Regras de trabalho entre os agentes
- Uma fonte de verdade: o repo no GitHub. Nada de versões paralelas em arquivos soltos.
- Muse não declara uma tarefa delegada sem confirmação. Antigravity não declara conclusão sem evidência (commit, teste, print).
- Antes de mudar código, ler o estado atual do repo. Depois de mudar, commitar com mensagem clara.
