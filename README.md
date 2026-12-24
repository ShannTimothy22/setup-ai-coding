# 4 prompt buat nyuruh AI ngoding

Rangkuman seri **Setup AI coding** dari [@shannlabs](https://www.instagram.com/shannlabs/).
Empat prompt, diurutin sesuai kapan kamu makainya dalam satu tugas ngoding.

Tinggal copy, paste ke AI coding kamu (Claude Code, Cursor, Codex, atau yang lain), lalu tulis permintaanmu.

| Kapan | Prompt | Idenya dari |
|---|---|---|
| Sebelum ngoding | [1. Suruh AI nanya dulu](#1-sebelum-ngoding-suruh-ai-nanya-dulu) | Matt Pocock, `skills` |
| Selama ngoding | [2. Suruh AI males](#2-selama-ngoding-suruh-ai-males) | Lauren Tan, `pstack` |
| Sebelum merge | [3. Review 3 putaran](#3-sebelum-merge-review-3-putaran) | Garry Tan, `gstack` |
| Selalu nyala | [4. Satu file aturan](#4-selalu-nyala-satu-file-aturan) | catatan Andrej Karpathy |

> **Catatan jujur.** Tiga prompt pertama itu versi pendekku dari ide mereka, bukan tool aslinya.
> Tool aslinya jauh lebih lengkap, link-nya ada di tiap bagian.
> Prompt kayak gini ngurangin kesalahan AI, bukan jaminan. Kodenya tetap kamu yang baca.

## 1. Sebelum ngoding: suruh AI nanya dulu

Paste di awal chat, lalu tulis permintaanmu.

```text
Sebelum ngoding, interogasi aku dulu sampai kita sepaham:
1. Tanya per ronde. Tiap pertanyaan dikasih nomor dan saran jawabanmu, disusun supaya aku cukup jawab "iya" kalau setuju.
2. Yang bisa kamu cari sendiri di kodeku, cari. Jangan tanyain ke aku.
3. Tanya keputusan yang cuma aku yang tahu: maunya apa, batasannya, mana yang boleh ditunda.
4. Jangan nulis atau ngubah kode sebelum aku bilang "sepaham". Kalau pertanyaan udah habis, kasih ringkasan, lalu minta konfirmasi.
```

Idenya dari fitur `grill-me` di [mattpocock/skills](https://github.com/mattpocock/skills).

## 2. Selama ngoding: suruh AI males

Paste di awal chat, lalu tulis permintaanmu.

```text
Ikutin 3 aturan ini tiap ngoding:
1. Males: cari perubahan paling kecil yang nyelesaiin masalah. Lebih milih ngehapus kode daripada nambah. Jangan bikin file, abstraksi, atau fitur yang nggak aku minta.
2. Jangan nulis komentar yang cuma nyeritain ulang isi kode. Komentar cuma buat "kenapa".
3. Jangan bilang beres cuma karena ke-compile. Jalanin fiturnya, tunjukin perintah dan hasilnya. Nggak bisa jalanin? Bilang, kasih cara ngetesnya.
Di akhir, sebutin jumlah baris yang ditambah dan dihapus.
```

Idenya dari `pstack` punya Lauren Tan, ada di [cursor/plugins](https://github.com/cursor/plugins).

## 3. Sebelum merge: review 3 putaran

Paste setelah kodenya jadi, sebelum kamu merge.

```text
Review perubahan kodeku 3 putaran. Tiap putaran baca ulang kodenya, satu fokus:
1. Bug: logika salah, edge case, error nggak ditangani
2. Keamanan: input nggak dicek, data rahasia bocor
3. Test: bagian yang belum dites. Tulis test-nya, lalu jalanin.
Tiap temuan: file, baris, kenapa salah, cara benerin. Nggak yakin? Bilang.
Jangan bilang "aman" tanpa bukti. Jangan ubah kode aplikasi sebelum aku setuju.
Terakhir, urutin dari yang paling bahaya.
```

Idenya dari [garrytan/gstack](https://github.com/garrytan/gstack).

## 4. Selalu nyala: satu file aturan

Yang ini bukan prompt, tapi satu file aturan yang dibaca AI tiap mulai kerja di project kamu.

File-nya: [CLAUDE.md di multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md)

Cara pakai:
1. Buka link-nya, copy semua isinya.
2. Simpan sebagai `CLAUDE.md` di folder project kamu (Claude Code). Pakai Cursor atau AI lain? Paste ke file aturan project-mu.
3. Udah punya file aturan? Tempel di bawahnya, jangan ditimpa.

Isinya 4 aturan: sebutin asumsi dulu, tulis seminimal mungkin, sentuh cuma baris yang perlu, test dulu baru benerin.

File itu dibuat orang lain dari [catatan Andrej Karpathy](https://x.com/karpathy/status/2015883857489522876) (27 Januari 2026), bukan dia yang nulis.
Kata Karpathy sendiri, instruksi kayak gini belum ngilangin semua kesalahan AI.

## Episode-nya

Tiap prompt dibahas di satu reel di [@shannlabs](https://www.instagram.com/shannlabs/): gstack, pstack, skills, dan file aturan Karpathy.

Bebas dipakai dan diubah.
