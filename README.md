# Sistem Rekomendasi Film

## Deskripsi

Proyek ini merupakan implementasi **Sistem Rekomendasi Film** berbasis **Content-Based Filtering** menggunakan teknik **Natural Language Processing (NLP)**. Sistem ini menganalisis metadata film seperti genre, cast, crew (sutradara), keywords, dan synopsis untuk merekomendasikan 5 film yang paling mirip.

## Teknologi

Proyek ini dibangun menggunakan:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

## Instalasi

1. **Clone repositori ini**:
```bash
git clone https://github.com/username/movie-recommender-system.git
cd movie-recommender-system
```

2. **Install dependencies**:
```bash
pip install -r requirements.txt
```

3. **Download dataset** (lihat bagian Dataset di bawah)

4. **Jalankan Jupyter Notebook**:
```bash
jupyter notebook
```

5. **Buka notebook**: Klik `movie_recommender.ipynb`

6. **Jalankan semua cell**: Menu → Cell → Run All

## Dataset

Proyek ini menggunakan **TMDB 5000 Movie Dataset**. Karena batasan ukuran file, dataset **tidak disertakan** di dalam repositori ini.

### Cara Download Dataset:

1. **Kunjungi Kaggle**: [TMDB 5000 Movie Dataset](https://www.kaggle.com/tmdb/tmdb-movie-metadata)
2. **Login** dengan akun Kaggle Anda (gratis!)
3. **Download dataset** dengan klik tombol "Download"
4. **Ekstrak file .zip** yang telah diunduh
5. **Letakkan kedua file CSV** ke dalam **folder root proyek** (di folder yang sama dengan `movie_recommender.ipynb`):
   - `tmdb_5000_movies.csv`
   - `tmdb_5000_credits.csv`

> **Penting**: Notebook tidak akan berjalan tanpa kedua file CSV ini di folder root proyek!

## Gambaran Umum Proyek

Sistem ini mengimplementasikan rekomendasi film menggunakan:
- **TF-IDF Vectorization**: Mengubah fitur film menjadi vektor numerik
- **Cosine Similarity**: Mengukur kesamaan antar film
- **Fitur yang Digunakan**: Genre, keywords, cast, crew (sutradara), dan overview

### Dataset

- **tmdb_5000_movies.csv**: Metadata film (4,803 film, 20 kolom)
- **tmdb_5000_credits.csv**: Informasi cast dan crew

## Cara Kerja

1. **Data Loading**: Load dan merge dataset movies dan credits
2. **Preprocessing**: Parse kolom JSON, ekstraksi fitur relevan
3. **Feature Engineering**: Buat 'tags' dengan menggabungkan genres, keywords, cast, director, dan overview
4. **Vectorization**: Konversi tags ke vektor TF-IDF
5. **Similarity**: Hitung cosine similarity antar semua film
6. **Recommendation**: Return 5 film paling mirip

## Cara Penggunaan

### Menjalankan Notebook

1. **Launch Jupyter Notebook**:
```bash
jupyter notebook
```

2. **Buka `movie_recommender.ipynb`**

3. **Jalankan semua cell**: Menu → Cell → Run All (atau tekan Shift+Enter di setiap cell)

4. **Tunggu proses selesai** (~30-60 detik untuk semua cell)

### Mendapatkan Rekomendasi

Setelah semua cell selesai dijalankan, Anda bisa mendapatkan rekomendasi dengan:

```python
# Penggunaan dasar - dapatkan 5 rekomendasi
display_recommendations('Avatar')

# Dapatkan lebih banyak rekomendasi (misal 10)
display_recommendations('The Dark Knight', n=10)
```

### Mencari Film yang Tersedia

Untuk melihat film apa saja yang tersedia di database:

```python
# Cari film yang mengandung keyword tertentu
final_df[final_df['title'].str.contains('Star', case=False)]['title'].head(10)

# Dapatkan semua judul film yang dimulai dengan 'A'
final_df[final_df['title'].str.startswith('A')]['title'].head(20)

# Browse film secara random
final_df.sample(10)['title'].tolist()

# Dapatkan total jumlah film
print(f"Total film tersedia: {len(final_df)}")
```

**Catatan**: Judul film bersifat **case-sensitive**. Gunakan judul yang persis sama seperti yang ada di database.

### Film Populer untuk Dicoba

```python
display_recommendations('Avatar')
display_recommendations('The Dark Knight')
display_recommendations('Inception')
display_recommendations('Titanic')
display_recommendations('The Matrix')
display_recommendations('Toy Story')
display_recommendations('Frozen')
display_recommendations('Iron Man')
```

## Contoh Output

```
Recommendations for: Avatar

1. Aliens vs Predator: Requiem
   Similarity Score: 0.4523

2. Guardians of the Galaxy
   Similarity Score: 0.4201

3. Star Wars: The Clone Wars
   Similarity Score: 0.4156
...
```

## Statistik Sistem

- **Total Film**: 4,803
- **Ukuran Vocabulary**: 5,000 kata unik
- **Metode Rekomendasi**: Content-Based Filtering
- **Metrik Similarity**: Cosine Similarity

## Keterbatasan

1. **Hanya Content-Based**: Tidak mempertimbangkan preferensi user
2. **Cold Start Problem**: Film baru dengan metadata terbatas tidak mendapat rekomendasi bagus
3. **Over-Specialization**: Cenderung merekomendasikan film yang sangat mirip
4. **Tanpa Filter Kualitas**: Tidak mempertimbangkan rating atau popularitas

## Peningkatan di Masa Depan

1. **Hybrid System**: Kombinasikan dengan collaborative filtering
2. **Advanced NLP**: Gunakan Word2Vec atau BERT embeddings
3. **Web Interface**: Buat aplikasi web dengan Flask/Streamlit
4. **Diversity**: Implementasi metrik diversity
5. **Filter**: Tambahkan filter genre, tahun, rating

## Struktur Proyek

```
movie-recommender-system/
├── movie_recommender.ipynb    # Notebook utama dengan implementasi lengkap
├── tmdb_5000_movies.csv       # Dataset metadata film (unduh dari Kaggle)
├── tmdb_5000_credits.csv      # Dataset cast & crew (unduh dari Kaggle)
├── requirements.txt           # Dependencies Python
├── README.md                  # File ini - dokumentasi proyek
└── .gitignore                 # Aturan Git ignore
```

### Penjelasan File

- **movie_recommender.ipynb**: Implementasi lengkap dengan 13 bagian termasuk analisis data, preprocessing, pembangunan model, dan testing
- **CSV files**: Dataset TMDB (unduh dari Kaggle - lihat instruksi di atas). Letakkan di folder root proyek
- **requirements.txt**: Install dengan `pip install -r requirements.txt`

## Pembuat

Content-Based Movie Recommender System  
Dibangun dengan pandas, scikit-learn, dan TF-IDF vectorization

---

**Selamat menemukan film baru!**
