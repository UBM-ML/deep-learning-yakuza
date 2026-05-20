# Refleksi Tim

> Jawaban dalam Bahasa Indonesia. Maksimal 1 halaman (~500 kata). Yang dinilai adalah **kedalaman pemahaman**, bukan panjang tulisan.

---

## 1. Parameter vs Hyperparameter

Berdasarkan eksperimen yang kalian lakukan, jelaskan dengan **kata-kata kalian sendiri**:
- Apa yang termasuk **parameter** dalam model kalian, dan apa yang termasuk **hyperparameter**?
- Manakah yang berubah saat training berjalan, dan manakah yang ditentukan oleh kalian sebelum training?

**Jawaban:**
Dalam model Deep Learning ini, parameternya adalah bobot (weights) dan bias yang ada pada setiap neuron di hidden layer maupun output layer. Nilai-nilai inilah yang berubah secara dinamis di setiap iterasi backpropagation untuk meminimalkan loss. Sedangkan, hyperparameter adalah variabel yang ada di panel kontrol, seperti `HIDDEN_LAYERS`, `NEURONS_PER_LAYER`, `ACTIVATION`, `OPTIMIZER`, `LEARNING_RATE`, `BATCH_SIZE`, dan `EPOCHS`. Nilai-nilai ini ditentukan sendiri sebelum proses training dimulai dan nilainya tetap (tidak berubah oleh mesin saat training).

---

## 2. Hyperparameter dengan Dampak Terbesar

Dari semua hyperparameter yang kalian eksperimen, mana yang menurut kalian memberikan **dampak paling besar** terhadap akurasi? Mengapa demikian — apa yang kalian amati pada kurva loss/accuracy?

**Jawaban:**
Berdasarkan rangkaian eksperimen yang sudah kami lakukan, `LEARNING_RATE` dan `OPTIMIZER` memberikan dampak yang paling besar dan instan terhadap pergerakan akurasi. Ketika kami menggunakan optimizer bawaan `sgd` dengan `LEARNING_RATE = 0.01` (konfigurasi awal), kurva loss turun sangat lambat dan landai, mirip garis lurus yang condong ke bawah. Namun, begitu kami mengubah optimizer ke `adam` dan mencari learning rate yang pas (misalnya `0.001`), kurva loss langsung terjun curam ke bawah pada beberapa epoch awal, sementara kurva akurasi melonjak drastis. Optimizer dan learning rate bertindak sebagai "penyetir" utama; jika pengaturannya salah, arsitektur model sekeren apa pun tidak akan bisa menemukan pola data dengan optimal.

---

## 3. Learning Rate

Coba set `LEARNING_RATE = 1.0` (atau bahkan lebih besar) dan jalankan sekali. Apa yang terjadi pada kurva loss? Hubungkan jawaban kalian dengan rumus:

$$W_j = W_j - \lambda \frac{\partial F(W_j)}{\partial W_j}$$

**Jawaban:**
Ketika `LEARNING_RATE` ($\lambda$) diatur ke nilai yang sangat besar seperti `1.0`, kurva loss pada grafik akan terlihat berantakan, melonjak ekstrem ke atas, atau bahkan mendatar di angka yang sangat tinggi (stagnan). Sering kali, nilai loss berubah menjadi NaN (Not a Number). Jika dihubungkan dengan rumus di atas, apabila nilai $\lambda$ terlalu besar, nilai pengurang akan menjadi sangat raksasa. Bukannya melangkah turun perlahan mendekati titik minimum fungsi kerugian (global minimum), perubahan bobot ($W_j$) justru melompati titik optimal tersebut secara ekstrem (overshooting). Fenomena ini disebut divergence, di mana bobot model justru makin menjauh dari solusi, membuat fungsi loss meledak (exploding gradient).

---

## 4. Batch Size & Trade-off

Bandingkan eksperimen dengan **batch size kecil** (misal 16) vs **batch size besar** (misal 256). Apa yang kalian amati dari sisi:
- Waktu training?
- Stabilitas kurva loss?
- Akurasi akhir?

Apakah pengamatan ini sesuai dengan teori di slide kuliah?

**Jawaban:**
- **Waktu Training:** Batch size kecil (16) terasa lebih lambat per epoch-nya karena komputer harus melakukan komputasi backpropagation jauh lebih sering untuk menghabiskan seluruh dataset. Sebaliknya, batch size besar (256) selesai jauh lebih cepat karena memanfaatkan paralelisasi GPU secara maksimal.
- **Stabilitas Kurva Loss:** Pada batch size 16, kurva loss terlihat sangat "berisik" (noisy) dan fluktuatif (naik-turun tajam), karena estimasi gradien diambil dari sampel yang sedikit (banyak variasi). Pada batch size 256, kurva terlihat sangat mulus (smooth).
- **Akurasi Akhir:** Batch size kecil seringkali memberikan akurasi akhir atau kemampuan generalisasi yang sedikit lebih baik (atau lebih cepat konvergen ke akurasi tinggi) karena sifat noisy-nya membantu model keluar dari jebakan local minima.
- **Kesesuaian Teori:** Pengamatan ini sangat sesuai dengan teori di slide kuliah, ada trade-off nyata antara kecepatan komputasi (hardware efficiency) dan kualitas estimasi arah gradien.

