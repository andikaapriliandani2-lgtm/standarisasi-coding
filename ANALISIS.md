# Analisis Kasus: Tim dengan 15 Developer

## 1. Identifikasi Masalah
Berdasarkan skenario:
- 15 developer melakukan commit langsung ke branch `main`
- Tidak terdapat pipeline CI/CD
- Test coverage hanya 25%
- Bug production muncul setiap minggu

### Masalah Utama
| No | Masalah | Dampak |
| :--- | :--- | :--- |
| 1 | Tidak ada branch strategy | Konflik merge tinggi dan cabang `main` sering rusak |
| 2 | Tidak ada code review | Kode berkualitas rendah lolos masuk ke basis kode |
| 3 | Tidak ada CI/CD | Bug tidak terdeteksi secara otomatis sebelum production |
| 4 | Test coverage rendah (25%) | Regresi fitur lama tidak terdeteksi |
| 5 | Tidak ada quality gate | Tidak ada standar minimum kualitas kode |

### Akar Masalah
**Kurangnya standarisasi proses integrasi kode** sehingga seluruh developer bekerja tanpa kontrak kolaborasi yang jelas mengenai cara menggabungkan perubahan ke cabang utama.

## 2. Standar yang Harus Diterapkan Pertama
1. **Prioritas 1 (Minggu 1–2): Branch Protection + Code Review**
   - *Alasan:* Menghentikan kerusakan langsung pada cabang `main` (*stop the bleeding*).
   - *Aksi:* Mengaktifkan *branch protection* pada `main` dan mewajibkan minimal 1 *reviewer* pada setiap Pull Request.
2. **Prioritas 2 (Minggu 3–4): Pipeline CI Sederhana**
   - *Alasan:* Deteksi dini kegagalan *build*, *lint*, dan *unit test*.
   - *Aksi:* Menjalankan GitHub Actions otomatis untuk pengecekan *linting* dan pengujian pada setiap PR.
3. **Prioritas 3 (Minggu 5–8): Peningkatan Coverage Bertahap**
   - *Alasan:* Kenaikan langsung dari 25% ke 80% tidak realistis dalam waktu singkat.
   - *Aksi:* Menetapkan target kenaikan coverage +10% setiap 2 minggu serta mewajibkan unit test untuk fitur baru.
4. **Prioritas 4 (Minggu 9–12): Quality Gate + Continuous Delivery (CD)**
   - *Alasan:* Otomasi penuh setelah disiplin tim terbentuk.
   - *Aksi:* Menegakkan ambang batas (*threshold*) coverage di CI dan otomatisasi *deploy* ke lingkungan *staging*.

## 3. Roadmap Perbaikan 3 Bulan
- **Bulan 1 (Fondasi):** Aktivasi *branch protection* di `main`, penerapan *Conventional Commits*, wajib PR + 1 *reviewer*, dan setup CI dasar (*lint* + *test*).
- **Bulan 2 (Peningkatan):** Menaikkan *coverage* hingga 50%, mewajibkan unit test pada fitur baru, integrasi pelaporan coverage, serta *refactoring* 5 modul paling kritis.
- **Bulan 3 (Otomasi Penuh):** Menaikkan *coverage* hingga >= 70%, aktivasi *quality gate* di CI, otomatisasi CD ke *staging*, dan evaluasi metrik *bug production*.

## 4. Metrik Keberhasilan
| Metrik | Baseline | Target 3 Bulan |
| :--- | :--- | :--- |
| Test coverage | 25% | >= 70% |
| Bug production / minggu | ~5 | < 1 |
| Waktu merge PR | Tidak terukur | < 1 hari |
| Broken `main` / bulan | Sering | 0 |
| Waktu code review | Tidak terukur | < 4 jam |
