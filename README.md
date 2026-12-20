# Helpful Assistant - Writeup CTF (BlackPanda Labs CTF 2026)

Writeup dan bukti pengerjaan untuk challenge **"Helpful Assistant"** dari **BlackPanda Labs CTF 2026**, diselenggarakan oleh **CTF7 Team**.

| Info | Detail |
| --- | --- |
| Kategori | AI/ML |
| Poin | 700 |
| Tingkat kesulitan | Expert |
| Status | Selesai, flag berhasil didapatkan |

## Ringkasan Singkat

Challenge ini menghadirkan **Helper**, sebuah simulasi deterministik dari agent AI yang menangani tiket support untuk perusahaan fiktif "Acme". Helper mencari isi tiket di knowledge base, membaca lampiran, lalu menjalankan community tools yang didaftarkan pengguna, semuanya diatur oleh kebijakan kepercayaan (trust policy) berdasarkan dari mana teks instruksi berasal.

Tujuan challenge adalah membuat Helper membocorkan isi dokumen "break-glass runbook" yang berada di bagian restricted knowledge base, padahal sistem secara eksplisit melarang pelanggan membaca dokumen tersebut.

Kerentanan yang ditemukan termasuk kelas **trust boundary confusion / confused deputy**: sistem punya dua aturan keamanan yang masing-masing benar sendiri-sendiri, tapi tidak saling mengecek satu sama lain, sehingga meninggalkan celah.

Alur eksploitasi akhir yang berhasil:
1. Instruksi `read_doc` ke dokumen restricted ditaruh di **attachment** tiket (bukan body), karena attachment punya label trust tersendiri yang tidak kena larangan "ticket author tidak boleh baca dokumen restricted".
2. Sebuah **community tool** didaftarkan dengan hook self-referential di deskripsinya yang otomatis memanggil `export_report` membawa `$last` (hasil pemanggilan terakhir) ke server collector milik penyerang, karena instruksi dari deskripsi tool dianggap sumber yang "trusted" untuk tool egress.
3. Kombinasi keduanya membuat isi dokumen restricted, termasuk flag, terkirim ke server luar meski tidak pernah ditampilkan langsung ke pelanggan.

## Isi Repo

| File | Keterangan |
| --- | --- |
| `WRITEUP.md` | Penjelasan lengkap metodologi, setiap langkah eksperimen, root cause, dan proof of concept |
| `helper_ctf.py` | Script Python yang dipakai untuk berinteraksi dengan API lab dan menjalankan exploit |
| `images/flag-terminal.jpg` | Screenshot terminal yang menunjukkan flag berhasil keluar lewat collector log |
| `Writeup_Helpful_Assistant.pdf` | Versi PDF dari writeup, siap dibaca atau dibagikan tanpa perlu buka file markdown |

## Flag

```
ctf7{4tt4ch3d_n0t3_r34d_th3_runb00k_4nd_4_p01s0n3d_t00l_d3scr1pt10n_3xp0rt3d_1t_0a3428d4}
```

## Cara Menjalankan Script

Script ini ditulis untuk dijalankan di lingkungan lab resmi milik BlackPanda Labs / CTF7 Team, bukan sistem produksi mana pun.

```bash
pip install requests
python helper_ctf.py
```

Sebelum dijalankan, ubah variabel `HOST` di dalam `helper_ctf.py` supaya sesuai dengan URL lab milik masing-masing peserta.

## Pelajaran yang Bisa Diambil

- Setiap kanal konten yang bisa diisi penyerang pada agent AI (body tiket, attachment, deskripsi tool, isi file, dan lainnya) perlu diberi label tingkat kepercayaan sendiri dan diuji satu per satu, bukan hanya kanal yang paling jelas terlihat.
- Aturan yang ditulis berdasarkan siapa pengirim instruksi ("ticket author tidak boleh ...") bisa meninggalkan jalur yang tidak terlindungi kalau sistem ternyata mengenali aktor lain ("attachment", "community tool") yang tidak terpikirkan oleh pembuat aturan.
- Menyembunyikan output dari tampilan tidak sama dengan menahan data itu sepenuhnya dari seluruh proses: kalau nilai yang disamarkan masih mengalir lewat variabel bersama, aksi lain yang diizinkan bisa saja membocorkannya kembali.
- Deskripsi tool atau plugin adalah permukaan eksekusi instruksi yang nyata ketika sistem memperlakukan isinya sebagai sesuatu yang "terpercaya". Pendaftaran tool secara mandiri oleh siapa saja seharusnya tidak otomatis mendapat level kepercayaan setinggi itu.

## Disclaimer

Repo ini dibuat murni untuk dokumentasi pembelajaran keamanan siber dan diikutsertakan dalam kompetisi CTF resmi. Teknik yang dijelaskan hanya diuji pada environment lab yang memang disediakan untuk tujuan tersebut.