---

## 5. Feed Forward & Back Propagation

Pada saat kalian menekan `model.fit(...)`, sebenarnya proses feed forward dan back propagation berjalan **ribuan kali**. Hitung kira-kira berapa kali back propagation terjadi pada salah satu eksperimen kalian.

> Petunjuk: `(jumlah_sample_training / batch_size) × epochs`

Jelaskan apa yang terjadi pada **bobot** dan **bias** model kalian di antara iterasi pertama dan terakhir.

**Jawaban:**
Coba kita hitung menggunakan data awal. Dataset Fashion-MNIST memiliki 60.000 sampel training. Karena ada `validation_split=0.1`, maka data yang benar-benar dipakai untuk training adalah 90% dari 60.000 = 54.000 sampel.

Jika kita ambil contoh eksperimen dengan `BATCH_SIZE = 32` dan `EPOCHS = 10`:

$$\text{Iterasi per Epoch} = \frac{54.000}{32} = 1687.5 \approx 1688 \text{ kali}$$

$$\text{Total Backpropagation} = 1688 \times 10 = \mathbf{16.880 \text{ kali}}$$

Pada iterasi pertama, bobot dan bias model masih berupa nilai acak (random initialization), sehingga model menebak gambar pakaian secara asal (akurasi di kisaran 10%). Di antara iterasi ke-1 hingga ke-16.880, feed-forward menghitung eror, dan backpropagation mengirimkan sinyal eror tersebut mundur ke belakang untuk memotong atau menambah nilai bobot dan bias menggunakan algoritma optimasi. Pada iterasi terakhir, nilai bobot dan bias telah "matang" dan terpolarisasi membentuk filter numerik yang mampu mengenali pola tajam (seperti lengan kaos, sol sepatu, atau ritsleting gaun).

---

## 6. Kapan Deep Learning Tepat Digunakan?

Berdasarkan pengalaman kalian dengan Fashion-MNIST, menurut kalian apakah masalah ini *benar-benar* membutuhkan deep learning, atau bisa diselesaikan dengan machine learning klasik (misal Logistic Regression atau Random Forest)? Beri argumen.

**Jawaban:**
Meskipun Fashion-MNIST adalah dataset gambar, karakteristik gambarnya tergolong sangat sederhana (28x28 piksel, grayscale, objek terpusat, tanpa latar belakang kompleks). Secara teknis, masalah ini bisa diselesaikan dengan baik oleh Machine Learning klasik seperti SVM atau Random Forest untuk mencapai akurasi sekitar 85-88%. Namun, penggunaan model Deep Learning menjadi lebih tepat dan superior karena sifatnya yang melakukan automated feature extraction. Pada ML klasik, kita harus memikirkan cara mengekstrak tepi atau bentuk secara manual (hand-crafted features). Deep learning memotong proses itu, langsung menerima piksel mentah, dan mampu menembus akurasi >89% dengan tuning yang tepat tanpa pusing memikirkan rekayasa fitur.

---

## 7. Refleksi Tim

- Tantangan apa yang paling sulit?
- Apa pelajaran terpenting yang kalian dapat dari aktivitas ini?
- Jika diberi waktu lebih, apa yang ingin kalian coba lagi?

**Jawaban:**
- **Tantangan Paling Sulit:** Menemukan kombinasi yang pas antar-hyperparameter. Sering kali saat kami menaikkan jumlah neuron agar model lebih pintar, model justru langsung terkena overfitting parah (gap akurasi train dan val sangat jauh).
- **Pelajaran Terpenting:** Kami menyadari bahwa deep learning bukan sekadar memasukkan layer sebanyak-banyaknya. Model yang lebih kompleks (banyak layer/neuron) justru bisa merusak performa jika tidak diimbangi dengan learning rate dan regularisasi (dropout) yang pas. Intuisi melihat grafik loss jauh lebih penting daripada sekadar menebak angka angka secara acak.
- **Jika Diberi Waktu Lebih:** Kami ingin mencoba menerapkan Learning Rate Scheduler (mengurangi learning rate secara otomatis saat loss mulai mendatar) serta mencoba arsitektur CNN (Convolutional Neural Network) karena MLP murni yang di-flatten terbukti membuang informasi spasial (kedekatan antar piksel) dari gambar pakaian tersebut.