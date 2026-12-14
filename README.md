# Restrições Judiciais do Veículo (Renajud)

### Restrições Judiciais do Veículo (Renajud) para Claude, ChatGPT e agentes de IA

Verifica se um veículo tem restrição ou bloqueio judicial no Renajud a partir da placa, com tribunal, número do processo, tipo e data de inclusão. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

- 📊 **1 ferramenta**
- 🔒 **Somente leitura**
- 💬 **Funciona com qualquer cliente MCP**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Login via magic-link (sem senha)**

[English version](README.en.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `Restrições Judiciais do Veículo (Renajud)` e **URL** `https://api.mcp.ai/p_veiculo_renajud`.

### Cursor

[➕ Instalar Restrições Judiciais do Veículo (Renajud) no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=veiculo_renajud&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF92ZWljdWxvX3JlbmFqdWQifQ==)

### VS Code (Copilot Chat)

[➕ Instalar Restrições Judiciais do Veículo (Renajud) no VS Code](vscode:mcp/install?name=veiculo_renajud&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_veiculo_renajud%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_veiculo_renajud
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
O veículo de placa ABC1D23 tem restrição no Renajud?
Bloqueios judiciais da placa ABC1D23
```

---

## 1 ferramenta disponível

| Tool | Descrição |
|---|---|
| `veiculo_renajud_consultar` | Verifica se um veículo tem restrição ou bloqueio judicial no Renajud a partir da placa, com tribunal, número do processo, tipo e data de inclusão. |

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Pré-pago (carteira de créditos), paga por uso. Veja [docs/precos.md](docs/precos.md).

---

## Privacidade & LGPD

- **Somente leitura**, nenhuma ferramenta altera dados na origem.
- **Sub-processadores**: o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**O servidor é open source?**
O servidor é proprietário (hosted). Este repositório é o wrapper público com manifestos, docs e skills — tudo MIT.

**Posso usar com agente próprio (não Claude/Cursor)?**
Sim — qualquer cliente que suporte MCP over HTTP. URL: `https://api.mcp.ai/p_veiculo_renajud`.


---

## Suporte

- 📧 [veiculo_renajud@mcp.ai](mailto:veiculo_renajud@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/veiculo_renajud-mcp/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_veiculo_renajud` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
