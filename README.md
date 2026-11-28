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

## Aturan tim

Aturan ditulis sebagai **skill** di `kit-tim/skills/`, supaya hanya dimuat saat relevan (tidak memakan token setiap sesi).

- `stack-tim`: default stack (desktop: Rust + Tauri 2 + Vue 3). Default, bukan larangan: kalau seseorang memilih stack lain untuk
  project baru, Claude mengingatkan sekali, lalu mencatat keputusannya di `## Keputusan stack` pada `CLAUDE.md` project.
  Keputusan project yang sudah tercatat selalu menang.

Setelah mengubah isi plugin, naikkan `version` di `kit-tim/.claude-plugin/plugin.json`, push, lalu anggota tim klik **Perbarui**
di Accrobat (atau `claude plugin update kit-tim@atma-dev-kit`).
