---
name: stack-tim
description: Default stack tim Atma Dev. Pakai saat memulai project atau aplikasi baru, memilih bahasa / framework / struktur (desktop, web, backend), atau saat pengguna meminta stack yang berbeda dari default tim.
---

# Default stack tim Atma Dev

Ini **default, bukan larangan**. Tujuannya supaya project baru seragam dan mudah dirawat siapa pun di tim.

## Urutan prioritas

1. **Keputusan project yang sudah ada menang.** Kalau repo sudah punya kode atau catatan keputusan stack (bagian
   `## Keputusan stack` di `CLAUDE.md` project, atau `docs/decisions/`), ikuti itu. Jangan mengingatkan default tim lagi.
2. **Permintaan stack lain untuk project baru:**
   - Ingatkan default tim dalam **satu kalimat**, sebut alasannya singkat. Contoh: "Default tim untuk desktop adalah Rust + Tauri 2
     (template dan review tim memakai itu). Tetap pakai Go?"
   - Kalau pengguna menegaskan, **lanjutkan tanpa membantah lagi**, lalu catat keputusan di `CLAUDE.md` project:
     ```
     ## Keputusan stack
     - Desktop: Go + Wails, bukan default tim (Rust + Tauri 2). Alasan: <alasan pengguna>. Diputuskan <tanggal>.
     ```
   - Jangan menolak, jangan bertanya lebih dari sekali, jangan menyisipkan pengingat di jawaban berikutnya.
3. **Selain itu, pakai default di bawah.**

## Desktop

- **Stack:** Tauri 2 + Vue 3 + TypeScript (frontend), Rust (backend). Paket: pnpm.
- **Struktur:**
  - `src/` untuk UI (komponen di `src/components/`, state bersama di modul `.ts` kecil)
  - `src-tauri/src/` untuk perintah Rust, satu modul per fitur, didaftarkan di `lib.rs`
  - `src-tauri/capabilities/` untuk izin; berikan hanya izin yang dipakai
- **Cek mutu sebelum commit:** `pnpm exec vue-tsc --noEmit` dan `cd src-tauri && cargo test`.
- **Jalankan:** `pnpm tauri dev`. Perubahan `tauri.conf.json` / capabilities baru terbaca setelah build ulang.

<!-- Tambahkan bagian Web, Backend, Mobile dengan pola yang sama saat tim sudah memutuskan defaultnya. -->
