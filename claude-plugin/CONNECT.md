# Vizento Connect

Hubungkan grup Vizento ke proyek Codex atau Claude. Pesan masuk ke sesi yang dipasangkan, dan Vizento Connect mengirim progres serta hasilnya kembali ke grup. Pekerjaan AI memakai akun Codex atau Claude Anda.

[Buka Vizento Messenger](https://web.vizento.id/) · [Situs Vizento](https://vizento.id/) · [Unduhan dan catatan rilis](https://github.com/dotnesia/vizento-connect/releases) · [Bantuan Messenger](https://vizento.id/help.html)

## Pilih mode dan pintasan

| Klien | Mode | Mulai dari |
| --- | --- | --- |
| Codex di macOS | **App Server** untuk menerima pekerjaan di latar belakang setelah rute diaktifkan. **MCP** untuk menjalankan integrasi di sesi yang Anda buka. | Plugin **Vizento Connect**, lalu **Setup**. Gunakan pintasan status untuk memeriksa pemasangan, atau pintasan fitur untuk membuka panduan dan tautan Messenger. |
| Codex di Linux atau Windows | **MCP** di sesi proyek. | `vizento-connect setup --client codex --mode mcp`, lalu **Vizento Start**. |
| Claude Desktop dan Claude CLI | **MCP** di sesi proyek. | `/vizento:setup` untuk panduan, `/vizento:info` untuk tautan resmi, dan `/vizento:help` untuk daftar perintah. Gunakan `/vizento:connect` untuk memasangkan grup, lalu `/vizento:start` untuk mulai menerima pesan. |

Gunakan `vizento-connect setup` untuk memasang Codex, Claude, atau keduanya dari satu binary. Setup mendukung login browser, token bot dengan input tersembunyi, dan server API self-hosted. Pairing dan pembatasan pengirim disimpan per profil.

Marketplace lokal Claude mencantumkan Vizento sebagai pengembang dan mengelompokkan plugin di kategori **Communication**. Paket menyertakan dua ilustrasi alur, panduan pengguna, dan metadata tautan resmi. Claude Desktop dapat memakai ikon bawaan untuk plugin lokal. Anthropic mengatur tampilan dan publikasi halaman direktori melalui [Developer Portal Claude](https://claude.com/docs/plugins/submit).

Program `vizento-connect` memakai [Vizento Connect Binary License](BINARY-LICENSE), termasuk salinan dari `get.sh`, `get.ps1`, dan updater. Paket plugin Claude dan Codex memakai [Vizento Connect Plugin License](LICENSE). Lisensi komponen pihak ketiga ada di [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt); `vizento-connect licenses` menampilkan lisensi program beserta lisensi pihak ketiga.

## Fitur yang tersedia

- **Rute per proyek.** Grup yang dipasangkan masuk ke antrean proyek yang sesuai. Rute otomatis mengikuti jalur folder proyek, termasuk ketika dua folder memiliki nama sama.
- **Progres dan hasil.** 👀 menandai pesan diterima, ⏳ menandai pesan diserahkan ke sesi MCP atau diambil App Server, ✅ menandai balasan final dan semua lampirannya terkirim, dan ⚠️ menandai pekerjaan yang perlu ditinjau. Pada MCP, gunakan `reply` dengan `needs_review: true`, `reply_to` pesan asal, dan penjelasan singkat untuk status tinjauan.
- **Pekerjaan dan berkas pada App Server.** Pilih root repo Git untuk rute yang boleh mengerjakan proyek. Lampiran masuk dan file hasil disimpan di folder layanan. Gunakan `codex open` untuk membuka draf tinjauan di Desktop.
- **Pembaruan dan pemulihan.** `update apply` memeriksa tanda tangan dan checksum rilis. Auto-update per pengguna tersedia sebagai pilihan. Worker sibuk ditunda dan pemulihan mempertahankan antrean. `codex detach` melepas layanan App Server profil yang dipilih.
- **Webhook keluar.** `relay` mengirim webhook grup yang menunjuk bot ini sebagai relay. Percobaan ulang berlaku per webhook, supaya satu tujuan yang gagal tidak menahan tujuan lain.

## Yang dibutuhkan
- Claude Code (perintah `claude`; di macOS, aplikasi Claude desktop saja juga dicoba lewat program di dalamnya) atau ChatGPT desktop / Codex.
- Satu akun Vizento **khusus untuk bot** (bukan akun pribadi Anda), dan akun bot terpisah untuk tiap komputer: dua komputer dengan akun yang sama sama-sama membaca chatnya, sementara izin dan sambungan grup tersimpan per komputer.
- Binary rilis dapat dijalankan tanpa Go atau Node.js.

## Pasang dan siapkan

Jalankan `vizento-connect setup`. Dari ZIP, klik dua kali `install.command` di macOS atau `install.bat` di Windows. Di Linux gunakan `bash install.sh`. Di Linux dengan BusyBox, perintah `vizento-connect sessions` memerlukan `ps` dari `procps` untuk menampilkan daftar proses. Skrip unduhan `get.sh` dan `get.ps1` juga membuka menu yang sama setelah memeriksa hash paket.

```sh
curl -fsSL https://github.com/dotnesia/vizento-connect/releases/latest/download/get.sh | sh
```

1. Pilih **Codex**, **Claude**, atau **keduanya**. Jika hanya satu klien ditemukan, pemasang memilihnya. Di macOS, pilih **App Server** atau **MCP** untuk Codex. Marketplace dan plugin Codex disiapkan otomatis saat Codex dipilih.
2. Masuk ke akun bot. **Login browser** dipilih secara bawaan. Pilih **Token bot** untuk memasukkan token dengan input tersembunyi. Kedua metode menerima alamat API self-hosted. Gunakan alamat HTTPS, atau HTTP untuk localhost. Kosongkan alamat untuk memakai server bawaan atau server akun yang sudah digunakan. Jika akun masih aktif, tekan Enter untuk memakai sesi itu. Untuk akun atau server lain, siapkan `VIZENTO_CHANNEL_DIR` terpisah agar pairing lama tetap tersedia.
3. Pilih folder proyek dan pasangkan grup melalui kode verifikasi. App Server memerlukan root repo Git dan hanya mulai menerima tugas setelah Anda memilih untuk mengaktifkannya. Untuk Claude atau Codex dalam mode MCP, buka sesi di folder proyek lalu ketik **Vizento Start**.

Pilih **0. Bantuan perintah** dari menu Setup untuk melihat referensi yang sama dengan `vizento-connect help`. Gunakan `vizento-connect setup --dry-run` untuk melihat klien yang terdeteksi. Sesudah plugin terpasang, **Plugins → Vizento Connect → Setup** di Codex Desktop membuka panduan ke alur pemasangan yang sama. Opsi terminal seperti `setup --client both --plugin` dan `install --codex` tetap tersedia untuk pemasangan yang sudah memiliki konfigurasi dan rute pilihan.

### Claude Code CLI

Di Claude, nama tampilan plugin adalah **Vizento Connect**. Identitas plugin sama di Claude dan Codex, dari sumber mana pun: `vizento@vizento-connect`. Setup memasangnya dari salinan lokal tanpa perlu GitHub. Dari marketplace GitHub, pasang dengan `claude plugin marketplace add dotnesia/vizento-connect` lalu `claude plugin install vizento@vizento-connect`, atau di Codex `codex plugin marketplace add dotnesia/vizento-connect` lalu `codex plugin add vizento@vizento-connect`. Jika marketplace GitHub sudah ditambahkan, Setup memakainya dan mengisi jalur program, juga di Windows. Nama lama (`vizento@vizento`, `vizento@vizento-releases`, `vizento-connect@vizento-local`) diganti oleh Setup atau pembaruan; pairing dan antrean tetap. Program `vizento-connect` sendiri tidak memerlukan plugin, misalnya untuk bot atau `relay`. Jika hanya ingin memasang integrasi Claude, jalankan `vizento-connect setup --client claude`. Tambahkan `--dry-run` untuk memeriksa deteksi Claude sebelum memasang. Alur dengan opsi `--client claude` memasang plugin MCP. Untuk login bot dan pairing dari satu menu, jalankan `vizento-connect setup` lalu pilih **Claude**.

Verifikasi plugin dengan `claude plugin list`. Buka sesi `claude` baru dari folder proyek. Jika grup belum dipasangkan, ketik **Vizento Connect** untuk memilih grup, lalu **Vizento Start** agar sesi mulai menerima pesan. Jalankan kembali **Vizento Start** setelah sesi pendengar dibuka ulang.

Untuk menguji tanpa memakai konfigurasi atau antrean yang aktif, arahkan `CLAUDE_CONFIG_DIR`, `VIZENTO_INSTALL_DIR`, dan `VIZENTO_CHANNEL_DIR` ke folder uji yang terpisah sebelum memasang dan menjalankan Claude CLI.

Program disimpan di `~/.vizento-connect`, atau `%LOCALAPPDATA%\VizentoConnect` di Windows. Folder hasil ekstrak boleh dihapus sesudahnya. Jika perintah pendek belum ada di PATH, wizard menampilkan jalur program yang bisa dipakai untuk melanjutkan.

Rute otomatis berasal dari **jalur folder proyek**, berupa nama singkat dan hash jalur. Dua folder bernama sama di tempat berbeda mendapat rute berbeda; alias symlink ke folder yang sama memakai rute yang sama. `connect` di terminal memilih rute yang sama dengan sesi Claude/Codex di folder itu. Memindahkan folder mengubah rutenya. Sesi dalam folder yang sama berbagi antrean; ini pemisahan per proyek, bukan per sesi. Di Codex, sesi dari home atau root tanpa proyek tetap berbagi rute `utama`. Pengaturan MCP `cwd` yang tetap akan membuat semua sesi memulai konektor di folder tetap itu juga: jangan tetapkan bila ingin rute mengikuti proyek.

**Migrasi dari rute berdasarkan nama folder atau `codex`:** pasangan grup dan pesan yang menunggu di rute lama tidak dipindahkan otomatis. Setelah memperbarui program dan membuka ulang sesi, lakukan **Vizento Connect** di tiap proyek untuk memilih grupnya lagi. Periksa antrean lama lewat `status`/`route` sebelum meninggalkannya. `VIZENTO_ROUTE` dan `connect --rute` tetap dapat memilih rute secara eksplisit; keduanya harus cocok bila dipakai bersama.

| Perintah | Gunanya |
|---|---|
| Vizento Help | tampilkan referensi yang sama dengan bantuan CLI, termasuk sebelum bot masuk |
| Vizento Start / Status / Connect / Disconnect | menyalakan, melihat, memasang, memutus |
| `Vizento Allow @nama` / `Vizento Revoke @nama` | izinkan atau cabut anggota di grup itu |
| `Vizento Allow @nama Task` / `Vizento Revoke @nama Task` | beri atau cabut izin anggota untuk memberi tugas |
| Vizento Admin On / Off | apakah admin grup boleh tanpa diizinkan satu per satu |
| Vizento Auto On / Off | **mode kerja**: pesan Anda (pemasang) dikerjakan sampai selesai |
| Vizento Update | pasang versi baru yang bertanda tangan |
| Vizento Update Auto On / Off | atur pengelola auto-update per pengguna (bawaan mati) |
| Vizento Rollback | kembali ke versi sebelumnya |

Untuk memeriksa atau mengendalikan App Server setelah pemasangan, gunakan `vizento-connect codex status`, `codex start`, `codex stop`, atau `codex open`. Tambahkan nama rute pada `start`, `stop`, atau `open` bila ada lebih dari satu grup.

Untuk melepas layanan dari macOS, jalankan `vizento-connect codex detach --dry-run`, lalu `vizento-connect codex detach`. Pilih profil melalui `VIZENTO_INSTALL_DIR` bila instalasinya memakai folder khusus. Perintah menunda pelepasan selama ada klaim atau balasan yang belum selesai. Pasangan grup, antrean, dan data proyek disimpan. Jalankan perintah yang sama bila pelepasan terputus. Pemasangan ulang dari profil akun yang sama menggunakan konfigurasi layanan sebelumnya.

App Server mulai dalam keadaan berhenti dan memakai workspace serta chat tersendiri. Pesan dari sebelum pemasangan tidak diputar ulang. Tunggu tugas aktif selesai sebelum menghentikan atau mengganti mode. Semua pembaca Connector yang berbagi antrean perlu memakai build yang mendukung mode ini.


## Antrean, tugas, dan masuk akun
- `inbox` memberi paling banyak 20 pesan sekali panggil, yang terlama dulu. Antrean menampung 1.000 pesan per proyek; kalau penuh, pengirim pesan terlama diberi tahu.
- Pesan yang sudah diambil tetapi sesinya mati sebelum melakukan apa pun lagi akan diberikan lagi, bertanda `redelivered`, dan bukan tugas lagi.
- Pesan yang dihapus selagi menunggu tidak diteruskan; yang diubah diteruskan dengan isi baru.
- Pesan yang lebih tua dari 24 jam bukan tugas lagi, juga dalam mode kerja (`VIZENTO_TASK_MAX_HOURS`, `0` tanpa batas).
- Server yang mendukungnya (API dengan `AUTH_PERSISTENT_MAX_DAYS`, bawaan 365) memperpanjang masuk bot selama dipakai: berakhir hanya bila 30 hari tidak dipakai atau setahun sesudah dibuat. Server lama, atau masuk yang dibuat sebelum ini, berakhir 30 hari sesudah dibuat. Mulai 5 hari sebelum berakhir `status`, penunggu, dan sesi memberi tahu; masuk lagi dengan `login-web`.
- Reaksi dikirim bergantian di latar belakang; sesudah antrean panjang reaksi bisa menyusul belakangan.

## Setelah membuka ulang aplikasi

- **Claude MCP dan Codex MCP** — buka sesi di folder proyek lalu ketik **Vizento Start** untuk melanjutkan mendengarkan. Selama penunggu berhenti, pesan tetap masuk antrean.
- **Codex App Server di macOS** — layanan berjalan di latar belakang saat pengguna masuk ke macOS. Jalankan `vizento-connect codex status` untuk melihat rute. Jika rute masih `paused`, jalankan `vizento-connect codex start <rute>` untuk mengaktifkannya.

## Perintah terminal

Claude dan Codex MCP memakai binary di `~/.vizento-connect/plugins/vizento/bin/vizento-connect` atau `%LOCALAPPDATA%\VizentoConnect\plugins\vizento\bin\vizento-connect.exe` di Windows. Jalankan `vizento-connect help` atau ketik **Vizento Help** di sesi MCP.

| Perintah | Gunanya |
|---|---|
| `setup` | buka menu pemasangan, login akun bot, dan pairing grup |
| `setup --client <klien>` | pilih `claude`, `codex`, atau `both`. Gunakan `--dry-run` untuk melihat rencana. |
| `update status`, `update check`, `update apply` | lihat versi lokal, periksa rilis bertanda tangan, atau pasang pembaruan secara manual |
| `connect` | pasangkan proyek di folder ini dengan grup (baru atau yang ada) dari terminal: tanya akun Anda, minta konfirmasi namanya, tampilkan kode 6 angka, dan menunggu sampai terkirim; `--baru`, `--grup <nomor>`, `--judul`, `--rute`, `--proyek` melewati pertanyaan |
| `doctor` | memeriksa semuanya sekaligus (terpasang di Claude dan Codex, masuk akun, server terjangkau, pembaca, grup, pembaruan) dan menulis cara memperbaiki tiap yang gagal; tidak mengubah apa pun, keluar dengan kode 1 bila ada yang gagal |
| `login --token <token>` | masuk dengan token bot (dibuat di aplikasi Vizento: Pengaturan, Perangkat, Token bot): tanpa kode dan tanpa browser; token disimpan dan masuk dibuat ulang sendiri bila berakhir. Lebih aman lewat `VIZENTO_TOKEN` atau `--token -` (nama perintah terlihat di daftar proses). Juga `install --token` |
| `login-web` | masuk akun bot lewat halaman di browser (Anda yang mengetik kode dan sandi) |
| `status` | akun bot, proses pembaca, antrean per proyek, pembaruan, dan baris "Yang belum" berisi langkah yang masih kurang (tanpa menampilkan token) |
| `login` | masuk lewat terminal, untuk server tanpa browser |
| `logout` | keluarkan akun bot; sesinya diakhiri di server (`--local` hanya menghapus di komputer ini) |
| `uninstall` | copot plugin Claude dan konfigurasi MCP Codex yang dikelola installer; `--dry-run` menampilkan rencana, `--data` sekaligus keluar dan menghapus izin. Lepas layanan Codex App Server dengan `codex detach` sebelum menjalankan perintah ini. `--data` ditolak bila layanan App Server lain masih memakai data akun yang sama. Plugin Setup Codex Desktop dikelola lewat menu Plugins. |

Kalau pesan menunggu lebih dari 5 menit tanpa diambil sesi mana pun, pengirimnya diberi tahu sekali. Ubah dengan `VIZENTO_IDLE_NOTICE_MINUTES` (`0` mematikan).

## Pemasangan tanpa menu
Untuk otomatisasi atau pemasangan dengan rute dan mode yang sudah ditentukan, gunakan opsi berikut. Di macOS App Server dipilih secara bawaan, dan MCP tersedia untuk chat lama.

| Mode | Perintah | Cara kerja |
|---|---|---|
| MCP | `vizento-connect install --codex mcp` | Mulai ulang Codex, buka proyek, lalu ketik **Vizento Start**. |
| App Server | `vizento-connect install --codex app-server --auto-messages --route <rute>` | Jalankan `vizento-connect codex start`, lalu pemilik grup dapat mengirim pesan biasa. |

Pemasangan tanpa menu dapat menerima `--route` hingga dua kali. Untuk mengizinkan satu rute mengerjakan kode di repositori tertentu, jalankan `vizento-connect setup --client codex --route <rute> --project <folder-git>`. Codex berjalan dari root repo yang dipilih. Lampiran dan hasil tugas tetap disimpan di folder layanan. Gunakan `vizento-connect codex open` setelah ada balasan untuk membuka workspace dan draf tinjauan di Codex Desktop. Draf hanya dijalankan jika Anda mengirimnya.

Tambahkan `--dry-run` untuk melihat rencana. Jalankan `vizento-connect doctor --codex` untuk memeriksa hasil pemasangan. Perintah khusus Codex tidak memasang plugin Claude. Jika blok MCP Codex sudah ada, pemasang mempertahankan blok itu.

Pada rute pilot yang sudah dicadangkan oleh App Server, gunakan `vizento-connect app-server-mode <rute>` untuk melihat mode atau tambahkan `mcp`, `app-server`, atau `shared` untuk mengubahnya. Mode `shared` adalah perilaku awal. App Server mengambil perintahnya, sementara MCP menerima pesan biasa. Mode eksklusif membatasi pengambilan baru dari grup pilot pada satu mode. Pesan untuk mode yang dijeda tetap dalam antrean sampai mode yang sesuai kembali aktif, sesuai batas antrean yang berlaku. Selesaikan pesan yang sudah diambil dan tugas App Server yang belum dikonfirmasi sebelum berpindah. Perbarui dan mulai ulang semua pembaca Connector yang berbagi folder antrean sebelum memakai pilihan ini. Proses Connector versi lama tidak membaca setelan mode per rute.


### Codex CLI dengan MCP

Ketik **Vizento Start** di sesi terminalnya. Codex CLI akan meminta persetujuan untuk alat `vizento`; pada mode tanpa tanya jawab (`codex exec`) permintaan itu otomatis ditolak, kecuali Anda sendiri mengizinkan alat tertentu di `~/.codex/config.toml`:

```toml
[mcp_servers.vizento.tools.wait]
approval_mode = "approve"

[mcp_servers.vizento.tools.reply]
approval_mode = "approve"
```

Dengan itu pesan bisa dibaca dan dibalas tanpa ditanya. Izinkan hanya yang Anda perlukan.

## Pembaruan

Jalankan `vizento-connect update status` untuk memeriksa versi lokal dan melihat komponen yang berbagi satu file. Gunakan `vizento-connect update check` untuk memeriksa rilis terbaru. `vizento-connect update apply` memvalidasi tanda tangan rilis dan checksum, lalu memperbarui komponen terkelola yang memenuhi syarat. Pembaruan worker yang masih memproses tugas ditunda. Jika rilis yang sama sudah terpasang pada komponen lain, pengulangan `update apply` dapat memakai binary tersebut setelah memeriksa checksum. Setelah memperbarui MCP atau plugin, buka ulang aplikasi atau sesi. Untuk plugin Claude dari marketplace lokal Vizento, updater menyelaraskan versi plugin dengan binary terverifikasi. Jika pendaftaran plugin belum selesai, jalankan `update apply` lagi atau tunggu percobaan otomatis berikutnya. Binary yang sudah terpasang dapat dipakai ulang. Untuk profil Claude dengan `CLAUDE_CONFIG_DIR` khusus, jalankan kembali `update auto_on` dari profil tersebut setelah memperbarui updater.

Jika proses updater terhenti saat memperbarui App Server atau plugin Codex, jalankan lagi `update apply` dari profil yang sama untuk memulihkan versi sebelumnya. Jalankan sekali lagi jika ingin mencoba pembaruan. Pembaruan otomatis mati secara bawaan. Jalankan `vizento-connect update auto_on` untuk mengaktifkan satu pengelola per pengguna, dan ulangi dari profil tambahan jika ingin mendaftarkannya. Pengelola menunda worker yang sibuk dan menahan rilis yang gagal setelah rollback. Gunakan `update status` untuk melihat jadwal dan hasilnya, atau `update auto_off` untuk mematikannya. Buka ulang sesi MCP setelah binary diperbarui.

## Baca sebelum memakai

[Kebijakan privasi](https://vizento.id/privacy.html) · [Ketentuan layanan](https://vizento.id/terms.html)

- Pesan chat masuk ke sesi yang bisa membaca dan mengubah berkas di komputer Anda. Izinkan orang seperlunya. Jangan pakai mode yang melewati semua izin.
- Mode kerja mati sampai Anda menyalakannya. "Tunggu ya sebelum commit, push, rilis, hapus" adalah instruksi kepada model, bukan pagar teknis.
- Chat Vizento biasa terbaca server; siapa pun yang menguasai akun Anda atau server bisa memberi tugas saat mode kerja menyala.
- Isi pesan yang diteruskan dikirim ke penyedia AI Anda. Beri tahu anggota grup.
- Chat terenkripsi ujung ke ujung tidak bisa dibaca bot.
- Untuk MCP, sesi pendengar harus terbuka. Komputer harus tetap menyala dan tidak tidur agar sesi atau layanan dapat menerima pesan. Token masuk tersimpan di `~/.claude/channels/vizento/`; jangan dibagikan.
