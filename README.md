# ChessHelperEngine — Release & Version Manifest

Repository ini menyimpan manifest versi resmi (`version.json`) untuk auto-update checker ekstensi **ChessHelper**.

## Cara Update Versi Baru
1. Upload file ZIP ekstensi terbaru ke tab **Releases** repository ini.
2. Edit `version.json`:
   - Naikkan `"latestVersion"` (misal dari `"2.2.0"` ke `"2.3.0"`).
   - Isi `"changelog"` singkat perubahan versi baru.
   - Pastikan `"downloadUrl"` mengarah ke link Releases atau link download kamu.
3. Semua ekstensi ChessHelper lama akan otomatis mendeteksi versi baru dan menampilkan banner **Update Tersedia + tombol Download**.
