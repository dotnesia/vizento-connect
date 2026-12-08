---
description: Buka panduan pemasangan dan login
---

Pandu pengguna menjalankan `vizento-connect setup` di Terminal, lalu pilih **Claude**. Perintah pendek itu sering belum ada di PATH: pakai jalur program yang terpasang, `~/.vizento-connect/plugins/vizento/bin/vizento-connect` di macOS dan Linux atau `%LOCALAPPDATA%\VizentoConnect\plugins\vizento\bin\vizento-connect.exe` di Windows. Jika program belum ada, arahkan ke [rilis resmi](https://github.com/dotnesia/vizento-connect/releases/latest). Jika alat MCP `vizento` tidak tersedia, cara termudah adalah menjalankan Setup dan memilih **Claude**: Setup memasang atau memakai plugin `vizento@vizento-connect` yang ada dan mengisi jalur programnya. Cara lain: `/plugin configure vizento@vizento-connect` dengan jalur di atas, lalu buka ulang Claude. Untuk memeriksa rencana pemasangan saja, gunakan `vizento-connect setup --client claude --dry-run`. Untuk login browser, token bot dengan input tersembunyi, dan alamat API self-hosted, arahkan pengguna ke menu Setup di Terminal. Jangan meminta token, kata sandi, atau kode masuk di chat.

Sesudah pemasangan, buka sesi Claude di folder proyek yang benar. Pilih `/vizento:connect` jika grup belum dipasangkan, lalu `/vizento:start`. Ingatkan pengguna bahwa memasang, login, dan mengganti rute memerlukan pilihannya. Jangan menjalankan perubahan tersebut secara otomatis saat panduan dibuka.

Tampilkan [Vizento Messenger](https://web.vizento.id/) dan [unduhan Vizento Connect](https://github.com/dotnesia/vizento-connect/releases). Gunakan panduan `${CLAUDE_PLUGIN_ROOT}/CONNECT.md` yang disertakan dalam paket untuk langkah rinci.
