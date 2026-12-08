+++
draft = false
date = '2026-12-08'
title = 'Mengatasi Universal SSL yang Tidak Mencakup Sub-subdomain di Cloudflare Workers'
type = 'blog'
description = 'Kenapa workspace di `demo.mocktail.mnabila.my.id` kena peringatan sertifikat padahal domain utamanya aman, dan cara benerin lewat hyphen-form subdomain biar tetap kecakup Universal SSL tanpa bayar ACM'
image = []
tags = ['cloudflare', 'cloudflare-workers', 'ssl', 'dns']
+++

## Latar Belakang

Mocktail, service mocking API yang saya bikin, punya dua mode deploy, yaitu binary native dan Cloudflare Workers. Yang mode Workers ini routing-nya berbasis host, admin portal di host apex `mocktail.mnabila.my.id`, lalu tiap workspace dapat subdomainnya sendiri. Secara default separatornya titik, jadi workspace `demo` kebuka di `demo.mocktail.mnabila.my.id`. Rapi, enak dibaca, dan sesuai ekspektasi saya.

Pas selesai deploy dan nyoba buka salah satu workspace lewat browser, yang muncul malah halaman peringatan sertifikat. Chrome nolak lanjut, `NET::ERR_CERT_COMMON_NAME_INVALID`, dan saya nggak bisa akses workspace itu sama sekali lewat HTTPS. Anehnya, host admin di `mocktail.mnabila.my.id` mulus-mulus saja, gemboknya hijau, sertifikatnya valid. Jadi masalahnya cuma di host workspace, bukan di domain utama, padahal keduanya satu Worker yang sama.

## Permasalahan

- **Host workspace kena peringatan sertifikat**, `demo.mocktail.mnabila.my.id` balikin `NET::ERR_CERT_COMMON_NAME_INVALID` dan nggak bisa diakses lewat HTTPS.
- **Host admin justru aman**, `mocktail.mnabila.my.id` sertifikatnya valid, jadi masalahnya spesifik di level host workspace.
- **Worker-nya sendiri sehat**, request yang maksa lewat sudah dilayani Worker dengan benar, jadi ini murni soal lapisan TLS, bukan logika aplikasi.
- **Universal SSL kelihatan aktif di dashboard**, statusnya `Active`, jadi nggak langsung kelihatan kalau ada host yang justru nggak kecakup.

## Pendekatan Solusi

Setelah ditelusuri, akar masalahnya ada di cakupan sertifikat Universal SSL Cloudflare. Universal SSL cuma nerbitin sertifikat untuk domain apex dan wildcard satu level, yakni `mnabila.my.id` dan `*.mnabila.my.id`. Wildcard `*.mnabila.my.id` ini cocoknya cuma untuk subdomain satu label. `mocktail.mnabila.my.id` masih kecakup karena cuma satu label di bawah root, tapi `demo.mocktail.mnabila.my.id` itu dua label dalam, alias sub-subdomain, dan untuk itu butuh wildcard `*.mocktail.mnabila.my.id` yang nggak pernah diterbitkan Universal SSL. Makanya host admin aman tapi host workspace nggak, keduanya beda kedalaman subdomain.

Untuk nutup celah ini, ada beberapa opsi yang saya pertimbangkan, masing-masing dengan trade-off sendiri.

| Pendekatan                                      | Kelebihan                                                              | Kekurangan                                                                                   |
| ----------------------------------------------- | --------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| **Aktifkan Advanced Certificate Manager (ACM)** | Dot-form `demo.mocktail...` tetap jalan, URL-nya rapi dan enak dibaca | Berbayar sekitar 10 USD per bulan cuma buat satu wildcard level kedua                        |
| **Pindah separator ke hyphen-form**             | Gratis, host jadi satu label dan otomatis kecakup Universal SSL       | URL jadi aneh (`demo-mocktail...`), dan DNS harus diatur manual                              |
| **Taruh workspace langsung di subdomain root**  | Gratis dan kecakup, misal `demo.mnabila.my.id`                        | Ngotorin root zone, dan kehilangan pengelompokan host workspace di bawah satu label mocktail |

