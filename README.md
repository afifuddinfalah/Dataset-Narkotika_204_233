[README.md](https://github.com/user-attachments/files/34458191/README.md)
<div align="center">

# ⚖️ Dataset-Narkotika_204_233

### Korpus 55 Putusan Pidana Khusus Narkotika & Psikotropika — Pengadilan Negeri Mojokerto

*Dataset dokumen hukum untuk eksperimen Temu Kembali Informasi (crawling, preprocessing, indexing, dan pencarian teks)*

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Putusan](https://img.shields.io/badge/Putusan-55%20PDF-2ea44f)
![Pengadilan](https://img.shields.io/badge/Pengadilan-PN%20Mojokerto-orange)
![Klasifikasi](https://img.shields.io/badge/Klasifikasi-Narkotika%20%26%20Psikotropika-red)
![Mata Kuliah](https://img.shields.io/badge/Mata%20Kuliah-Temu%20Kembali%20Informasi-8957e5)

**Universitas Muhammadiyah Malang · Fakultas Teknik · Informatika · UTS Semester Ganjil 2026/2027**

</div>

---

## 📖 Daftar Isi

1. [Tentang Dataset](#-tentang-dataset)
2. [Tim Penyusun](#-tim-penyusun)
3. [Isi Repository](#-isi-repository)
4. [Sekilas Angka](#-sekilas-angka)
5. [Skema `Overview.xlsx`](#-skema-overviewxlsx)
6. [Bagaimana Dataset Ini Dibuat](#-bagaimana-dataset-ini-dibuat)
7. [Cara Menjalankan Source Code (50 Putusan Hasil Crawler)](#-cara-menjalankan-source-code-50-putusan-hasil-crawler)
8. [Cara Mengunduh 5 Putusan Secara Manual](#-cara-mengunduh-5-putusan-secara-manual)
9. [Cara Memakai Dataset](#-cara-memakai-dataset)
10. [Keterbatasan & Catatan Kualitas Data](#-keterbatasan--catatan-kualitas-data)
11. [Etika, Lisensi, dan robots.txt](#-etika-lisensi-dan-robotstxt)
12. [Troubleshooting](#-troubleshooting)
13. [Daftar Lengkap 55 Putusan](#-daftar-lengkap-55-putusan)

---

## 🎯 Tentang Dataset

Putusan pengadilan adalah dokumen hukum yang **terbuka untuk publik**, panjang, terstruktur setengah-baku (identitas → dakwaan → pertimbangan → **amar putusan**), dan penuh istilah khas hukum. Karakter itu membuatnya cocok menjadi **korpus uji untuk sistem Temu Kembali Informasi (TKI)**: mulai dari akuisisi dokumen, ekstraksi teks dari PDF, *preprocessing*, pembobotan (TF‑IDF/BM25), sampai evaluasi pencarian.

Repository ini berisi **55 dokumen putusan PDF** dari **PN Mojokerto** pada klasifikasi **Pidana Khusus → Narkotika dan Psikotropika**, ditambah berkas ringkasan `Overview.xlsx` dan *source code* crawler yang dipakai untuk mengumpulkannya.

| Jalur akuisisi | Jumlah | Cara |
|---|:---:|---|
| 🤖 **Crawler** (`Crawler_Putusan_PN_Mojokerto_204_233.ipynb`) | **50** | Dikumpulkan otomatis dari Direktori Putusan Mahkamah Agung RI |
| ✋ **Unduh manual** | **5** | Diunduh langsung lewat peramban dari situs Mahkamah Agung |
| **Total** | **55** | |

> Semua dokumen berasal dari [Direktori Putusan Mahkamah Agung RI](https://putusan3.mahkamahagung.go.id/direktori.html). Dataset ini disusun untuk keperluan **akademik** (tugas mata kuliah).

---

## 👥 Tim Penyusun

| Anggota | NIM | 3 digit akhir |
|---|---|:---:|
| Muhamad Alfian Bayu Prayugo | 202310370311204 | `204` |
| Afifuddin Fajrul Falah | 202310370311233 | `233` |

**Dosen pengampu:** Galih W. W · **Kelas:** 7 / A, D · **Mata kuliah:** Temu Kembali Informasi

---

## 🗂️ Isi Repository

```text
Dataset-Narkotika_204_233/
├── README.md                                   ← dokumen ini
├── Dataset/
│   └── Narkotika.zip                           ← 55 PDF putusan
│       ├── crawler_50/                         ←   50 PDF hasil crawler (bernomor 1_ ... 50_)
│       └── manual_5/                           ←   5 PDF hasil unduh manual (putusan_...)
├── Overview/
        └── Overview.xlsx                           ← ringkasan 55 putusan (5 kolom)

```

**Pola penamaan berkas PDF**

| Jalur | Pola | Contoh |
|---|---|---|
| Crawler | `{urutan}_{nomor}_Pid.Sus_{tahun}_PN Mjk.pdf` (tanda `/` pada nomor perkara diganti `_`) | `1_70_Pid.Sus_2020_PN Mjk.pdf` |
| Manual | `putusan_{nomor}_pid.sus_{tahun}_pn_mjk_{yyyymmddhhmmss}.pdf` (nama bawaan situs) | `putusan_434_pid.sus_2023_pn_mjk_20261023162853.pdf` |

> ⚠️ **Tahun pada nama berkas adalah tahun nomor perkara** (tahun registrasi), bukan tahun putusan dibacakan. Putusan bernomor `476/Pid.Sus/2023/PN Mjk`, misalnya, diputus pada tahun 2024.

---

## 📊 Sekilas Angka

| Metrik | Nilai |
|---|---|
| Jumlah dokumen PDF | **55** (50 crawler + 5 manual) |
| Total halaman | **±1.110** halaman (rata‑rata ±20, terpendek 2, terpanjang 45) |
| Total teks | **±3,4 juta karakter** — semua PDF memuat lapisan teks (tidak ada PDF hasil pindai) |
| Ukuran berkas | **±8,7 MB** (±161 KB per dokumen; `Narkotika.zip` ±7,8 MB) |
| Lembaga peradilan | PN Mojokerto, tingkat **Pertama** |
| Klasifikasi | Pidana Khusus → Narkotika dan Psikotropika |

### Sebaran tahun perkara (berdasarkan nomor perkara)

| Tahun | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2026 | **Total** |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| Crawler | 13 | 15 | 10 | 8 | 2 | – | – | 2 | **50** |
| Manual | – | – | – | – | – | 1 | 4 | – | **5** |
| **Total** | 13 | 15 | 10 | 8 | 2 | 1 | 4 | 2 | **55** |

```text
2018 ████████████▌      13
2019 ██████████████▌    15
2020 █████████▌         10
2021 ███████▌            8
2022 ██                  2
2023 █                   1
2024 ████                4
2026 ██                  2
```

### Sepintas isi korpus *(hasil ekstraksi regex awal pada `Overview.xlsx`, belum divalidasi manual)*

- 🧪 Kata **sabu/shabu** muncul pada barang bukti **50 dari 55** putusan; narkotika golongan lain jauh lebih jarang.
- ⛓️ Dari 52 putusan yang lama pidana penjaranya berhasil dibaca, sekitar **tiga perempat berada pada kisaran 4–7 tahun** (median ±5 tahun, terlama yang terbaca 14 tahun).
- 💰 Denda yang terbaca paling sering **Rp800.000.000** dan **Rp1.000.000.000** (subsider pidana kurungan beberapa bulan).
- 🔍 Frasa dakwaan yang sering muncul: *menjual, menjadi perantara dalam jual beli, menguasai, menyimpan, membeli, penyalahguna, permufakatan jahat*.

---

## 🧾 Skema `Overview.xlsx`

Satu baris = satu putusan (**55 baris**, 1 *sheet*: `Sheet1`).

| Kolom | Isi | Sumber ekstraksi |
|---|---|---|
| `No` | Nomor urut 1–55 | Urutan koleksi |
| `No Putusan` | Nomor perkara, mis. `70/Pid.Sus/2020/PN Mjk` | Metadata halaman putusan |
| `Lembaga Peradilan` | `PN MOJOKERTO` (baris 51–55 ditulis `PN Mojokerto`) | Metadata halaman putusan |
| `Barang Bukti` | Daftar barang bukti yang ditetapkan majelis | Teks amar → frasa *"barang bukti berupa …"* |
| `Amar Putusan` | Bunyi amar (pernyataan bersalah, pidana, denda, status barang bukti, biaya perkara) | Teks setelah kata *MENGADILI* |

**Contoh isi satu baris** *(nama terdakwa dihilangkan pada contoh ini)*:

| Kolom | Nilai |
|---|---|
| `No Putusan` | `331/Pid.Sus/2022/PN Mjk` |
| `Lembaga Peradilan` | `PN MOJOKERTO` |
| `Barang Bukti` | `1 (satu) plastik klip berisi sabu dengan berat netto 0,247 gram; 1 (satu) pipet kaca berisi sabu …; Dirampas untuk dimusnahkan …` |
| `Amar Putusan` | `Menyatakan terdakwa [nama] terbukti secara sah dan meyakinkan bersalah melakukan tindak pidana ?tanpa hak menguasai Narkotika Golongan I bukan tanaman … Menjatuhkan pidana … penjara selama 4 (empat) tahun dan denda sebesar Rp.800.000.000 … Membebankan terdakwa untuk membayar biaya perkara sebesar Rp5.000 …` |

---

## 🧭 Bagaimana Dataset Ini Dibuat

```mermaid
flowchart LR
    A[(Direktori Putusan<br/>Mahkamah Agung RI)] --> B["Cell A · Crawler<br/>daftar → halaman detail"]
    B -->|"hanya putusan yang<br/>PUNYA link PDF"| C[("hasil_crawler.csv<br/>+ state_crawler.json")]
    C --> D["Cell B · Unduh PDF<br/>PDF → teks (PyMuPDF)"]
    D --> E["pdf/ + txt/<br/>50 putusan"]
    A -. "unduh manual<br/>lewat peramban" .-> F["5 PDF manual"]
    E --> G[["Overview.xlsx<br/>55 baris"]]
    F --> G
```

### Kriteria pemilihan putusan
1. Lembaga peradilan **PN Mojokerto**, **tingkat proses Pertama**.
2. Klasifikasi **Pidana Khusus → Narkotika dan Psikotropika**.
3. Halaman putusan **menyediakan berkas PDF**. Mahkamah Agung tidak mengunggah PDF untuk semua putusan; tombol *Download PDF* pada banyak putusan hanya bertanda “—”.
4. Tahun perkara dibaca dari nomor perkara pada halaman daftar; crawler memeriksa rentang 2000–2026, tetapi putusan ber‑PDF yang ditemukan baru berasal dari tahun 2018 dan sesudahnya.

### Mengapa sebaran tahunnya seperti itu?
Selama crawling, crawler mencatat **288 putusan PN Mojokerto tanpa PDF** di samping **50 putusan yang ber‑PDF**; artinya hanya **±15% dari ±338 putusan yang diperiksa** menyediakan PDF. Karena PDF hanya tersedia untuk sebagian kecil putusan, **50 putusan ber‑PDF baru terkumpul setelah menelusuri halaman daftar jauh ke belakang**, sehingga mayoritas dataset crawler berasal dari tahun 2018–2022. Lima putusan terbaru (2023–2024) ditambahkan lewat unduhan manual.

---

## 🤖 Cara Menjalankan Source Code (50 Putusan Hasil Crawler)

Notebook: [`Source Code/Crawler_Putusan_PN_Mojokerto_204_233.ipynb`](Source%20Code/Crawler_Putusan_PN_Mojokerto_204_233.ipynb)

### 1. Prasyarat

| Kebutuhan | Keterangan |
|---|---|
| Python | 3.10+ (dikembangkan & dijalankan di **Python 3.12.0**) |
| Lingkungan | VS Code + ekstensi Jupyter, atau Jupyter Notebook/Lab, di komputer **lokal** |
| Koneksi | Stabil. **Disarankan** punya cadangan hotspot HP (jaringan berbeda) bila IP dibatasi server |
| Paket | `curl_cffi`, `pymupdf`, `beautifulsoup4`, `lxml`, `pandas`, `openpyxl` |

> ℹ️ Situs Mahkamah Agung dilindungi **Cloudflare**. Pustaka `requests` biasa ditolak, karena itu crawler memakai **`curl_cffi`** yang meniru sidik jari TLS peramban Chrome. Notebook ini **belum diuji di Google Colab**; alamat IP pusat data seperti Colab lebih sering diblokir.

### 2. Struktur notebook (4 cell, jalankan berurutan)

| Cell | Fungsi | Mengirim request ke situs? |
|:--:|---|:--:|
| **0** | `%pip install` semua paket (**restart kernel** setelah selesai) | Tidak |
| **1** | *Setup*: konstanta `BASE`, `PN_SLUG`, `KAT_FOUND`, `OUT`, dan folder `pdf/` `txt/` | Tidak |
| **A** | **Crawler** — menelusuri halaman daftar PN Mojokerto, membuka halaman detail tiap putusan, mencatat metadata + **link PDF**, menyimpan hanya putusan yang punya PDF | **Ya** |
| **B** | **Pengunduh** — mengunduh PDF dari link yang dicatat Cell A, mengubah PDF menjadi TXT, menulis `Overview_berpdf.xlsx` | **Ya** |

Pemisahan Cell A dan Cell B disengaja: pencarian dan pengunduhan tidak menumpuk dalam satu proses sehingga lebih kecil kemungkinan terkena pembatasan server, dan keduanya bisa dilanjutkan secara terpisah.

### 3. Langkah demi langkah

1. **Clone repository** lalu buka notebook.
   ```bash
   git clone https://github.com/<username>/Dataset-Narkotika_204_233.git
   cd "Dataset-Narkotika_204_233/Source Code"
   ```
2. Jalankan **Cell 0**, tunggu instalasi selesai, lalu klik **Restart** kernel.
3. Jalankan **Cell 1**. Folder `UTS_TKI_Narkotika_Mojokerto/` (berisi `pdf/` dan `txt/`) dibuat di samping notebook.
4. Pastikan situs bisa dibuka normal di peramban biasa pada jaringan yang sama, lalu jalankan **Cell A**.
   - Satu sesi berhenti sendiri setelah **100 request** (`MAX_REQ`) atau begitu server membalas `HTTP 429/403`.
   - Saat berhenti dengan pesan `BERHENTI: ...`, **istirahatlah 30 menit – 2 jam** (atau ganti hotspot HP), lalu jalankan **Cell A yang sama** lagi. Progres dibaca dari `hasil_crawler.csv` dan `state_crawler.json`, sehingga tidak mengulang dari nol.
   - Ulangi sampai muncul `Total ber-PDF: 50/50`.
5. Jalankan **Cell B**. Ia mengunduh PDF yang belum ada, membuat TXT dari isi PDF, lalu menulis `Overview_berpdf.xlsx`. Bila terhenti oleh pembatasan server, ulangi dengan cara yang sama.
6. Hasil akhir berada di `UTS_TKI_Narkotika_Mojokerto/`:

   | Berkas / folder | Isi |
   |---|---|
   | `pdf/` | 50 PDF putusan |
   | `txt/` | 50 TXT (teks diekstrak dari PDF) |
   | `hasil_crawler.csv` | Metadata lengkap + link PDF + status unduhan |
   | `Overview_berpdf.xlsx` | Ringkasan 5 kolom |
   | `kandidat.json`, `state_crawler.json` | Memori crawler (daftar link & progres) |

> ⏱️ Siapkan waktu: karena jeda antar-request sengaja panjang dan hanya sebagian kecil putusan yang ber‑PDF, pengumpulan 50 putusan memakan **beberapa jam** yang dapat dicicil lintas hari.

### 4. Parameter yang dapat diubah (Cell A)

| Parameter | Nilai bawaan | Fungsi |
|---|---|---|
| `PN_SLUG` | `pn-mojokerto` | Pengadilan Negeri (sesuaikan bila memakai PN lain) |
| `KAT_FOUND` | `narkotika-dan-psikotropika-1` | Penanda klasifikasi pada URL direktori |
| `THN_MIN`, `THN_MAX` | `2000`, `2026` | Rentang tahun perkara yang dipertimbangkan |
| `TARGET` | `50` | Jumlah putusan ber‑PDF yang dikumpulkan |
| `DELAY_C` | `(20.0, 30.0)` | Jeda acak antar-request (detik) — **jangan dipersingkat** |
| `MAX_REQ` | `100` | Batas request per sesi |

### 5. Apa yang dilakukan Cell A di balik layar

1. Memuat progres lama (bila ada) dari `hasil_crawler.csv` dan `state_crawler.json`.
2. Menelusuri halaman daftar `…/pengadilan/pn-mojokerto/kategori/narkotika-dan-psikotropika-1/page/{n}.html`; tahun dibaca dari pola `/{tahun}/PN` pada nomor perkara untuk menyaring kandidat.
3. Membuka halaman detail, membaca tabel metadata (*Nomor, Tingkat Proses, Tahun, Lembaga Peradilan …*), dan memvalidasi: **PN Mojokerto · tingkat Pertama · tahun dalam rentang · bukan berstatus berkekuatan hukum tetap bila statusnya tertulis**.
4. Mengambil teks **Catatan Amar** (pola `MENGADILI … Tanggal Musyawarah`) dan memotong **Barang Bukti** dengan regex `barang bukti berupa … Membebankan`.
5. Mengambil link `download_file/…/pdf/…`; **putusan tanpa link PDF dicatat sebagai `tanpa PDF` dan dilewati**.
6. Menyimpan progres setiap putusan, dan berhenti sendiri bila server membatasi.

---

## ✋ Cara Mengunduh 5 Putusan Secara Manual

Lima putusan terbaru (2023–2024) diunduh langsung dari situs, tanpa crawler:

1. Buka **<https://putusan3.mahkamahagung.go.id/direktori.html>**.
2. Pilih **Pidana Khusus → Narkotika dan Psikotropika**, lalu filter pengadilan **PN Mojokerto**
   (atau langsung: `https://putusan3.mahkamahagung.go.id/direktori/index/pengadilan/pn-mojokerto/kategori/narkotika-dan-psikotropika-1.html`).
3. Gunakan filter **tahun putus** (mis. 2023 atau 2024) pada panel kiri.
4. Buka sebuah putusan dan periksa blok **Lampiran**: pilih hanya yang tombol **Download PDF**-nya aktif (bukan bertanda “—”).
5. Klik **Download PDF**. Berkas tersimpan dengan nama bawaan situs, mis. `putusan_434_pid.sus_2023_pn_mjk_20261023162853.pdf`.
6. Pindahkan berkas ke `Dataset/…/manual_5/`.
7. Salin metadata ke `Overview.xlsx` sebagai baris 51–55: **No Putusan**, **Lembaga Peradilan**, **Barang Bukti**, **Amar Putusan** (dibaca dari halaman putusan atau dari PDF).

| No | Nomor perkara | Diunduh |
|:--:|---|---|
| 51 | 26/Pid.Sus/2024/PN Mjk | 29‑10‑2026 |
| 52 | 281/Pid.Sus/2024/PN Mjk | 23‑10‑2026 |
| 53 | 358/Pid.Sus/2024/PN Mjk | 29‑10‑2026 |
| 54 | 434/Pid.Sus/2023/PN Mjk | 23‑10‑2026 |
| 55 | 439/Pid.Sus/2024/PN Mjk | 29‑10‑2026 |

---

## 🔬 Cara Memakai Dataset

### a. Membuka `Overview.xlsx`
```python
import pandas as pd

df = pd.read_excel("Overview/Overview.xlsx")
print(df.shape)                     # (55, 5)
print(df["No Putusan"].head())
```

### b. Mengekstrak teks dari PDF
```python
import os, pymupdf          # pip install pymupdf

def baca_pdf(path):
    with pymupdf.open(path) as doc:
        return "\n".join(halaman.get_text() for halaman in doc)

teks = baca_pdf("crawler_50/1_70_Pid.Sus_2020_PN Mjk.pdf")
print(len(teks), "karakter")
```

### c. Mesin pencari mini (TF‑IDF + cosine similarity)
Contoh berikut sudah diuji pada `Overview.xlsx` ini.

```python
import pandas as pd
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

df = pd.read_excel("Overview/Overview.xlsx")
docs = (df["Barang Bukti"].fillna("") + " " + df["Amar Putusan"].fillna("")).str.lower()

vec = TfidfVectorizer(ngram_range=(1, 2), min_df=2, sublinear_tf=True)
X = vec.fit_transform(docs)                      # matriks 55 dokumen x ±1.000 istilah

def cari(query, k=3):
    skor = cosine_similarity(vec.transform([query.lower()]), X).ravel()
    return df.assign(skor=skor).nlargest(k, "skor")[["No Putusan", "skor"]]

print(cari("menjual sabu perantara jual beli"))
```

### d. Ide eksperimen lanjutan
- 🔤 Bandingkan *stemming* Sastrawi vs tanpa *stemming* terhadap kualitas pencarian.
- ⚖️ Bandingkan **TF‑IDF vs BM25** pada kueri hukum (mis. *"permufakatan jahat"*, *"perantara jual beli"*).
- 🏷️ Ekstrak **lama pidana penjara** dan **jumlah denda** dari amar sebagai atribut terstruktur.
- 🗂️ Buat **inverted index** per bagian putusan (identitas, dakwaan, pertimbangan, amar) dan bandingkan efeknya.
- 📈 Hitung *precision/recall* dengan menyusun *judgement set* kecil secara manual.

---

## ⚠️ Keterbatasan & Catatan Kualitas Data

Dokumentasi yang jujur lebih berguna daripada dataset yang tampak sempurna. Hal‑hal berikut perlu diketahui sebelum memakai dataset ini:

| # | Catatan | Dampak / saran |
|:-:|---|---|
| 1 | **Rentang tahun.** Ketentuan penugasan merekomendasikan tahun 2023–2025. Hanya **5 putusan** (jalur manual) yang berada pada rentang itu. 50 putusan crawler berasal dari 2018–2022 dan 2026 karena **PDF hanya tersedia untuk sebagian kecil putusan**. | Jangan menganggap dataset ini mewakili putusan terbaru PN Mojokerto. |
| 2 | **Status berkekuatan hukum tetap tidak dapat diverifikasi.** Halaman putusan di situs tidak menampilkan status itu, sehingga crawler tidak dapat menyaringnya secara andal. | Putusan lama (2018–2021) lebih mungkin sudah berkekuatan hukum tetap. Verifikasi manual diperlukan bila status penting. |
| 3 | **Ekstraksi berbasis regex.** `Barang Bukti` dan `Amar Putusan` dipotong dengan pola teks. Pola tidak seragam antar majelis hakim. | Periksa PDF asli untuk analisis yang butuh ketepatan. |
| 4 | **Karakter `?` pada `Amar Putusan`** (±34 baris). Tanda kutip lengkung `“ ”` pada PDF terbaca sebagai `?` oleh mesin ekstraksi. | Ganti `?` atau abaikan saat *preprocessing*. |
| 5 | **Sisa penomoran `6.`** di akhir `Barang Bukti` (±19 baris). Potongan nomor butir amar *“6. Membebankan …”* ikut terambil. | Hapus dengan `.str.replace(r"\s*6\.\s*$", "", regex=True)`. |
| 6 | **Baris 51–55 (manual) disusun berbeda.** Teksnya diringkas dengan pemisah baris (`\n`), butir seperti *“Menetapkan status barang bukti”* tidak diuraikan, dan kolom `Lembaga Peradilan` ditulis `PN Mojokerto`. | Normalkan dahulu: `.str.replace("\n", "; ")` dan `.str.upper()`. |
| 7 | **Tahun pada nama berkas ≠ tahun putusan.** Itu tahun nomor perkara. | Gunakan teks PDF bila butuh tanggal putusan. |
| 8 | **Ukuran sampel kecil** (55 dokumen, satu pengadilan, satu klasifikasi). | Cocok untuk eksperimen pembelajaran TKI, bukan kesimpulan statistik tentang praktik peradilan. |
| 9 | **Statistik pada bagian “Sekilas Angka”** dihitung dengan regex awal (lama pidana terbaca pada 52 dari 55 putusan; denda terbaca pada 45). | Anggap sebagai gambaran kasar. |

---

## ⚖️ Etika, Lisensi, dan robots.txt

- **Sumber & sifat dokumen.** Putusan dipublikasikan oleh Mahkamah Agung RI untuk umum. Dokumen putusan pada penugasan ini diperlakukan sebagai data terbuka untuk keperluan akademik.
- **Kepatuhan crawler.** `robots.txt` situs diperiksa sebelum merancang crawler dan berisi `User-agent: *` dengan `Allow: /`, serta penanda konten (*Content‑Signal*): **`search=yes, ai-train=no, use=reference`**. Penggunaan untuk **membangun indeks pencarian** (inti TKI) sesuai dengan sinyal `search=yes`.
- **Penting:** sinyal **`ai-train=no`** berarti **dataset ini tidak boleh dipakai untuk melatih atau *fine‑tuning* model AI**.
- **Sopan terhadap server.** Jeda 20–30 detik antar-request, maksimum 100 request per sesi, satu koneksi berurutan (tanpa paralel), dan crawler berhenti otomatis saat server membalas `429/403`.
- **Data pribadi.** `Overview.xlsx` dan PDF memuat nama terdakwa sebagaimana tercantum dalam teks putusan publik. Jangan dipakai untuk memprofilkan, mempublikasikan ulang secara luas, atau menyorot individu.
- **Bukan nasihat hukum.** Dataset dan ringkasan di sini bukan referensi hukum resmi. Rujuk dokumen asli pada situs Mahkamah Agung.

---

## 🛠️ Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `HTTP 429` / `BERHENTI: ...` | Server membatasi jumlah request | Tunggu 30 menit – 2 jam atau ganti ke hotspot HP, lalu jalankan **cell yang sama**; progres dilanjutkan |
| Halaman Cloudflare *"Error 1015 — You are being rate limited"* | IP diblokir sementara karena terlalu banyak request | Berhenti total, tunggu 1–2 jam atau ganti jaringan. Jangan menurunkan `DELAY_C` |
| `Timeout: curl: (28) Operation timed out` | Server/jaringan tidak merespons 45 detik | Jalankan ulang Cell A (progres aman). Untuk mencoba otomatis 3 kali, ganti `soup_of` seperti di bawah |
| `PermissionError ... Overview.xlsx` | Berkas sedang terbuka di Excel/VS Code | Tutup berkasnya, jalankan ulang cell |
| `NameError: name 'OUT' is not defined` | Kernel baru dan **Cell 1** belum dijalankan | Jalankan Cell 1 sebelum Cell A/B |
| `ModuleNotFoundError: fitz` / `curl_cffi` | Paket belum terpasang atau kernel belum di-restart | Jalankan Cell 0, lalu **Restart** kernel |
| `FutureWarning: The fitz API is deprecated` | Peringatan versi PyMuPDF | Aman diabaikan, atau ganti `import fitz` menjadi `import pymupdf as fitz` |
| `TypeError: '<' not supported between 'str' and 'int'` di baris terakhir Cell A | Pengurutan kolom `Tahun` yang bercampur teks/angka | **Tidak memengaruhi data** (sudah tersimpan). Ganti baris terakhir dengan `pd.DataFrame(rows)["Tahun"].astype(str).value_counts().sort_index().to_dict()` |
| Hasil crawler jauh di bawah 50 | PDF memang tidak tersedia untuk sebagian besar putusan | Lanjutkan sesi berikutnya; periksa `Total ber-PDF` dan `tanpa PDF` |

**`soup_of` dengan percobaan ulang saat timeout** (opsional, menggantikan fungsi di Cell A):

```python
def soup_of(u):
    if REQ["n"] >= MAX_REQ:
        raise DibatasiC("batas sesi tercapai (sukarela). Istirahat 30 menit, lalu jalankan lagi")
    for percobaan in range(3):
        REQ["n"] += 1
        time.sleep(random.uniform(*DELAY_C))
        try:
            r = SC.get(u, timeout=60)
        except Exception as e:
            print(f"  koneksi bermasalah ({type(e).__name__}), percobaan {percobaan + 1}/3 ...")
            time.sleep(30 * (percobaan + 1))
            continue
        if r.status_code in (403, 429, 503) or b"Just a moment" in r.content[:3000]:
            raise DibatasiC(f"HTTP {r.status_code} -> {u}")
        if r.status_code != 200:
            print("  HTTP", r.status_code, u)
            return None
        return BeautifulSoup(r.text, "lxml")
    raise DibatasiC("server tidak merespons 3 kali berturut-turut")
```

---

## 📚 Daftar Lengkap 55 Putusan

| No | Nomor Perkara | Tahun Perkara | Sumber | Berkas |
|:--:|---|:--:|---|---|
| 1 | 70/Pid.Sus/2020/PN Mjk | 2020 | Crawler | `1_70_Pid.Sus_2020_PN Mjk.pdf` |
| 2 | 331/Pid.Sus/2022/PN Mjk | 2022 | Crawler | `2_331_Pid.Sus_2022_PN Mjk.pdf` |
| 3 | 172/Pid.Sus/2022/PN Mjk | 2022 | Crawler | `3_172_Pid.Sus_2022_PN Mjk.pdf` |
| 4 | 597/Pid.Sus/2020/PN Mjk | 2020 | Crawler | `4_597_Pid.Sus_2020_PN Mjk.pdf` |
| 5 | 328/Pid.Sus/2020/PN Mjk | 2020 | Crawler | `5_328_Pid.Sus_2020_PN Mjk.pdf` |
| 6 | 514/Pid.Sus/2020/PN Mjk | 2020 | Crawler | `6_514_Pid.Sus_2020_PN Mjk.pdf` |
| 7 | 378/Pid.Sus/2020/PN Mjk | 2020 | Crawler | `7_378_Pid.Sus_2020_PN Mjk.pdf` |
| 8 | 392/Pid.Sus/2020/PN Mjk | 2020 | Crawler | `8_392_Pid.Sus_2020_PN Mjk.pdf` |
| 9 | 626/Pid.Sus/2020/PN Mjk | 2020 | Crawler | `9_626_Pid.Sus_2020_PN Mjk.pdf` |
| 10 | 610/Pid.Sus/2019/PN Mjk | 2019 | Crawler | `10_610_Pid.Sus_2019_PN Mjk.pdf` |
| 11 | 611/Pid.Sus/2020/PN Mjk | 2020 | Crawler | `11_611_Pid.Sus_2020_PN Mjk.pdf` |
| 12 | 351/Pid.Sus/2020/PN Mjk | 2020 | Crawler | `12_351_Pid.Sus_2020_PN Mjk.pdf` |
| 13 | 309/Pid.Sus/2020/PN Mjk | 2020 | Crawler | `13_309_Pid.Sus_2020_PN Mjk.pdf` |
| 14 | 394/Pid.Sus/2018/PN Mjk | 2018 | Crawler | `14_394_Pid.Sus_2018_PN Mjk.pdf` |
| 15 | 35/Pid.Sus/2021/PN Mjk | 2021 | Crawler | `15_35_Pid.Sus_2021_PN Mjk.pdf` |
| 16 | 191/Pid.Sus/2018/PN Mjk | 2018 | Crawler | `16_191_Pid.Sus_2018_PN Mjk.pdf` |
| 17 | 625/Pid.Sus/2018/PN Mjk | 2018 | Crawler | `17_625_Pid.Sus_2018_PN Mjk.pdf` |
| 18 | 58/Pid.Sus/2019/PN Mjk | 2019 | Crawler | `18_58_Pid.Sus_2019_PN Mjk.pdf` |
| 19 | 336/Pid.Sus/2018/PN Mjk | 2018 | Crawler | `19_336_Pid.Sus_2018_PN Mjk.pdf` |
| 20 | 46/Pid.Sus/2019/PN Mjk | 2019 | Crawler | `20_46_Pid.Sus_2019_PN Mjk.pdf` |
| 21 | 190/Pid.Sus/2018/PN Mjk | 2018 | Crawler | `21_190_Pid.Sus_2018_PN Mjk.pdf` |
| 22 | 383/Pid.Sus/2018/PN Mjk | 2018 | Crawler | `22_383_Pid.Sus_2018_PN Mjk.pdf` |
| 23 | 47/Pid.Sus/2019/PN Mjk | 2019 | Crawler | `23_47_Pid.Sus_2019_PN Mjk.pdf` |
| 24 | 302/Pid.Sus/2018/PN Mjk | 2018 | Crawler | `24_302_Pid.Sus_2018_PN Mjk.pdf` |
| 25 | 36/Pid.Sus/2019/PN Mjk | 2019 | Crawler | `25_36_Pid.Sus_2019_PN Mjk.pdf` |
| 26 | 113/Pid.Sus/2019/PN Mjk | 2019 | Crawler | `26_113_Pid.Sus_2019_PN Mjk.pdf` |
| 27 | 147/Pid.Sus/2021/PN Mjk | 2021 | Crawler | `27_147_Pid.Sus_2021_PN Mjk.pdf` |
| 28 | 105/Pid.Sus/2019/PN Mjk | 2019 | Crawler | `28_105_Pid.Sus_2019_PN Mjk.pdf` |
| 29 | 156/Pid.Sus/2026/PN Mjk | 2026 | Crawler | `29_156_Pid.Sus_2026_PN Mjk.pdf` |
| 30 | 565/Pid.Sus/2018/PN Mjk | 2018 | Crawler | `30_565_Pid.Sus_2018_PN Mjk.pdf` |
| 31 | 173/Pid.Sus/2026/PN Mjk | 2026 | Crawler | `31_173_Pid.Sus_2026_PN Mjk.pdf` |
| 32 | 128/Pid.Sus/2021/PN Mjk | 2021 | Crawler | `32_128_Pid.Sus_2021_PN Mjk.pdf` |
| 33 | 119/Pid.Sus/2021/PN Mjk | 2021 | Crawler | `33_119_Pid.Sus_2021_PN Mjk.pdf` |
| 34 | 126/Pid.Sus/2021/PN Mjk | 2021 | Crawler | `34_126_Pid.Sus_2021_PN Mjk.pdf` |
| 35 | 628/Pid.Sus/2018/PN Mjk | 2018 | Crawler | `35_628_Pid.Sus_2018_PN Mjk.pdf` |
| 36 | 149/Pid.Sus/2021/PN Mjk | 2021 | Crawler | `36_149_Pid.Sus_2021_PN Mjk.pdf` |
| 37 | 14/Pid.Sus/2019/PN Mjk | 2019 | Crawler | `37_14_Pid.Sus_2019_PN Mjk.pdf` |
| 38 | 194/Pid.Sus/2019/PN Mjk | 2019 | Crawler | `38_194_Pid.Sus_2019_PN Mjk.pdf` |
| 39 | 15/Pid.Sus/2019/PN Mjk | 2019 | Crawler | `39_15_Pid.Sus_2019_PN Mjk.pdf` |
| 40 | 16/Pid.Sus/2019/PN Mjk | 2019 | Crawler | `40_16_Pid.Sus_2019_PN Mjk.pdf` |
| 41 | 151/Pid.Sus/2019/PN Mjk | 2019 | Crawler | `41_151_Pid.Sus_2019_PN Mjk.pdf` |
| 42 | 74/Pid.Sus/2021/PN Mjk | 2021 | Crawler | `42_74_Pid.Sus_2021_PN Mjk.pdf` |
| 43 | 246/Pid.Sus/2018/PN Mjk | 2018 | Crawler | `43_246_Pid.Sus_2018_PN Mjk.pdf` |
| 44 | 158/Pid.Sus/2021/PN Mjk | 2021 | Crawler | `44_158_Pid.Sus_2021_PN Mjk.pdf` |
| 45 | 166/Pid.Sus/2018/PN Mjk | 2018 | Crawler | `45_166_Pid.Sus_2018_PN Mjk.pdf` |
| 46 | 559/Pid.Sus/2018/PN Mjk | 2018 | Crawler | `46_559_Pid.Sus_2018_PN Mjk.pdf` |
| 47 | 119/Pid.Sus/2019/PN Mjk | 2019 | Crawler | `47_119_Pid.Sus_2019_PN Mjk.pdf` |
| 48 | 323/Pid.Sus/2018/PN Mjk | 2018 | Crawler | `48_323_Pid.Sus_2018_PN Mjk.pdf` |
| 49 | 61/Pid.Sus/2019/PN Mjk | 2019 | Crawler | `49_61_Pid.Sus_2019_PN Mjk.pdf` |
| 50 | 59/Pid.Sus/2019/PN Mjk | 2019 | Crawler | `50_59_Pid.Sus_2019_PN Mjk.pdf` |
| 51 | 26/Pid.Sus/2024/PN Mjk | 2024 | Manual (unduh 29-10-2026) | `putusan_26_pid.sus_2024_pn_mjk_20261029203357.pdf` |
| 52 | 281/Pid.Sus/2024/PN Mjk | 2024 | Manual (unduh 23-10-2026) | `putusan_281_pid.sus_2024_pn_mjk_20261023161739.pdf` |
| 53 | 358/Pid.Sus/2024/PN Mjk | 2024 | Manual (unduh 29-10-2026) | `putusan_358_pid.sus_2024_pn_mjk_20261029203226.pdf` |
| 54 | 434/Pid.Sus/2023/PN Mjk | 2023 | Manual (unduh 23-10-2026) | `putusan_434_pid.sus_2023_pn_mjk_20261023162853.pdf` |
| 55 | 439/Pid.Sus/2024/PN Mjk | 2024 | Manual (unduh 29-10-2026) | `putusan_439_pid.sus_2024_pn_mjk_20261029201024 (1).pdf` |

---

<div align="center">

**Dataset-Narkotika_204_233** · Temu Kembali Informasi · Universitas Muhammadiyah Malang · 2026

*Dibuat untuk belajar. Dipakai dengan tanggung jawab.* ⚖️

</div>
