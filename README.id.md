# Vizento Connect

**Kerja dengan Claude atau Codex dari chat [Vizento](https://web.vizento.id).** Pesan yang Anda kirim di Vizento sampai ke sesi yang berjalan di komputer Anda sendiri. Pesan ditandai diterima (👀), dikerjakan (⏳), selesai (✅), lalu dibalas di chat yang sama. Memakai langganan Claude atau Codex Anda sendiri.

[English](README.md) · [Pemasangan](docs/installation.md) · [Pemakaian](docs/usage.md) · [Keamanan](SECURITY.md) · [Pemecahan masalah](docs/troubleshooting.md) · [Catatan perubahan](CHANGELOG.md)

> **Status: pratinjau awal.** Perilakunya bisa berubah. Baca tabel yang sudah diuji di [README bahasa Inggris](README.md#platform-support) dan [catatan keamanan](SECURITY.md) sebelum memakai.

## Marketplace plugin

Gunakan [rilis bertanda tangan Vizento Connect](https://github.com/dotnesia/vizento-connect/releases/latest) untuk memasang binary. Paket marketplace menyediakan panduan dan perintah proyek untuk [Claude](claude-plugin/README.md) dan [Codex](codex-plugin/README.md). Keduanya memakai binary resmi yang terpasang di komputer Anda.

Repositori ini menyediakan sumber marketplace Vizento. Listing di direktori publik Anthropic dan OpenAI mengikuti proses tinjauan masing-masing.

## Mulai cepat

1. Unduh zip untuk sistem Anda dari [rilis terbaru](../../releases/latest), lalu ekstrak.
2. Jalankan pemasang:

   | Sistem | Berkas |
   |---|---|
   | Linux | `bash install.sh` |
   | Windows | klik dua kali `install.bat` |
   | macOS | klik dua kali `install.command` |

3. Buka sesi Claude atau Codex baru di folder proyek Anda, lalu ketik:
   1. `masuk ke akun bot Vizento` (kode Anda ketik sendiri di browser)
   2. `Vizento Connect` (pasangkan proyek ini dengan grup)
   3. `Vizento Start` (mulai mendengarkan)

## Yang dibutuhkan

- Claude Code (perintah `claude`) dan/atau Codex. Di macOS, bila tidak ada perintah `claude`, pemasang bisa memakai program di dalam aplikasi Claude desktop (letaknya tidak terdokumentasi, hanya cadangan terakhir).
- Satu akun Vizento **khusus bot**, bukan akun pribadi Anda, dan akun bot terpisah untuk tiap komputer.
- Masuk akun bot berlaku 30 hari (aturan server). `vizento-connect status` menunjukkan tanggalnya; masuk lagi sebelum itu.

## Perintah di dalam sesi

| Perintah | Gunanya |
|---|---|
| Vizento Start / Status / Connect / Disconnect | menyalakan, melihat, memasang, memutus |
| Vizento Allow @nama / Revoke @nama | izinkan atau cabut anggota di grup itu |
| Vizento Admin On / Off | apakah admin grup boleh tanpa diizinkan satu per satu |
| Vizento Auto On / Off | mode kerja: pesan Anda dikerjakan sampai selesai |
| Vizento Update | pasang versi baru yang bertanda tangan |
| Vizento Update Auto On / Off | pembaruan otomatis (bawaan: mati) |
| Vizento Rollback | kembali ke versi sebelumnya |

## Perintah di terminal

`status` (akun, pembaca, antrean, pembaruan), `login` (masuk dari terminal), `logout`, dan `uninstall` (`--dry-run`, `--data`). Rinciannya ada di [dokumentasi pemakaian](docs/usage.md#terminal-commands) (bahasa Inggris). Pesan yang menunggu tidak hilang: bila sesi mati sebelum menjawab, pesannya diberikan lagi dengan tanda `redelivered`.

## Yang perlu dipahami sebelum memakai

- Pesan chat masuk ke sesi yang bisa membaca dan mengubah berkas di komputer Anda. Izinkan orang seperlunya, dan jangan pakai mode yang melewati semua izin.
- Mode kerja mati sampai Anda menyalakannya. Permintaan agar model menunggu "ya" sebelum commit, push, rilis, atau menghapus adalah instruksi kepada model, bukan pagar teknis.
- Chat Vizento biasa terbaca server. Siapa pun yang menguasai akun Anda atau server dapat memberi tugas saat mode kerja menyala.
- Isi pesan yang diteruskan dikirim ke penyedia AI Anda. Beri tahu anggota grup.
- Chat terenkripsi ujung ke ujung tidak bisa dibaca bot.
- Token masuk akun bot tersimpan di `~/.claude/channels/vizento/`. Jangan dibagikan.

## Tentang repositori ini

Program menggunakan [Lisensi Binary Vizento Connect](BINARY-LICENSE). Dependensinya tetap mengikuti [lisensi pihak ketiga](THIRD_PARTY_NOTICES.txt). Paket [Claude](claude-plugin/LICENSE) dan [Codex](codex-plugin/LICENSE) menyertakan lisensi plugin yang terpisah.

Repositori ini berisi **rilis dan dokumentasi**. Kode sumber aplikasi disimpan di repositori terpisah. Izin atas materi milik Vizento diatur dalam lisensi di atas. Vizento Connect tidak berafiliasi dengan Anthropic atau OpenAI. Pemakaian langganan Anda sesuai ketentuan mereka adalah tanggung jawab Anda.