Saya pilih **pindah separator ke hyphen-form**. Alasannya simpel, saya mau tetap gratis dan nggak mau nambah biaya langganan ACM cuma buat satu wildcard. Dengan separator hyphen, workspace `demo` kebuka di `demo-mocktail.mnabila.my.id`, yang secara DNS cuma satu label di bawah root, jadi langsung masuk cakupan wildcard `*.mnabila.my.id` dari Universal SSL tanpa sertifikat tambahan. Trade-off-nya saya terima, URL-nya memang jadi kurang enak dilihat.

Kebetulan Mocktail sudah nyediain opsi ini lewat environment variable `WORKSPACE_SEPARATORS`, jadi tinggal diganti, nggak perlu ngoprek kode.

## Implementasi Teknis

Contoh di sini pakai domain `mnabila.my.id` dengan Worker Mocktail yang sudah di-deploy via `wrangler`. Zonanya sudah ada di Cloudflare dengan Universal SSL aktif. Yang berubah cuma tiga hal, yaitu separator workspace, pola `routes` di `wrangler.toml`, dan record DNS.

### Mengganti Separator ke Hyphen

Separator diatur lewat `WORKSPACE_SEPARATORS`. Nilai yang diterima ada tiga, `"."` (default, dot-form), `"-"` (hyphen-form), atau `".-"` kalau mau dua-duanya aktif. Saya set ke hyphen saja di bagian `vars` pada `wrangler.toml`.

```toml
[vars]
APEX_HOST = "mocktail.mnabila.my.id"
WORKSPACE_SEPARATORS = "-"
PUBLIC_BASE_URL = "https://mocktail.mnabila.my.id"
```

Dengan `WORKSPACE_SEPARATORS = "-"`, workspace `demo` sekarang diekspektasi ada di `demo-mocktail.mnabila.my.id`, bukan lagi `demo.mocktail.mnabila.my.id`.

### Menyesuaikan Pola Routes

Worker harus didaftarkan buat nangkap host hyphen-form itu. Di `wrangler.toml`, pola `routes` saya arahkan ke host admin dan pola catch-all hyphen. Pola `*mocktail.mnabila.my.id/*` inilah yang nangkap `demo-mocktail.mnabila.my.id` (perhatikan nggak ada titik setelah `*`, jadi dia cocok sama label yang diakhiri `mocktail`).

```toml
routes = [
  { pattern = "mocktail.mnabila.my.id/*", zone_name = "mnabila.my.id" },
  { pattern = "*mocktail.mnabila.my.id/*", zone_name = "mnabila.my.id" },
]
```

### Mengatur Record DNS Manual

Ini bagian yang nggak bisa diotomatisasi lewat fitur Custom Domains-nya Workers, soalnya pola hyphen catch-all itu bukan subdomain biasa. Jadi record-nya saya tambah manual di panel DNS Cloudflare, dua-duanya tipe `AAAA` ke alamat dummy `100::` dan wajib **Proxied** (orange-cloud) biar trafiknya lewat jaringan Cloudflare dan nyentuh Worker.

| Type | Name       | Content | Proxy    | Keterangan                       |
| ---- | ---------- | ------- | -------- | -------------------------------- |
| AAAA | `mocktail` | `100::` | Proxied  | Host admin portal                |
| AAAA | `*`        | `100::` | Proxied  | Semua host workspace hyphen-form |

Record `*` yang di-proxy inilah yang bikin `demo-mocktail.mnabila.my.id` keresolve ke Cloudflare, lalu diteruskan ke Worker lewat pola `routes` tadi. Karena `*` di sini wildcard satu label, dia sekalian masuk cakupan sertifikat `*.mnabila.my.id` dari Universal SSL.

### Deploy dan Verifikasi

Setelah semua diubah, deploy ulang Worker-nya.

```bash
$ wrangler deploy
```

Lalu cek host workspace lewat `curl`. Sebelumnya saya mastiin dulu handshake TLS-nya lolos, baru lihat status response.

```bash
$ curl -sS -o /dev/null -w '%{http_code}\n' https://demo-mocktail.mnabila.my.id/
```

Kalau beres, keluarnya kode status tanpa ada keluhan sertifikat sama sekali.

```text
200
```

Buat mastiin sertifikatnya memang nyakup host ini, saya intip langsung chain-nya pakai `openssl`.

```bash
$ echo | openssl s_client -connect demo-mocktail.mnabila.my.id:443 \
    -servername demo-mocktail.mnabila.my.id 2>/dev/null | \
    openssl x509 -noout -subject -ext subjectAltName
```

