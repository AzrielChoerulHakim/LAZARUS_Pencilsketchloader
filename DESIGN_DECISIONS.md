# Keputusan desain Ruang Garis

Referensi diperiksa langsung: pencil-sketch-loader.zip, App.tsx, plot-reveal.tsx, measure.ts, timeline.ts. Mekanisme penting: pengukuran DOM dan stroke berdasarkan geometri asli. Tidak menyalin dashboard, aset, atau code TSX. Implementasi baru tanpa artificial waiting. Design OS: AGENTS, DESIGN, workflow, studi 06, scroll registry, voice, mobile dan typography.

## A / Meja gambar
Pengantar → Perbandingan proses → Tiga studi ruang → Profil → Kredit

Sans humanis tegas, label teknis mono. Aksonometri orisinal dan foto proses. Measured pencil replay + paired scroll reveal. Terpilih: membuat proses ilustrasi menjadi pengalaman utama.

## B / Buku sketsa
Sampul → Sketsa berurutan → Profil

Teks seperti catatan tangan, narasi pendek. Lembaran sketsa monokrom. Linear scroll. Kurang memperlihatkan perubahan ke volume.

## C / Pameran maket
Maket → Detail ruang → Profil

Judul besar, keterangan minimal. Volume visual utama. Zoom spasial. Menghilangkan peran sketsa sebagai konsep.

## D / Dossier profesi
Profil → CV → Karya

Hierarki dokumen padat. Foto profil dan lampiran. Anchor. Tidak ada CV terverifikasi.

## E / Atlas ruang
Indeks → Tipologi → Diagram → Profil

Tipografi indeks dan peta. Diagram berkelompok. Filter tipologi. Terlalu sedikit studi untuk filter.

## F / Jurnal proses
Catatan → Gambar → Kesimpulan

Prosa dan margin notes. Gambar tahap per tahap. Accordion. Membutuhkan catatan autentik yang tidak tersedia.

## G / Papan presentasi
Satu proyek → Potongan → Aksonometri → Profil

Label teknis padat. Papan berskala. Pan horizontal. Berisiko memaksa zoom dan sulit dibaca di ponsel.

Pilih A. Signature: sketsa ulang overlay dari bounding rect dan text range serta gambar pasangan dari geometri yang sama. S11 before-after wipe, interaksi scroll desktop dan range yang dapat mengambil alih. Tidak ada scroll lock atau loading gate. Palet mineral green #DCE6D4, forest #183A34, oxide #A83C1F. Bahasa Indonesia. Semua studi fiktif dan orisinal, foto dengan kredit. Design/release validators dan audit visual manual belum dijalankan.

## Revisi palet (menggantikan palet sebelumnya)
Night Drafting: #20172F aubergine gelap, #5334A1 violet, #F2E9FF lavender terang, #FFAB61 tangerine. Seluruh gambar aksonometri diwarnai ulang mengikuti papan gambar gelap; bukan hanya latar website. Struktur, teks, geometri dan interaksi dipertahankan. Kontras statis: teks utama 14.59:1; teks sekunder 9.18:1; aksen 9.18:1; caption 7.88:1; profil 7.45:1; footer 7.87:1; label ilustrasi 9.96:1. Review rendering masih diperlukan.


## Visual polish — 2026-12-17
Make architectural drawing the dominant evidence; refine drawing sheet and caption proportions.
Retain the established palette, font families, source attribution, content and all existing interaction logic. This is a scoped composition revision, not a catalogue identity change.

### Source delivery — 2026-12-17
Owner explicitly requested direct main source commit on 2026-12-17 after being informed of incomplete predeployment QA; not a release-ready certification. Automatic deployment may follow.

- Scoped core geometry and interaction passed at 320, 390, 1440 and 844x390; mobile reverse, text resize, spacing and reduced-motion checks passed.
- Formal predeployment gate incomplete; no independent visual verification or full release sign-off.
- User explicitly instructed direct main source commit despite disclosed gaps.
- Existing test reported photo false at 640, 768 and 844px.
- Rollback baseline: `36d72ea13433e811b15991c1ae098f6218feb6c0`. Revert the polish commit rather than force-push.
