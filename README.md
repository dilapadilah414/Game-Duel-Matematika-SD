# Duel Matematika SD

Game edukasi matematika interaktif berbasis web (single-file HTML) untuk melatih kecepatan dan ketepatan berhitung siswa SD melalui duel dua pemain di papan 10 kotak.

## Fitur Utama
- **Pengaturan Awal Pemain**: Input nama dan pilih jenis kelamin (avatar laki-laki/perempuan) untuk kedua pemain.
- **Filter Jenis Pertanyaan**: Pilih **Penjumlahan**, **Pengurangan**, **Perkalian**, **Pembagian**, atau **Campuran**.
- **Penentuan Giliran (Suit)**: Batu-Gunting-Kertas di awal untuk menentukan siapa yang melangkah pertama.
- **Mekanisme Papan 10 Kotak & Face-Off**:
  - Pemain kiri bergerak ke kanan, pemain kanan bergerak ke kiri.
  - Jawaban benar maju 1 langkah; jawaban salah diam di start atau mundur 1 langkah.
  - Saat saling berhadapan, jawaban benar mendorong lawan mundur (dan sebaliknya).
- **Timer 30 Detik**: Batas waktu berpikir per soal; habis waktu dihitung salah.
- **Audio & Backsound**: Efek suara dan musik latar ceria (berbasis Tone.js) dengan tombol mute/unmute.
- **Responsif Mobile Landscape**: Panduan orientasi layar agar nyaman dimainkan di HP.

## Cara Menjalankan
1. Unduh atau *clone* repositori ini.
2. Buka file `duel_matematika.html` langsung di browser (Chrome, Edge, Firefox, atau Safari).
3. Tidak memerlukan instalasi *dependency* tambahan.

## Teknologi
- HTML5, CSS3, JavaScript (Vanilla)
- Tone.js (untuk *backsound* dan efek suara)

## Lisensi
Gunakan atau modifikasi bebas untuk keperluan pembelajaran dan proyek edukasi.