Output-nya nunjukin SAN yang mencakup wildcard satu level, jadi host hyphen-form ini kecakup.

```text
subject=CN = mnabila.my.id
X509v3 Subject Alternative Name:
    DNS:mnabila.my.id, DNS:*.mnabila.my.id
```

Peringatan sertifikat di browser hilang, dan workspace sekarang kebuka normal lewat HTTPS. Pindah satu separator, masalah TLS beres tanpa nambah biaya.

## Tantangan yang Dihadapi

Bagian yang paling nyebelin dari solusi ini justru datang setelah semuanya jalan. URL workspace-nya jadi kurang enak dilihat. `demo-mocktail.mnabila.my.id` nggak serapi `demo.mocktail.mnabila.my.id`, dan waktu saya tunjukin ke beberapa orang yang mau pakai Mocktail di domain mereka sendiri, bentuk hyphen ini sempat bikin mereka ngira saya salah ketik. Jadi memang ada yang saya korbankan di sini, kerapihan URL ditukar sama sertifikat gratis. Daripada maksain satu bentuk, saya biarkan opsi `".-"` tetap ada di `WORKSPACE_SEPARATORS`, jadi siapa pun yang sudah bayar ACM dan pengen dot-form yang rapi tinggal pakai itu. Keputusan rapi atau gratis saya serahin ke yang pakai.

Tantangan kedua ada di sisi DNS. Saya sempat ngira bisa tinggal daftarin host lewat fitur Custom Domains di dashboard Workers, biar sertifikat dan DNS-nya diurus otomatis. Ternyata nggak bisa, Custom Domains maunya hostname spesifik atau subdomain biasa, bukan pola wildcard catch-all hyphen yang saya butuhin. Jadi mau nggak mau record `*` dan `mocktail` itu saya tambah manual di panel DNS, baru dipasangin `routes` di `wrangler.toml` secara terpisah. Ini yang bikin setup-nya nggak sepraktis "klik connect" seperti Custom Domains, ada dua tempat yang harus diselarasin, yaitu DNS dan routes.

## Insight dan Pembelajaran

- **Universal SSL cuma nyakup apex dan wildcard satu level**, yakni `domain.com` dan `*.domain.com`, jadi tiap host dua label dalam seperti `a.b.domain.com` otomatis nggak kecakup.
- **Status Universal SSL `Active` nggak berarti semua host aman**, karena cakupannya terbatas di satu level wildcard, host sub-subdomain tetap kena peringatan walau statusnya hijau.
- **Hyphen-form subdomain itu trik gratis buat ngehindarin level kedua**, nukar `a.b.domain.com` jadi `a-b.domain.com` bikin host-nya balik jadi satu label yang kecakup Universal SSL.
- **Workers Custom Domains nggak bisa buat pola wildcard catch-all**, jadi untuk routing berbasis host yang dinamis, kombinasi `routes` plus record DNS proxied manual adalah jalannya.
- **Wildcard di luar satu level itu urusan berbayar**, kalau memang butuh `*.sub.domain.com`, siapkan ACM atau Total TLS, nggak ada jalan gratisnya.

## Penutup

Peringatan sertifikat di host workspace ini sebenarnya bukan salah konfigurasi Worker, cuma batas cakupan Universal SSL yang memang berhenti di satu level wildcard. Buat yang mau tetap gratis, mindahin separator ke hyphen-form adalah cara paling murah biar tiap host balik jadi satu label dan otomatis kecakup, dengan konsekuensi URL yang kurang rapi dan DNS yang harus diatur manual. Kalau kerapihan URL lebih penting daripada biaya, ACM dengan wildcard `*.mocktail.domain.com` tetap jadi jawaban yang lebih bersih.

## Referensi

- [Cloudflare Universal SSL](https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/), diakses pada 2026-12-08
- [Cloudflare Advanced Certificate Manager](https://developers.cloudflare.com/ssl/edge-certificates/advanced-certificate-manager/), diakses pada 2026-12-08
- [Cloudflare Workers Routes](https://developers.cloudflare.com/workers/configuration/routing/routes/), diakses pada 2026-12-08
- [Cloudflare DNS Proxy Status](https://developers.cloudflare.com/dns/proxy-status/), diakses pada 2026-12-08
- [Mocktail Repository](https://github.com/mnabila/mocktail), diakses pada 2026-12-08
