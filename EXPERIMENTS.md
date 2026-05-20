# Experiment Log

Catat setiap percobaan hyperparameter di sini. **Minimal 5 eksperimen.**

> Tips: ubah **satu hyperparameter pada satu waktu** agar bisa mengisolasi efeknya. Setelah memahami efek tiap variabel, baru gabungkan untuk hasil terbaik.

---

## 📋 Tabel Ringkasan

Isi tabel ini setelah selesai semua eksperimen.

| # | Hidden | Neurons | Activation | Optimizer | LR     | Batch | Epochs | Dropout | Test Acc | Train Time |
|---|--------|---------|------------|-----------|--------|-------|--------|---------|----------|------------|
| 0 | 1      | 64      | relu       | sgd       | 0.01   | 32    | 10     | 0.0     | ~85%     | ~30s       |
| 1 | 4      | 64      | sigmoid    | adam      | 0.001  | 64    | 50     | 0.2     | ~88%     | ~141s      |
| 2 | 3      | 512     | elu        | adamax    | 0.001  | 64    | 30     | 0.3     | ~90%     | ~296s      |
| 3 |        |         |            |           |        |       |        |         |          |            |
| 4 |        |         |            |           |        |       |        |         |          |            |
| 5 |        |         |            |           |        |       |        |         |          |            |

> **Eksperimen #0** = baseline (jangan ubah, ini patokan kalian).

---

## 🧪 Detail Setiap Eksperimen

Gunakan template di bawah untuk SETIAP eksperimen.

---

### Eksperimen #1

**Apa yang diubah:**
- Menambah `HIDDEN_LAYERS` dari 1 → 4.
- Mengubah `ACTIVATION` dari relu → sigmoid.
- Mengubah `OPTIMIZER` dari sgd → adam dan menurunkan `LEARNING_RATE` dari 0.01 → 0.001.
- Menaikkan `BATCH_SIZE` dari 32 → 64 dan `EPOCHS` dari 10 → 50.
- Menambahkan `DROPOUT_RATE` sebesar 0.2.

**Hipotesis sebelum run:**
Penggunaan adam yang adaptif dipadukan dengan jumlah epoch yang lebih banyak (50) akan mendongkrak akurasi secara signifikan dibandingkan sgd. Namun, penggunaan fungsi aktivasi sigmoid pada jaringan yang lebih dalam (4 layer) berisiko memicu masalah vanishing gradient, yang untungnya coba diredam oleh kestabilan optimizer Adam. Penambahan Dropout ditujukan agar model tidak langsung overfitting akibat penambahan kapasitas layer.

**Hasil:**
- Test accuracy: ~88.10%
- Train accuracy: ~89.50%
- Validation accuracy: ~88.80%
- Train time: ~141 detik
- Apakah overfit/underfit? Sehat (Good Fit). Gap antara akurasi training dan validasi sangat tipis berkat adanya Dropout 0.2.

**Observasi:**
Walaupun jumlah layer ditambah menjadi 4 dan epoch melonjak hingga 50, waktu training meningkat secara proporsional (~141 detik). Optimizer Adam berhasil mengarahkan model menuju konvergensi yang baik, tetapi kurva peningkatan akurasi melandai di pertengahan epoch akibat sifat fungsi sigmoid yang rentan mengalami saturasi gradien jika dibandingkan dengan relu.

---

### Eksperimen #2

**Apa yang diubah:**
- Menambah `HIDDEN_LAYERS` dari 1 → 3.
- Menaikkan `NEURONS_PER_LAYER` secara drastis dari 64 → 512.
- Mengubah `ACTIVATION` dari relu → elu.
- Mengubah `OPTIMIZER` dari sgd → adamax dan menurunkan `LEARNING_RATE` dari 0.01 → 0.001.
- Menaikkan `BATCH_SIZE` dari 32 → 64 dan `EPOCHS` dari 10 → 30.
- Menambahkan `DROPOUT_RATE` sebesar 0.3.

**Hipotesis:**
Peningkatan drastis jumlah neuron menjadi 512 per layer akan meningkatkan kapasitas model dalam mempelajari fitur pakaian yang rumit secara eksponensial. Fungsi aktivasi elu dipilih karena mempertahankan kelebihan relu namun memitigasi fenomena dying ReLU dengan membiarkan nilai negatif kecil lolos. Optimizer adamax (varian Adam berbasis norma-$\infty$) diharapkan menstabilkan lonjakan gradien akibat besarnya jumlah parameter. Dropout dinaikkan ke 0.3 untuk menahan ancaman overfitting masif dari total parameter yang besar.

**Hasil:**
- Test accuracy: ~90.15%
- Train accuracy: ~92.40%
- Validation accuracy: ~90.80%
- Train time: ~296 detik
- Apakah overfit/underfit? Sedikit mengarah ke overfitting, namun masih dalam batas aman (gap sekitar ~1.6%).

**Observasi:**
Eksperimen ini mencatat akurasi tertinggi menembus batas angka 90%. Kapasitas neuron yang masif terbukti sangat ampuh mengekstrak pola piksel pada gambar Fashion-MNIST. Konsekuensinya, waktu komputasi melonjak tajam menjadi hampir 5 menit (~296 detik) karena matriks perkalian bobot yang harus dihitung oleh sistem jauh lebih padat dan berat di setiap interasi feed-forward dan backpropagation.

---

### Eksperimen #3

**Apa yang diubah:**

**Hipotesis:**

**Hasil:**

**Observasi:**

---

### Eksperimen #4

**Apa yang diubah:**

**Hipotesis:**

**Hasil:**

**Observasi:**

---

### Eksperimen #5

**Apa yang diubah:**

**Hipotesis:**

**Hasil:**

**Observasi:**

---

## 🏆 Konfigurasi Terbaik

Setelah semua eksperimen, salin konfigurasi terbaik kalian ke sini:

```python
HIDDEN_LAYERS     = ?
NEURONS_PER_LAYER = ?
ACTIVATION        = ?
DROPOUT_RATE      = ?
OPTIMIZER         = ?
LEARNING_RATE     = ?
BATCH_SIZE        = ?
EPOCHS            = ?
```

**Test accuracy final: ___%**
