# claude-kit (Atma Dev)

Standar Claude Code tim. Dipakai lewat Accrobat: **Agent → Standar → + Tambah** `Atma-Dev/claude-kit`, lalu **Pasang yang kurang**.

Tanpa Accrobat:

```
/plugin marketplace add Atma-Dev/claude-kit
/plugin install kit-tim@atma-dev-kit
```

- `accrobat.json`: plugin wajib / disarankan, sumber marketplace pihak ketiga, program prasyarat
- `kit-tim/`: plugin berisi standar tim (skill di `skills/`, subagent di `agents/`, hook di `hooks/hooks.json`, MCP di `.mcp.json`)

Cek sebelum push: `claude plugin validate .` dan `claude plugin validate kit-tim`. Jangan taruh token / rahasia di repo ini;
MCP yang butuh token pakai `${NAMA_ENV}`.
