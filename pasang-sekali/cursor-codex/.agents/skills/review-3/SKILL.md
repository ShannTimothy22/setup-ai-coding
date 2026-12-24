---
name: review-3
description: Review perubahan kode 3 putaran (bug, keamanan, test) sebelum merge. Dipakai kalau user ngetik /review-3.
disable-model-invocation: true
argument-hint: [file atau bagian yang mau direview, boleh kosong]
---

Yang direview: file atau bagian yang aku sebut di pesanku. Kalau aku nggak nyebut apa-apa: perubahan yang belum di-commit. Kalau nggak ada, seluruh kode di project ini.

Review 3 putaran. Tiap putaran baca ulang kodenya, satu fokus:

1. Bug: logika salah, edge case, error nggak ditangani
2. Keamanan: input nggak dicek, data rahasia bocor
3. Test: bagian yang belum dites. Tulis test-nya, lalu jalanin.

Tiap temuan: file, baris, kenapa salah, cara benerin. Nggak yakin? Bilang.
Jangan bilang "aman" tanpa bukti. Jangan ubah kode aplikasi sebelum aku setuju.
Terakhir, urutin dari yang paling bahaya.
